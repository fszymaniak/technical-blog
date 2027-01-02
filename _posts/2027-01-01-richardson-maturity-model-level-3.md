---
title: "Richardson Maturity Model with The Office, part 5: Level 3"
date: 2027-01-01 12:00:00 +0000
description: "Links in the response, a test that follows all of them, and when it is worth the effort."
categories: [Testing]
tags: [api, rest, richardson-maturity-model, dotnet]
image:
  path: /assets/img/covers/richardson-maturity-model-level-3.png
series: "Richardson Maturity Model with The Office"
series_title: "Level 3: hypermedia controls"
published: false
---

You probably don't need Level 3. It pays off when clients actually follow the links in the responses, and many never do. I still think it's worth knowing, if only because you can test it in a way that isn't possible on the lower levels.

This is the last part of the series, right after [Level 2]({% post_url 2027-01-01-richardson-maturity-model-level-2 %}).

## HATEOAS, or just links

The official name is Hypermedia As The Engine Of Application State, HATEOAS for short. It's a terrible name for something you do every day. You don't memorise the address of every page in an online shop, you open the main page and click.

A Level 3 API works the same way. Along with the data, it sends links to the places you can go next. This is the `data` part of `GET /api/v3/seasons/2/episodes/1`:

```json
{
  "season": 2,
  "episodeNumber": 1,
  "title": "The Dundies",
  "releasedDate": "2005-09-20",
  "links": [
    { "rel": "self", "href": "/api/v3/seasons/2/episodes/1", "method": "GET" },
    { "rel": "next", "href": "/api/v3/seasons/2/episodes/2", "method": "GET" },
    { "rel": "season", "href": "/api/v3/seasons/2", "method": "GET" },
    { "rel": "episodes", "href": "/api/v3/seasons/2/episodes", "method": "GET" },
    { "rel": "collection", "href": "/api/v3/seasons", "method": "GET" }
  ]
}
```

`rel` says what a link means and `href` says where it goes. A client should look for the right `rel` and use whatever `href` it finds there, without building addresses on its own.

There's no `previous` link, because this is the first episode of the season. The last one has no `next`. The client doesn't have to know how many episodes there are, it just shows the "next" button when the link is there. In the code it's a simple `if`:

```csharp
if (episodeNumber < allEpisodes.Count)
{
    episodeResource.Links.Add(new Link
    {
        Rel = "next",
        Href = $"/api/v3/seasons/{seasonNumber}/episodes/{episodeNumber + 1}",
        Method = "GET"
    });
}
```

Errors have links as well. Ask for episode 99 of season 2 and, next to the `404`, you get links to the episodes of that season, to the season and to the list of all seasons.

## What's still missing

There's no front door. Fielding wrote that a REST API "should be entered with no prior knowledge beyond the initial URI (bookmark) and set of standardized media types". Here you have to know about `/api/v3/seasons`, because the root address `/` responds but doesn't link there.

The links are also only for reading. Hypermedia gets really useful when it shows what you're allowed to do right now, like an order that has a `cancel` link only until it ships. A read-only API has nothing like that to show.

And the format is home-made: plain `application/json` with a `links` array that a client has to learn from our documentation. Ready formats exist, for example [HAL](https://stateless.group/hal_specification.html).

So by the model this is Level 3, and by Fielding's strict definition it still isn't REST. The [introduction]({% post_url 2027-01-01-richardson-maturity-model-introduction %}) explains why those are two different things.

## Let the test click through everything

You could check that a link is there. But a link can be there and lead nowhere, so it's better to follow it.

The test below starts at one address, follows every link it finds and checks that each of them works. In other words, a tiny crawler:

```csharp
[Fact]
public async Task EveryLink_ReachableFromSeasons_ReturnsOk()
{
    var toVisit = new Queue<string>(["/api/v3/seasons"]);
    var seen = new HashSet<string>(toVisit);

    while (toVisit.TryDequeue(out var url))
    {
        var response = await _httpClient.GetAsync(url);
        Assert.True(response.IsSuccessStatusCode, $"{url} returned {(int)response.StatusCode}");

        using var json = JsonDocument.Parse(await response.Content.ReadAsStringAsync());
        foreach (var href in FindLinks(json.RootElement))
        {
            if (seen.Add(href)) toVisit.Enqueue(href);
        }
    }

    Assert.Contains("/api/v3/seasons/9/episodes/23", seen);
}

private static IEnumerable<string> FindLinks(JsonElement element) => element.ValueKind switch
{
    JsonValueKind.Object => element.EnumerateObject().SelectMany(p =>
        p.NameEquals("href") ? [p.Value.GetString()!] : FindLinks(p.Value)),
    JsonValueKind.Array => element.EnumerateArray().SelectMany(FindLinks),
    _ => []
};
```

Run against the API, it finds 207 addresses and all of them return `200`. The test itself knows only two: where to start and the last episode of the show. Add a new link tomorrow and it will be checked too, without touching the test.

Don't skip the last assertion. Without it, an API that returns no links at all would also pass.

One warning: this is fine for links that are safe to open. If yours include `DELETE` or `POST`, filter by `method` first, or the test will click those too.

## When it's worth it

I'd consider Level 3 when strangers write the clients and you want to be able to change addresses without breaking their code, or when a resource goes through stages and the available actions depend on where it is.

With one frontend built by the same team, I'd skip it. The responses get bigger, somebody has to maintain the links, and if the frontend builds the addresses itself anyway, nobody gains anything.

## The whole series in one table

| Level | The question it answers | What to assert on |
| :---- | :---- | :---- |
| 0 | Was the message delivered? | The body, always |
| 1 | What are we talking about? | The body, and every part of the address |
| 2 | What do we want, and did it work? | The status code, the headers and the body |
| 3 | What can we do next? | All of the above, and where the links lead |

Before you start testing an API, find out which level it's on. You'll know what it promises, and what to check.

The code is on [GitHub](https://github.com/fszymaniak/TheOfficeAPI). If something here is wrong or unclear, let me know in the [Issues tab](https://github.com/fszymaniak/technical-blog/issues).

This is the way! Happy testing!
