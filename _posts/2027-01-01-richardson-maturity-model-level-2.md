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

Level 2 is the first level where a status code is worth asserting on. The API starts to use HTTP the way HTTP was designed, and our tests become simpler.

This is part 4 of the series. The previous one was about [Level 1]({% post_url 2027-01-01-richardson-maturity-model-level-1 %}).

## What is Level 2?

We keep the resources from Level 1 and add two things:

- **verbs**: the method says what we want to do,
- **status codes**: the response says what happened, before we even read the body.

## One attribute, a big difference

In the code the change is small. Level 1 had `[HttpPost]`, Level 2 has `[HttpGet]`:

```csharp
[HttpGet("{episodeNumber}")]
[ProducesResponseType(typeof(ApiResponse<Episode>), StatusCodes.Status200OK)]
[ProducesResponseType(typeof(ApiResponse<object>), StatusCodes.Status404NotFound)]
public IActionResult GetEpisode([FromRoute] int seasonNumber, [FromRoute] int episodeNumber)
```

And where Level 1 returned `Ok(...)` for a season outside of the range, Level 2 returns `NotFound(...)`:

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

What does GET give us? By the [HTTP specification](https://www.rfc-editor.org/rfc/rfc9110.html#section-9.2) it is **safe**, so the client does not ask for any change on the server, and **idempotent**, so repeating the request has the same intended effect as sending it once. Now a client can retry after a timeout without fear, and a browser or a proxy knows that the response may be cached.

## Status codes in practice

These are real answers from the API:

| Request | Status code |
| :---- | :---- |
| `GET /api/v2/seasons/2/episodes/1` | `200 OK` |
| `GET /api/v2/seasons/99/episodes/1` | `404 Not Found` |
| `GET /api/v2/seasons/2/episodes/99` | `404 Not Found` |
| `GET /api/v2/seasons/abc` | `400 Bad Request` |
| `DELETE /api/v2/seasons/2/episodes/1` | `405 Method Not Allowed` |

The last response also has the header `Allow: GET`. The server tells us which method is supported, and the specification requires it for `405`.

## What is missing here?

Two things, and I prefer to show them than to hide them.

**There is no POST, PUT or DELETE.** The data about The Office does not change anymore, so the API is read-only. If it allowed changes, Level 2 would look like this:

| Operation | Request | Typical success code |
| :---- | :---- | :---- |
| Add an episode | `POST /seasons/2/episodes` | `201 Created` with a `Location` header |
| Replace an episode | `PUT /seasons/2/episodes/1` | `200 OK` or `204 No Content` |
| Delete an episode | `DELETE /seasons/2/episodes/1` | `204 No Content` |

Using only GET does not lower the level, because GET is the right verb for everything this API does.

**There are two formats of errors.** For season `99` we get our own format with `success` and `error`. For season `abc` we get `application/problem+json`, created by ASP.NET Core. Both codes are correct, but the client has to understand two different bodies. The maturity model does not say anything about it, and it is still a good finding for a tester. One standard format for both would be better, and there is one: [Problem Details, RFC 9457](https://www.rfc-editor.org/rfc/rfc9457.html).

## How to test it?

Now the status code is part of the contract. This test comes from the repository:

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

Why do we still check the body? Because `404` has more than one meaning. A typo in the URL also returns `404`, but with an empty body, so a test which checks only the code can pass without ever reaching the controller.

It is also worth adding a test for a method which should not work. I ran this one against the API and it passes:

```csharp
[Fact]
public async Task DeleteEpisode_Returns405AndAllowHeader()
{
    var response = await _httpClient.DeleteAsync("/api/v2/seasons/2/episodes/1");

    Assert.Equal(HttpStatusCode.MethodNotAllowed, response.StatusCode);
    Assert.Contains("GET", response.Content.Headers.Allow);
}
```

A small trap: in .NET the `Allow` header is in `response.Content.Headers`, not in `response.Headers`.

## Conclusion

On Level 2 the verb says what we want and the status code says what we got. Many teams stop here, and for many APIs it is a reasonable place to stop.

Next: Level 3: hypermedia controls.

Happy testing to all of you!
