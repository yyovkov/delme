# Import our own image with all external protoc binaries and files ready
FROM europe-west1-docker.pkg.dev/triple-management/triple/protoc:1.65.1_26.1 AS protoc

# Upstream golang toolchain, pulled through our registry cache
FROM europe-west1-docker.pkg.dev/triple-management/dockerhub/library/golang:1.27.3-trixie AS golang

RUN useradd -m -u 1000 user

# Base image with the code and the toolchain
FROM golang AS base

ADD . /app

# Hyperscan build stage
FROM golang AS hyperscan-builder

# Create sources_vendoring structure with Hyperscan and PCRE (using existing wget)
WORKDIR /sources_vendoring
# Vectorscan is the opensource multi-platform fork of Hyperscan
RUN wget https://github.com/VectorCamp/vectorscan/archive/refs/tags/vectorscan/5.4.12.tar.gz \
    && tar -xzf 5.4.12.tar.gz \
    && mv vectorscan-vectorscan-5.4.12 hyperscan

# Download PCRE sources that Chimera needs
RUN wget https://sourceforge.net/projects/pcre/files/pcre/8.45/pcre-8.45.tar.gz \
    && tar -xzf pcre-8.45.tar.gz \
    && mv pcre-8.45 hyperscan/pcre

# Install build dependencies
RUN rm -f /etc/apt/apt.conf.d/docker-clean; echo 'Binary::apt::APT::Keep-Downloaded-Packages "true";' > /etc/apt/apt.conf.d/keep-cache
RUN --mount=type=cache,target=/var/cache/apt,sharing=locked \
    --mount=type=cache,target=/var/lib/apt,sharing=locked \
    apt-get update && apt-get install -y \
    cmake \
    libboost-all-dev \
    ragel

WORKDIR /builddir
RUN cmake -DBUILD_CHIMERA=ON -DBUILD_STATIC_LIBS=ON \
    -DBUILD_SHARED_LIBS=OFF \
    -DBUILD_EXAMPLES=OFF \
    -DBUILD_TESTS=OFF \
    -DBUILD_TOOLS=OFF \
    -DCMAKE_BUILD_TYPE=Release \
    /sources_vendoring/hyperscan
RUN make -j$(nproc) hs hs_runtime chimera pcre
RUN mkdir -p /install-root
RUN make install DESTDIR=/install-root

# Copy PCRE library to the fake root
RUN cp /builddir/lib/libpcre.a /install-root/usr/local/lib/


FROM base AS build

# Copy entire Hyperscan install tree from fake root
COPY --from=hyperscan-builder /install-root/usr/local/ /usr/local/

WORKDIR /app
# Check whether https://pkg.go.dev/encoding/json/v2 is still feature flag enabled
ENV GOEXPERIMENT=jsonv2,greenteagc
RUN CGO_ENABLED=1 go build -tags chimera -o bin/goku ./cmd/goku

RUN CGO_ENABLED=0 go build -o bin/yajirobe ./cmd/yajirobe
RUN CGO_ENABLED=0 go build -o bin/giru ./cmd/giru
RUN CGO_ENABLED=0 go build -o bin/beerus ./cmd/beerus
RUN CGO_ENABLED=0 go build -o bin/bardock ./cmd/bardock
RUN CGO_ENABLED=0 go build -o bin/flappe ./cmd/flappe
# Generate non-root files here because /bin/sh is not available in scratch
RUN set -ex; \
    echo 'user:x:1000:1000::/:' > /passwd; \
    echo 'user:x:1000:' > /group

FROM scratch AS static-production
COPY --from=base /etc/ssl/certs/ca-certificates.crt /etc/ssl/certs/ca-certificates.crt
COPY --from=build /passwd /etc/passwd
COPY --from=build /group /etc/group

# CORE-590: the build step uses debian 13 so we need to use debian 13 here as well
# The question is that distroless debian 13 is not stable yet, so this may cause problems:
# https://github.com/GoogleContainerTools/distroless?tab=readme-ov-file#debian-13-preview
FROM gcr.io/distroless/cc-debian13:latest AS cgo-production
COPY --from=build /passwd /etc/passwd
COPY --from=build /group /etc/group

