FROM node:20-alpine AS base

RUN apk add --no-cache libc6-compat openssl
WORKDIR /app

FROM base AS dependencies

# Install from the workspace lockfile so the deployed dependency graph exactly matches local and CI builds.
COPY package.json package-lock.json ./
COPY apps/backend/package.json ./apps/backend/package.json
COPY packages/shared/package.json ./packages/shared/package.json
RUN npm ci

FROM dependencies AS builder

COPY packages/shared ./packages/shared
COPY apps/backend ./apps/backend

# The backend imports the compiled shared workspace, and Prisma must generate its runtime client before TypeScript builds.
RUN npm run build --workspace=@1hrlearning/shared
RUN npm run prisma:generate --workspace=@1hrlearning/backend
RUN npm run build --workspace=@1hrlearning/backend

FROM base AS runner

ENV NODE_ENV=production

# Preserve npm's workspace links and generated Prisma client while excluding all source-only repository content.
COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/package.json ./package.json
COPY --from=builder /app/apps/backend/package.json ./apps/backend/package.json
COPY --from=builder /app/apps/backend/dist ./apps/backend/dist
COPY --from=builder /app/apps/backend/prisma ./apps/backend/prisma
COPY --from=builder /app/packages/shared/package.json ./packages/shared/package.json
COPY --from=builder /app/packages/shared/dist ./packages/shared/dist

EXPOSE 4000

CMD ["node", "apps/backend/dist/server.js"]
