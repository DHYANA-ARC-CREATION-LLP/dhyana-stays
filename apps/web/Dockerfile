FROM node:22-alpine AS base
ENV PNPM_HOME="/pnpm"
ENV PATH="$PNPM_HOME:$PATH"
RUN corepack enable && corepack prepare pnpm@10.2.0 --activate
WORKDIR /app

FROM base AS deps
COPY pnpm-lock.yaml pnpm-workspace.yaml package.json ./
COPY apps/web/package.json apps/web/package.json
RUN pnpm install --frozen-lockfile --filter @dhyana/web...

FROM base AS build
COPY --from=deps /app/node_modules ./node_modules
COPY --from=deps /app/apps/web/node_modules ./apps/web/node_modules
COPY . .
RUN pnpm --filter @dhyana/web build

FROM base AS prod-deps
COPY pnpm-lock.yaml pnpm-workspace.yaml package.json ./
COPY apps/web/package.json apps/web/package.json
RUN pnpm install --prod --frozen-lockfile --filter @dhyana/web...

FROM base AS runtime
RUN addgroup -g 1001 -S appgroup && adduser -S appuser -u 1001 -G appgroup
ENV NODE_ENV=production
ENV PORT=3000
WORKDIR /app

COPY --from=prod-deps --chown=appuser:appgroup /app/node_modules ./node_modules
COPY --from=prod-deps --chown=appuser:appgroup /app/apps/web/node_modules ./apps/web/node_modules
COPY --from=prod-deps --chown=appuser:appgroup /app/package.json ./package.json
COPY --from=prod-deps --chown=appuser:appgroup /app/pnpm-workspace.yaml ./pnpm-workspace.yaml
COPY --from=prod-deps --chown=appuser:appgroup /app/apps/web/package.json ./apps/web/package.json
COPY --from=build --chown=appuser:appgroup /app/apps/web/.next ./apps/web/.next
COPY --from=build --chown=appuser:appgroup /app/apps/web/public ./apps/web/public

EXPOSE 3000

USER appuser
CMD ["pnpm", "--filter", "@dhyana/web", "start"]
