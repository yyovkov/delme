FROM europe-west1-docker.pkg.dev/triple-management/triple/python:3.14.7-1 AS base

ENV PREFECT_SERVER_ANALYTICS_ENABLED=False
ENV PREFECT_UI_STATIC_DIRECTORY=/app/static

WORKDIR /app

# Install the project's dependencies using the lockfile and settings
RUN --mount=type=cache,target=/root/.cache/uv \
    --mount=type=bind,source=uv.lock,target=uv.lock \
    --mount=type=bind,source=pyproject.toml,target=pyproject.toml \
    uv sync --frozen --no-install-project --no-dev

# Then, add the rest of the project source code and install it
ADD . /app
RUN --mount=type=cache,target=/root/.cache/uv \
    uv sync --frozen --no-dev

RUN chown -R user:user /app
USER user
CMD ["/app/docker/start_server"]

FROM base AS dev
USER root
RUN --mount=type=cache,target=/root/.cache/uv \
    uv sync --frozen
USER user

FROM base AS prod

ARG GIT_COMMIT
ENV GIT_COMMIT=$GIT_COMMIT
