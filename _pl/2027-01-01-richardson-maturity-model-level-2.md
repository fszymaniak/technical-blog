---
title: "Model dojrzałości Richardsona na przykładzie The Office, część 4: Poziom 2"
date: 2027-01-01 11:00:00 +0000
description: "Pierwszy poziom, na którym warto sprawdzać kod odpowiedzi."
image:
  path: /assets/img/covers/richardson-maturity-model-level-2.png
series: "Model dojrzałości Richardsona na przykładzie The Office"
series_title: "Poziom 2: metody HTTP i kody odpowiedzi"
published: false
---

Sezon 99 wreszcie zwraca `404`. Od poziomu 2 kod odpowiedzi naprawdę warto sprawdzać.

Zasoby zostają takie jak na [poziomie 1]({% link _pl/2027-01-01-richardson-maturity-model-level-1.md %}). Nowe jest to, że metoda HTTP mówi, co chcesz zrobić, a kod odpowiedzi, jak poszło.

## Co się zmienia w kodzie

Zaskakująco mało. `[HttpPost]` zamienia się w `[HttpGet]`:

```csharp
[HttpGet("{episodeNumber}")]
[ProducesResponseType(typeof(ApiResponse<Episode>), StatusCodes.Status200OK)]
[ProducesResponseType(typeof(ApiResponse<object>), StatusCodes.Status404NotFound)]
public IActionResult GetEpisode([FromRoute] int seasonNumber, [FromRoute] int episodeNumber)
```

A tam, gdzie poziom 1 dla sezonu spoza zakresu zwracał `Ok(...)`, mamy teraz `NotFound(...)`:

```csharp
if (season < 1 || season > seasonsCount)
{
    return NotFound(new ApiResponse<object>
    {
        Success = false,
        Error = $"Season parameter is outside of the scope. Please select the season number between 1 and {seasonsCount} (inclusive).",
        Message = "Invalid request"
    });
}
```

GET ma w [specyfikacji HTTP](https://www.rfc-editor.org/rfc/rfc9110.html#section-9.2) dwie obietnice. Jest **bezpieczny**, czyli klient nie prosi serwera o żadną zmianę, i **idempotentny**, czyli pięć takich samych żądań ma dać ten sam skutek co jedno. Klient może więc spokojnie ponowić żądanie po timeoucie, a przeglądarka i proxy wiedzą, że odpowiedź wolno trzymać w cache'u.

## Co odpowiada API

| Żądanie | Kod odpowiedzi |
| :---- | :---- |
| `GET /api/v2/seasons/2/episodes/1` | `200 OK` |
| `GET /api/v2/seasons/99/episodes/1` | `404 Not Found` |
| `GET /api/v2/seasons/2/episodes/99` | `404 Not Found` |
| `GET /api/v2/seasons/abc` | `400 Bad Request` |
| `DELETE /api/v2/seasons/2/episodes/1` | `405 Method Not Allowed` |

W ostatniej odpowiedzi jest jeszcze nagłówek `Allow: GET`. Przy `405` wymaga go specyfikacja.

## A gdzie POST, PUT i DELETE?

Nie ma. Serial skończył się w 2013 roku, dane się nie zmieniają, więc API służy tylko do odczytu. Gdyby dało się edytować odcinki, wyglądałoby to mniej więcej tak:

| Operacja | Żądanie | Typowy kod sukcesu |
| :---- | :---- | :---- |
| Dodanie odcinka | `POST /seasons/2/episodes` | `201 Created` z nagłówkiem `Location` |
| Zastąpienie odcinka | `PUT /seasons/2/episodes/1` | `200 OK` lub `204 No Content` |
| Usunięcie odcinka | `DELETE /seasons/2/episodes/1` | `204 No Content` |

Sam GET nie obniża poziomu. To API tylko odczytuje dane, a do tego GET jest właściwą metodą.

## Dwa różne body dla błędów

Dla sezonu `99` dostajesz nasz format, z polami `success` i `error`. Dla sezonu `abc` przychodzi `application/problem+json` prosto z ASP.NET Core. Oba kody są poprawne, ale klient musi obsłużyć dwa różne formaty.

Model dojrzałości w ogóle się tym nie zajmuje, a zgłosić i tak warto. Jest nawet standard, który załatwiłby oba przypadki: [Problem Details, RFC 9457](https://www.rfc-editor.org/rfc/rfc9457.html).

## Jak to przetestować

Teraz sprawdzanie kodu odpowiedzi ma sens. Test z repozytorium:

```csharp
[Fact]
public async Task GetEpisode_WithInvalidEpisode_Returns404NotFound()
{
    // Act
    var endpoint = string.Format(EpisodeEndpoint, 1, 999);
    var response = await _httpClient.GetAsync(endpoint);

    // Assert - Level 2 returns 404 Not Found
    Assert.Equal(HttpStatusCode.NotFound, response.StatusCode);

    var apiResponse = await DeserializeResponseAsync<ApiResponse<object>>(response);

    Assert.NotNull(apiResponse);
    Assert.False(apiResponse.Success);
    Assert.Contains("Episode parameter is outside of the scope", apiResponse.Error);
}
```

Do body zagląda nadal, bo `404` może znaczyć różne rzeczy. Zrób literówkę w adresie, a też dostaniesz `404`, tylko z pustym body. Test, który patrzy na sam kod, mógłby przejść, choć żądanie nawet nie dotarło do kontrolera.

Warto też sprawdzić metodę, która nie powinna działać. Tego testu nie ma w repozytorium, ale na działającym API przechodzi:

```csharp
[Fact]
public async Task DeleteEpisode_Returns405AndAllowHeader()
{
    var response = await _httpClient.DeleteAsync("/api/v2/seasons/2/episodes/1");

    Assert.Equal(HttpStatusCode.MethodNotAllowed, response.StatusCode);
    Assert.Contains("GET", response.Content.Headers.Allow);
}
```

Uwaga na drobiazg: w .NET nagłówek `Allow` siedzi w `response.Content.Headers`, a nie w `response.Headers`.

Wiele API kończy na poziomie 2 i często to w zupełności wystarcza. W ostatniej części zobaczymy, co daje jeszcze jeden krok.

Udanego testowania!
