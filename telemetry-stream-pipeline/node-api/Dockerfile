FROM node:22-bookworm-slim AS deps
WORKDIR /build
COPY package.json package-lock.json* ./
RUN npm install --omit=dev --no-fund --no-audit

FROM node:22-bookworm-slim
WORKDIR /app
COPY --from=deps --chown=node:node /build/node_modules ./node_modules
COPY --chown=node:node package.json ./
COPY --chown=node:node src ./src
ENV NODE_ENV=production
USER node:node
EXPOSE 8092
CMD ["node", "src/server.js"]
