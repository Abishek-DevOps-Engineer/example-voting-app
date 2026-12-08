FROM node:26-slim AS builder 

WORKDIR /usr/src/app

COPY package.json .

RUN npm install --omit=dev
 
FROM node:26-slim

WORKDIR /usr/src/app

COPY --from=builder /usr/src/app/node_modules ./node_modules

COPY . .

ENV PORT=80

EXPOSE 80

CMD ["node", "server.js"]

