# Contributing to Letterbook <!-- omit from toc -->

Welcome to the Letterbook project! We're happy you're here! There's more detail below, but if you're eager to get started with contributing to Letterbook, this is the absolute shortest guide:

1. Read the [Code of Conduct][coc].
2. Start a [Github discussion][discuss-contrib] to introduce yourself. Tell us what interests you, and we'll help you find something you want to work on.
3. Check out the development [Quick Start Guide](#quick-start).

## Table of Contents <!-- omit from toc -->

- [Code of Conduct](#code-of-conduct)
  - [Responsible "AI" Contributions](#responsible-ai-contributions)
- [Collaboration](#collaboration)
  - [Getting started](#getting-started)
  - [How to help](#how-to-help)
- [Documentation](#documentation)
  - [Useful links](#useful-links)
- [Development](#development)
  - [Quick Start](#quick-start)
  - [Navigating the Codebase](#navigating-the-codebase)
    - [Start with `Letterbook.Core`](#start-with-letterbookcore)
    - [Work on the UI](#work-on-the-ui)
    - [Work on the first-party or third-party (mastodon) API](#work-on-the-first-party-or-third-party-mastodon-api)
    - [Work on ActivityPub handling](#work-on-activitypub-handling)
    - [Work on message queue workers](#work-on-message-queue-workers)
    - [Work on other features](#work-on-other-features)
  - [Running the Server](#running-the-server)
  - [Running tests](#running-tests)
  - [Using VS Code](#using-vs-code)
  - [Using Jetbrains Rider and VisualStudio](#using-jetbrains-rider-and-visualstudio)
  - [Dependencies](#dependencies)
    - [~~_Docker_~~](#docker)
    - [Postgresql](#postgresql)
    - [Host secrets](#host-secrets)
    - [MacOS OpenSSL](#macos-openssl)
  - [Debugging](#debugging)
    - [Telemetry](#telemetry)
    - [Rootless Docker](#rootless-docker)
    - [Debugging Federation](#debugging-federation)
- [License](#license)


# Code of Conduct

First, the most important thing is to please read the [Code of Conduct][coc]. It's adapted from the commonly used contributor covenant, but it's not just boilerplate. Be sure you can uphold the project's shared values and abide by the standards laid out in that document. You're more than welcome to ask for clarification.

These values will have a direct impact on the features we do and don't implement, how we prioritize them, and how they are designed. For example:

* We believe tracking and mass data harvesting are dangerous and unethical; we won't build or support those activities and will attempt to limit the personal data we collect
* We believe that cryptocoins, NFTs, and related technologies are purposefully wasteful and deceptive; we will not incorporate them
* We believe so-called AI—especially generative AI—is extractive, wasteful, hazardous, and usually deceptive; we will view it with skepticism
* We will prefer opt-in rather than opt-out dynamics wherever possible
* We will seek and respect consent, by helping people to make well informed choices without manipulation
* We will build moderation and administration tools that preserve autonomy and privacy, as well as foster safety

## Prohibiting automated contributions (including using "AI")

We hope that you'll view contributing to the project as joining a team.
As a team, we want to learn and grow together, and to support and respect each other.
As a result, the team will not consider any unsolicited patches or reviews that were produced mostly or entirely by automation.
When reporting security issues, we consider the report itself to be the contribution.
Evidence of security issues may be produced through mostly or entirely automated means, but the report must be produced and submitted on the same terms as any other contribution.
We require that the author of any contribution be able to explain their reasoning, and help to educate others, not merely produce code.
You're welcome to use any tools you find helpful, but not at the expense of other people's time and attention.
Automated code generators shift burden and effort from the author to the reviewer.
This quickly becomes a net negative for the project, and will not be tolerated.
Violations of this policy will be treated as a violation of the [Code of Conduct][coc].

# Collaboration

Second, before you jump in and start working, we encourage you to talk to us. Please, start a [Githbub discussion][discuss-contrib] in the Contributors category. Introduce yourself, and let us know what you're interested in working on. We can help you find something you'll enjoy. And, we will likely need to talk through the project goals, or the system design and architecture.

But even if you don't need help to get on boarded, there's a good chance that whatever seems most urgent to you also seems most urgent to someone else. We would rather coordinate our efforts, to minimize waste and frustration when multiple people do overlapping work.

## Getting started

The best thing to do is to look through our active project board. Currently, that's [Single User Preview][preview-board]. Go through our open issues, and the to do items in the epics. You're also welcome to look through the epics and other issues, and open new issues if you don't find something you expected.

## How to help

There's a lot of ways you can help the project, and we're more than happy to have any contribution you can make. The main thing we need at the moment is to build out core features, but it's certainly not the only thing. We have a long way to go. We'll go farther and faster by working together. In terms of code contributions, we currently need:

1. Visual and web design
2. Web UI development
3. C# backend development

And these are the things we need, going beyond code:

1. Technical and copywriting
2. Cross-project coordination
3. Product research and design

# Documentation

Writing docs is both hard and valuable, but to be honest we haven't kept up with it as well as we should have. All of the documentation we do have is maintained here, in the Letterbook repository. There are some readme documents in project directories, but the best documents we have now are [Architecture Decision Records][adr-what]. These and other kinds of documentation are hosted at the project website, [letterbook.com][dotcom]. That site is created via a static site generator, which is also managed here in the repository, under the [Letterbook.Docs project](./Letterbook.Docs/). The SSG is designed to use a close as is practical to the same web stack as Letterbook itself. The hope is that maintaining and extending our documentation would equip contributors to also contribute to the rest of the project, and vice versa.

## Useful links

* [Letterbook Docs][dotcom]
* [ActivityPub Spec](https://www.w3.org/TR/activitypub/)
* [ActivityStreams Vocabulary](https://www.w3.org/TR/activitystreams-vocabulary/)

# Development

We've tried to make the process to get up and running as easy as possible. But it's easy for the people who work on a project regularly to not notice when complexity drifts in. If it's not straightforward to at least build and run the app for development, let us know and we'll try to correct that.

Most things are not implemented, but some of it has been stubbed out to provide some structure to the project. Letterbook is still in the very early stages. So if something looks broken, it probably is; it's not just you.

## Quick Start

This will get you up an running quickly. You can skip ahead for some discussion of our dependencies if you like.

0. [Install the dotnet 9 SDK][dotnet] and a docker runtime with docker compose (either [docker desktop][docker] or [podman][podman] should work)

1. Start up the database
```shell
docker-compose up -d
```

2. Add an application host secret
```shell
dotnet user-secrets set "HostSecret" "$(openssl rand -base64 32)" --project Source/Letterbook
```

3. Restore development and runtime dependencies
```shell
dotnet tool restore
dotnet restore Letterbook.sln
dotnet build
```

4. Run Letterbook (in watch mode)
```shell
dotnet watch run --project Source/Letterbook --launch-profile dev
```

5. An invite code was printed in the server logs on first startup. Use that code to make an account http://localhost:5127/account/register

## Navigating the Codebase

### Start with `Letterbook.Core`

Letterbook is organized in a modular fashion, which allows the service to be run in multiple different configurations. This allows the project to have a relatively simple initial setup, and also to scale up and down gracefully to (hopefully) support any expected load. However, this could make the project a little bit hard to navigate, at first. Most of the specialized application logic is contained in the Core services and data models. It's likely those will be involved when adding features or fixing bugs. Depending on what you're trying to do, you may also need to make changes in one of these projects:

### Work on the UI

- `Letterbook.Web`

All the web UI views and controllers are located there.

### Work on the first-party or third-party (mastodon) API

- `Letterbook.Api`

All the API controllers and DTOs are located there. Note the DTO (data transfer object) type mappers, as they play a large role in the function of the API.

### Work on ActivityPub handling

- `Letterbook.Adapter.ActivityPub`
- `Letterbook.Api`

Most of the functionality related to ActivityPub is in one of those projects. The Api hosts the ActivityPub endpoints, notably the inbox. It also serves `activity/json` documents when they're requested by ID. The ActivityPub adapter provides a client to send and fetch AP documents. The client signs outgoing requests on behalf of the appropriate Actor, when possible. The adapter also configures extensions to the basic ActivityStreams types, and mappers to/from core domain models.

### Work on message queue workers

- `Letterbook.Workers`

All the workers are defined and configured in the Workers project.

### Work on other features

Other adapters may of course be involved. If a change requires a new or updated db query, that would happen in the Adapters.Db project. That's also where db migrations are configured. The TimescaleFeeds project plays a critical role with timelines and notifications. Other adapters are critical when working with their respective features.


## Running the Server

> [!IMPORTANT]
> The build depends on some dotnet tools to generate some docs and assets.  
> You must run `dotnet tool restore` to get the tools before you build the project for the first time. 

Letterbook is meant to be easy to set up and run. The default `Letterbook` host project provides all the functionality of the service. However, it's also possible to run the major components on their own. In development, you can run the `Letterbook` project from any of the launch settings. 

## Running tests

The Letterbook.sln contains the full set of unit and integration tests. Unit tests have zero dependencies, and they should run in just a few seconds. Integration tests depend on hosting or connecting to real services, and will also take longer to run. To run all tests, simply run the default test command.
```shell
dotnet test
```

There is also a solution filter that excludes the integration tests. To run only unit tests, target that solution file when running dotnet test. If you're using Jetbrains Rider or Visual Studio, you can also open that `.slnf` file like a solution. 
```shell
dotnet test Letterbook.UnitTests.slnf
```

## Using VS Code

There are recommended extensions and `launch.json` targets configured in the repo. Install the extensions and then run the `Letterbook` configuration.

Tests can be run from the suggested test explorer extension.

## Using Jetbrains Rider and VisualStudio

There are `launchSettings.json` targets configured in the repo. Open Letterbook.sln and then run the `Letterbook: dev` profile.

Tests can be run from the built-in test runner.

## Dependencies

### ~~_Docker_~~
Docker is _not_ actually a dependency for Letterbook. We use docker as a convenient way to manage our other dependencies in development, but you can use other methods if you prefer. To do that, you should read on to the following sections. We don't plan to ever introduce a real dependency on Docker, although we will likely (eventually) publish a docker container image for admins who prefer that option.

### Postgresql
Letterbook depends on a Postgres database. It attempts to seed an initial administrator account on startup, so you must have the database available in order to run the app. Letterbook depends on the database for essentially everything, so even if we didn't require it on start up, we would require it for any API call you could make.

If it's your first time setting up the database you will need to apply the Database migrations by running the entity framework tools.

This process is documented in more detail at [Letterbook.Adapter.Db](Letterbook.Adapter.Db/readme.md).

### Host secrets
Letterbook depends on a host secret which comes from a secret provider in order to mint and validate authentication tokens. In development, you can use Dotnet user secrets. (We don't have a production solution, yet 😅). In the interest of developing good security practice, this is not something we can provide in the repository. You have to generate your own secret.

> [!NOTE]
> We should really do this with the database password/connection string, too

```shell
dotnet user-secrets set "HostSecret" "$(openssl rand -base64 32)" --project Letterbook
```

The actual value isn't important as long as you're just running and debugging locally. So if you don't have openssl you can use any string of 32 characters. But using cryptographically secure secrets is a good habit to build.

### MacOS OpenSSL

At the moment, Letterbook uses `System.Security.Cryptography` for its RSA implementation. On Linux and MacOS, this is backed by the system's OpenSSL library. If you are running on MacOS, you are likely to run into an exception:

```
System.PlatformNotSupportedException: OpenSSL is required for algorithm 'RSAOpenSsl' but could not be found
```

You can fix this by installing OpenSSL via [Homebrew](https://brew.sh) and providing its library path to the dotnet 
runtime. This is done by setting the environment variable `DYLD_LIBRARY_PATH`. The correct value might vary by version,
but it's likely to be `/opt/homebrew/opt/openssl@3/lib`.

If your run dotnet from the command line, you can add the environment variable to your shell's startup script.

If you use JetBrains Rider as your IDE, things are a bit more complicated. Rider doesn't launch via a shell, and MacOS
doesn't currently seem to provide a way to set global environment variables. You can work around this by either adding the
environment variable in the [launch settings file](Letterbook.Api/Properties/launchSettings.json) or creating a
local launch configuration in Rider and configuring the environment variable there:

![Screenshot of an example Rider launch configuration that specifies the library path](docs/rider-macos-openssl-launch-config.png)

For test runs, you can set the path in Rider settings: 
Settings -> Build, Execution, Deployment -> Unit Testing -> Test Runner

![Screenshot of an example Rider test runner configuration that specifies the library path](docs/rider-macos-openssl-test-runner.png)

## Debugging

![Screenshot of a grafana dashboard showing a distributed trace with correlated logs](docs/grafana-trace-detail.png)

## Troubleshooting

### Build fails Check Generated Files step

```shell
Run CHANGED=$(git status --porcelain -uno)
  CHANGED=$(git status --porcelain -uno)
  if [ -n "$CHANGED" ]; then
    echo "$CHANGED"
    echo 'Failed: Stale files'
    exit 1
  fi
  shell: /usr/bin/bash --noprofile --norc -e -o pipefail {0}
  env:
    NUGET_PACKAGES: /home/runner/work/Letterbook/Letterbook/.nuget/packages
    DOTNET_ROOT: /usr/share/dotnet
  
 M docs/OpenApi/letterbook-v1.json
Failed: Stale files
Error: Process completed with exit code 1.
```

This means you need to commit some changes to documentation files to `docs/OpenApi`.

To see what they are, do the same the [the build script](./.github/workflows/pull-request.yml) does:

```shell
dotnet build Letterbook.sln --configuration Release && git status --porcelain -uno
```

### Telemetry

Letterbook is normally very debuggable. You can just pick a launch profile and run it with debugging enabled. But, it's still a good idea to use and get familiar with the telemetry. At some point, there will be Letterbook instances running in production, and simply attaching a debugger will no longer be an option. We provide some observability backends to in docker compose, to use during development. Using our own telemetry during development helps us to make that telemetry more useful. It also generally makes it more apparent what the server is doing.

This is all provided using tools from Grafana, because they align with the [high level development philosophy][adr-01] for the project. In particular, Grafana tools are both self-hostable, and available as managed services. In addition, Grafana has a useful free tier on their hosted cloud suite. Using those tools during development means that it should be a nearly drop-in replacement to monitor production instances. We have a few dashboards already, and you're encouraged to expand those or add more, as you discover the need for them.

When you have the docker compose project up, you can access Grafana dashboards at http://localhost:3000

### Rootless Docker

One of the backends we provide is Prometheus, a very popular metrics database. By default, Prometheus works by periodically scraping HTTP metrics endpoints on the applications you're monitoring. Normally that's very simple, but it's a problem if you're running it in rootless Docker (the docker daemon doesn't have root privileges). It's very difficult to allow rootless containers to access the host's network namespace, which means that Prometheus won't be able to scrape Letterbook while its running on your host system.

The solution that seems to work best is to tunnel those connections through a unix domain socket. So, if you're running rootless docker on linux, and you want the full range of telemetry data for your dashboards, there are a couple of extra steps.

1. Add the `rootless.yml` overlay to the docker-compose.yml file  
```shell
docker compose -f docker-compose.yml -f rootless.yml up -d
```  
  
This will set up a socat container in the docker networking namespace, listening on port 3000 and forwarding to a socket that is mounted as a volume in the container. Prometheus will scrape this endpoint instead of the special docker host domain.  
  
2. Use `socat` on the host to listen on the same socket and then forward to Letterbook    
```shell
./scripts/socket.sh
```  
  
### Debugging Federation

In addition to Letterbook's own dependencies, you may find it useful to have a 3rd party system to exercise federation. The [Letterbook Sandcastles project][sandcastles] provides pre-configured instances of some other fediverse software. We encourage you to make use of that, and to contribute configurations for any other federated peers you're familiar with.

There is a `Letterbook: sandcastle` launch setting that is preconfigured to work well with the Sandcastle project. The configured host name will be `https://host.castle` when using that option. Peer services running in Sandcastles should be able to connect to Letterbook using that domain.

# License

Letterbook is licensed under the [AGPL, version 3.0][license]. The maintainers may, at our discretion, update to any future version of that license. Anyone who contributes to the project must do so under the same terms. That is, you are licensing your work to the project and the other contributors under that same license and any future version as becomes necessary.

[dotnet]: https://dotnet.microsoft.com/en-us/download
[docker]: https://www.docker.com/products/docker-desktop/
[podman]: https://podman.io/
[swagger]: http://localhost:5127/swagger/index.html
[coc]: https://github.com/Letterbook/Letterbook/blob/main/CODE_OF_CONDUCT.md
[preview-board]: https://github.com/orgs/Letterbook/projects/5/views/4
[minimum-board]: https://github.com/orgs/Letterbook/projects/1/views/2
[license]: https://github.com/Letterbook/Letterbook/blob/main/LICENSE
[adr-what]: https://www.redhat.com/architect/architecture-decision-records
[adr]: https://github.com/Letterbook/Letterbook/tree/main/docs/decisions
[adr-01]: https://github.com/Letterbook/Letterbook/tree/main/docs/decisions/01-system-design-guidance.md
[sandcastles]: https://github.com/Letterbook/Sandcastles
[discuss-contrib]: https://github.com/Letterbook/Letterbook/discussions/categories/contributing
[dotcom]: https://letterbook.com
