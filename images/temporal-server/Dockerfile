# Build with a golang toolchain we pick, so the Go runtime linked into every binary is
# one we patch ourselves instead of whatever upstream happened to release with.
FROM europe-west1-docker.pkg.dev/triple-management/dockerhub/library/golang:1.27.5-trixie AS golang

FROM golang AS temporal-build

# The tag is what upstream can move, the commit is what was reviewed. Checking
# one against the other before anything is compiled is what stops a retagged
# release from ending up inside an image that still calls itself 1.31.2. The
# commit is not an ARG, so no build argument can relax the check.
ARG TEMPORAL_VERSION=1.31.2
ENV TEMPORAL_COMMIT=19a774302c613da9adc4436ab14278ccdca8e0a5

WORKDIR /src
RUN git clone --quiet --depth 1 --branch "v${TEMPORAL_VERSION}" https://github.com/temporalio/temporal.git . \
    && revision="$(git rev-parse HEAD)" \
    && if [ "${revision}" != "${TEMPORAL_COMMIT}" ]; then \
        echo "v${TEMPORAL_VERSION} resolves to ${revision}, expected ${TEMPORAL_COMMIT}" >&2; \
        exit 1; \
    fi

# disable_grpc_modules is what upstream's Makefile builds with: it excludes the
# gRPC client of cloud.google.com/go/storage, which the server never uses and
# which costs 16MB of binary and dependency surface. -s -w drops the DWARF
# tables, which only a debugger reads: panics still print full stack traces.
RUN CGO_ENABLED=0 go build -tags disable_grpc_modules -ldflags "-s -w" -o /out/temporal-server ./cmd/server
RUN CGO_ENABLED=0 go build -tags disable_grpc_modules -ldflags "-s -w" -o /out/temporal-sql-tool ./cmd/tools/sql

FROM golang AS cli-build

# The CLI is versioned apart from the server. 1.7.3 is the one shipped in
# temporalio/admin-tools:1.31.2.
ARG TEMPORAL_CLI_VERSION=1.9.1
ENV TEMPORAL_CLI_COMMIT=1de87a9f26991bf4f5c0a5ff96f2cea8d7a3cbde

WORKDIR /src
RUN git clone --quiet --depth 1 --branch "v${TEMPORAL_CLI_VERSION}" https://github.com/temporalio/cli.git . \
    && revision="$(git rev-parse HEAD)" \
    && if [ "${revision}" != "${TEMPORAL_CLI_COMMIT}" ]; then \
        echo "v${TEMPORAL_CLI_VERSION} resolves to ${revision}, expected ${TEMPORAL_CLI_COMMIT}" >&2; \
        exit 1; \
    fi

# The version is a variable the release pipeline stamps in, so a plain build
# reports 0.0.0-DEV. Flags taken from the upstream .goreleaser.yml.
RUN CGO_ENABLED=0 go build \
    -ldflags "-s -w -X github.com/temporalio/cli/internal/temporalcli.Version=${TEMPORAL_CLI_VERSION}" \
    -o /out/temporal-cli ./cmd/temporal

# Same runtime the upstream server image ships: alpine with certificates and
# timezones, and nothing else. The Cloud Run bootstrap jobs run shell scripts
# that reach the metadata server with busybox wget.
FROM europe-west1-docker.pkg.dev/triple-management/dockerhub/library/alpine:3.25.0

RUN apk add --no-cache ca-certificates tzdata \
    && addgroup -g 1000 temporal \
    && adduser -u 1000 -G temporal -D temporal

COPY --from=temporal-build /out/temporal-server /usr/local/bin/temporal-server
COPY --from=temporal-build /out/temporal-sql-tool /usr/local/bin/temporal-sql-tool
COPY --from=cli-build /out/temporal-cli /usr/local/bin/temporal-cli
COPY --from=temporal-build /src/schema /etc/temporal/schema
COPY dynamicconfig/docker.yaml /etc/temporal/config/dynamicconfig/docker.yaml

WORKDIR /etc/temporal

USER temporal
