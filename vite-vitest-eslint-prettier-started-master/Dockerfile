# Build the static site.
FROM node:26-slim AS build
# package.json pins this npm version in devEngines.
RUN npm install -g npm@12.2.3
WORKDIR /app
COPY package.json package-lock.json ./
# Skip the "prepare" script: it installs git hooks, which the image does not need.
RUN npm ci --ignore-scripts
COPY . .
RUN npm run build

# Serve the built files with Caddy.
FROM caddy:2-alpine
COPY Caddyfile /etc/caddy/Caddyfile
COPY --from=build /app/dist /srv
