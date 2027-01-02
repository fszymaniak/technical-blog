---
title: "Richardson Maturity Model with The Office, part 3: Level 1"
date: 2027-01-01 10:00:00 +0000
description: "Every season and episode gets its own address, but errors still return 200 OK."
categories: [Testing]
tags: [api, rest, richardson-maturity-model, dotnet]
image:
  path: /assets/img/covers/richardson-maturity-model-level-1.png
series: "Richardson Maturity Model with The Office"
series_title: "Level 1: resources"
published: false
---

At Level 1 every season and every episode gets its own address. Errors don't get any better: ask for a season that doesn't exist and you still get `200 OK`.

The previous part was about [Level 0]({% post_url 2027-01-01-richardson-maturity-model-level-0 %}) and its single endpoint.

## From actions to resources

Back to our office. The reception desk is gone, and every season and episode now has its own door with a number on it. Fowler describes this step as handling complexity "by using divide and conquer".

Here are the same three requests at both levels:

| | Level 0 | Level 1 |
| :---- | :---- | :---- |
| All seasons | `{"action": "getAllSeasons"}` | `POST /api/v1/seasons` |
| Episodes of season 2 | `{"action": "getSeasonEpisodes", "season": 2}` | `POST /api/v1/seasons/2/episodes` |
| One episode | `{"action": "getEpisode", "season": 2, "episode": 1}` | `POST /api/v1/seasons/2/episodes/1` |

The request body is gone, because everything it said is now in the URI.

In the code, routing takes over from the big `switch`. There is a `SeasonsController` and an `EpisodesController`:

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

`[HttpPost]` on a method called `GetEpisode` should hurt a little. Level 2 will fix that.

## What got better

The access log, for a start. At Level 0 every line says `POST /api/v0/theOffice`, and now you can see which episode somebody asked for. Each endpoint also has its own parameters, which makes both the tests and the Swagger page easier to read. And you can set permissions or rate limits for one address without looking inside the body.

## What didn't

This is what `POST /api/v1/seasons/99/episodes/1` returns:

```json
{
  "success": false,
  "data": null,
  "message": "Invalid request",
  "error": "Season parameter is outside of the scope. Please select the season number between 1 and 9 (inclusive)."
}
```

It's `200 OK` again, so keep asserting on the body.

POST is a problem too. It doesn't promise that a request is safe to repeat, so a client looking at `POST /api/v1/seasons` can't tell that it only reads a list. Neither can a proxy or a cache on the way.

## Three wrong addresses

Now that the address carries information, it can also be wrong. I tried three:

| Request | Status code | Who answered? |
| :---- | :---- | :---- |
| `POST /api/v1/seasons/99/episodes` | 200, `success: false` | Our controller |
| `POST /api/v1/seasons/abc/episodes` | 400, `application/problem+json` | Model validation in ASP.NET Core |
| `POST /api/v1/seasons/2` | 404, empty body | Routing, there is no such endpoint |

Each one got a different answer from a different place. The last one is the odd one: you can ask for all seasons, or for the episodes of season 2, but not for season 2 itself. That endpoint appears only at Level 2.

It's an easy gap to miss, and an easy one to find if you go through the path piece by piece: `/seasons`, `/seasons/2`, `/seasons/2/episodes`.

In the next part we finally get a proper `404`.

Happy testing!
