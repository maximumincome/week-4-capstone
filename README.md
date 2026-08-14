FreshCart — README / Project Documentation

Week 4 Capstone: Containerize, Compose, and Ship a Two-Container App

Overview
FreshCart is a small grocery storefront and checkout API that was containerized using Docker and Docker Compose. The project demonstrates multi-stage Docker builds, Docker layer caching, container networking, persistent PostgreSQL storage, non-root containers, and vulnerability scanning with Trivy.

Architecture
The application consists of three services:
•	Storefront — a Vite-built static frontend served by Nginx.
•	Checkout API — a Node.js/TypeScript API providing products and order functionality.
•	PostgreSQL — the application database, initialized with checkout-api/db/init.sql.


The services communicate through a Docker Compose network:
Browser
   |
   v
Storefront :8080
   |
   v
Checkout API :3000
   |
   v
PostgreSQL :5432

The architecture diagram is included in docs/diagrams/freshcart-container-topology.png.
Multi-Stage Builds
Both application images use multi-stage builds. The build stages contain the tooling needed to install dependencies and compile the applications. The production stages contain only what is required to run them.

Checkout API
FROM node:22-alpine AS builder

COPY package*.json ./
RUN npm ci

COPY . .
RUN npm run build

FROM node:22-alpine AS production

COPY package*.json ./
RUN npm ci --omit=dev

COPY --from=builder /app/dist ./dist

USER node
CMD ["node", "dist/index.js"]
The TypeScript source, development dependencies, tsx, TypeScript compiler, and other build tooling are deliberately left out of the production image.

Storefront
FROM node:20-alpine AS builder

COPY package*.json ./
RUN npm ci

COPY . .
RUN npm run build

FROM nginx:alpine AS production

COPY --from=builder /app/dist /usr/share/nginx/html
COPY nginx/nginx.conf /etc/nginx/nginx.conf
The storefront build produces static assets which are served by the minimal Nginx runtime image.

Layer Ordering and Build Cache
The Dockerfiles copy package manifests before application source code. This separates the dependency installation layer from the source-code layer.
COPY package*.json ./
RUN npm ci

COPY . .
RUN npm run build
When application code changes but package.json or package-lock.json does not, Docker can reuse the dependency installation layer instead of reinstalling dependencies.
Docker Compose
docker-compose.yml runs the storefront, checkout API, and PostgreSQL together. The checkout API receives DATABASE_URL pointing at the Compose service name postgres, so it does not depend on a hard-coded host address.

services:
  postgres:
    image: postgres:16
    volumes:
      - ./checkout-api/db/init.sql:/docker-entrypoint-initdb.d/init.sql:ro
      - freshcart-postgres-data:/var/lib/postgresql/data

  checkout-api:
    build:
      context: ./checkout-api
    environment:
      DATABASE_URL: postgres://freshcart:freshcart@postgres:5432/freshcart
      PORT: 3000

  storefront:
    build:
      context: ./storefront
    ports:
      - "8080:8080"

volumes:
  freshcart-postgres-data:
The PostgreSQL data directory uses a named volume because database state must survive container recreation. The init.sql file is mounted read-only and is used to initialize the database.

Security Decisions
Non-root execution
The checkout API explicitly switches to the built-in node user with USER node. The storefront Nginx image was also configured to operate without root privileges. Running application processes as non-root reduces the impact of a successful container compromise.

Minimal runtime images
Alpine-based runtime images were used to reduce unnecessary packages and the runtime attack surface.

Production dependencies only
RUN npm ci --omit=dev
Development dependencies are not installed in the checkout API production stage.

Vulnerability Scanning
The final checkout API image was scanned with Trivy. The initial scan reported several findings, including a CRITICAL vulnerability in tar 7.5.11. The image was rebuilt after addressing the runtime dependency issue and rescanned.

The later scan for freshcart-checkout-api:3.0.3 reported:
Alpine OS: Total 0 (HIGH: 0, CRITICAL: 0)
The Node.js dependency scan still reported three HIGH findings involving brace-expansion and ip-address. These remaining findings were documented rather than claiming that the image was completely vulnerability-free.

Registry
The checkout API image was tagged with a real version rather than latest and pushed to Docker Hub.
maximumincome/freshcart-checkout-api:3.0.3

Portfolio Lessons
The project demonstrated that containerization is more than putting an application inside a Docker image. The Dockerfile determines what enters the image, how layers are cached, which tools remain at runtime, which user executes the application, and how the application communicates with other services. The most important lessons were multi-stage builds, layer ordering, non-root execution, persistent database storage, Compose networking, and scanning the final image rather than relying only on source-level checks.
