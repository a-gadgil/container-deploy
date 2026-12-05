FROM node:22-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --omit=dev && npm cache clean --force
COPY src ./src
RUN adduser -D -u 10001 appuser && chown -R appuser:appuser /app
USER 10001
EXPOSE 8100
CMD ["node", "src/server.js"]
