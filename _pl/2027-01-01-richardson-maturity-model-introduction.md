---
title: "Model dojrzałości Richardsona i The Office, część 1: Wstęp"
date: 2027-01-01 08:00:00 +0000
description: "Co oznaczają cztery poziomy dojrzałości i dlaczego tester powinien wiedzieć, na którym jest API."
image:
  path: /assets/img/covers/richardson-maturity-model-introduction.png
series: "Model dojrzałości Richardsona i The Office"
series_title: "Wstęp"
---

Prawie każde API, na które trafiam, nazywa się „REST API”. Jedne mają jeden endpoint, który przyjmuje tylko POST. Inne zwracają `200 OK` razem z komunikatem o błędzie. Z niektórymi naprawdę dobrze się pracuje. Wszystkie mają tę samą etykietę, więc sama etykieta niewiele mówi testerowi.

Model dojrzałości Richardsona (Richardson Maturity Model, w skrócie RMM) pozwala to lepiej nazwać. W tej serii przejdziemy przez jego poziomy na przykładzie jednego małego API, zbudowanego cztery razy: [TheOfficeAPI](https://github.com/fszymaniak/TheOfficeAPI). Udostępnia ono sezony i odcinki serialu The Office, jest napisane w .NET 10, a każdy poziom zwraca te same dane. Zmienia się tylko sposób rozmowy z API.

## Seria

1. Wstęp (jesteś tutaj)
2. Poziom 0: jeden endpoint, by wszystkimi rządzić
3. Poziom 1: zasoby
4. Poziom 2: metody HTTP i kody odpowiedzi
5. Poziom 3: hipermedia

## Skąd wziął się ten model?

Leonard Richardson przedstawił go w [prezentacji na QCon w 2008 roku](https://www.crummy.com/writing/speaking/2008-QCon/act3.html). Spopularyzował go Martin Fowler w [artykule z 2010 roku](https://martinfowler.com/articles/richardsonMaturityModel.html), od którego nadal najlepiej zacząć lekturę.

Model ma cztery poziomy, a każdy dokłada do poprzedniego jeden pomysł:

| Poziom | Co dodaje | Jak to wygląda w TheOfficeAPI |
| :---- | :---- | :---- |
| 0 | HTTP tylko jako transport | `POST /api/v0/theOffice` z polem `action` w treści żądania |
| 1 | Zasoby | `POST /api/v1/seasons/2/episodes/1` |
| 2 | Metody HTTP i kody odpowiedzi | `GET /api/v2/seasons/2/episodes/1` |
| 3 | Hipermedia | Ten sam GET pod `/api/v3`, z linkami w odpowiedzi |

## Poziom 2 to nie „prawie REST”

Łatwo odczytać tę tabelę tak, że poziom 2 to „REST w 66%”. To tak nie działa. Fowler podkreśla, że RMM nie jest definicją poziomów samego REST. Roy Fielding, który zdefiniował REST, uważa poziom 3 za warunek wstępny. Według jego definicji API na poziomie 2 nie jest więc jeszcze REST-owe, a API na poziomie 3 nie staje się takie automatycznie.

Czy to znaczy, że API na poziomie 2 jest złe? Nie. Model opisuje, jak API korzysta z HTTP. Nie mówi, czy jest szybkie, bezpieczne, dobrze udokumentowane albo przydatne. Traktuj go jak słownik, a nie jak ocenę.

## Dlaczego ma to obchodzić testera?

Bo od poziomu zależy, gdzie API informuje o sukcesie i błędzie, a właśnie to sprawdzamy w asercjach. Zapytajmy każdy poziom o sezon 99, który nie istnieje (dziewięć wystarczyło):

| Poziom | Żądanie | Kod odpowiedzi | Gdzie jest błąd? |
| :---- | :---- | :---- | :---- |
| 0 | `POST /api/v0/theOffice` | 200 | Tylko w treści |
| 1 | `POST /api/v1/seasons/99/episodes` | 200 | Tylko w treści |
| 2 | `GET /api/v2/seasons/99/episodes` | 404 | W kodzie i w treści |
| 3 | `GET /api/v3/seasons/99/episodes` | 404 | W kodzie i w treści, razem z linkiem powrotnym |

Test, który sprawdza tylko kod odpowiedzi, byłby zielony w dwóch pierwszych wierszach. Wrócimy do tego w następnym wpisie.

## Uruchom to u siebie

Potrzebujesz [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0):

```bash
git clone https://github.com/fszymaniak/TheOfficeAPI.git
cd TheOfficeAPI
dotnet run --project src/TheOfficeAPI
```

API działa pod adresem `http://localhost:5000`, a Swagger UI pod `http://localhost:5000/swagger`, z listą do przełączania poziomów. Wszystkie cztery działają jednocześnie, więc możesz je porównać obok siebie:

```bash
curl -X POST http://localhost:5000/api/v1/seasons
curl http://localhost:5000/api/v2/seasons
```

Jedno ostrzeżenie co do numerów. `v0` do `v3` w ścieżkach to poziomy dojrzałości, a nie wersje produktu. W prawdziwym projekcie `/v2` zwykle oznacza „drugą wersję kontraktu”, więc nie kopiuj tego nazewnictwa.

I jedno ograniczenie: TheOfficeAPI służy tylko do odczytu. Nie ma w nim dodawania ani usuwania odcinków, o czym przypomnę tam, gdzie to ważne.

## Podsumowanie

RMM nie powie Ci, czy API jest dobre. Powie, jak dużą część HTTP naprawdę wykorzystuje, a dla nas, testerów, to wskazówka, gdzie szukać błędów.

Następny wpis: Poziom 0: jeden endpoint, by wszystkimi rządzić.

Udanego testowania!
