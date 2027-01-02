---
title: "Richardson Maturity Model with The Office, part 1: Introduction"
date: 2027-01-01 08:00:00 +0000
description: "The four maturity levels of an API, and what a tester gets out of knowing them."
categories: [Testing]
tags: [api, rest, richardson-maturity-model, dotnet]
image:
  path: /assets/img/covers/richardson-maturity-model-introduction.png
series: "Richardson Maturity Model with The Office"
series_title: "Introduction"
---

Call any HTTP API a "REST API" and nobody will object. It can have a single endpoint that takes only POST. It can answer `200 OK` and explain in the body that something broke. Still REST, apparently.

The Richardson Maturity Model (RMM) is a handy way to be more precise. It has four levels, from 0 to 3, and I'll go through them using [TheOfficeAPI](https://github.com/fszymaniak/TheOfficeAPI), a small .NET 10 API with the seasons and episodes of The Office. It serves the same data four times, once per level, so you can see exactly what each level changes.

## The series

1. Introduction (you are here)
2. Level 0: one endpoint to rule them all
3. Level 1: resources
4. Level 2: HTTP verbs and status codes
5. Level 3: hypermedia controls

## Where the model comes from

Leonard Richardson showed it in a [talk at QCon in 2008](https://www.crummy.com/writing/speaking/2008-QCon/act3.html), and Martin Fowler made it popular with an [article in 2010](https://martinfowler.com/articles/richardsonMaturityModel.html). If you read only one more thing on the topic, read Fowler.

Each level adds one idea to the previous one:

| Level | What it adds | What it looks like in TheOfficeAPI |
| :---- | :---- | :---- |
| 0 | HTTP used only as transport | `POST /api/v0/theOffice` with an `action` in the body |
| 1 | Resources | `POST /api/v1/seasons/2/episodes/1` |
| 2 | HTTP verbs and status codes | `GET /api/v2/seasons/2/episodes/1` |
| 3 | Hypermedia controls | The same GET under `/api/v3`, with links in the response |

## So Level 2 is 66% REST?

It's tempting to read the table that way, but no. Fowler writes that the RMM "is not a definition of levels of REST itself", and Roy Fielding, who came up with REST, says Level 3 is a pre-condition for it. By his definition most of what we call REST isn't.

That doesn't make a Level 2 API bad. The model only tells you how much of HTTP an API uses. Whether it's fast, secure or pleasant to work with is a separate question.

## What's in it for a tester

The level tells you where to look for errors. I asked each level for season 99, which doesn't exist (nine were enough):

| Level | Request | Status code | Where is the error? |
| :---- | :---- | :---- | :---- |
| 0 | `POST /api/v0/theOffice` | 200 | Only in the body |
| 1 | `POST /api/v1/seasons/99/episodes` | 200 | Only in the body |
| 2 | `GET /api/v2/seasons/99/episodes` | 404 | In the status code and in the body |
| 3 | `GET /api/v3/seasons/99/episodes` | 404 | In the status code and in the body, with a link to go back |

If your test checks only the status code, it passes on the first two rows. More on that in the next part.

## Run it yourself

You need the [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0):

```bash
git clone https://github.com/fszymaniak/TheOfficeAPI.git
cd TheOfficeAPI
dotnet run --project src/TheOfficeAPI
```

The API starts on `http://localhost:5000`. Swagger UI is at `http://localhost:5000/swagger`, with a dropdown for switching between levels. All four run at once, so you can compare them side by side:

```bash
curl -X POST http://localhost:5000/api/v1/seasons
curl http://localhost:5000/api/v2/seasons
```

Don't copy the `v0` to `v3` naming into a real project. Here the numbers are maturity levels, while everywhere else `/v2` means the second version of an API.

Also, the API is read-only, so there is no adding or deleting episodes. I'll come back to this at Level 2, where it matters most.

Next up is Level 0, where asking for a season that doesn't exist gets you a cheerful `200 OK`.

Happy testing!
