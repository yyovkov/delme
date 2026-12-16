FROM europe-west1-docker.pkg.dev/triple-management/triple/python:3.14.7-1 AS prod

ENV DBT_PROFILES_DIR=/app

WORKDIR /app

RUN --mount=type=cache,target=/root/.cache/uv \
    --mount=type=bind,source=uv.lock,target=uv.lock \
    --mount=type=bind,source=pyproject.toml,target=pyproject.toml \
    uv sync --frozen --no-install-project

WORKDIR /app
COPY --chown=user:user . /app
RUN chown -R user:user /app

USER user

ARG BUCKET_DWH
ARG BUCKET_DWH_EVENT_EXPORT
ARG BUCKET_PUBSUB_EVENT
ARG DATASET_PREFIX
ARG DT

RUN set -ex; \
    dbt --debug clean; \
    dbt --debug deps; \
    dbt --debug list

ARG GIT_COMMIT
ENV GIT_COMMIT=$GIT_COMMIT
