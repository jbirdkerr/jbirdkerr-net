# syntax=docker/dockerfile:1
# Container image for the Astro blog, served by nginx on the home k8s cluster
# behind Cloudflare. Built by .github/workflows/blog-image.yml (linux/arm64).
#
#   docker build -t blog:dev blog/
#   docker run --rm -p 8080:8080 blog:dev

FROM node:22-slim AS build
WORKDIR /app

COPY package.json package-lock.json ./
RUN npm ci

COPY . .

# Giscus settings are public (they end up in the HTML), so build args are fine.
ARG PUBLIC_GISCUS_REPO=""
ARG PUBLIC_GISCUS_REPO_ID=""
ARG PUBLIC_GISCUS_CATEGORY=""
ARG PUBLIC_GISCUS_CATEGORY_ID=""
ENV PUBLIC_GISCUS_REPO=$PUBLIC_GISCUS_REPO \
    PUBLIC_GISCUS_REPO_ID=$PUBLIC_GISCUS_REPO_ID \
    PUBLIC_GISCUS_CATEGORY=$PUBLIC_GISCUS_CATEGORY \
    PUBLIC_GISCUS_CATEGORY_ID=$PUBLIC_GISCUS_CATEGORY_ID

RUN npm run build

# version.json lets CI wait until the cluster is serving this exact build
# before it purges the Cloudflare cache. Kept last so a new SHA only
# invalidates this layer.
ARG GIT_SHA=dev
RUN printf '{"sha":"%s"}\n' "$GIT_SHA" > dist/version.json

# Runs as uid 101 and listens on 8080; no root needed.
FROM nginxinc/nginx-unprivileged:stable-alpine
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /app/dist /usr/share/nginx/html
EXPOSE 8080
