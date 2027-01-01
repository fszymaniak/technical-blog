---
title: "Model dojrzałości Richardsona i The Office, część 4: Poziom 2"
date: 2027-01-01 11:00:00 +0000
description: "Pierwszy poziom, na którym warto sprawdzać kod odpowiedzi."
image:
  path: /assets/img/covers/richardson-maturity-model-level-2.png
series: "Model dojrzałości Richardsona i The Office"
series_title: "Poziom 2: metody HTTP i kody odpowiedzi"
published: false
---

Poziom 2 to pierwszy poziom, na którym warto sprawdzać kod odpowiedzi. API zaczyna używać HTTP zgodnie z jego przeznaczeniem, a nasze testy się upraszczają.

To czwarta część serii. Poprzednia była o [poziomie 1]({% link _pl/2027-01-01-richardson-maturity-model-level-1.md %}).

## Czym jest poziom 2?

Zostawiamy zasoby z poziomu 1 i dodajemy dwie rzeczy:

- **metody HTTP**: metoda mówi, co chcemy zrobić,
- **kody odpowiedzi**: kod mówi, co się stało, zanim w ogóle przeczytamy treść.

## Jeden atrybut, duża różnica

W kodzie zmiana jest mała. Na poziomie 1 było `[HttpPost]`, na poziomie 2 jest `[HttpGet]`:

```csharp
[HttpGet("{episodeNumber}")]
[ProducesResponseType(typeof(ApiResponse<Episode>), StatusCodes.Status200OK)]
[ProducesResponseType(typeof(ApiResponse<object>), StatusCodes.Status404NotFound)]
public IActionResult GetEpisode([FromRoute] int seasonNumber, [FromRoute] int episodeNumber)
```

A tam, gdzie poziom 1 zwracał `Ok(...)` dla sezonu spoza zakresu, poziom 2 zwraca `NotFound(...)`:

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

Co daje nam GET? Według [specyfikacji HTTP](https://www.rfc-editor.org/rfc/rfc9110.html#section-9.2) jest **bezpieczny**, czyli klient nie prosi o żadną zmianę na serwerze, i **idempotentny**, czyli powtórzenie żądania ma taki sam zamierzony skutek jak wysłanie go raz. Klient może więc bez obaw ponowić żądanie po timeoucie, a przeglądarka lub proxy wie, że odpowiedź można zapisać w cache'u.

## Kody odpowiedzi w praktyce

To prawdziwe odpowiedzi API:

| Żądanie | Kod odpowiedzi |
| :---- | :---- |
| `GET /api/v2/seasons/2/episodes/1` | `200 OK` |
| `GET /api/v2/seasons/99/episodes/1` | `404 Not Found` |
| `GET /api/v2/seasons/2/episodes/99` | `404 Not Found` |
| `GET /api/v2/seasons/abc` | `400 Bad Request` |
| `DELETE /api/v2/seasons/2/episodes/1` | `405 Method Not Allowed` |

Ostatnia odpowiedź ma też nagłówek `Allow: GET`. Serwer mówi, którą metodę obsługuje, a specyfikacja wymaga tego przy `405`.

## Czego tu brakuje?

Dwóch rzeczy, i wolę je pokazać, niż ukryć.

**Nie ma POST, PUT ani DELETE.** Dane o The Office już się nie zmieniają, więc API służy tylko do odczytu. Gdyby pozwalało na zmiany, poziom 2 wyglądałby tak:

| Operacja | Żądanie | Typowy kod sukcesu |
| :---- | :---- | :---- |
| Dodanie odcinka | `POST /seasons/2/episodes` | `201 Created` z nagłówkiem `Location` |
| Zastąpienie odcinka | `PUT /seasons/2/episodes/1` | `200 OK` lub `204 No Content` |
| Usunięcie odcinka | `DELETE /seasons/2/episodes/1` | `204 No Content` |

Używanie samego GET nie obniża poziomu, bo GET to właściwa metoda do wszystkiego, co to API robi.

**Są dwa formaty błędów.** Dla sezonu `99` dostajemy nasz własny format z polami `success` i `error`. Dla sezonu `abc` dostajemy `application/problem+json`, utworzony przez ASP.NET Core. Oba kody są poprawne, ale klient musi rozumieć dwie różne treści. Model dojrzałości nic o tym nie mówi, a dla testera to i tak wartościowe znalezisko. Lepszy byłby jeden standardowy format dla obu przypadków, i taki istnieje: [Problem Details, RFC 9457](https://www.rfc-editor.org/rfc/rfc9457.html).

## Jak to testować?

Kod odpowiedzi jest teraz częścią kontraktu. Ten test pochodzi z repozytorium:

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

Dlaczego nadal sprawdzamy treść? Bo `404` ma więcej niż jedno znaczenie. Literówka w adresie też zwraca `404`, tylko z pustą treścią, więc test sprawdzający sam kod może przejść, choć żądanie nigdy nie dotarło do kontrolera.

Warto też dodać test metody, która nie powinna działać. Ten przechodzi na działającym API:

```csharp
[Fact]
public async Task DeleteEpisode_Returns405AndAllowHeader()
{
    var response = await _httpClient.DeleteAsync("/api/v2/seasons/2/episodes/1");

    Assert.Equal(HttpStatusCode.MethodNotAllowed, response.StatusCode);
    Assert.Contains("GET", response.Content.Headers.Allow);
}
```

Mała pułapka: w .NET nagłówek `Allow` jest w `response.Content.Headers`, a nie w `response.Headers`.

## Podsumowanie

Na poziomie 2 metoda mówi, czego chcemy, a kod odpowiedzi, co dostaliśmy. Wiele zespołów zatrzymuje się tutaj i dla wielu API to rozsądne miejsce.

Następny wpis: Poziom 3: hipermedia.

Udanego testowania!
