# Browser-step runner (run_browser_step.mjs) in its own test container.
# The Playwright image ships the browsers matching the pinned npm version.
FROM mcr.microsoft.com/playwright:v1.60.0-noble

RUN apt-get update \
    && apt-get install -y --no-install-recommends socat \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app/scripts/e2e
COPY package.json package-lock.json ./
RUN npm ci

COPY docker-entrypoint.sh /usr/local/bin/e2e-browser-entrypoint

WORKDIR /app
ENTRYPOINT ["e2e-browser-entrypoint"]
