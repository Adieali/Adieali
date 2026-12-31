# Adie Ali

Linux systems administrator based in Antananarivo, Madagascar (UTC+3). Trained in systems and network administration at ENI Fianarantsoa, currently IT Manager.

I build labs that reproduce real production incidents, then the platform that would have prevented them.

## Projects

**[linux-doctor](https://github.com/Adieali/linux-doctor)**: 30 Linux production incidents to fix from your terminal. Each scenario boots a real Debian server under systemd in a container, with a ticket, red herrings and production constraints. A check script tests your fix and rejects shortcuts that create another problem. CI replays every published solution on each push. Content in French.

**[linux-checkup](https://github.com/Adieali/linux-checkup)**: the Debian platform linux-doctor would have wanted to find. One Ansible playbook builds five servers: a redundant HAProxy front end, PostgreSQL with a streaming replica, Redis, and a monitoring host that also restores the latest backup every week to prove it works. The 30 incidents become settings checked by Molecule, Prometheus alerts tested with promtool, and one runbook per alert. Content in French.

**[n8n-claude-relance-pieces](https://github.com/Adieali/n8n-claude-relance-pieces)**: an n8n workflow for accounting firms. Claude drafts the reminder emails for missing receipts, then code checks every amount and date against the source data before a draft is created. Nothing is sent without a human. Demo data is fictional. [One-page overview](https://adieali.github.io/n8n-claude-relance-pieces/) in French.

## Stack

Debian, systemd, nginx, HAProxy, keepalived, nftables, PostgreSQL, Redis, Ansible (Molecule), Prometheus and Alertmanager, Docker, Bash, GitHub Actions, n8n.

## Contact

[LinkedIn](https://www.linkedin.com/in/adie-ali)
