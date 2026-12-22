# Optional Layer-2 Supervisor Blueprint

Generate an optional lightweight **Layer-2 supervisor** when a bulk run spans tens of minutes or hours (for example, as a lingering user-space `systemd` unit wrapping `systemd-inhibit` so the machine stays awake and survives terminal disconnects).

## 1. Two-Speed Polling Loop

- **Fast zero-LLM health poll (every `30s`):** Inspect worker PID liveness, `state.json` mtime, output byte growth, backoff timers, disk space, and proxy reachability at zero token cost.
- **Periodic smart review (every `~10 min` or on anomaly):** Invoke a stronger AI model with a compact health digest (counts, stalled items, recent errors, sample output snippets) to decide whether to nudge, split, restart, or stay quiet.

## 2. Control Mailbox & Atomic Acks

Decouple supervisor decisions from worker memory using two small files:
- **`supervisor-control.json`:** Commands written atomically by Layer-2 for Layer-1 to pick up at its next poll boundary (with unique command ID, timestamp, reason, and parameters).
- **`supervisor-acks.jsonl`:** Append-only acknowledgment log written by Layer-1 recording execution outcome and timestamp.

## 3. Standard Structured Actions

| Action | Purpose |
| :--- | :--- |
| `noop` | Healthy progress; log check and continue waiting. |
| `nudge_finalize` | Ask a stalled-but-nearly-done session to write its final output file now. |
| `inject_prompt` | Supply a targeted clarification or missing path hint to the active worker. |
| `extend_timeout` | Grant extra runtime when genuine output bytes are still growing. |
| `split_module` | Dynamically subdivide a repeatedly failing oversized unit into smaller packets. |
| `restart_module` | Reset a single failed/corrupt item cleanly without re-running completed units. |
| `pause_backoff` / `skip_backoff` | Hold workers during upstream outages, or resume immediately once connectivity returns. |
| `restart_worker` | Restart the worker process cleanly while honoring explicit user `Ctrl-C` / stop signals (never respawn over a user stop). |

## 4. Future Opt-In Enhancement (Remote Monitoring)

When desired in a future project step, a lightweight webhook notifier can forward milestone digests and stall alerts to a messaging bot (such as Bale, Telegram, or Slack) using credentials stored strictly in `docs/secrets/`. No live bot code ships inside `Kit`.
