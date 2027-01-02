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

Ask a Level 0 API for something that doesn't exist and it may well answer `200 OK`. A test that checks only the status code will be happy with that.

If you missed the beginning, start with the [introduction]({% post_url 2027-01-01-richardson-maturity-model-introduction %}).

## One endpoint for everything

Fowler describes Level 0 as using HTTP "as a transport system for remote interactions, but without using any of the mechanisms of the web". In practice you get one address, one method, and a body that says what you want. He also calls it "the Swamp of POX", from Plain Old XML. We have JSON now, but it's the same swamp.

Picture an office with a single reception desk. Whatever you need, you go there and hand over a note. Our desk is `POST /api/v0/theOffice`, and the note has an `action` field:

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

There are two more actions, `getAllSeasons` and `getSeasonEpisodes`. All three land in the same controller method, in one `switch`. I've cut it down a bit:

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

Look at `default`. The API has no idea what you asked for and it still returns `Ok`.

## Season 99

Here is the answer for a season that was never made:

```json
{
  "success": false,
  "data": null,
  "message": "Invalid request",
  "error": "Season parameter is outside of the scope. Please select the season number between 1 and 9 (inclusive)."
}
```

The status code is `200`. Your monitoring will count this as a success. So will a retry policy, and so will `EnsureSuccessStatusCode()` in C#.

That's why tests at this level have to read the body. This one is from the repository:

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

`HttpStatusCode.OK` in a test for an error looks like a mistake, but that's the contract here. `Assert.False(apiResponse.Success)` is the line that does the work.

## Except when it isn't 200

Now send text where the API expects a number:

```json
{
  "action": "getEpisode",
  "season": "two",
  "episode": 1
}
```

You get `400 Bad Request`, with the content type `application/problem+json` and no `success` field anywhere.

This comes from the `[ApiController]` attribute. ASP.NET Core validates the request before our method runs, and if the JSON doesn't fit the model, the framework sends its own response. Read the controller and you'd swear it always returns 200. A unit test of the controller would agree, because it skips that step. You need an integration test to catch it.

So there are two kinds of errors to cover at Level 0:

- business errors, with `200` and `success: false`,
- malformed requests, with `400` and a completely different body.

## When it's a good idea

One address is fine for an internal service with one client, when the same team changes both sides. SOAP, JSON-RPC and usually GraphQL send everything to one address too. The difference is that they come with rules for reporting errors. If you invent your own `action` field, you have to invent and document those rules as well.

In the next part every season and episode gets its own address. The `200` for season 99 stays, unfortunately.

Happy testing!
