# Password Rotation Automation — Convergence Architecture

**Author:** Andavarapu Sampat Kalyan
**LLD Version:** v7
**Architecture:** Convergence (forward-only, state-detection based)

---

## Quick Start

```bash
# Single group
ansible-playbook password_rotation.yml --limit Cen_NonProd_OS

# Multiple groups
ansible-playbook password_rotation.yml --limit "Cen_NonProd_OS,Cen_NonProd_DB"

# Human-provided password
ansible-playbook password_rotation.yml --limit Cen_NonProd_OS \
  -e "password_generator_engine=human_provided" \
  -e "new_password_override=MyPass123!"

# Dry run with mock SS provider (no real SS calls)
ansible-playbook password_rotation.yml --limit Cen_NonProd_OS \
  -e "ss_provider=mock"
```

---

## Five Pluggable Layers

| Layer | Config var | Built-in options |
|---|---|---|
| State Store | `state_store.source` + `state_store.mechanism` | ss_current/field, ss_current/history, ss_secondary/secret, vault/kv, redis/kv |
| Password Generator | `password_generator_engine` | random, diceware, human_provided, policy_derived |
| Rotation Strategy | `type` (per user item, mandatory) | os, db, apps, weblogic |
| SS Connector | `ss_provider` | delinea, mock |
| Notification | `notification_strategy` | email, slack, webhook, none |

---

## Two Hard Rules

1. `--limit` must contain only group names. Hostnames are not supported.
2. Group config must use the namespaced pattern: `<GroupName>_config` in `inventory/group_vars/<GroupName>.yml`.

---

## Adding a New Rotation Strategy

1. Create `roles/rotation_strategies/tasks/my_strategy/`
2. Create `vars/main.yml` declaring `strategy_parallel_defaults`
3. Create 6 phase files: `preflight.yml`, `detect_state.yml`, `apply.yml`, `verify_apply.yml`, `post.yml`, `verify_post.yml`
4. Each phase file receives `rotation_context` and `target_host`
5. Each phase must detect its own prior completion from observable host state
6. Create `README.md` declaring required host vars and execution environment dependencies
7. Set `type: my_strategy` on user items in inventory

---

## Execution Environment Dependencies

- `community.general` >= 7.0.0 (for `now()` filter)
- `ansible.posix` >= 1.5.0
- APPS strategy: `pexpect` Python library must be installed in the EE
- DB strategy: `sqlplus` must be available on target hosts
- WebLogic strategy: WLST must be available on target hosts

---

## AWX Setup

**Required credentials:**
- SS machine credential: provides `ss_username`, `ss_password`
- SMTP credential (if `notification_strategy: email`): `smtp_server`, `smtp_port`, `email_sender`

**Job Template settings:**
- Limit: prompt on launch (required — never leave blank)
- Verbosity: 1 (Normal) for production
- Extra vars: leave blank unless using `human_provided` generator

---

## Architecture Reference

See `Password_Rotation_Convergence_LLD_v7.docx` for full design documentation.
