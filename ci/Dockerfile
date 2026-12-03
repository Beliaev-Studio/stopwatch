# Build tools for Stopwatch.vistro.ru on the Ubuntu release used by its web server.
FROM node:24.22.3-bookworm-slim AS node

FROM ubuntu:26.04

ARG DEBIAN_FRONTEND=noninteractive

RUN sed -Ei 's#(archive|security)\.ubuntu\.com/ubuntu#mirror.yandex.ru/ubuntu#g' /etc/apt/sources.list.d/ubuntu.sources \
    && apt-get -o Acquire::Retries=3 update --error-on=any \
    && apt-get -o Acquire::Retries=3 install -y --no-install-recommends \
        autoconf \
        automake \
        build-essential \
        ca-certificates \
        git \
        libpng-dev \
        libtool \
        nasm \
        openssh-client \
        pkg-config \
        rsync \
        unzip \
    && rm -rf /var/lib/apt/lists/*

COPY --from=node /usr/local/bin/node /usr/local/bin/node
COPY --from=node /usr/local/lib/node_modules/npm /usr/local/lib/node_modules/npm
RUN ln -s ../lib/node_modules/npm/bin/npm-cli.js /usr/local/bin/npm \
    && ln -s ../lib/node_modules/npm/bin/npx-cli.js /usr/local/bin/npx

# Gulp CLI uses import() for ESM gulpfiles with top-level await.
ENV NODE_OPTIONS=--no-experimental-require-module
