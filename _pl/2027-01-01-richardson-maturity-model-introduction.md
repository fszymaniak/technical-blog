---
title: "Model dojrzałości Richardsona na przykładzie The Office, część 1: Wstęp"
date: 2027-01-01 08:00:00 +0000
description: "Cztery poziomy dojrzałości API i co z nich ma tester."
image:
  path: /assets/img/covers/richardson-maturity-model-introduction.png
series: "Model dojrzałości Richardsona na przykładzie The Office"
series_title: "Wstęp"
---

Nazwij dowolne API po HTTP „REST API”, a nikt nie zaprotestuje. Może mieć jeden endpoint, który przyjmuje tylko POST. Może odpowiadać `200 OK` i dopiero w body tłumaczyć, że coś się wysypało. Nadal REST, a jakże.

Model dojrzałości Richardsona (Richardson Maturity Model, RMM) pozwala mówić o tym dokładniej. Ma cztery poziomy, od 0 do 3. Pokażę je na [TheOfficeAPI](https://github.com/fszymaniak/TheOfficeAPI), małym API w .NET 10 z sezonami i odcinkami The Office. Te same dane są tam wystawione cztery razy, raz na każdy poziom, więc dobrze widać, co się między nimi zmienia.

## Seria

1. Wstęp (jesteś tutaj)
2. Poziom 0: jeden endpoint, by wszystkimi rządzić
3. Poziom 1: zasoby
4. Poziom 2: metody HTTP i kody odpowiedzi
5. Poziom 3: hipermedia

## Skąd się wziął ten model

Leonard Richardson pokazał go w [prezentacji na QCon w 2008 roku](https://www.crummy.com/writing/speaking/2008-QCon/act3.html), a spopularyzował Martin Fowler [artykułem z 2010 roku](https://martinfowler.com/articles/richardsonMaturityModel.html). Jeśli masz przeczytać na ten temat jeszcze tylko jedną rzecz, niech to będzie Fowler.

Każdy poziom dokłada jeden pomysł do poprzedniego:

| Poziom | Co dodaje | Jak to wygląda w TheOfficeAPI |
| :---- | :---- | :---- |
| 0 | HTTP tylko jako transport | `POST /api/v0/theOffice` z polem `action` w body |
| 1 | Zasoby | `POST /api/v1/seasons/2/episodes/1` |
| 2 | Metody HTTP i kody odpowiedzi | `GET /api/v2/seasons/2/episodes/1` |
| 3 | Hipermedia | Ten sam GET pod `/api/v3`, z linkami w odpowiedzi |

## Czyli poziom 2 to REST w 66%?

Kusi, żeby tak czytać tę tabelę, ale nie. Fowler wprost pisze, że RMM nie definiuje poziomów REST-a, a według Roya Fieldinga, który REST wymyślił, poziom 3 to dopiero warunek wstępny. Jeśli trzymać się jego definicji, większość tego, co nazywamy REST-em, nim nie jest.

Nie znaczy to, że API na poziomie 2 jest złe. Model mówi tylko, ile z HTTP dane API wykorzystuje. Czy jest szybkie, bezpieczne i wygodne, to już osobna sprawa.

## Co z tego ma tester

Poziom podpowiada, gdzie szukać błędów. Zapytajmy na każdym o sezon 99, którego nie ma (dziewięć wystarczyło):

| Poziom | Żądanie | Kod odpowiedzi | Gdzie jest błąd? |
| :---- | :---- | :---- | :---- |
| 0 | `POST /api/v0/theOffice` | 200 | Tylko w body |
| 1 | `POST /api/v1/seasons/99/episodes` | 200 | Tylko w body |
| 2 | `GET /api/v2/seasons/99/episodes` | 404 | W kodzie i w body |
| 3 | `GET /api/v3/seasons/99/episodes` | 404 | W kodzie i w body, razem z linkiem powrotnym |

Jeśli Twój test sprawdza tylko kod odpowiedzi, w dwóch pierwszych wierszach przejdzie. Więcej o tym w następnej części.

## Odpal to u siebie

Potrzebujesz [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0):

```bash
git clone https://github.com/fszymaniak/TheOfficeAPI.git
cd TheOfficeAPI
dotnet run --project src/TheOfficeAPI
```

API wstaje na `http://localhost:5000`. Swagger UI jest pod `http://localhost:5000/swagger`, a poziomy przełączasz tam z listy. Wszystkie cztery działają naraz, więc możesz je porównać:

```bash
curl -X POST http://localhost:5000/api/v1/seasons
curl http://localhost:5000/api/v2/seasons
```

Nie przenoś nazw `v0`–`v3` do prawdziwego projektu. Tutaj to poziomy dojrzałości, a wszędzie indziej `/v2` oznacza drugą wersję API.

I jeszcze jedno: to API służy tylko do odczytu, więc odcinka nie dodasz ani nie usuniesz. Wrócę do tego przy poziomie 2, bo tam ma to największe znaczenie.

W następnej części poziom 0, na którym pytanie o nieistniejący sezon kończy się radosnym `200 OK`.

Udanego testowania!
