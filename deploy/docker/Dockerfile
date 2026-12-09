# syntax=docker/dockerfile:1
# Build from the repository root: docker build -f deploy/docker/Dockerfile .

FROM node:24-trixie-slim@sha256:83079001d4ca6bf276035aa1c7b819b9542fc87a858a4fdc52ccc014bbf92143 AS build
ENV CI=true COREPACK_ENABLE_DOWNLOAD_PROMPT=0
RUN corepack enable
WORKDIR /src
COPY package.json pnpm-lock.yaml pnpm-workspace.yaml ./
COPY packages/protocol/package.json packages/protocol/
COPY packages/server/package.json packages/server/
RUN pnpm install --frozen-lockfile --filter @flow-sync/server...
COPY packages/protocol/src packages/protocol/src
COPY packages/server/src packages/server/src
RUN pnpm --filter @flow-sync/server build && mkdir -p /out/data

FROM gcr.io/distroless/nodejs24-debian13:nonroot@sha256:b8cec4b2f2126ff7bd034ec9ac207ffb3272667dfdc48376e3b035d3270549ba
COPY --from=build /src/packages/server/dist/ /app/
COPY --from=build --chown=65532:65532 /out/data /data
ENV NODE_ENV=production PORT=8080 FLOW_SYNC_DATA=/data/flow-sync.db
USER 65532:65532
EXPOSE 8080
VOLUME ["/data"]
HEALTHCHECK --interval=30s --timeout=5s --start-period=10s CMD ["/nodejs/bin/node", "/app/healthcheck.cjs"]
CMD ["/app/node.cjs"]
