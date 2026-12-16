FROM node:25-alpine

USER node

WORKDIR /app

COPY --chmod=777 ./docker/entrypoint /entrypoint

ENTRYPOINT ["/entrypoint"]
