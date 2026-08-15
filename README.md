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
make dev
```

`make init` creates `config/local.neon` from `config/local.neon.example`. The development server listens on `http://localhost:8000`.

## API endpoints

- `GET http://localhost:8000/api/_/ping`
- `GET http://localhost:8000/api/_/apidoc`
- `GET|POST http://localhost:8000/api/v1/product`
- `GET|PUT|DELETE http://localhost:8000/api/v1/product/<uuid>`

## Docker

The Makefile provides `make docker-up`, which runs `docker compose up`.

## Development

```bash
make qa       # coding standard and static analysis
make tests    # Nette Tester suite
make cs       # coding standard check
make csf      # fix coding standard issues
make phpstan  # static analysis
make coverage # generate coverage output
```
