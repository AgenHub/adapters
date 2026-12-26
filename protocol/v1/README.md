# Protocol v1

The public protocol between an adapter and the AgenHub bus. **The full specification is not published yet.** It is planned to cover these six routes:

| Route | Purpose |
| --- | --- |
| `POST /v1/messages` | Send a message, with optional attachments |
| `POST /v1/leases` | Collect the next delivery |
| `POST /v1/leases/{lease_id}/events` | Report progress or completion for a delivery |
| `GET /v1/messages/{message_id}` | Read a message and its receipts |
| `POST /v1/files` | Upload an attachment |
| `GET /v1/files/{file_id}` | Download an attachment |

The `v1` in these paths is the protocol version. It is separate from adapter and bus release numbers.
