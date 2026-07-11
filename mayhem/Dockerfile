# syntax=docker/dockerfile:1.7
#
# Commit-image Dockerfile for ntopng (OSS-Fuzz port) — builds ON TOP of the org C/C++ base image
# (ghcr.io/mayhemheroes/base). The base provides debian + clang/llvm + libFuzzer + the
# identities + the build-contract ENV; this only adds the per-commit ntopng build.
#
# Build (from the repo root):
#   DOCKER_BUILDKIT=1 docker build -f mayhem/Dockerfile \
#       --build-arg COMMIT=$(git rev-parse HEAD) \
#       [--build-arg SOURCE_DATE_EPOCH=$(date +%s)] \
#       -t ntopng-commit:test .

FROM ghcr.io/mayhemheroes/base:20260621

ARG COMMIT
ARG REPO_URL
# SOURCE_DATE_EPOCH stays an ARG (available to build.sh); never bake it as ENV — an empty value
# breaks clang. build.sh unsets it when empty.
ARG SOURCE_DATE_EPOCH

# Sanitizer override: the base exports SANITIZER_FLAGS (ASan+UBSan, halting) as the default.
# Declare it WITHOUT a default so an unset arg lets the base ENV flow through; --build-arg overrides.
ARG SANITIZER_FLAGS
ARG MAYHEM_JOBS=

# ntopng builds with autotools and requires nDPI as a peer SOURCE directory (../nDPI, i.e. /nDPI
# since the ntopng tree lands at /mayhem): ntopng's own configure.ac.in looks for
# ../nDPI/src/lib/libndpi.a and, if missing, builds it itself — it never `make install`s nDPI
# system-wide. So nDPI is fetched+compiled HERE (root, at image-build time, network available)
# and never touched again by mayhem/build.sh (which must be able to re-run under --network none).
USER root
RUN [ -n "${SOURCE_DATE_EPOCH:-}" ] && repro-sources-list.sh || true
RUN apt-get update && apt-get install -yq --no-install-recommends \
      autoconf automake libtool pkg-config zip \
      libzmq3-dev libpcap-dev libjson-c-dev libmaxminddb-dev libxml2-dev \
      libsqlite3-dev flex bison libcurl4-openssl-dev librrd-dev \
      protobuf-compiler libprotobuf-dev ca-certificates git && \
    rm -rf /var/lib/apt/lists/*
WORKDIR /
RUN git clone --depth 1 https://github.com/ntop/nDPI.git /nDPI && \
    cd /nDPI && ./autogen.sh && ./configure && make -j"$(nproc)" && \
    chown -R 2000:2000 /nDPI
USER mayhem

# Source enters from the build CONTEXT (the CI checkout): the FULL repo (incl. .git history)
# is copied to /mayhem as `mayhem`; build.sh builds in place.
WORKDIR /mayhem
COPY --chown=2000:2000 . /mayhem

RUN bash mayhem/build.sh

# Run ntopng's functional suite at build time (a failing suite fails the image build).
RUN if [ -f mayhem/test.sh ]; then bash mayhem/test.sh; else echo "no mayhem/test.sh"; fi

LABEL org.opencontainers.image.source="${REPO_URL}" \
      org.opencontainers.image.revision="${COMMIT}" \
      rlenv.tier="commit" \
      rlenv.source_date_epoch="${SOURCE_DATE_EPOCH}" \
      rlenv.user="mayhem"

USER mayhem
WORKDIR /mayhem
