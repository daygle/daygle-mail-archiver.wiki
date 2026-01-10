# Logs & Audit

The application records operational logs and audit events used by administrators for troubleshooting and compliance.

Key points:
- `logs` table and `audit` entries capture worker and API events (`worker/src/worker.py` writes logs)
- The Logs page in the UI surfaces recorded actions and supports filtering
- Deletion and retention events are recorded in `deletion_stats` for dashboard analytics

See the `Logs` page in the administration section for searching and exporting log entries.
