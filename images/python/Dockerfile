# TRIPLE NOTE
# Base packages to install and build commands taken from https://github.com/docker-library/python/blob/c9ebb15ad11c123eec102b7efa0007afe63be7cf/3.13/slim-bookworm/Dockerfile
# Patched to:
# - avoid stripping symbols
# - use apt and gcc cache
# - multi-stage build

FROM europe-west1-docker.pkg.dev/triple-management/dockerhub/library/ubuntu:26.04 AS base

# create default non-root user removing the default "ubuntu" user
RUN set -eux; userdel -r ubuntu; groupadd -g 1000 user; useradd -N -m -g 1000 -u 1000 user

# force all builders to use apt with RUN --mount=type=cache,target=/var/cache/apt,sharing=locked --mount=type=cache,target=/var/lib/apt,sharing=locked
RUN rm -f /etc/apt/apt.conf.d/docker-clean; echo 'Binary::apt::APT::Keep-Downloaded-Packages "true";' > /etc/apt/apt.conf.d/keep-cache
# install runtime dependencies
RUN --mount=type=cache,target=/var/cache/apt,sharing=locked --mount=type=cache,target=/var/lib/apt,sharing=locked \
    set -eux; \
    apt-get update; \
    apt-get install -y --no-install-recommends \
        ca-certificates \
        netbase \
        tzdata

FROM base AS builder

# Different versions of python may have different "Release Manager" and "OIDC issuer". The version specific info is
# provided at https://www.python.org/downloads/metadata/sigstore/
ENV PYTHON_VERSION=3.14.7
ENV PYTHON_RELEASE_MANAGER=hugo@python.org
ENV PYTHON_OIDC_ISSUER=https://github.com/login/oauth

RUN --mount=type=cache,target=/var/cache/apt,sharing=locked --mount=type=cache,target=/var/lib/apt,sharing=locked \
    set -eux; \
    apt-get install -y --no-install-recommends \
        dpkg-dev \
        gcc \
        gnupg \
        libbluetooth-dev \
        libbz2-dev \
        libc6-dev \
        libdb-dev \
        libffi-dev \
        libgdbm-dev \
        liblzma-dev \
        libncurses-dev \
        libreadline-dev \
        libsqlite3-dev \
        libssl-dev \
        make \
        python3 \
        python3-pip \
        python3-venv \
        uuid-dev \
        wget \
        xz-utils \
        zlib1g-dev \
        ccache

# Setup ccache
ENV CCACHE_DIR=/ccache
RUN mkdir -p $CCACHE_DIR && chmod 777 $CCACHE_DIR
ENV PATH=/usr/lib/ccache:$PATH
RUN cp /usr/bin/ccache /usr/local/bin/; \
    ln -s ccache /usr/local/bin/gcc

# Since Python 3.14 verification of digital signatures is changed: https://peps.python.org/pep-0761/
RUN wget -O python.tar.xz "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz" \
    && wget -O python.tar.xz.sigstore "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz.sigstore" \
    && python3 -m venv /tmp/sigstore-venv \
    && /tmp/sigstore-venv/bin/pip install sigstore==4.5.0 \
    && /tmp/sigstore-venv/bin/python -m sigstore verify identity \
      --bundle python.tar.xz.sigstore \
      --cert-identity ${PYTHON_RELEASE_MANAGER} \
      --cert-oidc-issuer ${PYTHON_OIDC_ISSUER} \
      python.tar.xz

RUN mkdir -p /usr/src/python
RUN tar --extract --directory /usr/src/python --strip-components=1 --file python.tar.xz
WORKDIR /usr/src/python

RUN --mount=type=cache,target=$CCACHE_DIR \
    gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; \
    ./configure \
        --build="$gnuArch" \
        --enable-loadable-sqlite-extensions \
        --enable-optimizations \
        --enable-option-checking=fatal \
        --enable-shared \
        $(test "$gnuArch" != 'riscv64-linux-musl' && echo '--with-lto') \
        --with-ensurepip \
        --disable-test-modules

