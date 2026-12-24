# Stoganet

Self-hosted media platform.

## Repositories

| Repo | Stack | Role |
| --- | --- | --- |
| [`stoganet`](https://github.com/stoganet/stoganet) | Go | The backend. The only service clients talk to. |
| [`stogarr`](https://github.com/stoganet/stogarr) | Go | Media acquisition engine. |
| [`android-client`](https://github.com/stoganet/android-client) | Kotlin, Compose | Android TV and phone apps. |
| [`stoga-bot`](https://github.com/stoganet/stoga-bot) | Go | Chat bot that acts on Stoganet services for its users. |
| [`opds-server`](https://github.com/stoganet/opds-server) | Python | OPDS feed for the ebook library. |
| `infra` *(private)* | Ansible, OpenTofu, Docker Compose | Hosts, containers, private mesh and DNS. |
