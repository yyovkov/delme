FROM europe-west1-docker.pkg.dev/triple-management/triple/python:3.14.7-1 AS python

FROM europe-west1-docker.pkg.dev/triple-management/dockerhub/library/golang:1.27.5-trixie AS gobuilder
# https://github.com/pressly/goose/tree/master?tab=readme-ov-file#install
RUN --mount=type=cache,target=/go/pkg \
    go install -tags='no_postgres no_libsql no_sqlite3 no_mssql no_vertica no_mysql no_ydb' github.com/pressly/goose/v3/cmd/goose@latest

FROM python AS base

ENV GOOSE_DRIVER=clickhouse
ENV GOOSE_MIGRATION_DIR=/app/tes/zeno/migrations

RUN --mount=type=cache,target=/var/cache/apt,sharing=locked --mount=type=cache,target=/var/lib/apt,sharing=locked \
    set -ex; \
    apt-get update; \
    # packages here will stay
    apt-get install -y --no-install-recommends libpq-dev libjpeg-dev zlib1g-dev xmlsec1 libcairo2 libcairo2-dev libffi-dev libxslt1.1

RUN --mount=type=cache,target=/root/.cache/uv \
    --mount=type=bind,source=uv.lock,target=uv.lock \
    --mount=type=bind,source=pyproject.toml,target=pyproject.toml \
    uv sync --frozen --no-install-project --no-dev

COPY --from=gobuilder /go/bin/goose /usr/local/bin/goose
WORKDIR /app
COPY --chown=user:user . /app
# Precompile app bytecode: PYTHONDONTWRITEBYTECODE=1 means it is never cached at runtime
RUN python -m compileall -q /app/tes /app/config
RUN chown -R user:user /app

USER user

CMD ["/app/docker/prod/start"]

FROM base AS dev

USER root

RUN --mount=type=cache,target=/root/.cache/uv \
    --mount=type=bind,source=uv.lock,target=uv.lock \
    --mount=type=bind,source=pyproject.toml,target=pyproject.toml \
    uv sync --frozen --no-install-project


USER user

CMD ["/app/docker/dev/start"]

FROM base AS prod

ARG GIT_COMMIT
ENV GIT_COMMIT=$GIT_COMMIT
