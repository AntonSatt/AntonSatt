# Anton Sätterkvist

**DevOps & Platform Engineer @ Samhall AB · Stockholm, Sweden**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/anton-satterkvist)
[![Portfolio](https://img.shields.io/badge/Portfolio-antonsatt.com-000?style=flat&logo=googlechrome&logoColor=white)](https://antonsatt.com)
[![AWS Certified Cloud Practitioner](./profile/aws-cert.svg)](https://www.credly.com/badges/0e0e2694-9ed1-495e-ac3a-e6412499eb08)

I build internal developer platforms. At Samhall AB, a Swedish state-owned company with more than 20,000 employees, I designed the self-service flow that gives a team a repository with shared standards and a secure Azure environment in about seven minutes after one approval, and today I am the technical owner of the platform: the self-service flow, our Backstage developer portal and the Keycloak identity broker. [How it works →](https://antonsatt.com/platform-work.html)

That code lives in Samhall's private organization, so what you see here is my own: hackathon builds, my own Kubernetes and small tools. Alongside the job I study DevOps Engineering at [Chas Academy](https://chasacademy.se/program/devops-engineer) (graduating 2027).

Happy at Samhall, and always up for a good conversation about DevOps, cloud, AI and security.

### Live

[![antonsatt.com](https://img.shields.io/website?url=https%3A%2F%2Fantonsatt.com&up_message=online&down_message=offline&label=antonsatt.com&logo=googlechrome)](https://antonsatt.com)
[![Where does your app live?](https://img.shields.io/badge/Where_does_your_app_live%3F-try_it-2ea44f?style=flat&logo=kubernetes&logoColor=white)](https://wdyal.antonsatt.com)
[![SSH Radar](https://img.shields.io/website?url=https%3A%2F%2Fssh-radar.antonsatt.com&up_message=online&down_message=offline&label=SSH%20Radar&logo=grafana)](https://ssh-radar.antonsatt.com)
[![CarbonShift](https://img.shields.io/website?url=https%3A%2F%2Fcarbonshift.antonsatt.com&up_message=online&down_message=offline&label=CarbonShift&logo=leaflet)](https://carbonshift.antonsatt.com)

## Projects

- **[CarbonShift](https://github.com/AntonSatt/CarbonShift)** - Where should your servers run? A map that shows where the same servers would emit less and cost less, across AWS, Azure, Google, Scaleway and OVHcloud. Reads Terraform plans, and has an MCP server for AI assistants. Version 2 of the project that won 🏆 1st place at the Grafana, HiQ and AWS hackathon 2025. [Try it](https://carbonshift.antonsatt.com/) · [Case study](https://antonsatt.com/carbon-shift.html)
- **[Where does your app live?](https://github.com/AntonSatt/where-does-your-app-live)** - Paste a domain and see who owns the servers behind it, and whether it is really European. Runs on my own K3s in the cloud. [Try it](https://wdyal.antonsatt.com)
- **[Are You Dead?](https://github.com/AntonSatt/echo-atech/tree/main/areyoudead)** - 🏆 1st place, Arduino challenge at MagasinX 2026. A dead man's switch where the apartment's own WiFi notices whether you're alive: two ESP32-S3 boards read WiFi CSI, an Arduino UNO Q runs MQTT and the watchdog, and it sends an SMS after a minute without signs of life.
- **[Advanced DevOps final project](https://github.com/AntonSatt/chas-devops-slutprojekt)** - K3s on Hetzner built entirely from GitLab CI with Terraform, Ansible and Argo CD, with a fresh cluster for every merge request. My part: GitOps, monitoring and alerting, a Helm chart for Synapse and Element, and the docs.
- **[SSH Radar](https://github.com/AntonSatt/SSH-Radar)** - An SSH honeypot that maps real brute-force attempts live in Grafana. Python, PostgreSQL, MaxMind. [Live](https://ssh-radar.antonsatt.com/)
- **[Sky Radar](https://github.com/AntonSatt/sky-radar)** - A live flight radar built in a day at Byte Me's CyberDeck hackathon: MicroPython on an ESP32-C3 driving an LED ring, an 8x8 matrix and an OLED. [Project page](https://antonsatt.github.io/sky-radar/)
- **[Are We Up](https://github.com/AntonSatt/are-we-up)** - Self-hostable uptime monitoring with Prometheus, Grafana, Alertmanager and Blackbox Exporter.
- **[Mallo](https://github.com/AntonSatt/mallo)** - My DevOps part of a team project: GitLab CI/CD, K3s deployments, gated production releases and observability. [Case study](https://antonsatt.com/mallo.html)

**Open source:** a merged fix in [berget-ai/guardrails-md](https://github.com/berget-ai/guardrails-md/pull/22), an agent-safety plugin for OpenCode.

## Stack

**Platform**

![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat&logo=kubernetes&logoColor=white)
![Helm](https://img.shields.io/badge/Helm-0F1689?style=flat&logo=helm&logoColor=white)
![Argo CD](https://img.shields.io/badge/Argo_CD-EF7B4D?style=flat&logo=argo&logoColor=white)
![Backstage](https://img.shields.io/badge/Backstage-9BF0E1?style=flat&logo=backstage&logoColor=black)
![OpenTofu](https://img.shields.io/badge/OpenTofu-FFDA18?style=flat&logo=opentofu&logoColor=black)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat&logo=terraform&logoColor=white)
![Bicep](https://img.shields.io/badge/Bicep-0078D4?style=flat)
![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=flat&logo=ansible&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)

**Cloud, identity and delivery**

![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat)
![Entra ID](https://img.shields.io/badge/Entra_ID-0078D4?style=flat)
![Keycloak](https://img.shields.io/badge/Keycloak-4D4D4D?style=flat&logo=keycloak&logoColor=white)
![OIDC](https://img.shields.io/badge/OIDC-F78C40?style=flat&logo=openid&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white)
![GitLab CI/CD](https://img.shields.io/badge/GitLab_CI%2FCD-FC6D26?style=flat&logo=gitlab&logoColor=white)

**Systems, observability and AI**

![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat&logo=gnubash&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat&logo=grafana&logoColor=white)
![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=flat&logo=claude&logoColor=white)

## Highlights

- 🏆 Two 1st places: CarbonShift at the Grafana, HiQ and AWS hackathon (Nov 2025) and Are You Dead? in the Arduino challenge at MagasinX (Jul 2026)
- AWS Certified Cloud Practitioner (Mar 2026)
- Co-founded Chas Hack, Chas Academy's student hackathon, and volunteer at AI Engineering Stockholm events

[LinkedIn](https://www.linkedin.com/in/anton-satterkvist) · [antonsatt.com](https://antonsatt.com)
