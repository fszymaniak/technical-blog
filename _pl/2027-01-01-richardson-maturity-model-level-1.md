---
title: "Model dojrzałości Richardsona na przykładzie The Office, część 3: Poziom 1"
date: 2027-01-01 10:00:00 +0000
description: "Każdy sezon i odcinek dostaje własny adres, ale błędy nadal zwracają 200 OK."
image:
  path: /assets/img/covers/richardson-maturity-model-level-1.png
series: "Model dojrzałości Richardsona na przykładzie The Office"
series_title: "Poziom 1: zasoby"
published: false
---

Na poziomie 1 każdy sezon i każdy odcinek dostaje własny adres. Z błędami jest po staremu: pytasz o sezon, którego nie ma, i nadal dostajesz `200 OK`.

Poprzednia część była o [poziomie 0]({% link _pl/2027-01-01-richardson-maturity-model-level-0.md %}) i jego jedynym endpoincie.

## Od akcji do zasobów

Wracamy do naszego biura. Recepcji już nie ma, za to każdy sezon i odcinek ma własne drzwi z numerem. Fowler mówi tu o zasadzie „dziel i zwyciężaj”.

Te same trzy zapytania na obu poziomach:

| | Poziom 0 | Poziom 1 |
| :---- | :---- | :---- |
| Wszystkie sezony | `{"action": "getAllSeasons"}` | `POST /api/v1/seasons` |
| Odcinki sezonu 2 | `{"action": "getSeasonEpisodes", "season": 2}` | `POST /api/v1/seasons/2/episodes` |
| Jeden odcinek | `{"action": "getEpisode", "season": 2, "episode": 1}` | `POST /api/v1/seasons/2/episodes/1` |

Body w żądaniu zniknęło, bo wszystko, co w nim było, jest teraz w URI.

W kodzie zamiast wielkiego `switch` pracuje routing. Mamy `SeasonsController` i `EpisodesController`:

```csharp
[ApiController]
[Route("api/v1/seasons/{seasonNumber}/episodes")]
public class EpisodesController : ControllerBase
{
    [HttpPost]
    public IActionResult GetSeasonEpisodes([FromRoute] int seasonNumber)
    {
        // ...
    }

    [HttpPost("{episodeNumber}")]
    public IActionResult GetEpisode([FromRoute] int seasonNumber, [FromRoute] int episodeNumber)
    {
        // ...
    }
}
```

`[HttpPost]` nad metodą `GetEpisode` powinno trochę boleć. Naprawimy to na poziomie 2.

## Co się poprawiło

Przede wszystkim logi. Na poziomie 0 w każdej linijce jest `POST /api/v0/theOffice`, a teraz widać, o który odcinek ktoś pytał. Każdy endpoint ma też własne parametry, więc i testy, i Swaggera łatwiej się czyta. Do tego uprawnienia czy limity ustawisz dla konkretnego adresu, bez zaglądania do body.

## A co nie

Oto odpowiedź na `POST /api/v1/seasons/99/episodes/1`:

```json
{
  "success": false,
  "data": null,
  "message": "Invalid request",
  "error": "Season parameter is outside of the scope. Please select the season number between 1 and 9 (inclusive)."
}
```

Znowu `200 OK`, więc dalej sprawdzaj body.

Kłopotem jest też sam POST. Nie daje gwarancji, że żądanie można bezpiecznie powtórzyć, więc z `POST /api/v1/seasons` klient nie wyczyta, że chodzi o zwykłe pobranie listy. Proxy ani cache po drodze też nie.

## Trzy złe adresy

Skoro adres coś teraz znaczy, to może być też błędny. Sprawdźmy trzy:

| Żądanie | Kod odpowiedzi | Kto odpowiedział? |
| :---- | :---- | :---- |
| `POST /api/v1/seasons/99/episodes` | 200, `success: false` | Nasz kontroler |
| `POST /api/v1/seasons/abc/episodes` | 400, `application/problem+json` | Walidacja modelu w ASP.NET Core |
| `POST /api/v1/seasons/2` | 404, puste body | Routing, bo nie ma takiego endpointu |

Za każdym razem odpowiada kto inny i inaczej. Najdziwniejszy jest ostatni przypadek: możesz zapytać o wszystkie sezony albo o odcinki sezonu 2, ale o sam sezon 2 już nie. Ten endpoint pojawia się dopiero na poziomie 2.

Łatwo to przeoczyć, ale równie łatwo znaleźć, jeśli przejdziesz ścieżkę kawałek po kawałku: `/seasons`, `/seasons/2`, `/seasons/2/episodes`.

W następnej części wreszcie dostaniemy porządne `404`.

Udanego testowania!