# make -j 8 EXTRA_CFLAGS=-g -O2 -ffile-prefix-map=/usr/src/python=. -flto=auto -ffat-lto-objects -flto=auto -ffat-lto-objects -fstack-protector-strong -Wformat -Werror=format-security -fno-omit-frame-pointer -mno-omit-leaf-frame-pointer LDFLAGS=-Wl,-Bsymbolic-functions -flto=auto -ffat-lto-objects -flto=auto -Wl,-z,relro
RUN --mount=type=cache,target=$CCACHE_DIR \
    nproc="$(nproc)"; \
    EXTRA_CFLAGS="$(dpkg-buildflags --get CFLAGS) -fno-omit-frame-pointer -mno-omit-leaf-frame-pointer"; \
    LDFLAGS="$(dpkg-buildflags --get LDFLAGS)"; \
    make -j "$nproc" \
        "EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" \
        "LDFLAGS=${LDFLAGS:-}"

# https://github.com/docker-library/python/issues/784
# prevent accidental usage of a system installed libpython of the same version
RUN rm python
RUN --mount=type=cache,target=$CCACHE_DIR \
    nproc="$(nproc)"; \
    EXTRA_CFLAGS="$(dpkg-buildflags --get CFLAGS) -fno-omit-frame-pointer -mno-omit-leaf-frame-pointer"; \
    LDFLAGS="$(dpkg-buildflags --get LDFLAGS)"; \
    make -j "$nproc" \
        "EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" \
        "LDFLAGS=${LDFLAGS:-},-rpath='\$\$ORIGIN/../lib'" \
        python

RUN mkdir -p /chroot
RUN make install DESTDIR=/chroot; \
	find /chroot/usr/local -depth \
		\( \
			\( -type d -a \( -name test -o -name tests -o -name idle_test \) \) \
			-o \( -type f -a \( -name '*.pyc' -o -name '*.pyo' -o -name 'libpython*.a' \) \) \
		\) -exec rm -rf '{}' +

# The command below:
# - finds all executables (binaries) within the compiled Python target path
# - runs ldd for each one, to list the libraries (.so) that each executable depends on
# - keeps only dependencies that resolve to an absolute path, dropping unresolved ones
#   ("libpython3.14.so.1.0 => not found" would otherwise be queried as the pattern "not")
# - drops the libraries Python ships itself
# - resolves each library to its canonical path, so /lib/... becomes the real /usr/lib/... file
# - queries for the package to which the libraries belong to (dpkg-query). The pattern must
#   be an absolute path: dpkg-query treats a pattern that does not start with / * [ or ? as a
#   substring match, which also matches unrelated files and pulls in their packages
# - extracts the names of the packages from the output
# - writes the names of the packages to a text file, for use in the next stage of the build
# - fails the build if a build-time package still made it into the list
RUN set -eux; \
    find /chroot/usr/local -type f -executable -exec ldd '{}' ';' 2>/dev/null \
    | awk '$2 == "=>" && substr($3, 1, 1) == "/" { print $3 }' \
    | grep -v '^/chroot/usr/local/' \
    | sort -u \
    | xargs -r readlink -f \
    | sort -u \
    | xargs -r dpkg-query --search \
    | grep -ve "diversion by" \
    | cut -d: -f1 \
    | sort -u > /chroot/python_runtime_pkgs.txt; \
    if grep -qE -- '-dev$|^perl' /chroot/python_runtime_pkgs.txt; then \
        echo 'build-time packages leaked into the runtime package list:' >&2; \
        grep -E -- '-dev$|^perl' /chroot/python_runtime_pkgs.txt >&2; \
        exit 1; \
    fi

FROM base AS prod

# make some useful symlinks that are expected to exist ("/usr/local/bin/python" and friends)
RUN ln -svT "pip3" "/usr/local/bin/pip"; \
    ln -svT "python3" "/usr/local/bin/python"; \
    ln -svT "python3-config" "/usr/local/bin/python-config"

COPY --from=europe-west1-docker.pkg.dev/triple-management/ghcr/astral-sh/uv:0.13-python3.14-trixie /usr/local/bin/uv /usr/local/bin/uvx /usr/local/bin/
COPY --from=builder /chroot /

# install runtime dependencies on prod target
RUN --mount=type=cache,target=/var/cache/apt,sharing=locked --mount=type=cache,target=/var/lib/apt,sharing=locked \
    set -eux; \
    apt-get update; \
    apt-get install -y --no-install-recommends \
        $(cat /python_runtime_pkgs.txt)

ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1
ENV UV_COMPILE_BYTECODE=1
ENV UV_LINK_MODE=copy
ENV UV_PYTHON_DOWNLOADS=0
ENV UV_PROJECT_ENVIRONMENT="/usr/local/"

CMD ["python3"]
