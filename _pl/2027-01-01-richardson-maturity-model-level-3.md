---
title: "Model dojrzałości Richardsona na przykładzie The Office, część 5: Poziom 3"
date: 2027-01-01 12:00:00 +0000
description: "Linki w odpowiedzi, test, który wchodzi w każdy z nich, i kiedy to się opłaca."
image:
  path: /assets/img/covers/richardson-maturity-model-level-3.png
series: "Model dojrzałości Richardsona na przykładzie The Office"
series_title: "Poziom 3: hipermedia"
published: false
---

Poziom 3 pewnie nie jest Ci potrzebny. Opłaca się, gdy klienci faktycznie chodzą po linkach z odpowiedzi, a wielu nigdy tego nie robi. Mimo to warto go poznać, choćby dlatego, że da się go przetestować tak, jak niższych poziomów się nie da.

To ostatnia część serii, zaraz po [poziomie 2]({% link _pl/2027-01-01-richardson-maturity-model-level-2.md %}).

## HATEOAS, czyli po prostu linki

Oficjalnie nazywa się to Hypermedia As The Engine Of Application State, w skrócie HATEOAS. Okropna nazwa na coś, co robisz codziennie. W sklepie internetowym nie uczysz się na pamięć adresów wszystkich podstron, tylko wchodzisz na główną i klikasz.

API na poziomie 3 działa podobnie. Oprócz danych wysyła linki do miejsc, do których możesz pójść dalej. To część `data` z `GET /api/v3/seasons/2/episodes/1`:

```json
{
  "season": 2,
  "episodeNumber": 1,
  "title": "The Dundies",
  "releasedDate": "2005-09-20",
  "links": [
    { "rel": "self", "href": "/api/v3/seasons/2/episodes/1", "method": "GET" },
    { "rel": "next", "href": "/api/v3/seasons/2/episodes/2", "method": "GET" },
    { "rel": "season", "href": "/api/v3/seasons/2", "method": "GET" },
    { "rel": "episodes", "href": "/api/v3/seasons/2/episodes", "method": "GET" },
    { "rel": "collection", "href": "/api/v3/seasons", "method": "GET" }
  ]
}
```

`rel` mówi, co link oznacza, a `href`, dokąd prowadzi. Klient powinien znaleźć właściwy `rel` i użyć adresu, który tam jest, zamiast sklejać go samemu.

Nie ma tu linku `previous`, bo to pierwszy odcinek sezonu. W ostatnim nie będzie `next`. Klient nie musi wiedzieć, ile jest odcinków: jest link, to pokazuje przycisk „następny”. W kodzie to zwykły `if`:

```csharp
if (episodeNumber < allEpisodes.Count)
{
    episodeResource.Links.Add(new Link
    {
        Rel = "next",
        Href = $"/api/v3/seasons/{seasonNumber}/episodes/{episodeNumber + 1}",
        Method = "GET"
    });
}
```

Linki są też przy błędach. Zapytaj o odcinek 99 sezonu 2, a razem z `404` dostaniesz linki do odcinków tego sezonu, do samego sezonu i do listy wszystkich sezonów.

## Czego jeszcze brakuje

Brakuje drzwi wejściowych. Według Fieldinga klient powinien na starcie znać tylko adres początkowy i standardowe typy mediów. Tutaj musi wiedzieć o `/api/v3/seasons`, bo główny adres `/` wprawdzie odpowiada, ale tam nie linkuje.

Poza tym linki służą tylko do czytania. Najwięcej dają wtedy, gdy pokazują, co wolno zrobić w tej chwili. Przykład: zamówienie, które ma link `cancel` tylko do momentu wysyłki. API tylko do odczytu nie ma tu czego pokazać.

No i format jest domowej roboty: zwykły `application/json` z tablicą `links`, której klient musi się nauczyć z naszej dokumentacji. Są gotowe formaty, na przykład [HAL](https://stateless.group/hal_specification.html).

Według modelu to więc poziom 3, a według ścisłej definicji Fieldinga nadal nie REST. Dlaczego to dwie różne rzeczy, tłumaczy [wstęp]({% link _pl/2027-01-01-richardson-maturity-model-introduction.md %}).

## Niech test przeklika wszystko

Można sprawdzić, czy link jest w odpowiedzi. Tylko że link może być i prowadzić donikąd, więc lepiej w niego wejść.

Test poniżej zaczyna od jednego adresu, wchodzi w każdy znaleziony link i sprawdza, czy działa. Taki mały crawler:

```csharp
[Fact]
public async Task EveryLink_ReachableFromSeasons_ReturnsOk()
{
    var toVisit = new Queue<string>(["/api/v3/seasons"]);
    var seen = new HashSet<string>(toVisit);

    while (toVisit.TryDequeue(out var url))
    {
        var response = await _httpClient.GetAsync(url);
        Assert.True(response.IsSuccessStatusCode, $"{url} returned {(int)response.StatusCode}");

        using var json = JsonDocument.Parse(await response.Content.ReadAsStringAsync());
        foreach (var href in FindLinks(json.RootElement))
        {
            if (seen.Add(href)) toVisit.Enqueue(href);
        }
    }

    Assert.Contains("/api/v3/seasons/9/episodes/23", seen);
}

private static IEnumerable<string> FindLinks(JsonElement element) => element.ValueKind switch
{
    JsonValueKind.Object => element.EnumerateObject().SelectMany(p =>
        p.NameEquals("href") ? [p.Value.GetString()!] : FindLinks(p.Value)),
    JsonValueKind.Array => element.EnumerateArray().SelectMany(FindLinks),
    _ => []
};
```

Na działającym API znajduje 207 adresów i wszystkie zwracają `200`. Sam zna tylko dwa: ten, od którego zaczyna, i ostatni odcinek serialu. Jeśli jutro dojdzie nowy link, też zostanie sprawdzony, a testu nie trzeba ruszać.

Nie pomijaj ostatniej asercji. Bez niej przeszłoby też API, które nie zwraca ani jednego linku.

Jedno ostrzeżenie: to działa dla linków, które można bezpiecznie otworzyć. Jeśli wśród Twoich są `DELETE` albo `POST`, najpierw odfiltruj je po `method`, bo test kliknie i w nie.

## Kiedy warto

Poziom 3 ma sens, gdy klientów piszą obcy ludzie, a Ty chcesz móc zmieniać adresy i nie psuć im kodu. Albo gdy zasób przechodzi przez kolejne etapy i od etapu zależy, co można z nim zrobić.

Przy jednym frontendzie, który robi ten sam zespół, raczej szkoda zachodu. Odpowiedzi puchną, ktoś musi pilnować linków, a jeśli frontend i tak sam skleja adresy, nikt nic z tego nie ma.

## Cała seria w jednej tabeli

| Poziom | Na jakie pytanie odpowiada | Co sprawdzać |
| :---- | :---- | :---- |
| 0 | Czy wiadomość dotarła? | Zawsze body |
| 1 | O czym rozmawiamy? | Body i każdy fragment adresu |
| 2 | Czego chcemy i czy się udało? | Kod odpowiedzi, nagłówki i body |
| 3 | Co możemy zrobić dalej? | Wszystko powyżej oraz to, dokąd prowadzą linki |

Zanim zaczniesz testować API, sprawdź, na którym jest poziomie. Będzie wiadomo, co obiecuje i co trzeba sprawdzić.

Kod jest na [GitHubie](https://github.com/fszymaniak/TheOfficeAPI). Jeśli coś tu jest nie tak albo niejasne, daj znać w [Issues](https://github.com/fszymaniak/technical-blog/issues).

Udanego testowania!
