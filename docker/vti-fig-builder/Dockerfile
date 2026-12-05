# Builder for the VTI-Fig named release: vta, vtc, pnm and cnm for a Raspberry Pi 5.
# The Rust base is upstream's own pin (their Dockerfile, VTI-Fig-R1): Debian bookworm,
# glibc 2.36, to match Raspberry Pi OS bookworm.
# clang, cmake, libdbus-1-dev, libssl-dev, pkg-config: upstream's builder list.
# Node + npm: vtc-service/build.rs runs `npm install` and `npm run build` for the
# admin UI (admin-ui/.nvmrc says 22). The node image is NOT pinned by digest yet;
# the version it gave is recorded in lock.json.
FROM node:22-bookworm-slim AS node
FROM rust:1.100.0-bookworm@sha256:ade39a710ef85f3506cffcfec3e8a24ba090badef1dff2fb798f71d878833fea
RUN apt-get update \
 && apt-get install -y --no-install-recommends clang cmake libdbus-1-dev libssl-dev pkg-config \
 && rm -rf /var/lib/apt/lists/*
COPY --from=node /usr/local/bin/node /usr/local/bin/node
COPY --from=node /usr/local/lib/node_modules /usr/local/lib/node_modules
RUN ln -s ../lib/node_modules/npm/bin/npm-cli.js /usr/local/bin/npm \
 && ln -s ../lib/node_modules/npm/bin/npx-cli.js /usr/local/bin/npx \
 && node --version && npm --version
