---
title: "Richardson Maturity Model with The Office, part 1: Introduction"
date: 2027-01-01 08:00:00 +0000
---

Almost every API I meet is called a "REST API". Some of them have one endpoint that accepts only POST. Some return `200 OK` together with an error message. Some are really nice to work with. All of them have the same label, so the label alone does not tell a tester much.

The Richardson Maturity Model (RMM) gives us better words for that. In this series I will go through its levels using one small API, built four times: [TheOfficeAPI](https://github.com/fszymaniak/TheOfficeAPI). It serves seasons and episodes of The Office, it is written in .NET 10, and every level returns the same data. Only the way we talk to the API changes.

## The series

1. Introduction (you are here)
2. [Level 0: one endpoint to rule them all]({% post_url 2027-01-01-richardson-maturity-model-level-0 %})
3. [Level 1: resources]({% post_url 2027-01-01-richardson-maturity-model-level-1 %})
4. [Level 2: HTTP verbs and status codes]({% post_url 2027-01-01-richardson-maturity-model-level-2 %})
5. [Level 3: hypermedia controls]({% post_url 2027-01-01-richardson-maturity-model-level-3 %})

## Where does the model come from?

Leonard Richardson presented it in a [talk at QCon in 2008](http://www.crummy.com/writing/speaking/2008-QCon/act3.html). Martin Fowler made it popular with his [article from 2010](https://martinfowler.com/articles/richardsonMaturityModel.html), which is still the best place to read about it.

The model has four levels, and each one adds a single idea to the previous one:

| Level | What it adds | What it looks like in TheOfficeAPI |
| :---- | :---- | :---- |
| 0 | HTTP used only as transport | `POST /api/v0/theOffice` with an `action` in the body |
| 1 | Resources | `POST /api/v1/seasons/2/episodes/1` |
| 2 | HTTP verbs and status codes | `GET /api/v2/seasons/2/episodes/1` |
| 3 | Hypermedia controls | The same GET under `/api/v3`, with links in the response |
{: style="display: block; overflow-x: auto;"}

## Level 2 is not "almost REST"

It is easy to read the table as "Level 2 is 66% REST". It does not work like that. Fowler stresses that the RMM "is not a definition of levels of REST itself". Roy Fielding, who defined REST, treats Level 3 as a pre-condition of REST. So by his definition an API on Level 2 is not REST yet, and an API on Level 3 is not automatically REST either.

Does it mean that a Level 2 API is bad? No. The model describes how an API uses HTTP. It does not say if the API is fast, secure, well documented or useful. Treat it as a vocabulary, not as a score.

## Why should a tester care?

Because the level decides where the information about success and failure lives, and that is exactly what we assert on. Let's ask every level for season 99, which does not exist (nine seasons were enough):

| Level | Request | Status code | Where is the error? |
| :---- | :---- | :---- | :---- |
| 0 | `POST /api/v0/theOffice` | 200 | Only in the body |
| 1 | `POST /api/v1/seasons/99/episodes` | 200 | Only in the body |
| 2 | `GET /api/v2/seasons/99/episodes` | 404 | In the status code and in the body |
| 3 | `GET /api/v3/seasons/99/episodes` | 404 | In the status code and in the body, with a link to go back |
{: style="display: block; overflow-x: auto;"}

A test which checks only the status code would be green for the first two rows. We will come back to this in the next post.

## Run it yourself

You need the [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0):

```bash
git clone https://github.com/fszymaniak/TheOfficeAPI.git
cd TheOfficeAPI
dotnet run --project src/TheOfficeAPI
```

The API listens on `http://localhost:5000`, and Swagger UI is available at `http://localhost:5000/swagger`, with a dropdown to switch between the levels. All four levels work at the same time, so you can compare them side by side:

```bash
curl -X POST http://localhost:5000/api/v1/seasons
curl http://localhost:5000/api/v2/seasons
```

One warning about the numbers. `v0` to `v3` in the paths are maturity levels, not versions of a product. In a real project `/v2` usually means "the second version of the contract", so please do not copy this naming.

One more limitation: TheOfficeAPI is read-only. You will not find creating or deleting episodes there, and I will say it clearly when it matters.

# Conclusion

The RMM does not tell you if an API is good. It tells you how much of HTTP the API really uses, and for us testers it is a hint where to look for errors.

Next: [Level 0: one endpoint to rule them all]({% post_url 2027-01-01-richardson-maturity-model-level-0 %}).

Happy testing to all of you!
