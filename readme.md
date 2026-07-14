# Sarang Back (백사랑)

**Zabbix · Linux · Observability** — I troubleshoot large-scale monitoring environments and contribute practical fixes back upstream.
Operated a Zabbix environment monitoring **20,000+ hosts** within KT Cloud infrastructure in Korea (on-site contract).

📍 Seoul, KR · 📫 qorwlsdk1995@naver.com

---

## 🔧 Zabbix ecosystem contributions

**6 merged contributions across two official Zabbix repositories + 1 upstream-adopted deployment analysis**

### [zabbix/zabbix-docker](https://github.com/zabbix/zabbix-docker) — 4 merged PRs + 1 adopted analysis

| PR | What it fixes | Status |
|---|---|---|
| [#1942](https://github.com/zabbix/zabbix-docker/pull/1942) | `ZBX_ALLOW_HTTP_AUTH` authentication regression — traced to a frontend-config redesign commit that silently fell back to defaults; restored the documented variable and flagged the related regression [#1940](https://github.com/zabbix/zabbix-docker/issues/1940) | ✅ Merged into 7.4 |
| [#1945](https://github.com/zabbix/zabbix-docker/pull/1945) | Obsolete `ZBX_JAVAGATEWAY_ENABLE` references that led users following the docs into a silent no-op Java Gateway setup — removed across READMEs, env files, and `kubernetes.yaml` | ✅ Merged into 7.4 |
| [#1946](https://github.com/zabbix/zabbix-docker/pull/1946) | Wrong agent config include path in READMEs (`zabbix_agent.d` → `zabbix_agentd.d`) — the documented path was never included by the agents, so user alias configs were silently ignored | ✅ Merged into 7.4 |
| [#1837](https://github.com/zabbix/zabbix-docker/pull/1837) | 10 documentation errors across `server-mysql`, `web-nginx-mysql`, and `agent` image READMEs | ✅ Merged |
| [#1937](https://github.com/zabbix/zabbix-docker/pull/1937) | Analysis of [#1930](https://github.com/zabbix/zabbix-docker/issues/1930) — `snmptraps` volume implicit-null parsing incompatibility with some Compose parsers; maintainer adopted a similar patch | 🔁 Analysis adopted upstream |

### [zabbix/community-templates](https://github.com/zabbix/community-templates) — 2 merged templates (security/audit series)

| PR | Contribution | Status |
|---|---|---|
| [#745](https://github.com/zabbix/community-templates/pull/745) | New Zabbix 7.4 community template — a lightweight Linux security/audit baseline (agent 2): 4 operational signals behind fully macro-driven thresholds (incl. per-filesystem context macros), with audit-oriented tagging (`class=security`) so problems can be filtered and exported as compliance evidence. Designed to layer onto hosts alongside the stock Linux templates, not replace them | ✅ Merged |
| [#748](https://github.com/zabbix/community-templates/pull/748) | New Zabbix 7.4 community template — Linux **access records** (agent active): collects SSH accepted/failed logins and sudo command execution from the auth log via `log[]` items as security-audit evidence, with a macro-driven brute-force trigger and per-distribution log-path/regex macros (RHEL & Debian families). Read-only by design | ✅ Merged |

My troubleshooting workflow mirrors the support cycle: **reproduce → diagnose → resolve → document.**

## 🛠 Projects

- **[MORI-SOC](https://github.com/saranf/mori-soc)** — Zabbix-integrated SOC-lite and audit-evidence workflow (FastAPI · PostgreSQL · Docker Compose). Turns monitoring/security signals from Zabbix, Trivy, FleetDM, Wazuh, and Loki into structured triage records, incidents, and who/when/what audit trails for ISMS-P / ISO 27001 readiness.
- **[Trivy Agent Lab](https://github.com/saranf/trivy_Test)** — lightweight read-only vulnerability-scanner agent built around scan → normalize → push → heartbeat, keeping agents dumb and intelligence central.
- **[AWS Security Audit Tool](https://github.com/saranf/aws_security_helping_script)** — 100% read-only Bash/boto3 auditing of IAM, network, data encryption, and EKS, with auto-generated executive and per-domain reports.

## 📚 Stack

`Zabbix` `SNMP` `Linux` `Docker/Compose` `Python` `Shell` `PostgreSQL/MySQL` `Ansible` `Grafana` `Loki` `AWS` `Azure`

AWS Certified Solutions Architect – Associate · All repositories maintained with bilingual EN/KO documentation.
