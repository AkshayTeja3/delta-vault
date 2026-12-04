[bLLDRzf04BqZyHzMd9gMgEtLgg9Gugfk2KOsa2DQx0ciOkzQksCY6lM_TzPVDOw9o0MjzytdcxV3hK6kCK-JuS0y2PbnpLCM9ToO2Q8Msnp1YvGCnHzWNzesYP20nmoOqhXNmy5m039FMQ0IO2_30MF-mzmDxC6zyvP-SLfxxeEz-zkOJvLyJ4I42qM_nzBnVZ9VJMQRHU3VBvRsOh9Q-f.pdf](https://github.com/user-attachments/files/35879329/bLLDRzf04BqZyHzMd9gMgEtLgg9Gugfk2KOsa2DQx0ciOkzQksCY6lM_TzPVDOw9o0MjzytdcxV3hK6kCK-JuS0y2PbnpLCM9ToO2Q8Msnp1YvGCnHzWNzesYP20nmoOqhXNmy5m039FMQ0IO2_30MF-mzmDxC6zyvP-SLfxxeEz-zkOJvLyJ4I42qM_nzBnVZ9VJMQRHU3VBvRsOh9Q-f.pdf)# delta-vault

A versioned, collaborative document editing backend built with **Java** and **Spring Boot**. `delta-vault` manages concurrent document edits using optimistic versioning (`baseVersion`), append-only edit logs, periodic state snapshots, active editor presence heartbeats, role-based access control (RBAC), and owner-configurable conflict resolution policies.

---

## Key Features (V1 Scope)

* **Document CRUD & RBAC:** Role-based permissions (`OWNER`, `EDITOR`, `VIEWER`) per document.
* **Optimistic Version Control:** Every committed edit advances the monotonic document `version` (`0 -> 1 -> 2...`). Clients submit edits against a `baseVersion`.
* **Idempotent Edit Submissions:** `(documentId, clientId, idempotencyKey)` guarantees safe retries without duplicating text or advancing versions twice.
* **Owner-Configurable Conflict Policies:** Document owners choose how stale `baseVersion` edits are handled:
  * `MANUAL_PROMPT` — Rejects stale edits with `409 Conflict` and returns intervening edits/state so the user can choose to re-edit, rebase, or overwrite.
  * `AUTO_REBASE_ON_CONFLICT` — Deterministically shifts/rebases non-overlapping edits onto `currentVersion` and rejects overlapping edits with `409 Conflict`.
  * `STRICT_REJECT` — Rejects any edit where `baseVersion < currentVersion` with `409 Conflict`.
* **Append-Only Edit Log & Snapshots:** Every change—including manual overwrites and reverts—is recorded as an immutable edit entry. Full snapshots are stored every `N` edits (default `50`) for fast reconstruction and rollbacks.
* **Active Presence Heartbeats:** Tracks active editors and cursor positions within a configurable TTL window.

### Out of Scope (V1)
* Rich frontend editor UI
* Multi-region distributed WebSocket/CRDT mesh
* Binary file/media attachments and external SSO

---

## Tech Stack

* **Language:** Java 21+
* **Framework:** Spring Boot (Web, Data JPA, Validation)
* **Database:** PostgreSQL (JSONB operation payloads, transactional locking, unique constraints)
* **Architecture Style:** Layered Spring Boot service with Strategy pattern for conflict resolution

---

## Repository Structure

```text
delta-vault/
├── docs/
│   ├── stage1-prd-and-rules.md
│   └── stage2-schema-and-api.md
├── sql/
│   └── V1__init_schema.sql
├── src/
│   └── main/java/com/deltavault/...
├── README.md
└── .gitignore

```

---


## Architecture & UML Diagrams

### 1. Domain & Service Class Diagram
[bLLDRzf04BqZyHzMd9gMgEtLgg9Gugfk2KOsa2DQx0ciOkzQksCY6lM_TzPVDOw9o0MjzytdcxV3hK6kCK-JuS0y2PbnpLCM9ToO2Q8Msnp1YvGCnHzWNzesYP20nmoOqhXNmy5m039FMQ0IO2_30MF-mzmDxC6zyvP-SLfxxeEz-zkOJvLyJ4I42qM_nzBnVZ9VJMQRHU3VBvRsOh9Q-f.pdf](https://github.com/user-attachments/files/35879375/bLLDRzf04BqZyHzMd9gMgEtLgg9Gugfk2KOsa2DQx0ciOkzQksCY6lM_TzPVDOw9o0MjzytdcxV3hK6kCK-JuS0y2PbnpLCM9ToO2Q8Msnp1YvGCnHzWNzesYP20nmoOqhXNmy5m039FMQ0IO2_30MF-mzmDxC6zyvP-SLfxxeEz-zkOJvLyJ4I42qM_nzBnVZ9VJMQRHU3VBvRsOh9Q-f.pdf)

### 2. Concurrent Edit & Conflict Sequence Diagram
[RLJRRfj047stv7yOfMf5LD_Yz2MLg69Zjw9nWWkaBqbahTc9WmAxQ5cGtAh_tXcCSt7o0bfcvimvPsOvBwqmjigpRaTKLgigNwFfTkYKM6rWgjVTJa4PQP8MGbaucilKUbfPexCCpH684YPB_o0fN8laHoMCtCKh-t2GCDD9bQEoZ1QXgTC4czIeJheTAQnOYnBXQAbBkp4O_LeqqTdq08.pdf](https://github.com/user-attachments/files/35879432/RLJRRfj047stv7yOfMf5LD_Yz2MLg69Zjw9nWWkaBqbahTc9WmAxQ5cGtAh_tXcCSt7o0bfcvimvPsOvBwqmjigpRaTKLgigNwFfTkYKM6rWgjVTJa4PQP8MGbaucilKUbfPexCCpH684YPB_o0fN8laHoMCtCKh-t2GCDD9bQEoZ1QXgTC4czIeJheTAQnOYnBXQAbBkp4O_LeqqTdq08.pdf)


---


| Method & Endpoint | Role | Description |
| :--- | :--- | :--- |
| `POST /api/v1/documents` | Authenticated | Create document and initial `v0` snapshot |
| `GET /api/v1/documents/{docId}` | `VIEWER+` | Fetch document state at latest or `?version=N` |
| `PATCH /api/v1/documents/{docId}` | `OWNER` | Update title or `conflictPolicy` |
| `POST /api/v1/documents/{docId}/members` | `OWNER` | Add or update member role |
| `POST /api/v1/documents/{docId}/edits` | `EDITOR+` | Submit versioned, idempotent edit operation |
| `GET /api/v1/documents/{docId}/edits` | `VIEWER+` | Read append-only edit history by version range |
| `POST /api/v1/documents/{docId}/revert` | `OWNER` | Append a `REVERT` edit targeting a prior version |
| `POST /api/v1/documents/{docId}/presence/heartbeat` | `EDITOR+` | Update active presence heartbeat |
| `GET /api/v1/documents/{docId}/presence` | `VIEWER+` | List active editors within TTL window |

