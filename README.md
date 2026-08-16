# API Skeleton

Example native Nette API project using [contributte/api](https://github.com/contributte/api).

## Requirements

- PHP 8.4 or newer
- [Composer](https://getcomposer.org/)
- `make` for the provided development commands

## Create a project

```bash
composer create-project contributte/api-skeleton acme
cd acme
make init
make project
```

`make init` creates `config/local.neon` from `config/local.neon.example`. `make project` installs dependencies and prepares writable runtime directories.

## Run and verify the API

```bash
make dev
```

The development server listens on <http://localhost:8000>. In another terminal, verify it:

```bash
curl http://localhost:8000/api/_/ping
# pong
```

## API discovery

Open <http://localhost:8000/api/_/apidoc> to discover the available API routes and their request and response schemas.

## Development

```bash
make qa       # coding standard and static analysis
make tests    # Nette Tester suite
make cs       # coding standard check
make csf      # fix coding standard issues
make phpstan  # static analysis
make coverage # generate coverage output
```
