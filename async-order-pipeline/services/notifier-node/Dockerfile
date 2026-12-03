FROM node:22-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --omit=dev && chown -R node:node /app
COPY --chown=node:node src ./src
USER node
ENTRYPOINT ["node", "src/index.js"]
