# Sarang Back (백사랑)

**Infrastructure · Observability · Security Evidence.** I find, reproduce and fix bugs in the official Zabbix container images, and build **MORI-SOC**, an open-source audit-evidence platform on top of the monitoring stack.
Previously operated a Zabbix environment monitoring **20,000+ hosts** within KT Cloud infrastructure in Korea (on-site contract).

**11 merged contributions to official Zabbix repositories, plus 4 fixes adopted upstream by the maintainers.**

Seoul, KR · qorwlsdk1995@naver.com

---

## Upstream contributions: Zabbix

Each issue was reproduced against the published images before a fix was proposed, and verified again with the fix applied.

### Selected fixes (zabbix/zabbix-docker)

| PR | Problem and cause | Status |
|---|---|---|
| [#1966](https://github.com/zabbix/zabbix-docker/pull/1966) | Containers failed to start on upgrade to 7.2+ when TLS files were given by name, the documented form; 6.0/7.0 worked. Traced to a template-migration commit that left the path resolution unreachable. Frontend TLS was silently disabled by the same cause | Adopted upstream ([`fd8e24e4`](https://github.com/zabbix/zabbix-docker/commit/fd8e24e4)), shipped in 7.4.15 |
| [#2009](https://github.com/zabbix/zabbix-docker/pull/2009) | Server and proxy failed to start when HashiCorp Vault was used without `ZBX_VAULTDBPATH` and the token was given as `VAULT_TOKEN_FILE`. Verified with 50+ cases across four images, including regressions in my own first draft | Adopted upstream ([`f84377045`](https://github.com/zabbix/zabbix-docker/commit/f84377045)) |
| [#1974](https://github.com/zabbix/zabbix-docker/pull/1974) | Apache web images exited at startup under an arbitrary UID (OpenShift-style `--user <uid>`): `id -un` failed under `set -e`. A case the maintainer's own fix for agent/server/proxy had missed. Verified on 4 base OSes and both DB variants | Merged |
| [#1942](https://github.com/zabbix/zabbix-docker/pull/1942) | `ZBX_ALLOW_HTTP_AUTH` was silently ignored after a frontend-config redesign, so HTTP authentication could not be turned off. Also flagged the related regression [#1940](https://github.com/zabbix/zabbix-docker/issues/1940) | Merged |
| [#1997](https://github.com/zabbix/zabbix-docker/pull/1997) | Comma-separated `AllowKey` / `DenyKey` values were written to the agent config in reverse order. Rules apply in order, so a different rule could match first | Adopted upstream ([`4b5f1a00e`](https://github.com/zabbix/zabbix-docker/commit/4b5f1a00e)) |

<details>
<summary><b>All zabbix/zabbix-docker contributions: 9 merged, 4 adopted upstream</b></summary>

**Merged**

| PR | What it fixes |
|---|---|
| [#1974](https://github.com/zabbix/zabbix-docker/pull/1974) | Apache web images exiting at startup under an arbitrary UID |
| [#1961](https://github.com/zabbix/zabbix-docker/pull/1961) | The Zabbix server's `snmptraps` volume was mounted read-write in Compose because of a malformed mode flag |
| [#1942](https://github.com/zabbix/zabbix-docker/pull/1942) | `ZBX_ALLOW_HTTP_AUTH` ignored after a frontend-config redesign |
| [#1951](https://github.com/zabbix/zabbix-docker/pull/1951) | User parameter scripts never loaded on the Windows agent: `UserParameterDir` missing from the config template |
| [#1946](https://github.com/zabbix/zabbix-docker/pull/1946) | Wrong agent include path in READMEs (`zabbix_agent.d` → `zabbix_agentd.d`), so documented alias configs were never loaded |
| [#1945](https://github.com/zabbix/zabbix-docker/pull/1945) | Obsolete `ZBX_JAVAGATEWAY_ENABLE` removed from READMEs, env files and `kubernetes.yaml`; following the docs produced a silent no-op setup |
| [#1958](https://github.com/zabbix/zabbix-docker/pull/1958) | Documented `ZBX_TIMEOUT` default for server/proxy corrected (4 → 3), following my root-cause analysis in [#1948](https://github.com/zabbix/zabbix-docker/issues/1948) |
| [#1954](https://github.com/zabbix/zabbix-docker/pull/1954) | `ZBX_LISTEN_IP` / `ZBX_LISTEN_PORT` documented for the Java Gateway |
| [#1837](https://github.com/zabbix/zabbix-docker/pull/1837) | 10 documentation errors across three image READMEs |

**Adopted upstream** (the maintainer applied the fix in his own commit)

| PR | What it fixes |
|---|---|
| [#2009](https://github.com/zabbix/zabbix-docker/pull/2009) | Server/proxy startup failure with `VAULT_TOKEN_FILE` when DB credentials are not stored in Vault |
| [#1997](https://github.com/zabbix/zabbix-docker/pull/1997) | `AllowKey` / `DenyKey` values written in reverse order |
| [#1966](https://github.com/zabbix/zabbix-docker/pull/1966) | Startup failure on upgrade when TLS files are given by name; shipped in 7.4.15 |
| [#1937](https://github.com/zabbix/zabbix-docker/pull/1937) | Analysis of [#1930](https://github.com/zabbix/zabbix-docker/issues/1930): `snmptraps` volume definition rejected by some Compose parsers |

</details>

### Templates (zabbix/community-templates): 2 merged

- [#745](https://github.com/zabbix/community-templates/pull/745) **Linux security/audit baseline** (agent 2): 4 operational signals behind macro-driven thresholds, tagged `class=security` for compliance-evidence workflows.
- [#748](https://github.com/zabbix/community-templates/pull/748) **Linux access records** (agent active): SSH logins and sudo commands from the auth log as audit evidence, with a macro-driven brute-force trigger. Read-only by design.

My troubleshooting workflow mirrors the support cycle: **reproduce → diagnose → resolve → document.**

## MORI-SOC: audit evidence from the monitoring stack

**[github.com/saranf/mori-soc](https://github.com/saranf/mori-soc)** · Apache-2.0 · sole designer & developer

Sits **read-only on top of Zabbix · FleetDM · Wazuh · Trivy · Loki** and turns operational signals into **ISO 27001 / ISMS-P audit evidence**: alert triage, per-CVE risk decisions and exceptions, incidents, and a control catalog, with every change recorded as *who · when · what*.

> **Core idea:** operational signal → human decision → control evidence.

- Zabbix integration tested end to end against a real API (problem → triage → incident → evidence); Fleet asset path verified against a live osquery environment
- CI runs the E2E suite against real PostgreSQL, plus Trivy image scanning and pip-audit
- LLM-assisted features (regulation-text structuring, personal-data flow mapping) produce candidates for human review, never decisions
- Bilingual KO/EN UI, one-command demo. ["Honest by design"](https://github.com/saranf/mori-soc#readme): every integration claim in the README states how it was tested

## Other projects

- **[Trivy Agent Lab](https://github.com/saranf/trivy_Test)**: read-only vulnerability-scanner agent built around scan → normalize → push → heartbeat, keeping agents simple and logic central.
- **[AWS Security Audit Tool](https://github.com/saranf/aws_security_helping_script)**: read-only Bash/boto3 audit of IAM, network, encryption and EKS, with executive and per-domain reports.

## Stack

`Zabbix` `Linux` `SNMP` `Docker/Compose` `Python` `FastAPI` `PostgreSQL/MySQL` `Shell` `Ansible` `Grafana` `Loki` `LLM APIs (Claude)` `AWS` `Azure`

AWS Certified Solutions Architect – Associate · Repositories documented in EN/KO.
