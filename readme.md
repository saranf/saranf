# Sarang Back (백사랑)

**Infrastructure · Observability · Security Evidence.** I build **MORI-SOC**, an open-source audit-evidence platform, and contribute the fixes I find along the way upstream to the **official Zabbix repositories** (10 merged).
Previously operated a Zabbix environment monitoring **20,000+ hosts** within KT Cloud infrastructure in Korea (on-site contract).

Seoul, KR · qorwlsdk1995@naver.com

---

## MORI-SOC: audit-evidence layer on top of your monitoring stack

**[github.com/saranf/mori-soc](https://github.com/saranf/mori-soc)** · Apache-2.0 · sole designer & developer

A self-hosted platform that sits **read-only on top of Zabbix · FleetDM · Wazuh · Trivy · Loki** and turns operational signals into **ISO 27001 / ISMS-P audit evidence**: alert triage, per-CVE risk decisions and exceptions, incidents, and a control catalog, with every change recorded as *who · when · what*.

> **Core idea:** operational signal → human decision → control evidence.

**Verified, not claimed:**
- Zabbix integration tested **end-to-end against a real API** (problem → collect → triage → incident → evidence); Fleet asset path verified against a live osquery environment
- PostgreSQL-backed persistence; **CI runs the E2E suite against real PostgreSQL**, plus Trivy image scanning and pip-audit
- **GitHub-OIDC-verified** code-review evidence pipeline; LLM-assisted features (regulation-text structuring, personal-data flow mapping) designed as *candidates requiring human review*, never auto-decisions
- Bilingual KO/EN UI · one-command demo · ["Honest by design"](https://github.com/saranf/mori-soc#readme): every integration claim in the README is labeled by how it was actually tested

## Upstream contributions: Zabbix ecosystem

**10 merged contributions across two official repositories, plus 2 adopted upstream by the maintainers** (one deployment analysis, one regression fix shipped in 7.4.15). Most were found while building and running MORI against real environments.

<details>
<summary><b>zabbix/zabbix-docker: 8 merged PRs, 2 adopted upstream</b> (click to expand)</summary>

| PR | What it fixes | Status |
|---|---|---|
| [#1966](https://github.com/zabbix/zabbix-docker/pull/1966) | Regression: bare TLS file names (`ZBX_TLSCAFILE=ca.crt`, the documented form) were resolved against the working directory instead of the `/var/lib/zabbix/enc` volume. 7.2+ daemons failed to start on upgrade while 6.0/7.0 worked, and frontend TLS was silently disabled. Root cause traced to a template-migration commit; the maintainer confirmed the fix and applied it directly ([`fd8e24e4`](https://github.com/zabbix/zabbix-docker/commit/fd8e24e4)) | Adopted upstream, shipped in 7.4.15 |
| [#1961](https://github.com/zabbix/zabbix-docker/pull/1961) | Fixed the read-only `snmptraps` volume mount for the Zabbix server in the Compose definitions | Merged |
| [#1958](https://github.com/zabbix/zabbix-docker/pull/1958) | Corrected the documented `ZBX_TIMEOUT` default for server/proxy (4 → 3) to match the effective default. Resolution of my root-cause analysis in [#1948](https://github.com/zabbix/zabbix-docker/issues/1948), which traced how an upstream config override was lost in template substitution | Merged |
| [#1954](https://github.com/zabbix/zabbix-docker/pull/1954) | Documented `ZBX_LISTEN_IP` / `ZBX_LISTEN_PORT` for the Java Gateway. Both are supported by the entrypoint and shipped in the env example, but were undiscoverable from the README | Merged |
| [#1951](https://github.com/zabbix/zabbix-docker/pull/1951) | Windows agent config template was missing the active `UserParameterDir` line. The Dockerfile created `C:\zabbix\user_scripts`, but scripts placed there were silently never loaded; added the line to match the other three agent templates | Merged into 7.4 |
| [#1946](https://github.com/zabbix/zabbix-docker/pull/1946) | Wrong agent config include path in READMEs (`zabbix_agent.d` → `zabbix_agentd.d`). The documented path was never included by the agents, so user alias configs were silently ignored | Merged into 7.4 |
| [#1945](https://github.com/zabbix/zabbix-docker/pull/1945) | Obsolete `ZBX_JAVAGATEWAY_ENABLE` references that led users following the docs into a silent no-op Java Gateway setup; removed across READMEs, env files, and `kubernetes.yaml` | Merged into 7.4 |
| [#1942](https://github.com/zabbix/zabbix-docker/pull/1942) | `ZBX_ALLOW_HTTP_AUTH` authentication regression, traced to a frontend-config redesign commit that silently fell back to defaults. Restored the documented variable and flagged the related regression [#1940](https://github.com/zabbix/zabbix-docker/issues/1940) | Merged into 7.4 |
| [#1837](https://github.com/zabbix/zabbix-docker/pull/1837) | 10 documentation errors across `server-mysql`, `web-nginx-mysql`, and `agent` image READMEs | Merged |
| [#1937](https://github.com/zabbix/zabbix-docker/pull/1937) | Analysis of [#1930](https://github.com/zabbix/zabbix-docker/issues/1930): `snmptraps` volume implicit-null parsing incompatibility with some Compose parsers; the maintainer adopted a similar patch | Analysis adopted upstream |

</details>

<details>
<summary><b>zabbix/community-templates: 2 merged templates (Linux security/audit series)</b> (click to expand)</summary>

| PR | Contribution | Status |
|---|---|---|
| [#745](https://github.com/zabbix/community-templates/pull/745) | Lightweight Linux security/audit **baseline** template (agent 2): 4 operational signals behind fully macro-driven thresholds (incl. per-filesystem context macros), with audit-oriented tagging (`class=security`) for compliance-evidence workflows. Layers alongside the stock Linux templates | Merged |
| [#748](https://github.com/zabbix/community-templates/pull/748) | Linux **access records** template (agent active): SSH accepted/failed logins and sudo command execution from the auth log via `log[]` items as security-audit evidence, with a macro-driven brute-force trigger and per-distribution log-path/regex macros. Read-only by design | Merged |

</details>

My troubleshooting workflow mirrors the support cycle: **reproduce → diagnose → resolve → document.**

## Other projects

- **[Trivy Agent Lab](https://github.com/saranf/trivy_Test)**: lightweight read-only vulnerability-scanner agent built around scan → normalize → push → heartbeat, keeping agents dumb and intelligence central.
- **[AWS Security Audit Tool](https://github.com/saranf/aws_security_helping_script)**: 100% read-only Bash/boto3 auditing of IAM, network, data encryption, and EKS, with auto-generated executive and per-domain reports.

## Stack

`Zabbix` `Linux` `SNMP` `Docker/Compose` `Python` `FastAPI` `PostgreSQL/MySQL` `Shell` `Ansible` `Grafana` `Loki` `LLM APIs (Claude)` `AWS` `Azure`

AWS Certified Solutions Architect – Associate · All repositories maintained with bilingual EN/KO documentation.
