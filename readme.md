# Sarang Back (백사랑)

**Zabbix · Linux · Observability** — I operate large-scale monitoring environments and contribute the fixes back upstream.
Most recently: operated a Zabbix environment monitoring **20,000+ hosts** within KT Cloud's infrastructure (on-site contract), Korea.

📍 Seoul, KR · 📫 qorwlsdk1995@naver.com

---

## 🔧 Merged contributions — [zabbix/zabbix-docker](https://github.com/zabbix/zabbix-docker) (official, ★2.8k)

| PR | What it fixes | Status |
|---|---|---|
| [#1942](https://github.com/zabbix/zabbix-docker/pull/1942) | `ZBX_ALLOW_HTTP_AUTH` authentication regression — traced to a frontend-config redesign commit that silently fell back to defaults; restored the documented variable and flagged the related regression [#1940](https://github.com/zabbix/zabbix-docker/issues/1940) | ✅ Merged into 7.4 |
| [#1945](https://github.com/zabbix/zabbix-docker/pull/1945) | Obsolete `ZBX_JAVAGATEWAY_ENABLE` references that led users following the docs into a silent no-op Java Gateway setup — removed across READMEs, env files, and `kubernetes.yaml` | ✅ Merged into 7.4 |
| [#1837](https://github.com/zabbix/zabbix-docker/pull/1837) | 10 documentation errors across `server-mysql`, `web-nginx-mysql`, and `agent` image READMEs | ✅ Merged |
| [#1937](https://github.com/zabbix/zabbix-docker/pull/1937) | Analysis of [#1930](https://github.com/zabbix/zabbix-docker/issues/1930) — `snmptraps` volume implicit-null parsing incompatibility with some compose parsers; maintainer adopted a similar patch | 🔁 Fixed upstream |

My workflow is the support cycle itself: **reproduce → diagnose → resolve → document.**

## 🛠 Projects

- **[MORI-SOC](https://github.com/saranf/mori-soc)** — audit-ready SOC-lite platform (FastAPI · PostgreSQL · Docker Compose) integrating Zabbix, Trivy, FleetDM, Wazuh, Loki, and Grafana. Automatically accumulates who/when/what audit trails for ISMS-P / ISO 27001 readiness.
- **[Trivy Agent Lab](https://github.com/saranf/trivy_Test)** — lightweight read-only vulnerability-scanner agent (scan → normalize → push → heartbeat), designed to keep agents dumb and intelligence central.
- **[AWS Security Audit Tool](https://github.com/saranf/aws_security_helping_script)** — 100% read-only Bash/boto3 auditing of IAM, network, data encryption, and EKS, with auto-generated executive and per-domain reports.

## 📚 Stack

`Zabbix` `SNMP` `Linux` `Docker/Compose` `Python` `Shell` `PostgreSQL/MySQL` `Ansible` `Grafana` `Loki` `AWS` `Azure`

AWS Certified Solutions Architect – Associate · All repositories maintained with bilingual EN/KO documentation.
