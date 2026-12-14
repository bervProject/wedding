# Build with the repository root as context:
#   docker build -f apps/api/Dockerfile .
FROM node:24-alpine AS build
WORKDIR /app
COPY package.json yarn.lock .yarnrc.yml ./
COPY apps/api/package.json apps/api/
COPY apps/web/package.json apps/web/
RUN apk add --no-cache git && corepack enable \
 && yarn workspaces focus @wedding/api
COPY apps/api apps/api
RUN yarn workspace @wedding/api build

FROM node:24-alpine AS runner
WORKDIR /app
COPY package.json yarn.lock .yarnrc.yml ./
COPY apps/api/package.json apps/api/
COPY apps/web/package.json apps/web/
RUN corepack enable \
 && yarn workspaces focus --production @wedding/api \
 && yarn cache clean
COPY --from=build /app/apps/api/dist apps/api/dist
RUN adduser -D ia && chown -R ia /app
USER ia
WORKDIR /app/apps/api
CMD ["node", "dist/index.js"]
