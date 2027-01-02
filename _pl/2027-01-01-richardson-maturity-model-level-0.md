---
title: "Model dojrzałości Richardsona na przykładzie The Office, część 2: Poziom 0"
date: 2027-01-01 09:00:00 +0000
description: "Nieudane żądanie może zwrócić 200 OK. Jak wygląda poziom 0 i jak go testować."
image:
  path: /assets/img/covers/richardson-maturity-model-level-0.png
series: "Model dojrzałości Richardsona na przykładzie The Office"
series_title: "Poziom 0: jeden endpoint, by wszystkimi rządzić"
published: false
---

Zapytaj API na poziomie 0 o coś, czego nie ma, a może Ci odpowiedzieć `200 OK`. Test, który sprawdza tylko kod odpowiedzi, niczego nie zauważy.

Jeśli nie znasz pierwszej części, zacznij od [wstępu]({% link _pl/2027-01-01-richardson-maturity-model-introduction.md %}).

## Jeden endpoint do wszystkiego

Według Fowlera na poziomie 0 HTTP służy tylko do przesyłania wiadomości, a z reszty jego możliwości nikt nie korzysta. W praktyce masz jeden adres, jedną metodę i body, w którym piszesz, o co Ci chodzi. Fowler nazywa to też „the Swamp of POX”, bagnem POX, od Plain Old XML. Dziś mamy JSON-a, ale bagno to samo.

Wyobraź sobie biuro z jedną recepcją. Z każdą sprawą idziesz tam i podajesz karteczkę. Nasza recepcja to `POST /api/v0/theOffice`, a na karteczce jest pole `action`:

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

Są jeszcze dwie akcje: `getAllSeasons` i `getSeasonEpisodes`. Wszystkie trzy trafiają do tej samej metody kontrolera i do jednego `switch`. Tu w skróconej wersji:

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

Spójrz na `default`. API nie ma pojęcia, o co pytasz, a i tak zwraca `Ok`.

## Sezon 99

Tak wygląda odpowiedź dla sezonu, którego nigdy nie nakręcono:

```json
{
  "success": false,
  "data": null,
  "message": "Invalid request",
  "error": "Season parameter is outside of the scope. Please select the season number between 1 and 9 (inclusive)."
}
```

Kod odpowiedzi to `200`. Monitoring policzy to jako sukces, mechanizm ponawiania też, podobnie jak `EnsureSuccessStatusCode()` w C#.

Dlatego na tym poziomie test musi zajrzeć do body. Ten jest z repozytorium:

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

`HttpStatusCode.OK` w teście błędu wygląda jak pomyłka, ale taki tu jest kontrakt. Całą robotę robi `Assert.False(apiResponse.Success)`.

## Chyba że jednak nie 200

Wyślijmy teraz tekst tam, gdzie API czeka na liczbę:

```json
{
  "action": "getEpisode",
  "season": "two",
  "episode": 1
}
```

Dostajesz `400 Bad Request`, typ `application/problem+json`, a pola `success` nie ma wcale.

To sprawka atrybutu `[ApiController]`. ASP.NET Core sprawdza żądanie, zanim w ogóle dojdzie do naszej metody, i jeśli JSON nie pasuje do modelu, odpowiada za nas. Z kodu kontrolera wynika, że zawsze będzie 200. Test jednostkowy kontrolera to potwierdzi, bo ten krok omija. Żeby to wyłapać, potrzebujesz testu integracyjnego.

Na poziomie 0 masz więc do pokrycia dwa rodzaje błędów:

- biznesowe, czyli `200` i `success: false`,
- źle zbudowane żądania, czyli `400` i zupełnie inne body.

## Czy to kiedyś ma sens?

Jasne, choćby w wewnętrznej usłudze z jednym klientem, gdy obie strony zmienia ten sam zespół. SOAP, JSON-RPC i zwykle GraphQL też wysyłają wszystko na jeden adres. Tyle że one mają gotowe zasady zgłaszania błędów. Przy własnym polu `action` te zasady też musisz wymyślić i opisać.

W następnej części każdy sezon i odcinek dostanie własny adres. `200` dla sezonu 99 niestety zostaje.

Udanego testowania!
