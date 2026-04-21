# Server Infrastructure & Running Services

## 1. `116.202.221.252` — Dev, RPC & Staging

> Primarily used for development, RPC endpoints, and miscellaneous services.

### RPC

- **Ethereum RPC** node

### IPFS

- **IPFS server** — used by Unipaws for image uploads

### FunHunt — Dev

| Item | Details |
|------|---------|
| Path | `/root/funhunt/dev` |
| Services | API, Socket, Cronjob |
| Process Manager | PM2 |

### FunHunt — Staging

| Item | Details |
|------|---------|
| Path | `/root/funhunt/staging` |
| Status | **Not running** — ready to start via PM2, `.env` already configured |
| Process Manager | PM2 |

### Supporting Services (Dev)

- Scylla
- Redis
- PostgreSQL
- Elasticsearch

---

## 2. `65.108.78.57` — Production Services & Indexers

> Hosts critical production services and blockchain indexers.

### FunHunt Indexer

| Item | Details |
|------|---------|
| Path | `/root/funhunt-indexer` |
| Current Branch | `feature/rotate` |

> **Note:** The FunHunt indexer branch is separate from the Unipaws indexer because the codebases have diverged and cannot run simultaneously. Consider separating into its own repository or refactoring to resolve this.

### Catgirl + Unipaws Services

All managed by **PM2**.

| # | Service | Path |
|---|---------|------|
| 1 | Catgirl Cronjob | `/root/unipaws-services/cronjob` |
| 2 | Catgirl Socket Service | `/root/unipaws-services/catsocket` |
| 3 | Kemicloud (image processing for Unipaws) | `/root/unipaws-services/kemicloud` |
| 4 | Kemi Passport | `/root/unipaws-services/kemi-passport` |

> **Important — Kemicloud migration note:**
> If this server is migrated, the `assets/` folder **must** be moved along with the repo. It is **not** tracked in GitHub due to its size. It contains images required for generation and should be backed up to an external drive.

### Unipaws Indexer

| Item | Details |
|------|---------|
| Path | `/root/indexer` |
| Scope | Indexes Unipaws & Catgirl NFTs across **7 chains** |

---

## 3. `157.180.108.52` — Production Database Server

> Dedicated database server for all production data stores and supporting infrastructure.

### Databases

| Database | Environment |
|----------|-------------|
| ClickHouse | Production |
| ScyllaDB | Production |
| PostgreSQL | Production |

### Supporting Services

- Kafka
- Redis
- Elasticsearch

All services are managed by **Docker**.