FROM static-production AS yajirobe
COPY --from=build --chown=user:user /app/bin/yajirobe /yajirobe
ENTRYPOINT [ "/yajirobe" ]
USER user
ENV GIN_MODE=release
ARG GIT_COMMIT
ENV GIT_COMMIT=$GIT_COMMIT

FROM static-production AS giru
COPY --from=build --chown=user:user /app/bin/giru /giru
ENTRYPOINT [ "/giru" ]
USER user
ARG GIT_COMMIT
ENV GIT_COMMIT=$GIT_COMMIT

FROM cgo-production AS beerus
COPY --from=build --chown=user:user /app/bin/beerus /beerus
ENTRYPOINT [ "/beerus" ]
USER user
ARG GIT_COMMIT
ENV GIT_COMMIT=$GIT_COMMIT

FROM cgo-production AS bardock
COPY --from=build --chown=user:user /app/bin/bardock /bardock
ENTRYPOINT [ "/bardock" ]
USER user
ENV GIN_MODE=release
ARG GIT_COMMIT
ENV GIT_COMMIT=$GIT_COMMIT

FROM cgo-production AS flappe
COPY --from=build --chown=user:user /app/bin/flappe /flappe
ENTRYPOINT [ "/flappe" ]
USER user
ARG GIT_COMMIT
ENV GIT_COMMIT=$GIT_COMMIT

FROM cgo-production AS goku
COPY --from=build --chown=user:user /app/bin/goku /goku
ENTRYPOINT [ "/goku" ]
USER user
ENV GIN_MODE=release
ARG GIT_COMMIT
ENV GIT_COMMIT=$GIT_COMMIT

FROM build AS goten-build
RUN CGO_ENABLED=1 go build -tags chimera -o bin/goten ./cmd/goten
RUN CGO_ENABLED=0 go build -o bin/goten-export ./cmd/goten-export

FROM cgo-production AS goten-base
COPY --from=goten-build --chown=user:user /app/bin/goten /triple-enrichment
ENTRYPOINT [ "/triple-enrichment" ]
USER user
ENV GIN_MODE=release
ENV DB_PATH=/data/triple-enrichment.db
ENV GOGC=20
ARG GIT_COMMIT
ENV GIT_COMMIT=$GIT_COMMIT

FROM golang AS goten-releaser
RUN CGO_ENABLED=0 GOBIN=/usr/local/bin go install github.com/google/go-containerregistry/cmd/crane@v0.22.1
COPY --from=goten-build /app/bin/goten /app/bin/goten-export /usr/local/bin/
COPY scripts/goten-releaser.sh /usr/local/bin/goten-releaser
ENTRYPOINT [ "goten-releaser" ]
ARG GIT_COMMIT
ENV GIT_COMMIT=$GIT_COMMIT

FROM base AS dev

# Copy entire Hyperscan install tree for development
COPY --from=hyperscan-builder /install-root/usr/local/ /usr/local/

# goose config is needed for running migrations on test environment
ENV GOOSE_MIGRATION_DIR=/app/migrations
ENV GOOSE_DRIVER=clickhouse

ENV PATH="/app/bin:${PATH}"

# Copy protoc compiler and plugins from helper image
COPY --from=protoc /usr/local/bin/protoc /usr/local/bin/
COPY --from=protoc /usr/local/bin/protoc-gen-go /usr/local/bin/
COPY --from=protoc /usr/local/bin/protoc-gen-go-grpc /usr/local/bin/
COPY --from=protoc /usr/local/bin/grpc_python_plugin /usr/local/bin/
COPY --from=protoc /opt/include/ /opt/include/

WORKDIR /app

RUN mkdir -p /home/user/.cache/go-build && chown -R user:user /app /home/user/.cache

# Check whether https://pkg.go.dev/encoding/json/v2 is still feature flag enabled
ENV GOEXPERIMENT=jsonv2,greenteagc

USER user
