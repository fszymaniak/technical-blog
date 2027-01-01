---
title: "Model dojrzałości Richardsona i The Office, część 2: Poziom 0"
date: 2027-01-01 09:00:00 +0000
description: "Nieudane żądanie może zwrócić 200 OK. Jak wygląda poziom 0 i jak go testować."
image:
  path: /assets/img/covers/richardson-maturity-model-level-0.png
series: "Model dojrzałości Richardsona i The Office"
series_title: "Poziom 0: jeden endpoint, by wszystkimi rządzić"
published: false
---

Na poziomie 0 nieudane żądanie może zwrócić `200 OK`. Jeśli Twój test sprawdza tylko kod odpowiedzi, pozostanie zielony, choć API mówi, że coś poszło nie tak.

To druga część serii. Jeśli początek Cię ominął, zacznij od [wstępu]({% link _pl/2027-01-01-richardson-maturity-model-introduction.md %}).

## Czym jest poziom 0?

Fowler opisuje go jako używanie HTTP w roli transportu dla zdalnych wywołań, bez korzystania z mechanizmów sieci WWW. Jest jeden adres i jedna metoda, a o tym, co chcemy zrobić, mówi treść żądania. Druga nazwa tego poziomu to „the Swamp of POX”, czyli bagno POX, gdzie POX oznacza Plain Old XML. Tutaj używamy JSON-a, ale bagno jest to samo.

Wyobraź sobie biuro, w którym z każdą sprawą idziesz do jednej recepcji i na kartce opisujesz, czego potrzebujesz. To właśnie nasz endpoint.

## Jak to wygląda?

Wszystko trafia do `POST /api/v0/theOffice`, a o tym, co się stanie, decyduje `action`:

```http
POST /api/v0/theOffice
Content-Type: application/json

{
  "action": "getEpisode",
  "season": 2,
  "episode": 1
}
```

```json
{
  "success": true,
  "data": {
    "season": 2,
    "episodeNumber": 1,
    "title": "The Dundies",
    "releasedDate": "2005-09-20"
  },
  "message": "Episode retrieved successfully",
  "error": null
}
```

Są trzy akcje: `getAllSeasons`, `getSeasonEpisodes` i `getEpisode`. W kontrolerze to jedna metoda z jednym `switch`. W skrócie wygląda tak:

```csharp
[HttpPost("theOffice")]
public IActionResult HandleRequest([FromBody] ApiRequest request)
{
    switch (request.Action.ToLower())
    {
        case "getallseasons":
            // ...
        case "getseasonepisodes":
            return HandleGetSeasonEpisodes(request);

        case "getepisode":
            return HandleGetEpisode(request);

        default:
            return Ok(new ApiResponse<object>
            {
                Success = false,
                Error = $"Unknown action: {request.Action}",
                Message = "Invalid action"
            });
    }
}
```

Spójrz na gałąź `default`. Nie znamy tej akcji, a i tak zwracamy `Ok`.

## Błąd, który wygląda jak sukces

Zapytajmy o sezon 99:

```json
{
  "success": false,
  "data": null,
  "message": "Invalid request",
  "error": "Season parameter is outside of the scope. Please select the season number between 1 and 9 (inclusive)."
}
```

Kod odpowiedzi to `200`. Wszystko, co patrzy tylko na kod, uzna to za sukces: dashboard w monitoringu, mechanizm ponawiania żądań, `EnsureSuccessStatusCode()` w C# i Twój test.

## Jak to testować?

Za każdym razem sprawdzaj treść odpowiedzi. Ten test pochodzi z repozytorium:

```csharp
[Fact]
public async Task GetEpisode_WithInvalidSeason_ReturnsErrorResponse()
{
    // Arrange
    var request = new ApiRequest { Action = "getEpisode", Season = 999, Episode = 1 };

    // Act
    var response = await SendApiRequestAsync(request);

    // Assert
    Assert.Equal(HttpStatusCode.OK, response.StatusCode);

    var apiResponse = await DeserializeResponseAsync<ApiResponse<object>>(response);

    Assert.NotNull(apiResponse);
    Assert.False(apiResponse.Success);
    Assert.Contains("Season parameter is outside of the scope", apiResponse.Error);
}
```

`HttpStatusCode.OK` w teście błędu wygląda na pomyłkę, ale taki jest kontrakt poziomu 0. Asercja, która naprawdę coś sprawdza, to `Assert.False(apiResponse.Success)`.

## „Zawsze 200” nie zawsze jest prawdą

A co, jeśli zamiast liczby wyślemy tekst?

```json
{
  "action": "getEpisode",
  "season": "two",
  "episode": 1
}
```

Tym razem dostajemy `400 Bad Request` z typem treści `application/problem+json`. Odpowiedź ma więc inny kształt i w ogóle nie ma w niej pola `success`.

Powodem jest atrybut `[ApiController]`. ASP.NET Core sprawdza żądanie, zanim uruchomi się nasza metoda, a gdy JSON nie pasuje do modelu, framework odpowiada sam. Kod kontrolera mówi „zawsze 200”, a działające API mówi co innego. Test jednostkowy kontrolera tego nie wykryje, bo omija tę część przetwarzania. Test integracyjny wykryje.

Na poziomie 0 trzeba więc pokryć dwa rodzaje błędów:

- błędy biznesowe: `200` i `success: false`,
- niepoprawne żądania: `400` i inna treść.

## Kiedy poziom 0 wystarczy?

Sprawdzi się w wewnętrznej usłudze z jednym klientem, gdy obie strony zmienia ten sam zespół. Wiele znanych protokołów też wysyła wszystko na jeden adres, na przykład SOAP, JSON-RPC i zwykle GraphQL. One mają jednak własne zasady zgłaszania błędów, a własne pole `action` ich nie ma, więc każdy zespół musi je wymyślić i opisać sam.

## Podsumowanie

Na poziomie 0 kod odpowiedzi mówi, że wiadomość dotarła, a nie że wszystko się udało. Czytaj treść.

Następny wpis: Poziom 1: zasoby.

Udanego testowania!
