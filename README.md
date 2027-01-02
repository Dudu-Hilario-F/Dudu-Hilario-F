# 👨‍💻 Carlos Eduardo Hilário Ferreira

### DevSecOps • DevOps • SecOps • Cloud & Infra Security

Sou **Analista de Segurança na Prefeitura de Paraíba do Sul**, onde comecei no suporte e hoje cuido da infraestrutura e da segurança da rede que atende as secretarias: firewalls, segmentação, VPNs, Active Directory e virtualização. Em projeto próprio, opero **SIEM e Threat Intelligence** para empresas. Estou levando essa experiência para **DevSecOps**, com infraestrutura como código e segurança dentro do pipeline.

![DevSecOps](https://img.shields.io/badge/DevSecOps-0A0A0A?style=flat&logo=github-actions&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/CI%2FCD-2088FF?style=flat&logo=githubactions&logoColor=white)
![Wazuh](https://img.shields.io/badge/SIEM-Wazuh-1A4C8B?style=flat)
![Fortinet](https://img.shields.io/badge/Fortinet-EE3124?style=flat&logo=fortinet&logoColor=white)
![pfSense](https://img.shields.io/badge/pfSense-212121?style=flat&logo=pfsense&logoColor=white)
![MikroTik](https://img.shields.io/badge/MikroTik-293239?style=flat&logo=mikrotik&logoColor=white)

---

## 🛡️ Sobre mim

Minha base é **operar infraestrutura e segurança de verdade**: redes que não podem parar, firewalls em uso e alertas que precisam de resposta. É isso que trago para o DevSecOps, onde a mesma infraestrutura passa a ser código, com verificação de segurança antes de cada mudança.

Por conhecer também o lado ofensivo, construo defesas que sabem o que estão defendendo.

---

## 🎯 Áreas de foco

- 🔐 **DevSecOps** — segurança no CI/CD: SAST, SCA, SBOM, busca de segredos e assinatura de imagem
- ⚙️ **DevOps** — Docker, GitHub Actions e infraestrutura como código
- 🧭 **SecOps** — SIEM, Threat Intelligence, correlação de indicadores e hardening
- ☁️ **Cloud & Infra Security** — redes, firewall, segmentação, VPN, AD e virtualização (cloud em evolução)

---

## 🚀 Projetos em destaque

### 🧠 Hydra CTI + Wazuh — SIEM com Threat Intelligence
Projeto próprio, fora da prefeitura, para proteger e correlacionar eventos de empresas:

- **Integração:** cerca de **39,5 mil indicadores** (IPs, domínios, URLs e hashes) enviados da plataforma de CTI para o Wazuh
- **Detecção:** alertas que cruzam hashes e IPs maliciosos com os eventos coletados
- **Proteção:** APIs internas sem exposição, TLS, acesso restrito por origem e serviço sem privilégio

### 📊 Painel NOC/SOC — *em desenvolvimento*
Visão única de ativos, aplicações e alertas da infraestrutura:

- **Conectores:** MikroTik, pfSense, OPNsense e agente próprio para servidores
- **Segurança:** MFA obrigatório, papéis e permissões, trilha de auditoria, containers sem root
- **CI configurado com:** Gitleaks (segredos) · Bandit (SAST) · pip-audit (SCA) · mypy · testes automatizados
- **Stack:** Python/FastAPI · Next.js · PostgreSQL · Redis · Docker

### 🏗️ Infraestrutura como Código on-premises — *em andamento*
Controlador dedicado para levar a infraestrutura para Terraform e Ansible:

- **Segredos:** dados sensíveis cifrados com SOPS e age
- **Barreiras:** commit com segredo ou IP real é recusado, e há testes que provam o bloqueio
- **Hardening:** SSH só por chave, firewall que nega por padrão e separação por níveis de criticidade

> 🔒 Os repositórios são privados por envolverem ambientes reais. Uma versão de laboratório, com dados fictícios, será publicada aqui.

---

## 🧰 Stack & Ferramentas

| Categoria | Tecnologias |
|---|---|
| SIEM / Detecção | Wazuh, Sysmon, auditd, Sigma |
| Redes & Firewall | FortiGate, MikroTik (RouterOS), pfSense/OPNsense, VLANs, VPNs, segmentação |
| Sistemas & Virtualização | Linux, Windows Server, Active Directory, Samba AD DC, Proxmox |
| CI/CD & Containers | GitHub Actions, Docker, Docker Compose, Git |
| Segurança no pipeline | CodeQL, Bandit, Grype, Trivy, Syft (SBOM), Cosign, Gitleaks |
| Automação & IaC | Ansible, Terraform, Bash, PowerShell *(iniciando)* |

---

## 📜 Certificações & Formação

- 📦 **LFEL1007 — Automating Supply Chain Security: SBOMs and Signatures** (The Linux Foundation) — [badge](https://www.credly.com/badges/b0ed1f96-d6f9-4067-90df-24814ce3298c/public_url)
- 🐧 **LFS101 — Introduction to Linux** (The Linux Foundation) — [badge](https://www.credly.com/badges/d8d2ef3d-dcb0-484f-8d76-12beda82217c/public_url)
- ✅ **BTF — Certified Blue Team Fundamentals** (CyberWarFare Labs)
- ✅ **FortiGate 7.6 Operator** (Fortinet)
- ✅ **CLLMSE — Certified LLM Security Expert** (Red Team Leaders)
- 🎓 **Tecnólogo em Banco de Dados** *(em andamento)*

---

## 📈 Aprendendo agora

`Terraform` · `Ansible` · `Python` · `AWS`

---

## ⚠️ Nota de segurança

Por questões éticas, **não publico** detalhes sensíveis dos ambientes em que atuo (topologias, regras de firewall, IPs, clientes ou configurações reais).

---

## 📫 Contato

- 💼 **LinkedIn:** [Carlos Eduardo Hilário Ferreira](https://www.linkedin.com/in/carlos-eduardo-hil%C3%A1rio-ferreira-921708280/)
- 🐙 **GitHub:** [Dudu-Hilario-F](https://github.com/Dudu-Hilario-F)
- ✉️ **E-mail:** carloseduardohhferreira@gmail.com
