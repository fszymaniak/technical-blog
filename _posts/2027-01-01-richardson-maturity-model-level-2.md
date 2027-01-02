---
title: "Richardson Maturity Model with The Office, part 4: Level 2"
date: 2027-01-01 11:00:00 +0000
description: "The first level where a status code is worth asserting on."
categories: [Testing]
tags: [api, rest, richardson-maturity-model, dotnet]
image:
  path: /assets/img/covers/richardson-maturity-model-level-2.png
series: "Richardson Maturity Model with The Office"
series_title: "Level 2: HTTP verbs and status codes"
published: false
---

Season 99 finally returns `404`. From Level 2 on, a status code is worth asserting on.

The resources stay as they were at [Level 1]({% post_url 2027-01-01-richardson-maturity-model-level-1 %}). What's new is that the HTTP method says what you want to do, and the status code says how it went.

## The change in the code

It's surprisingly small. `[HttpPost]` becomes `[HttpGet]`:

```csharp
[HttpGet("{episodeNumber}")]
[ProducesResponseType(typeof(ApiResponse<Episode>), StatusCodes.Status200OK)]
[ProducesResponseType(typeof(ApiResponse<object>), StatusCodes.Status404NotFound)]
public IActionResult GetEpisode([FromRoute] int seasonNumber, [FromRoute] int episodeNumber)
```

And where Level 1 returned `Ok(...)` for a season out of range, we now have `NotFound(...)`:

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

GET comes with two promises from the [HTTP specification](https://www.rfc-editor.org/rfc/rfc9110.html#section-9.2). It's **safe**, meaning the client isn't asking the server to change anything, and **idempotent**, meaning that sending it five times has the same intended effect as sending it once. So a client can retry after a timeout without worrying, and a browser or a proxy knows it may cache the response.

## What the API answers

| Request | Status code |
| :---- | :---- |
| `GET /api/v2/seasons/2/episodes/1` | `200 OK` |
| `GET /api/v2/seasons/99/episodes/1` | `404 Not Found` |
| `GET /api/v2/seasons/2/episodes/99` | `404 Not Found` |
| `GET /api/v2/seasons/abc` | `400 Bad Request` |
| `DELETE /api/v2/seasons/2/episodes/1` | `405 Method Not Allowed` |

That last response also has an `Allow: GET` header, which the specification requires with a `405`.

## Where are POST, PUT and DELETE?

There aren't any. The show ended in 2013, so the data doesn't change and the API is read-only. If you could edit episodes, it would look more or less like this:

| Operation | Request | Typical success code |
| :---- | :---- | :---- |
| Add an episode | `POST /seasons/2/episodes` | `201 Created` with a `Location` header |
| Replace an episode | `PUT /seasons/2/episodes/1` | `200 OK` or `204 No Content` |
| Delete an episode | `DELETE /seasons/2/episodes/1` | `204 No Content` |

Having only GET doesn't lower the level. Everything this API does is reading, and GET is the right method for that.

## Two kinds of error body

Ask for season `99` and you get our own format, with `success` and `error`. Ask for season `abc` and you get `application/problem+json` from ASP.NET Core. Both status codes are correct, but the client has to understand two different bodies.

The maturity model has nothing to say about this. I'd still report it. There is even a standard that would cover both cases: [Problem Details, RFC 9457](https://www.rfc-editor.org/rfc/rfc9457.html).

## Testing it

Now we can check the status code and mean it. This test is from the repository:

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

It still looks at the body, because `404` can mean more than one thing. Make a typo in the URL and you also get `404`, just with an empty body. A test that checks only the code could pass without ever reaching the controller.

It's also worth testing a method that shouldn't work. This one isn't in the repository, but it passes against the API:

```csharp
[Fact]
public async Task DeleteEpisode_Returns405AndAllowHeader()
{
    var response = await _httpClient.DeleteAsync("/api/v2/seasons/2/episodes/1");

    Assert.Equal(HttpStatusCode.MethodNotAllowed, response.StatusCode);
    Assert.Contains("GET", response.Content.Headers.Allow);
}
```

Watch out for one thing here: in .NET the `Allow` header is in `response.Content.Headers`, not in `response.Headers`.

Plenty of APIs stop at Level 2, and that's often fine. The last part is about what you get if you go one step further.

Happy testing!
