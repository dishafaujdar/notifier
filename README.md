# Notifire

A durable notification backend core so as to know how notification work, what's it's inside components and how they work the trade offs, why choose one over other etc.

### PostgreSQL (recommended)

- Durable (WAL-backed)
- Lease-based worker recovery
- Concurrent workers using `FOR UPDATE SKIP LOCKED`
- Dead-letter queue
- Automatic retries


### BullMQ

Redis-backed queue implementing the same QueueAdapter interface.

---

## Providers

Current

- SMTP

---

## Features

- Workflow-driven notifications
- Handlebars templates with frontmatter subjects
- Durable PostgreSQL queue (default)
- Optional BullMQ adapter
- Concurrent workers
- Automatic retries & dead-letter queue
- Worker crash recovery using leases

---

## License

MIT