---
title: "Richardson Maturity Model with The Office, part 2: Level 0"
date: 2027-01-01 09:00:00 +0000
description: "A failed request can return 200 OK. What Level 0 looks like and how to test it."
categories: [Testing]
tags: [api, rest, richardson-maturity-model, dotnet]
image:
  path: /assets/img/covers/richardson-maturity-model-level-0.png
series: "Richardson Maturity Model with The Office"
series_title: "Level 0: one endpoint to rule them all"
published: false
---

On Level 0 a failed request can return `200 OK`. If your test checks only the status code, it will stay green while the API tells you that something went wrong.

This is part 2 of the series. If you missed the beginning, start with the [introduction]({% post_url 2027-01-01-richardson-maturity-model-introduction %}).

## What is Level 0?

Fowler describes it as using HTTP "as a transport system for remote interactions, but without using any of the mechanisms of the web". There is one address and one method, and the body says what we want to do. Its other name is "the Swamp of POX", where POX means Plain Old XML. We use JSON here, but the swamp is the same.

Imagine an office where every request goes to one reception desk, and you have to explain on paper what you need. That is our endpoint.

## How does it look?

Everything goes to `POST /api/v0/theOffice`, and `action` decides what happens:

```http
POST /api/v0/theOffice
Content-Type: application/json

{
  "action": "getEpisode",
  "season": 2,
  "episode": 1
}
```

```json
{
  "success": true,
  "data": {
    "season": 2,
    "episodeNumber": 1,
    "title": "The Dundies",
    "releasedDate": "2005-09-20"
  },
  "message": "Episode retrieved successfully",
  "error": null
}
```

There are three actions: `getAllSeasons`, `getSeasonEpisodes` and `getEpisode`. In the controller it is one method with one `switch`. Here it is, shortened:

```csharp
[HttpPost("theOffice")]
public IActionResult HandleRequest([FromBody] ApiRequest request)
{
    switch (request.Action.ToLower())
    {
        case "getallseasons":
            // ...
        case "getseasonepisodes":
            return HandleGetSeasonEpisodes(request);

        case "getepisode":
            return HandleGetEpisode(request);

        default:
            return Ok(new ApiResponse<object>
            {
                Success = false,
                Error = $"Unknown action: {request.Action}",
                Message = "Invalid action"
            });
    }
}
```

Look at the `default` branch. We do not know this action, and we still return `Ok`.

## The failure which looks like a success

Let's ask for season 99:

```json
{
  "success": false,
  "data": null,
  "message": "Invalid request",
  "error": "Season parameter is outside of the scope. Please select the season number between 1 and 9 (inclusive)."
}
```

The status code is `200`. Anything that looks only at the status code will count it as a success: a monitoring dashboard, a retry policy, `EnsureSuccessStatusCode()` in C#, and your test.

## How to test it?

Assert on the body every time. This is a test from the repository:

```csharp
[Fact]
public async Task GetEpisode_WithInvalidSeason_ReturnsErrorResponse()
{
    // Arrange
    var request = new ApiRequest { Action = "getEpisode", Season = 999, Episode = 1 };

    // Act
    var response = await SendApiRequestAsync(request);

    // Assert
    Assert.Equal(HttpStatusCode.OK, response.StatusCode);

    var apiResponse = await DeserializeResponseAsync<ApiResponse<object>>(response);

    Assert.NotNull(apiResponse);
    Assert.False(apiResponse.Success);
    Assert.Contains("Season parameter is outside of the scope", apiResponse.Error);
}
```

`HttpStatusCode.OK` in a test for an error looks wrong, but this is the contract of Level 0. The assertion that really checks something is `Assert.False(apiResponse.Success)`.

## "Always 200" is not always true

What if we send text instead of a number?

```json
{
  "action": "getEpisode",
  "season": "two",
  "episode": 1
}
```

This time we get `400 Bad Request` with the content type `application/problem+json`, so the body has a different shape and there is no `success` field at all.

The reason is the `[ApiController]` attribute. ASP.NET Core validates the request before our method runs, and when the JSON does not match the model, the framework answers on its own. The code of the controller says "always 200", and the running API says something else. A unit test of the controller would not find it, because it skips this part of the pipeline. An integration test would.

So on Level 0 there are two kinds of errors to cover:

- business errors: `200` and `success: false`,
- malformed requests: `400` and a different body.

## When is Level 0 fine?

It is fine for an internal service with one client, where both sides are changed by the same team. Many well-known protocols also send everything to one address, for example SOAP, JSON-RPC and usually GraphQL. They have their own rules for errors, and a custom `action` field does not, so each team has to invent and document its own.

## Conclusion

On Level 0 the status code tells you that the message was delivered, not that it worked. Read the body.

Next: Level 1: resources.

Happy testing to all of you!
