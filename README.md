# Payelink Technical Documentation

Technical documentation for the **Payelink SDKs**: a set of Python SDKs for agent discovery, identity, and payments.

## What This Docs Cover

| SDK | Purpose |
|-----|---------|
| **Search** (`payelink-agent-search`) | Discover AI agents across protocols (A2A, ACP, custom registries). One search, discover agents from anywhere. |
| **Identity** (`payelink-agent-identity`) | Decentralized agent identities (`did:key`), DID document generation/resolution, and agent-to-agent trust verification. |
| **Pay** (`payelink-agent-pay`) | Wallet transfers via the Payelink Payment API: type-safe, retries, and payment-specific error handling. |

Use this site for:

- **Getting started** – Installation, quick start, and configuration for each SDK
- **Guides** – Common workflows, examples, and best practices
- **API reference** – Endpoints, request/response shapes, and SDK usage

## Development

### Prerequisites

- [Node.js](https://nodejs.org/)

### Run the docs locally

Install the docs CLI:

```bash
npm i -g mint
```

From the root of this repo (where `docs.json` is):

```bash
mint dev
```

Open **http://localhost:3000** to preview.

### Troubleshooting

- **Dev server won’t start:** Run `mint update` to get the latest CLI.
- **404 on a page:** Run from the folder that contains `docs.json`.

## Publishing

Connect the docs platform’s GitHub app from your dashboard so pushes to the default branch deploy to production automatically.

## Resources

- [Payelink SDKs](../) – Search, Identity, and Pay SDK source in this repo
