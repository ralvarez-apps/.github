# ralvarez-apps

Go and TypeScript services and apps — a gRPC-first platform suite plus the personal tools built on it, with a few public experiments and visualisers out front.

## Public

- **[wro-fe-2027](https://github.com/ralvarez-apps/wro-fe-2027)** — interactive 3D visualiser for the WRO 2027 Future Engineers Smart Warehouse challenge: scenarios, robot routes, limits and scoring, with PDF citations.
- **[crypto-tracker](https://github.com/ralvarez-apps/crypto-tracker)** — cryptocurrency price tracker.
- **[connect-movies](https://github.com/ralvarez-apps/connect-movies)** — movie catalogue service on Connect/gRPC.

## Platform suite (private)

A gRPC-first family of services and the apps built on them:

- **Identity and access** — `ralvapass`: user pools, applications, sessions, PATs, passkeys, tokens and JWKS over Connect, gRPC and REST on one port.
- **Notifications** — `ralvasend`: idempotent email and web push over Connect and gRPC, backed by an outbox.
- **Commerce** — `ralvacommerce`: catalog, inventory ledger, procurement, landed costing and sales orders. `ralvamedia`: presigned S3/R2 uploads, immutable CDN variants and async photo cutouts. `ralvarates`: exchange-rate and FX snapshot ingestion, history and cached observations.
- **Money** — `ralvafi`: personal finance app with a Go REST/gRPC API, embedded React console, MCP server and Excel sync CLI. `ralvaledger`: ledger as a library, a service and a client, gRPC first.
- **Work tracking** — `ralvadocket`: self-hosted portal for backlogs kept as per-item Markdown in git, with a Reports module. `ralvabacklog`: the `rdk` CLI and MCP server behind it. `autoreports`: GitHub commits and notes into daily work reports and timesheets.
- **Wellness** — `ralvagym`: zero-friction workout and recovery tracker with an AI coach that spots fatigue, plateaus and overload trends.

Earlier experiments: `connect-*` / `sql-*` service pairs (auth, user, movies, social, chats, files) and realtime chat over WebSockets.