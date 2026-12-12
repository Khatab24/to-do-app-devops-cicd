FROM node:22.22-bookworm-slim

WORKDIR /usr/src/app

COPY package.json package-lock.json ./
RUN npm ci --omit=dev

COPY src ./src

ENV NODE_ENV=production SQLITE_DB_LOCATION=/usr/src/app/data/todo.db
RUN mkdir -p /usr/src/app/data && chown -R node:node /usr/src/app/data
USER node

EXPOSE 3000
CMD ["node", "src/index.js"]
