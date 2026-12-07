---
okf_version: "0.2"
---

# Files

- [linkkeep-svc Architecture](architecture.md) - How the four domains (core, api, cli, sync) interact through a shared JSON-backed Store.
- [linkkeep-svc Domain Guide](domain-guide.md) - Per-domain reference for the key types, functions, and business rules across core, api, cli, and sync.
- [linkkeep-svc Quickstart](quickstart.md) - Multi-domain bookmark management service in Python. Entry point for OpenWiki documentation covering install, the four domains, CLI/REST usage, storage config, and a task-routing map.
- [Testing Strategy and Isolation Patterns](testing.md) - How the three test modules exercise the core, api, and sync domains, the temp-directory and singleton-override isolation patterns they rely on, and the invariants each test pins so changes stay safe.

# Directories

- [workflows](workflows/)
