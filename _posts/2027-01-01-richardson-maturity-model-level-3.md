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

Most APIs do not need Level 3. It pays off only when the clients really follow the links, and many clients do not. Still, it is worth knowing, because it allows a kind of test that is not possible on the lower levels.

This is the last part of the series. The previous one was about [Level 2]({% post_url 2027-01-01-richardson-maturity-model-level-2 %}).

## What is Level 3?

The official name is HATEOAS: Hypermedia As The Engine Of Application State. The name is terrible, but the idea is known to everybody who has used a web page. You do not remember the address of every page in a shop. You open the main page and click the links.

On Level 3 an API works in the same way. The response contains the data and also the links to what you can do next.

## How does it look?

`GET /api/v3/seasons/2/episodes/1`, showing only the `data` part:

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

`rel` tells us what the link means, and `href` tells us where it goes. The client should depend on `rel` and treat `href` as something it does not build on its own.

Notice that there is no `previous` link, because this is the first episode of the season. The last episode has no `next`. The client does not need to know how many episodes there are. It shows the "next" button when the link exists. The state of the resource decides which links we get:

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

Errors have links too. For episode 99 of season 2 we get `404` and links to the episodes of this season, to the season and to all seasons, so the client has a way back.

## What is missing here?

The same as before, I prefer to show the gaps.

- **There is no front door.** Fielding wrote that a REST API "should be entered with no prior knowledge beyond the initial URI (bookmark) and set of standardized media types". In TheOfficeAPI you have to know `/api/v3/seasons`. The root address `/` responds, but it does not link there. A link from the root would fix it.
- **The links only read.** Hypermedia is most useful when the links show which actions are allowed now, for example an order with a `cancel` link only until it is shipped. A read-only API cannot show that.
- **The format is our own.** The response is plain `application/json` with a custom `links` array, so a client has to learn it from our documentation. There are formats made for this, for example [HAL](https://stateless.group/hal_specification.html).

So we have Level 3 in the sense of the model, and by Fielding's strict definition it is still not full REST. As I wrote in the [introduction]({% post_url 2027-01-01-richardson-maturity-model-introduction %}), these are two different things.

## How to test it?

The easy way is to check that a link exists. It is not enough, because a link can exist and lead nowhere.

The better way is to let the test behave like a client: start from one address, follow every link and check that each one works. It is a small crawler:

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

I ran it against the API: it found 207 addresses, and every one returned `200`. The test knows only the first address and the last episode. If somebody adds a new link tomorrow, it will be checked without changing the test.

The last assertion is important. Without it, an API which returns no links at all would also pass.

A crawler like this works for links that are safe to follow. If your API has links with `DELETE` or `POST`, filter by `method` first, or you will have a very bad day.

## Do you need Level 3?

It can be a good choice when:

- the clients are written by people you do not know, and you want to change addresses without breaking them,
- the resource has a workflow, and the available actions depend on its state.

It is probably too much when you have one frontend made by the same team. The links make every response bigger, somebody has to maintain them, and if the client builds the addresses on its own anyway, nobody gets the benefit.

## Conclusion

The whole series in one table:

| Level | The question it answers | What to assert on |
| :---- | :---- | :---- |
| 0 | Was the message delivered? | The body, always |
| 1 | What are we talking about? | The body, and every part of the address |
| 2 | What do we want, and did it work? | The status code, the headers and the body |
| 3 | What can we do next? | All of the above, and where the links lead |

Do not chase the highest level. Find out which level your API is on, and test it according to the promises it makes.

The code is on [GitHub](https://github.com/fszymaniak/TheOfficeAPI). Suggestions and constructive feedback are more than welcome in the [Issues tab](https://github.com/fszymaniak/technical-blog/issues).

This is the way! Happy testing to all of you!
