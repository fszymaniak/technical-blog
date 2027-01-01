---
title: "Model dojrzałości Richardsona i The Office, część 5: Poziom 3"
date: 2027-01-01 12:00:00 +0000
description: "Linki w odpowiedzi, test, który przechodzi po wszystkich, i kiedy to się opłaca."
image:
  path: /assets/img/covers/richardson-maturity-model-level-3.png
series: "Model dojrzałości Richardsona i The Office"
series_title: "Poziom 3: hipermedia"
published: false
---

Większość API nie potrzebuje poziomu 3. Opłaca się tylko wtedy, gdy klienci naprawdę korzystają z linków, a wielu tego nie robi. Mimo to warto go znać, bo umożliwia rodzaj testu, którego na niższych poziomach nie da się napisać.

To ostatnia część serii. Poprzednia była o [poziomie 2]({% link _pl/2027-01-01-richardson-maturity-model-level-2.md %}).

## Czym jest poziom 3?

Oficjalna nazwa to HATEOAS: Hypermedia As The Engine Of Application State, czyli hipermedia jako silnik stanu aplikacji. Nazwa jest okropna, ale sam pomysł zna każdy, kto korzystał ze strony internetowej. Nie pamiętasz adresu każdej strony w sklepie. Otwierasz stronę główną i klikasz linki.

Na poziomie 3 API działa tak samo. Odpowiedź zawiera dane, a także linki do tego, co można zrobić dalej.

## Jak to wygląda?

`GET /api/v3/seasons/2/episodes/1`, tylko część `data`:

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

`rel` mówi, co link oznacza, a `href`, dokąd prowadzi. Klient powinien polegać na `rel`, a `href` traktować jako coś, czego sam nie buduje.

Zauważ, że nie ma linku `previous`, bo to pierwszy odcinek sezonu. Ostatni odcinek nie ma `next`. Klient nie musi wiedzieć, ile jest odcinków. Pokazuje przycisk „następny”, gdy link istnieje. O tym, jakie linki dostaniemy, decyduje stan zasobu:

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

Błędy też mają linki. Dla odcinka 99 sezonu 2 dostajemy `404` oraz linki do odcinków tego sezonu, do sezonu i do wszystkich sezonów, więc klient ma jak wrócić.

## Czego tu brakuje?

Tak jak poprzednio, wolę pokazać luki.

- **Nie ma drzwi wejściowych.** Według Fieldinga klient REST API powinien na początku znać tylko adres startowy i standardowe typy mediów. W TheOfficeAPI trzeba znać `/api/v3/seasons`. Adres główny `/` odpowiada, ale tam nie linkuje. Wystarczyłoby dodać taki link.
- **Linki służą tylko do odczytu.** Hipermedia najbardziej się przydają, gdy linki pokazują, co wolno zrobić w danej chwili, na przykład zamówienie z linkiem `cancel` tylko do momentu wysyłki. API tylko do odczytu tego nie pokaże.
- **Format jest nasz własny.** Odpowiedź to zwykły `application/json` z własną tablicą `links`, więc klient musi poznać ją z naszej dokumentacji. Istnieją formaty stworzone do tego celu, na przykład [HAL](https://stateless.group/hal_specification.html).

Mamy więc poziom 3 w rozumieniu modelu, ale według ścisłej definicji Fieldinga to nadal nie jest pełny REST. Jak było we [wstępie]({% link _pl/2027-01-01-richardson-maturity-model-introduction.md %}), to dwie różne rzeczy.

## Jak to testować?

Najprościej sprawdzić, czy link istnieje. To za mało, bo link może istnieć i prowadzić donikąd.

Lepiej, żeby test zachowywał się jak klient: zaczął od jednego adresu, przeszedł po każdym linku i sprawdził, czy każdy działa. To mały crawler:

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

Uruchomiony na tym API znajduje 207 adresów i każdy zwraca `200`. Test zna tylko pierwszy adres i ostatni odcinek. Jeśli jutro ktoś doda nowy link, zostanie on sprawdzony bez zmiany testu.

Ostatnia asercja jest ważna. Bez niej przeszłoby też API, które nie zwraca żadnych linków.

Taki crawler nadaje się do linków, po których można bezpiecznie przejść. Jeśli Twoje API ma linki z `DELETE` albo `POST`, najpierw filtruj po `method`, bo inaczej czeka Cię bardzo zły dzień.

## Czy potrzebujesz poziomu 3?

To może być dobry wybór, gdy:

- klientów piszą ludzie, których nie znasz, a chcesz móc zmieniać adresy bez psucia ich kodu,
- zasób ma swój cykl życia, a dostępne akcje zależą od jego stanu.

To raczej przesada, gdy masz jeden frontend tworzony przez ten sam zespół. Linki powiększają każdą odpowiedź, ktoś musi je utrzymywać, a jeśli klient i tak sam buduje adresy, nikt na tym nie zyskuje.

## Podsumowanie

Cała seria w jednej tabeli:

| Poziom | Na jakie pytanie odpowiada | Co sprawdzać |
| :---- | :---- | :---- |
| 0 | Czy wiadomość dotarła? | Treść, zawsze |
| 1 | O czym rozmawiamy? | Treść i każdy fragment adresu |
| 2 | Czego chcemy i czy się udało? | Kod odpowiedzi, nagłówki i treść |
| 3 | Co możemy zrobić dalej? | Wszystko powyżej oraz to, dokąd prowadzą linki |

Nie goń za najwyższym poziomem. Ustal, na którym jest Twoje API, i testuj je zgodnie z tym, co obiecuje.

Kod jest na [GitHubie](https://github.com/fszymaniak/TheOfficeAPI). Sugestie i konstruktywne uwagi są mile widziane w [zakładce Issues](https://github.com/fszymaniak/technical-blog/issues).

Udanego testowania!
