# Build stage to compile and gather all required binaries
FROM europe-west1-docker.pkg.dev/triple-management/dockerhub/library/golang:1.27.5-trixie AS build

# Unlikely to change, define first
WORKDIR /tmp

# Install required build dependencies
# Explicitly install gcc for Bazel to find it
RUN rm -f /etc/apt/apt.conf.d/docker-clean; echo 'Binary::apt::APT::Keep-Downloaded-Packages "true";' > /etc/apt/apt.conf.d/keep-cache
RUN --mount=type=cache,target=/var/cache/apt,sharing=locked \
    --mount=type=cache,target=/var/lib/apt,sharing=locked \
    set -ex && apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    gcc \
    g++ \
    pkg-config \
    cmake \
    curl \
    git \
    unzip \
    libtool \
    autoconf \
    zlib1g-dev \
    libssl-dev

# Clone only what we need
ARG GRPC_VERSION=1.65.1
RUN git clone --depth 1 --shallow-submodules -b v${GRPC_VERSION} --recursive https://github.com/grpc/grpc && \
    git clone --depth 1 https://github.com/googleapis/googleapis && \
    git clone --depth 1 https://github.com/googleapis/api-common-protos

# Build protoc and Python gRPC plugin
# Add CC environment variable to specify the compiler
WORKDIR /tmp/grpc
RUN --mount=type=cache,target=/bazel_cache \
    export CC=gcc && \
    /tmp/grpc/tools/bazel build --disk_cache=/bazel_cache/disk --repository_cache=/bazel_cache/repository @com_google_protobuf//:protoc && \
    /tmp/grpc/tools/bazel build --disk_cache=/bazel_cache/disk --repository_cache=/bazel_cache/repository //src/compiler:grpc_python_plugin

WORKDIR /tmp
# Install protoc and setup include directories
# Here we copy the protoc binary from the bazel build output
RUN cp -a /tmp/grpc/bazel-bin/external/com_google_protobuf/. /usr/local/bin/ && \
    mkdir -p /usr/local/include/google/protobuf && \
    cp -a /tmp/grpc/bazel-grpc/external/com_google_protobuf/src/google/protobuf/. /usr/local/include/google/protobuf/

# Install Go protoc plugins
ARG PROTOC_GEN_GO_VERSION=v1.36.6
ARG PROTOC_GEN_GO_GRPC_VERSION=v1.5.1
ENV GOCACHE=/root/.cache/go-build
ENV GOMODCACHE=/go/pkg/mod
RUN --mount=type=cache,target=${GOCACHE} \
    --mount=type=cache,target=${GOMODCACHE} \
    go install google.golang.org/protobuf/cmd/protoc-gen-go@${PROTOC_GEN_GO_VERSION} && \
    go install google.golang.org/grpc/cmd/protoc-gen-go-grpc@${PROTOC_GEN_GO_GRPC_VERSION}

# Final stage with just the binaries and include files we need
FROM europe-west1-docker.pkg.dev/triple-management/dockerhub/library/debian:bullseye-slim AS helper

# Create include directories
RUN mkdir -p /opt/include/google/protobuf

# Copy from build stage
COPY --from=build /tmp/googleapis/google/ /opt/include/google/
COPY --from=build /tmp/api-common-protos/google/ /opt/include/google/
COPY --from=build /tmp/grpc/bazel-grpc/external/com_google_protobuf/src/google/protobuf/ /opt/include/google/protobuf/
# Copy the protoc binary from the build stage
COPY --from=build /tmp/grpc/bazel-bin/external/com_google_protobuf/protoc /usr/local/bin/
# Copy the Python gRPC plugin
COPY --from=build /tmp/grpc/bazel-bin/src/compiler/grpc_python_plugin /usr/local/bin/
# Copy the Go plugins
COPY --from=build /go/bin/protoc-gen-go /usr/local/bin/
COPY --from=build /go/bin/protoc-gen-go-grpc /usr/local/bin/

# Verify all required binaries are present
RUN echo "Verifying required binaries..." && \
    if ! [ -f /usr/local/bin/protoc ]; then echo "protoc not found" && exit 1; fi && \
    if ! [ -f /usr/local/bin/protoc-gen-go ]; then echo "protoc-gen-go not found" && exit 1; fi && \
    if ! [ -f /usr/local/bin/protoc-gen-go-grpc ]; then echo "protoc-gen-go-grpc not found" && exit 1; fi && \
    if ! [ -f /usr/local/bin/grpc_python_plugin ]; then echo "grpc_python_plugin not found" && exit 1; fi && \
    if ! [ -d /opt/include/google/protobuf ]; then echo "Well-known proto files not found" && exit 1; fi && \
    echo "All required binaries are present."

# This is a helper image for copying files, not for execution
WORKDIR /
