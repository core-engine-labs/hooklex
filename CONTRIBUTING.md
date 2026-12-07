# Contributing to Hooklex

Thanks for your interest in contributing to Hooklex!

## Prerequisites

- [Node.js](https://nodejs.org/) (LTS)
- [pnpm](https://pnpm.io/)
- [Docker](https://www.docker.com/) (for PostgreSQL)

## Local Setup

1. Fork and clone the repository:
   ```bash
   git clone [https://github.com/core-engine-labs/hooklex.git](https://github.com/core-engine-labs/hooklex.git)
   cd hooklex
   ```

2. Install workspace dependencies:
```bash
pnpm install

```


3. Start a local PostgreSQL instance:
```bash
docker run -d --name hooklex-dev-db \
  -e POSTGRES_USER=hooklex \
  -e POSTGRES_PASSWORD=hooklex_password \
  -e POSTGRES_DB=hooklex \
  -p 5432:5432 \
  postgres:16-alpine

```


4. Set `DATABASE_URL` and start the dev servers (Prisma migrations run on startup):
```bash
export DATABASE_URL="postgresql://hooklex:hooklex_password@localhost:5432/hooklex"
pnpm dev

```
* Client runs on `http://localhost:3000`
* Server runs on `http://localhost:5000`




