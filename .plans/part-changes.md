# Changing a part in plain words

- Issue: none
- Status: On hold since 2027-01-01, because the AI builds new parts before it changes STEP files
- Started: 2027-01-01

This is the server's part of the work. The order across the repos is in [Core and the first AI change](https://github.com/YuvrajGupta1808/paramorph-studio/blob/develop/.plans/core-and-ai.md).

## Goal

A small program on the owner's computer takes a person's words from the app, lets core ask the AI, and sends back what the app has to do.

## Out of scope

- The login, the credit count and anything online. [What is missing for that](#before-it-goes-online) is listed, not planned.
- What the AI is asked and how its answer is checked. That is in [core](https://github.com/YuvrajGupta1808/paramorph-core/blob/develop/.plans/part-changes/README.md).

## Approach

This repo has no code yet. The sign-in plan makes this program too, in its own pull request 7. Whichever plan gets there first makes `Program.cs`, and the other adds its routes to it.

### What is built

| Path | Does |
| --- | --- |
| `src/Paramorph.Server/Program.cs` | Reads the settings and puts the parts together |
| `src/Paramorph.Server/Routes/PartChangeRoutes.cs` | The [routes](#routes): read, call one service, answer |
| `src/Paramorph.Server/Services/PartChangeService.cs` | Finds the progress, calls the loop, keeps the new progress |
| `src/Paramorph.Server/Services/OpenPartChange.cs` | Holds the one open change, in memory |
| `core/` | `paramorph-core` as a git submodule, at a released version |

One person on one computer needs one open change. A new one replaces it and stops its question to the AI, so there is never more than one question at a time. While a try is worked on, the change stays in place with a mark. That is how the server tells "busy" (`409`) from "unknown" (`404`).

### No paid request by accident

The server makes the real AI client only when `PARAMORPH_ALLOW_PAID_REQUESTS` is `yes`. Otherwise it does not start, and says that this setting is missing or is not `yes`. `.env.example` has it as `no`. A filled-in address and a working key are therefore not enough to spend money.

Until the owner's separate yes, only the program with the fake AI client below is used.

### Safety on one computer

There is no login in this version. Any website that is open in the same browser could try to send requests to the program, and each could cost money. So:

- It listens on `127.0.0.1` only, so no other computer reaches it.
- It answers only when the `Origin` of the request is exactly `PARAMORPH_APP_URL` and the `Host` is its own address. The check is on every route, and a request without an `Origin` is refused too.
- Both `POST` routes need an anti-forgery token in the header `X-CSRF-TOKEN`. The server makes a random one at its start and gives it out with `GET /api/sessions/current`. Another website can send a request, but the browser does not let it read the answer, so it never gets the token. A cookie is not needed for this.
- The app's page has another address than the server, so the browser first asks the server for permission (CORS). The server gives it to `PARAMORPH_APP_URL` only, for `GET`, `POST` and the headers `Content-Type` and `X-CSRF-TOKEN`.
- It starts without a credit count only when `ASPNETCORE_ENVIRONMENT` is `Development` and each of its addresses is `127.0.0.1`. In every other case it stops at the start and says what is wrong.

### Settings

| Name | Example |
| --- | --- |
| `ASPNETCORE_ENVIRONMENT` | `Development`. Without it the server does not start |
| `ASPNETCORE_URLS` | `http://127.0.0.1:5280` |
| `PARAMORPH_AI_COMPANY` | `Example AI`, the name that the app shows |
| `PARAMORPH_ALLOW_PAID_REQUESTS` | `no` |
| `PARAMORPH_APP_URL` | `http://localhost:8080`, the same name as in the sign-in plan |

The three of the [AI client](https://github.com/YuvrajGupta1808/paramorph-core/blob/develop/.plans/ai-client.md#settings) come on top. A missing one stops the start.

### Routes

The messages on them are in [core](https://github.com/YuvrajGupta1808/paramorph-core/blob/develop/.plans/part-changes/messages.md).

| Method and path | Sends | Answers |
| --- | --- | --- |
| `GET /api/sessions/current` | Nothing | `200` with `aiCompany` and `csrfToken` |
| `POST /api/part-changes` | The person's words and the part description | `200` with the next step |
| `POST /api/part-changes/{changeId}/attempts` | The number of the try, and the new part description or the problem | `200` with the next step |

- The steps are those in the [AI loop](https://github.com/YuvrajGupta1808/paramorph-core/blob/develop/.plans/part-changes/ai-loop.md#two-calls). `impossible` and `gaveUp` are normal answers and come with `200`.
- The app shows the name of the AI company before the first request (CHG-11). It comes from the settings, so no name is in the code.
- `GET /api/sessions/current` is the route of the [sign-in plan](https://github.com/YuvrajGupta1808/paramorph-studio/blob/develop/.plans/sign-in-and-credits/api.md), which also sends `csrfToken` with it. So the app works the same way once people can sign in.
- The server makes the ID of the change.
- To stop, the app closes the request. The server then ends the question to the AI. No extra route is needed.
- No message goes to the server when the person presses Accept or Reject. The change is over by then.

| Code | When |
| --- | --- |
| `400` `invalid-request` | The body breaks the format |
| `403` `request-not-trusted` | The `Origin`, the `Host` or the anti-forgery token is wrong or missing. The app reads the token again and tries once more, because a restarted server has a new one |
| `404` `part-change-not-found` | The change is unknown, over, or was replaced by a newer one |
| `409` `attempt-in-progress` | This try is being worked on already |
| `409` `wrong-attempt-number` | The try has another number than the one that is expected |
| `413` `request-too-large` | The body is over 512 KB. The largest allowed part takes about 250 KB (estimate: 1,000 faces at 250 bytes) |
| `500` `unexpected-error` | An unexpected error, without details |

Errors have the form that the sign-in plan uses: `application/problem+json` with a fixed `code`, and no exception, path or text from the request.

### When something breaks

| What happens | Result |
| --- | --- |
| The AI is slow, down, refuses the key or has no money left | `200` with the step `unavailable`, because it is an expected result of the loop. Core sets the [time limit and the repeats](https://github.com/YuvrajGupta1808/paramorph-core/blob/develop/.plans/ai-client.md#the-client). The part is unchanged |
| The connection is lost while the AI works | The app says so, and the part is unchanged. Sending the words again is a new change and a new paid request to the AI |
| The page is closed or loaded again | The same. The server drops the old change when a new one starts |
| The change is started in a second window | The second one wins. The first gets `404` |
| The server is stopped and started again | Its memory is empty and it has a new anti-forgery token. The next try gets `403`, and `404` once the app has read the new token |

The server cannot tell why a change is gone. So for every `404` the app says the same: "This change is no longer open. The part was not changed."

## Steps

- [ ] The program with its routes, for one computer only, in one pull request

It needs the release of `paramorph-core` that holds the change request and the loop, and the shared CI has to check out submodules. The second is pull request 2 of the [sign-in plan](https://github.com/YuvrajGupta1808/paramorph-studio/blob/develop/.plans/sign-in-and-credits/infra.md#the-shared-ci). Whichever plan gets there first makes that change.

## How it is tested

With the real program in the test (`WebApplicationFactory`) and the fake AI client:

- The whole way of one change, from the first request to the receipt, with the example files of the plate.
- No `Origin`, a wrong `Origin` and a wrong `Host` are refused on each route, and the AI is not asked. The same holds for a `POST` without the token and one with the token of an earlier start.
- An AI client that fails and one that never answers give the step `unavailable`, with a fake clock.
- The browser's question for permission gets a yes for the right address and none for a wrong one.
- Each missing setting stops the start. So does `PARAMORPH_ALLOW_PAID_REQUESTS=no` with the real client, a start outside Development, and an address other than `127.0.0.1`.
- A second change ends the first, and the question of the first is cancelled.
- One test for each code under [Routes](#routes). The same try sent twice at once gives one `200` and one `409` `attempt-in-progress`, and the AI is asked once.
- The name of the AI company comes from the settings.
- An unexpected exception becomes a `500` without details.

For the try in the browser the test project also has a small program of its own. It starts the same server with a fake AI client, so a person can click through the app for free. The fake finds its hole or face by size in the question that it gets, because the app gives out the IDs. This program is in `tests/`, has no real AI client in it, and is never part of the server. It needs neither `PARAMORPH_ALLOW_PAID_REQUESTS` nor the three settings of the AI client, and uses `Fake AI` as the name of the company. The other settings are the same.

## Before it goes online

Not planned here. Each point needs its own plan and the owner's yes.

- The sign-in plan, with the credit count behind `ICreditCheck`, and the account checked on every route.
- The progress of many people in PostgreSQL, because two copies of the server do not share their memory.
- A limit for all accounts together for each day, which the sign-in plan asks for. A [spend cap](https://github.com/YuvrajGupta1808/paramorph-core/blob/develop/.plans/ai-client.md#what-the-public-documents-say) at the AI company is a second net, because it does not stop at once.
- A source for the key that renews itself, when the AI takes only a token that ends ([AI client](https://github.com/YuvrajGupta1808/paramorph-core/blob/develop/.plans/ai-client.md#the-key-can-change-while-the-program-runs)).
- A setting that chooses the source of the key: a fixed one from `PARAMORPH_AI_KEY`, or a renewed token of the server's own account at the host. The name `PARAMORPH_AI_KEY_SOURCE` is a proposal.
- A start without the AI. Online, a missing AI setting or `PARAMORPH_ALLOW_PAID_REQUESTS` without `yes` must not stop the server, because the login runs in the same program. Only the AI then answers `unavailable`. On one computer the [rule above](#no-paid-request-by-accident) stays.
- The sentence in the privacy page about what goes to the AI company.

## Done when

Every test above passes in CI, without a network and without a key.

## Decisions

- `part-changes` as the name of the route. It says what it is, and it does not clash with the sign-in routes.
- The app asks and the server answers. The other options are [in core's plan](https://github.com/YuvrajGupta1808/paramorph-core/blob/develop/.plans/part-changes/messages.md#options-for-the-link).
