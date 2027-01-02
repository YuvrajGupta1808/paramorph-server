# The server that runs sign-in and credits

- Issue: none
- Status: Active. Waits until the owner has read how the repos connect, in `docs/architecture.md` of paramorph-studio
- Started: 2027-01-01

## Goal

One program answers the app at `https://api.<domain>`. It takes in `identity` and adds only what belongs to a program that runs online.

The goal for all repos, what the owner decided and the order are on [one page in paramorph-studio](https://github.com/YuvrajGupta1808/paramorph-studio/blob/develop/.plans/sign-in-and-credits/README.md).

## Out of scope

- How sign-in and credits work. That is the [plan of `identity`](https://github.com/YuvrajGupta1808/paramorph-identity/blob/develop/.plans/sign-in-and-credits.md).
- The AI and the changes to a part. They have a plan of their own in this repo.
- The release workflow and the Google Cloud Platform setup. They are in the [plan of `infra`](https://github.com/YuvrajGupta1808/paramorph-infra/blob/develop/.plans/test-and-prod/README.md).

## Approach

ASP.NET Core with .NET 10. `Program.cs` only wires the parts together:

1. It reads the [settings](https://github.com/YuvrajGupta1808/paramorph-studio/blob/develop/.plans/sign-in-and-credits/infra.md#settings-of-the-server) once. When one is missing or cannot be right, the program stops and names the setting, not its value.
2. It puts in the visitor's address.
3. It adds the parts of `identity`, with its three methods.
4. It answers `/health` with `200`, without a sign-in and without asking the database. So a database that is away does not look like a broken release.

Started with the argument `migrate`, the same program brings the tables of `identity` up to date and ends. A release runs it before the new version starts, with the database user for migrations. When it fails, the program ends with an error and the old version stays.

An unexpected exception becomes a `500` in the standard form, without details.

### How `identity` comes in

As a git submodule in `modules/identity`, at a released version. CI checks out submodules for it ([the shared CI](https://github.com/YuvrajGupta1808/paramorph-studio/blob/develop/.plans/sign-in-and-credits/infra.md#the-shared-ci)). A new version comes in with a pull request of its own.

### The address of a visitor

The limits in `identity` count for each visitor, so the server has to know the visitor's own address.

- It comes from the last entry of `X-Forwarded-For`, which Google is expected to add. None of Google's pages that were read says so for Cloud Run, so the [checks by hand](https://github.com/YuvrajGupta1808/paramorph-studio/blob/develop/.plans/sign-in-and-credits/tests.md#by-hand-once-it-is-online) try it with a faked header. Earlier entries can be faked. With a load balancer it is [the second to last](https://docs.cloud.google.com/load-balancing/docs/https#x-forwarded-for_header).
- The server also reads `X-Forwarded-Proto`. Without it .NET takes the request for plain HTTP, and the sign-in fails (tried).
- Both need .NET's lists of known proxies to be emptied, because Google's addresses change.
- On one computer no proxy is in front, and the server reads neither header.

### The container image

A `Dockerfile` builds the program in one stage and runs it in a second one without the build tools, as a user without administrator rights. `.env.example` holds fake values for one computer.

## Steps

- [ ] The program, with `identity`, `/health`, the migrations and the container image

## Done when

- `dotnet test` passes, with a real PostgreSQL 17:
  - the program starts with the settings for one computer, and `/health` answers,
  - with one setting missing it stops, and the message holds no value,
  - with Google's headers it treats the request as HTTPS, and a faked first entry in `X-Forwarded-For` does not get around a limit,
  - an unexpected exception becomes a `500` without details,
  - `migrate` fills an empty database, and a second run changes nothing.
- CI builds the container image and starts it once.
- Together with the app on one computer, a person signs up by email and lands in the account.

## Decisions

- **`identity` is a submodule and not a NuGet package.** A package from GitHub needs a token even for public code.
- **The migrations are in the same program.** So the tables and the code that uses them always come from the same version.
- **`/health` does not ask the database.** When the database is away, a new version is not at fault, and its visitors get `503` from the routes that need it.
