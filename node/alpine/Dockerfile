# syntax=docker/dockerfile:1.29@sha256:572cebbc2b15e6f84c077742952674889cb63cd5e9b80abdffcbe587b6f19183
FROM node:24-alpine@sha256:deb5d6677935319519001805859a80efb24b45a7e9e291f574809f3b938eba6f

# Multi-architecture build arguments
ARG TARGETPLATFORM
ARG TARGETOS
ARG TARGETARCH
ARG BUILDPLATFORM

# Node.js application version
ARG NODE_VERSION=22.17.0
ENV NODE_VERSION=$NODE_VERSION
ENV NODE_ENV=production

# Install runtime dependencies
RUN --mount=type=cache,target=/var/cache/apk,sharing=locked \
  { \
  set -ex; \
  \
  # NOTE: Alpine repos only serve the latest package version per release.
  # Exact version pins break when repos rotate — the base image digest above
  # is the reproducibility boundary, not individual package versions.
  apk add --no-cache \
  ca-certificates \
  curl \
  tini; \
  \
  # Clean up \
  rm -rf /tmp/* /var/tmp/*; \
  }

# Upgrade bundled npm to patch known CVEs in npm's vendored dependencies
# (undici, ip-address and tar advisories)
RUN npm install -g npm@12.2.2

# npm 12.2.2 vendors tar 7.5.22, which has CVE-2026-140242 (fixed in 7.5.24).
# Replace that copy only while npm ships an older one. Stay on 7.x: npm 12 does
# not work with tar 8.
ARG NPM_TAR_VERSION=7.5.24
RUN set -eu; \
  npm_modules="$(npm root -g)/npm/node_modules"; \
  if node -e "process.exit(require('$npm_modules/semver').lt(require('$npm_modules/tar/package.json').version, process.env.NPM_TAR_VERSION) ? 0 : 1)"; then \
    npm pack "tar@$NPM_TAR_VERSION" --pack-destination /tmp --cache /tmp/npm-cache; \
    rm -rf "$npm_modules/tar"; \
    mkdir "$npm_modules/tar"; \
    tar -xzf "/tmp/tar-$NPM_TAR_VERSION.tgz" -C "$npm_modules/tar" --strip-components=1; \
    rm -rf "/tmp/tar-$NPM_TAR_VERSION.tgz" /tmp/npm-cache; \
  fi

# Add labels for multi-arch support and metadata
LABEL org.opencontainers.image.title="Node.js Runtime (Alpine)" \
  org.opencontainers.image.description="Multi-architecture Node.js runtime container based on Alpine Linux" \
  org.opencontainers.image.version="${NODE_VERSION}" \
  org.opencontainers.image.vendor="Node.js Foundation" \
  org.opencontainers.image.source="https://github.com/marcusrbrown/containers" \
  org.opencontainers.image.licenses="MIT" \
  org.opencontainers.image.base.name="node:24-alpine" \
  org.opencontainers.image.base.digest="sha256:4f696fbf39f383c1e486030ba6b289a5d9af541642fc78ab197e584a113b9c03"

# Base image already provides 'node' user at UID/GID 1000

# Set up application directory
WORKDIR /app
RUN chown node:node /app

# Copy entrypoint script
COPY --chmod=755 docker-entrypoint.sh /usr/local/bin/docker-entrypoint.sh

# Copy package files for better layer caching
COPY --chown=node:node package*.json ./

# Switch to non-root user
USER node

# Install dependencies
RUN npm ci --only=production && npm cache clean --force

# Copy application code
COPY --chown=node:node . .

# Health check
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD ["/bin/sh", "-c", "curl -f http://localhost:3000/health || exit 1"]

# Expose default Node.js port
EXPOSE 3000

# Use tini as init system for proper signal handling
ENTRYPOINT ["/sbin/tini", "--", "/usr/local/bin/docker-entrypoint.sh"]
CMD ["node", "index.js"]
