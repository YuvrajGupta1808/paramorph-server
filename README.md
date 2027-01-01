# paramorph-server

The backend of Paramorph: the part that will run on a server, keep people's projects and do work for the app. It is part of [Paramorph Studio](https://github.com/YuvrajGupta1808/paramorph-studio), an open-source CAD app (a program for designing parts) for single 3D parts, and a personal project by Yuvraj Gupta.

## Why it is a separate repo

The server will own the database. Everything stored in a Paramorph account will go through it, so the rules for that data stay in one place. The app is separate because it runs in the browser and works without a server.

## Status

### Works today

No code yet. Apart from this README, the repo holds only shared setup files, such as the CI workflows (automatic checks on GitHub), the coding rules in `CLAUDE.md` and the plans in `.plans/`.

### Planned

- An API that the app calls.
- Changing a part in plain words, on one computer and without a login. [The plan](.plans/part-changes.md) is on hold.
- Checking a part online, with the files kept private and deleted afterwards ([REL-8 and REL-9](https://github.com/YuvrajGupta1808/paramorph-studio/blob/develop/docs/product-requirements.md#rel-putting-it-online)).
- Downloading your projects and deleting your account ([ACC-8](https://github.com/YuvrajGupta1808/paramorph-studio/blob/develop/docs/product-requirements.md#login-and-accounts)).
- Saving projects to an account, in a PostgreSQL database, so that a person can save on one computer and open on another ([ACC-6](https://github.com/YuvrajGupta1808/paramorph-studio/blob/develop/docs/product-requirements.md#login-and-accounts)).

The plan is to build it with .NET (ASP.NET Core).

## Run and test

There is nothing to run or test yet. The first code brings its build and test commands in the same pull request. Until then, CI checks only [the pull request itself](https://github.com/YuvrajGupta1808/paramorph-studio/blob/develop/standards/README.md#the-pipeline).

## How it fits with the other repos

None of these connections exists yet. This is the plan:

- [app](https://github.com/YuvrajGupta1808/paramorph-app): will send requests to the server.
- [checker](https://github.com/YuvrajGupta1808/paramorph-checker): will compare the parts that people upload.
- [core](https://github.com/YuvrajGupta1808/paramorph-core): will hold the code that the server shares with other repos.
- [identity](https://github.com/YuvrajGupta1808/paramorph-identity): will tell who is signed in. The server will then decide which projects that person may open.
- [infra](https://github.com/YuvrajGupta1808/paramorph-infra): will describe the Google Cloud setup that the server runs on.

The full list of repos is in [paramorph-studio](https://github.com/YuvrajGupta1808/paramorph-studio/tree/develop#repositories).

## License

MIT, as [chosen for every Paramorph repo except `app`](https://github.com/YuvrajGupta1808/paramorph-studio/blob/develop/docs/product-requirements.md#limits-to-work-within). The text is in [paramorph-studio's LICENSE](https://github.com/YuvrajGupta1808/paramorph-studio/blob/develop/LICENSE).
