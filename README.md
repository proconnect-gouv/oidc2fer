# An OIDC Gateway to the french SAML education federation (RENATER)

As of today, this project is **not yet ready for production**. Expect breaking changes.

## Getting started

### Prerequisite

Make sure you have a recent version of Docker and [Docker
Compose](https://docs.docker.com/compose/install) installed on your laptop:

```bash
$ docker -v
  Docker version 20.10.2, build 2291f61

$ docker compose -v
  docker compose version 1.27.4, build 40524192
```

> ⚠️ You may need to run the following commands with `sudo` but this can be
> avoided by assigning your user to the `docker` group.

### Local development (without Docker)

Install [uv](https://docs.astral.sh/uv/getting-started/installation/) then:

```bash
uv sync --group dev   # creates .venv and installs all dependencies
uv run pytest         # run unit tests
uv run ruff format src tests satosa
uv run ruff check src tests satosa
uv run pylint src/oidc2fer
```

### Project bootstrap

The easiest way to start working on the project is to use GNU Make:

```bash
$ make bootstrap
```

This command builds the `app-dev` container, installs dependencies, and sets up
the development services.  It's a good idea to use this command each time
you are pulling code from the project repository to avoid dependency-related or
migration-related issues.

Your Docker services should now be up and running 🎉

Note that if you need to run them afterward, you can use the eponym Make rule:

```bash
$ make run
```

Finally, you can check all available Make rules using:

```bash
$ make help
```

## Creating a release

1. Update `CHANGELOG.md` to change the `Unreleased` header to the new version
number and date.
2. Commit and push to `main`.
3. Create a `vX.Y.Z` tag from `main` and push it.

## Deploying a release

Deployments are managed in the `k8s-proconnect` repository, which holds the Helm
chart, the configuration of each environment and the SIRET map.

1. Make sure the release you want to deploy has been built and appears on
   https://github.com/proconnect-gouv/oidc2fer/pkgs/container/oidc2fer
2. In `k8s-proconnect`, update `image.tag` in
   `environments/common/oidc2fer-values.yaml.gotmpl`.

## Environment variables

| variable | usage |
| --- | --- |
| `LOG_LEVEL` | Sets the log level for the root logger, i.e. the default. Defaults to `INFO`. |
| `LOG_LEVELS` | A JSON object that can be used to set log levels for specific loggers, e.g. `{"satosa.backends.saml2": "DEBUG"}`. Defaults to `{}`. |

## Contributing

This project is intended to be community-driven, so please, do not hesitate to
get in touch if you have any question related to our implementation or design
decisions.

## License

This work is released under the MIT License (see [LICENSE](./LICENSE)).

