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

Level 1 gives every thing its own address, but it does not fix the errors. A season which does not exist still returns `200 OK`.

This is part 3 of the series. The previous one was about [Level 0]({% post_url 2027-01-01-richardson-maturity-model-level-0 %}).

## What is Level 1?

On Level 1 we introduce resources. Instead of one reception desk, every season and every episode has its own door with a number. Fowler describes it as handling complexity "by using divide and conquer": one big endpoint is split into many smaller ones.

On Level 0 we said "run the action `getEpisode` with these parameters". On Level 1 we say "I want to talk to this episode":

| | Level 0 | Level 1 |
| :---- | :---- | :---- |
| All seasons | `{"action": "getAllSeasons"}` | `POST /api/v1/seasons` |
| Episodes of season 2 | `{"action": "getSeasonEpisodes", "season": 2}` | `POST /api/v1/seasons/2/episodes` |
| One episode | `{"action": "getEpisode", "season": 2, "episode": 1}` | `POST /api/v1/seasons/2/episodes/1` |

The body of the request is gone. What to get is now in the URI.

## How does it look in the code?

The big `switch` disappears, and routing does its job. We have `SeasonsController` and `EpisodesController`:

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

`[HttpPost]` on a method called `GetEpisode` should hurt your eyes a little. We only read data, but the method says POST. This is the part which Level 2 will fix.

## What do we get?

- **Readable logs.** On Level 0 every line in the access log is `POST /api/v0/theOffice`. On Level 1 you can see which episode was requested.
- **Smaller pieces.** Each endpoint has its own parameters, so its tests and its Swagger description are easier to read.
- **Precise rules.** Routing, permissions or rate limits can be set for one address, without reading the body first.

## What do we still not get?

The status codes. Here is the response for `POST /api/v1/seasons/99/episodes/1`:

```json
{
  "success": false,
  "data": null,
  "message": "Invalid request",
  "error": "Season parameter is outside of the scope. Please select the season number between 1 and 9 (inclusive)."
}
```

It is again `200 OK`, so the advice from the previous post is still valid: assert on the body.

The meaning is also missing. POST does not promise that the request is safe to repeat. A client that sees only `POST /api/v1/seasons` cannot know that it just reads a list, and neither can a proxy or a cache between them.

## How to test it?

With resources we get a new group of test cases, because now the address itself can be wrong. Let's check three of them:

| Request | Status code | Who answered? |
| :---- | :---- | :---- |
| `POST /api/v1/seasons/99/episodes` | 200, `success: false` | Our controller |
| `POST /api/v1/seasons/abc/episodes` | 400, `application/problem+json` | Model validation in ASP.NET Core |
| `POST /api/v1/seasons/2` | 404, empty body | Routing, there is no such endpoint |

Three wrong addresses and three different answers. The last one is interesting: you can ask for all seasons and for the episodes of season 2, but not for season 2 itself. It was added only on Level 2. When you test an API with resources, try every part of the path separately: `/seasons`, `/seasons/2`, `/seasons/2/episodes`. Gaps like this one are easy to find that way.

## Conclusion

Level 1 answers the question "what are we talking about?". It does not say what we want to do with it, or if it worked.

Next: Level 2: HTTP verbs and status codes.

Happy testing to all of you!
