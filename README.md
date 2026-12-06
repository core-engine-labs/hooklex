<div align="center">

<img src="assets/logo.svg" alt="Hooklex logo" width="110" height="110" />

# Hooklex

### Catch every webhook. Inspect everything. Debug without guessing.

[![License: AGPL v3](https://img.shields.io/badge/License-AGPL_v3-7E22CE?style=for-the-badge)](LICENSE)
[![Docker Pulls](https://img.shields.io/docker/pulls/muhammadhassan34/hooklex-server?style=for-the-badge&logo=docker&logoColor=white&color=7E22CE)](https://hub.docker.com/r/muhammadhassan34/hooklex-server)
[![GitHub Stars](https://img.shields.io/github/stars/core-engine-labs/hooklex?style=for-the-badge&logo=github&color=7E22CE)](https://github.com/core-engine-labs/hooklex/stargazers)
[![TypeScript](https://img.shields.io/badge/TypeScript-Node.js-7E22CE?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)

[![Server Image Size](https://img.shields.io/docker/image-size/muhammadhassan34/hooklex-server/latest?label=server%20image&logo=docker&logoColor=white&color=555)](https://hub.docker.com/r/muhammadhassan34/hooklex-server)
[![Client Image Size](https://img.shields.io/docker/image-size/muhammadhassan34/hooklex-client/latest?label=client%20image&logo=docker&logoColor=white&color=555)](https://hub.docker.com/r/muhammadhassan34/hooklex-client)

**A local-first webhook testing platform.** Get a unique URL that accepts any HTTP request, then inspect headers, query params, body, and metadata in a code-grade UI.
Everything runs on your machine: you own the data and the retention policy, with no third-party SaaS in the loop.

[**Demo**](#-demo) · [**Quick Start**](#-quick-start-30-seconds) · [**Why Hooklex?**](#-why-hooklex) · [**Features**](#-key-features) · [**Config**](#️-configuration--environment-variables) · [**Open Source vs Cloud**](#-open-source-vs-cloud) · [**Contributing**](#-contributing)

</div>

<br />

## 🎬 Demo

<!--
  TODO: Replace the path below with your demo video.
  If you upload the .mp4 directly through GitHub's editor (drag & drop into a README/issue/PR comment),
  GitHub gives you a URL like https://github.com/user-attachments/assets/<id>.
  Paste that URL on its own line (no tags, no markdown) and GitHub will render an inline player.
  Delete the <video> block and fallback link in that case.
-->

<div align="center">

<video src="assets/demo.mp4" controls muted playsinline width="100%"></video>

<sub>Video not loading? <a href="assets/demo.mp4">Watch the demo (assets/demo.mp4)</a> · or use <code>&lt;VIDEO_URL&gt;</code></sub>

</div>

<br />

## 🚀 Quick Start (30 Seconds)

**Requires:** Docker with Compose v2.

**1. Download and start everything (client, server, PostgreSQL):**

```bash
curl -sO https://raw.githubusercontent.com/core-engine-labs/hooklex/main/docker-compose.yml && docker compose up -d
```

**2. Open http://localhost:3000** and create your first collection. Copy its endpoint URL.

**3. Send a test webhook** (replace `<YOUR_ENDPOINT_URL>` with the URL from the UI):

```bash
curl -X POST "<YOUR_ENDPOINT_URL>" \
  -H "Content-Type: application/json" \
  -H "X-Webhook-Event: order.created" \
  -d '{
    "id": "evt_1PqXyZ2eZvKYlo2C",
    "type": "order.created",
    "created": 1735689600,
    "data": {
      "order_id": "ord_8f3a91",
      "customer": { "email": "dev@example.com" },
      "total": 4999,
      "currency": "usd"
    }
  }'
```

The request shows up in the UI immediately.

**4. Tag a replay** (both query params are required; sending only one returns `400`):

```bash
curl -X POST "<YOUR_ENDPOINT_URL>?isReplay=true&replayedFrom=evt_1PqXyZ2eZvKYlo2C" \
  -H "Content-Type: application/json" \
  -d '{"id":"evt_1PqXyZ2eZvKYlo2C","type":"order.created"}'
```

It gets an orange **REPLAY** badge and your `replayedFrom` label in the request header banner. See [The isReplay System](#-the-isreplay-system).

> [!NOTE]
> The browser talks to the server directly at `http://localhost:5000`, so both ports must be published to your host. To use custom ports, set `CLIENT_PORT` and `SERVER_PORT` in a `.env` file next to your compose file.

> [!WARNING]
> Change the default database password (`POSTGRES_PASSWORD`) before running anywhere other than your own machine.

<details>
<summary><b>View the full <code>docker-compose.yml</code></b></summary>

<br />

```yaml
services:
  db:
    image: postgres:16-alpine
    container_name: hooklex-db
    restart: unless-stopped
    environment:
      POSTGRES_USER: ${POSTGRES_USER:-hooklex}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:-hooklex_password}
      POSTGRES_DB: ${POSTGRES_DB:-hooklex}
    volumes:
      - hooklex_pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER:-hooklex} -d ${POSTGRES_DB:-hooklex}"]
      interval: 5s
      timeout: 5s
      retries: 10

  server:
    image: muhammadhassan34/hooklex-server:latest
    container_name: hooklex-server
    restart: unless-stopped
    depends_on:
      db:
        condition: service_healthy
    environment:
      SERVER_PORT: ${SERVER_PORT:-5000}
      CLIENT_PORT: ${CLIENT_PORT:-3000}
      DATABASE_URL: postgresql://${POSTGRES_USER:-hooklex}:${POSTGRES_PASSWORD:-hooklex_password}@db:5432/${POSTGRES_DB:-hooklex}
    ports:
      - "${SERVER_PORT:-5000}:${SERVER_PORT:-5000}"
    # Arguments are optional. Remove this `command` block to use the defaults.
    command:
      - "dist/start-all.js" # mandatory script entry point
      - "--read-limit"
      - "${READ_LIMIT:-100}"
      - "--write-limit"
      - "${WRITE_LIMIT:-100}"
      - "--expire-after"
      - "${EXPIRE_AFTER:-1}"
      - "--cron-schedule"
      - "${CRON_SCHEDULE:-*/1 * * * *}"

  client:
    image: muhammadhassan34/hooklex-client:latest
    container_name: hooklex-client
    restart: unless-stopped
    depends_on:
      - server
    environment:
      CLIENT_PORT: ${CLIENT_PORT:-3000}
      SERVER_PORT: ${SERVER_PORT:-5000}
    ports:
      - "${CLIENT_PORT:-3000}:${CLIENT_PORT:-3000}"

volumes:
  hooklex_pgdata:
```

</details>

### 🌍 Receive Real Webhooks Locally (Stripe, Shopify, GitHub)

Third-party services can't reach `localhost`. Expose the Hooklex **server** port (`5000`) with a tunnel, then swap the tunnel host into your endpoint URL.

**Cloudflare Tunnel** (no account needed for quick tunnels):

```bash
npx cloudflared tunnel --url http://localhost:5000
```

**ngrok:**

```bash
ngrok http 5000
```

Both print a public `https://...` URL. Take your endpoint URL from the UI and replace `http://localhost:5000` with that host, then paste it into the Stripe, Shopify, or GitHub webhook settings.

> [!WARNING]
> A tunnel makes your Hooklex server reachable from the internet. Use it for testing only, and stop it when you're done. Only the server port (`5000`) needs to be exposed. Keep the UI on `localhost:3000`.

<br />

## 💡 Why Hooklex?

| | **Hooklex** (Self-Hosted) | **Webhook.site** | **ngrok Inspector** (`:4040`) | **RequestBin / Beeceptor** |
|---|---|---|---|---|
| **Data privacy & self-hosting** | Runs on your machine. Payloads never leave your PostgreSQL. | Hosted service; payloads stored on their servers | Inspector UI is local, but traffic is relayed through ngrok's cloud | Hosted service |
| **History, retention & rate limits** | You set it: `--expire-after`, `--read-limit`, `--write-limit`, `--cron-schedule` | Governed by plan limits | Short-lived; tied to the running agent session | Governed by plan limits |
| **Payload inspection** | Monaco editor (collapsible JSON/XML, search), global search (body, IP, headers, query params), inline image/video/PDF preview, Base64 copy | Request viewer with headers and body | Request/response viewer for traffic through the tunnel | Request viewer with headers and body |
| **TypeScript interface generation** | ✅ `To TS` from any JSON or XML body | ➖ | ➖ | ➖ |
| **Replay tracking & exports** | ✅ `isReplay` badge + `replayedFrom` label (searchable). Export to CSV, Markdown, PDF | Replay and forwarding features vary by plan | Replay button re-sends a request; no origin labels | Varies by tool and plan |

<sub>Competitor cells are summarized from public product behavior and may change. Check each vendor's current docs and pricing before deciding.</sub>

<br />

## ✨ Key Features

<table>
<tr>
<td width="50%" valign="top"><h3>🔗 Unique Endpoint URLs</h3><p>Every collection gets its own URL that accepts any incoming HTTP request. No setup, no guessing.</p></td>
<td width="50%" valign="top"><h3>🧰 Wide Method Support</h3><p><code>GET</code> <code>POST</code> <code>PUT</code> <code>PATCH</code> <code>DELETE</code> <code>HEAD</code> <code>OPTIONS</code> <code>TRACE</code> plus <code>PURGE</code> and <code>PROPFIND</code>. Anything else gets a clean <code>405</code> with an <code>Allow</code> header.</p></td>
</tr>
<tr>
<td width="50%" valign="top"><h3>🎨 Beautiful Content Preview</h3><p>The <b>Monaco editor</b> (the engine behind VS Code) gives you collapsible nodes, search, and syntax highlighting for JSON and XML. Preview images, videos, and PDFs inline, and copy binary bodies as <b>Base64</b>.</p></td>
<td width="50%" valign="top"><h3>📁 Organized Collections</h3><p>Group endpoints per project or client, like Postman or Insomnia, but built for <i>receiving</i> requests.</p></td>
</tr>
<tr>
<td width="50%" valign="top"><h3>🔍 Global Search</h3><p>Search by collection name, body content, IP address, headers, and query parameters. Filter by <code>isReplay</code> and by public or private visibility.</p></td>
<td width="50%" valign="top"><h3>🔁 isReplay Tracking</h3><p>Re-send a request with <code>?isReplay=true&amp;replayedFrom=&lt;label&gt;</code> and get a <b>REPLAY</b> badge plus an origin label right in the UI.</p></td>
</tr>
<tr>
<td width="50%" valign="top"><h3>📤 Export Anywhere</h3><p>Export any request as <b>CSV</b>, <b>Markdown</b>, or <b>PDF</b> for spreadsheets, docs, and reports.</p></td>
<td width="50%" valign="top"><h3>🧬 TypeScript Type Generation</h3><p>Turn any JSON or XML body into a typed interface instantly.</p></td>
</tr>
<tr>
<td width="50%" valign="top"><h3>🧹 Automatic Cleanup</h3><p>Background jobs remove expired and deleted data on a schedule you control, so your database never gets stuck.</p></td>
<td width="50%" valign="top"><h3>🐳 Simple Docker Deployment</h3><p>Two images and a PostgreSQL database. Prisma migrations run automatically on startup.</p></td>
</tr>
</table>

<br />

## 🏗️ Architecture

```mermaid
flowchart LR
    A["🌐 Webhook sender<br/>(Stripe, Shopify, your app...)"] -->|"any HTTP request"| B["⚙️ Hooklex Server<br/>:5000"]
    B -->|"stores"| C[("🐘 PostgreSQL")]
    D["🖥️ Hooklex Client<br/>:3000"] -->|"inspect and export"| B
    E["👩‍💻 You"] --> D
```

<br />

## 🧩 Open Source vs Cloud

| | 🟢 **Open Source** (Free, runs locally) | 🔒 **Cloud** (Coming soon) |
|---|:---:|:---:|
| Full server and client code | ✅ | ✅ |
| All HTTP methods | ✅ | ✅ |
| Monaco editor and rich preview (JSON, XML, images, PDFs, Base64) | ✅ | ✅ |
| Local collections and global search (`isReplay` support) | ✅ | ✅ |
| Export to CSV, Markdown, and PDF | ✅ | ✅ |
| TypeScript type generation | ✅ | ✅ |
| **Custom Actions:** live forwarding to local or staging servers | ➖ | ✅ |
| **Routing conditions** and **dynamic custom responses** | ➖ | ✅ |
| **Cloud persistence and backup** (30 to 90 days of history, no need to keep your machine on) | ➖ | ✅ |
| **Public request sharing** (shareable link for any request) | ➖ | ✅ |

<br />

## ⚙️ Configuration / Environment Variables

> [!IMPORTANT]
> `CLIENT_PORT` and `SERVER_PORT` **must be identical** on the client and server images.

### 🖥️ Client image

| Variable | Description | Default Value | Required |
|----------|-------------|---------------|:--------:|
| `CLIENT_PORT` | Port the client listens on. | `3000` | No |
| `SERVER_PORT` | Port of the Hooklex server the client connects to. | `5000` | No |

### ⚙️ Server image

| Variable | Description | Default Value | Required |
|----------|-------------|---------------|:--------:|
| `SERVER_PORT` | Port the server listens on. | `5000` | No |
| `CLIENT_PORT` | Port of the Hooklex client (used for CORS / allowed origin). | `3000` | No |
| `DATABASE_URL` | PostgreSQL connection string, e.g. `postgresql://user:pass@host:5432/hooklex`. | none | **Yes** |

### 🎛️ Server arguments (all optional)

| Argument | Description | Default Value | Required |
|----------|-------------|---------------|:--------:|
| `--read-limit` | Maximum read requests per minute, per IP. | `100` | No |
| `--write-limit` | Maximum write requests per minute, per IP. | `100` | No |
| `--expire-after` | Days to keep request data before it expires. | `1` | No |
| `--cron-schedule` | Cron schedule for the cleanup jobs (deleted collections, expired requests, deleted requests). | `*/1 * * * *` (every minute) | No |

Pass arguments through the `command` in Docker Compose (see the collapsible `docker-compose.yml` in [Quick Start](#-quick-start-30-seconds)), or run a one-off:

```bash
docker compose run --rm <SERVICE_NAME> node dist/start-all.js --read-limit 500 --write-limit 500
```

### 📦 Ports and volumes

| Service | Default Port | Volume |
|---------|:------------:|--------|
| Client | `3000` (set by `CLIENT_PORT`) | None. Stateless. |
| Server | `5000` (set by `SERVER_PORT`) | None. All data lives in PostgreSQL. |
| PostgreSQL | `5432` (internal) | Named volume, e.g. `hooklex_pgdata`, to persist data. |

<br />

## 🔁 The isReplay System

Re-testing a webhook in a busy history is hard. `isReplay` makes re-runs obvious. Add **both** query parameters to your webhook URL:

```text
?isReplay=true&replayedFrom=msg_wrong
```

| Parameter | What you get in the UI |
|-----------|------------------------|
| `isReplay=true` | An orange **REPLAY** badge in the sidebar list. |
| `replayedFrom=<label>` | Your label in the request header banner, searchable from global search. |

> [!TIP]
> Send **both** parameters or **neither**. A request with only one is rejected with `400 Bad Request`.

<br />

## 📚 Documentation

Hooklex ships with its own documentation, and there are two ways to read it:

| Option | How |
|--------|-----|
| 🌐 **In the app (recommended)** | Run the client and server, then open **http://localhost:3000/docs** for a rendered documentation site covering features, `isReplay`, exports, and more. |
| 💻 **In the code** | Browse the `.mdx` documentation files in the repository, for example the [Features Overview](https://github.com/core-engine-labs/hooklex). They are plain text, so you can read them straight from GitHub or your editor. |

> [!TIP]
> If you changed `CLIENT_PORT`, use your own port: `http://localhost:<CLIENT_PORT>/docs`.

<br />

## 🛠️ Local Development

**Prerequisites**

- [Node.js](https://nodejs.org/) (LTS)
- [pnpm](https://pnpm.io/)
- [Docker](https://www.docker.com/) (for the PostgreSQL database)

**Steps**

```bash
# 1. Clone the repository
git clone https://github.com/core-engine-labs/hooklex.git
cd hooklex

# 2. Install dependencies
pnpm install

# 3. Start a local PostgreSQL database
docker run -d --name hooklex-dev-db \
  -e POSTGRES_USER=hooklex \
  -e POSTGRES_PASSWORD=hooklex_password \
  -e POSTGRES_DB=hooklex \
  -p 5432:5432 \
  postgres:16-alpine

# 4. Configure environment variables
export DATABASE_URL="postgresql://hooklex:hooklex_password@localhost:5432/hooklex"

# 5. Run in development mode (migrations are applied on startup)
pnpm dev
```

<br />

## 🤝 Contributing

Contributions are welcome and appreciated.

1. 🐛 **Open an issue first** for bugs or feature ideas, with steps to reproduce or a clear description.
2. 🍴 **Fork** the repository and create a branch from `main` (for example `feat/my-change` or `fix/my-bug`).
3. 🔧 **Make your changes.** Keep them focused, and make sure the project builds and runs locally.
4. 🚀 **Open a Pull Request** that explains what changed and why, and links the related issue.

By contributing, you agree that your contributions are licensed under the AGPL-3.0.

<br />

## 📜 License

Hooklex is licensed under the [GNU Affero General Public License v3.0](LICENSE) (AGPL-3.0).

<br />

<div align="center">

**If Hooklex saves you time, consider giving it a ⭐ on GitHub.**

Made with 💜 by [Core Engine Labs](https://github.com/core-engine-labs) · [Follow on X](https://x.com/Coreenginewdux)

</div>