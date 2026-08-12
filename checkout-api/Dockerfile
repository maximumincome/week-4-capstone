FROM node:22-alpine AS builder

WORKDIR /app

COPY package*.json ./

RUN npm ci

COPY . .

RUN npm run build


FROM node:22-alpine AS production

WORKDIR /app

# Update Alpine OS packages
RUN apk update && apk upgrade

# Upgrade npm
RUN npm install -g npm@11

COPY package*.json ./

RUN npm ci --omit=dev

COPY --from=builder /app/dist ./dist

# Run the application as a non-root user
USER node

CMD ["node", "dist/index.js"]
