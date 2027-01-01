---
title: "Model dojrzałości Richardsona i The Office, część 3: Poziom 1"
date: 2027-01-01 10:00:00 +0000
description: "Każdy sezon i odcinek dostaje własny adres, ale błędy nadal zwracają 200 OK."
image:
  path: /assets/img/covers/richardson-maturity-model-level-1.png
series: "Model dojrzałości Richardsona i The Office"
series_title: "Poziom 1: zasoby"
published: false
---

Poziom 1 daje każdej rzeczy własny adres, ale nie naprawia błędów. Sezon, który nie istnieje, nadal zwraca `200 OK`.

To trzecia część serii. Poprzednia była o [poziomie 0]({% link _pl/2027-01-01-richardson-maturity-model-level-0.md %}).

## Czym jest poziom 1?

Na poziomie 1 pojawiają się zasoby. Zamiast jednej recepcji każdy sezon i każdy odcinek ma własne drzwi z numerem. Fowler opisuje to jako radzenie sobie ze złożonością metodą „dziel i zwyciężaj”: jeden duży endpoint dzielimy na wiele mniejszych.

Na poziomie 0 mówiliśmy: „uruchom akcję `getEpisode` z tymi parametrami”. Na poziomie 1 mówimy: „chcę porozmawiać z tym odcinkiem”:

| | Poziom 0 | Poziom 1 |
| :---- | :---- | :---- |
| Wszystkie sezony | `{"action": "getAllSeasons"}` | `POST /api/v1/seasons` |
| Odcinki sezonu 2 | `{"action": "getSeasonEpisodes", "season": 2}` | `POST /api/v1/seasons/2/episodes` |
| Jeden odcinek | `{"action": "getEpisode", "season": 2, "episode": 1}` | `POST /api/v1/seasons/2/episodes/1` |

Treść żądania zniknęła. To, co chcemy pobrać, jest teraz w URI.

## Jak to wygląda w kodzie?

Duży `switch` znika, a jego pracę przejmuje routing. Mamy `SeasonsController` i `EpisodesController`:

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

`[HttpPost]` nad metodą o nazwie `GetEpisode` powinno trochę kłuć w oczy. Tylko odczytujemy dane, a metoda HTTP to POST. Naprawi to dopiero poziom 2.

## Co zyskujemy?

- **Czytelne logi.** Na poziomie 0 każda linia w logu dostępu to `POST /api/v0/theOffice`. Na poziomie 1 widać, o który odcinek ktoś pytał.
- **Mniejsze części.** Każdy endpoint ma własne parametry, więc jego testy i opis w Swaggerze łatwiej się czyta.
- **Dokładniejsze reguły.** Routing, uprawnienia i limity żądań można ustawić dla jednego adresu, bez zaglądania do treści.

## Czego nadal brakuje?

Kodów odpowiedzi. Oto odpowiedź na `POST /api/v1/seasons/99/episodes/1`:

```json
{
  "success": false,
  "data": null,
  "message": "Invalid request",
  "error": "Season parameter is outside of the scope. Please select the season number between 1 and 9 (inclusive)."
}
```

To znowu `200 OK`, więc rada z poprzedniego wpisu jest aktualna: sprawdzaj treść.

Brakuje też znaczenia. POST nie obiecuje, że żądanie można bezpiecznie powtórzyć. Klient, który widzi tylko `POST /api/v1/seasons`, nie wie, że to zwykły odczyt listy. Nie wie tego też proxy ani cache po drodze.

## Jak to testować?

Razem z zasobami dochodzi nowa grupa przypadków testowych, bo teraz błędny może być sam adres. Sprawdźmy trzy:

| Żądanie | Kod odpowiedzi | Kto odpowiedział? |
| :---- | :---- | :---- |
| `POST /api/v1/seasons/99/episodes` | 200, `success: false` | Nasz kontroler |
| `POST /api/v1/seasons/abc/episodes` | 400, `application/problem+json` | Walidacja modelu w ASP.NET Core |
| `POST /api/v1/seasons/2` | 404, pusta treść | Routing, bo nie ma takiego endpointu |

Trzy błędne adresy i trzy różne odpowiedzi. Ostatnia jest ciekawa: można zapytać o wszystkie sezony i o odcinki sezonu 2, ale o sam sezon 2 już nie. Ten endpoint pojawia się dopiero na poziomie 2. Gdy testujesz API z zasobami, sprawdź każdy fragment ścieżki osobno: `/seasons`, `/seasons/2`, `/seasons/2/episodes`. Takie luki łatwo w ten sposób znaleźć.

## Podsumowanie

Poziom 1 odpowiada na pytanie „o czym rozmawiamy?”. Nie mówi, co chcemy z tym zrobić ani czy się udało.

Następny wpis: Poziom 2: metody HTTP i kody odpowiedzi.

Udanego testowania!
