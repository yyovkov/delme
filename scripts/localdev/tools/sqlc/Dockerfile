FROM europe-west1-docker.pkg.dev/triple-management/triple/python:3.14.7-1 as base
COPY --from=sqlc/sqlc:1.31.0 /workspace/sqlc /usr/local/bin/sqlc
