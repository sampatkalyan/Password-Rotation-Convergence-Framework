# AWX / OLAM Setup Guide

## Contents
1. Job Template Settings
2. SS Credentials (three options)
3. AWX API Credentials for Job Lease (two options, optional)
4. Notification Credentials
5. State Store Setup
6. First Run Checklist
7. Common Extra Vars
8. Switching Between Auth Modes
9. Project Directory Structure

---

## 1. Job Template Settings

| Setting | Value | Notes |
|---|---|---|
| Inventory | Your inventory | Must contain target groups |
| Project | This repository | Sync from Git |
| Playbook | `password_rotation.yml` | |
| Limit | **Prompt on launch** | Required — never leave blank |
| Verbosity | 1 (Normal) | Use 2 for debugging |
| Forks | 5 | Match `parallel.fork_count` in group_vars/all.yml |
| Allow Simultaneous | **No** | Prevents same-template parallel runs — your first line of race protection |
| Job Timeout | 7200 | 2 hours — covers longest AutoConfig runs |

---

## 2. SS Credentials (three options)

Pick ONE option. Set `ss_auth_mode` in `group_vars/all.yml` to match.

---

### Option 1 — Pre-issued Token (use now, ss_auth_mode: token)

The simplest option. Generate a token from SS UI and pass it via AWX.
Token is refreshed automatically every 18 minutes using the SS
`/api/v1/api-token/generate-token` endpoint.

**Step 1 — Create custom credential type in AWX:**
Administration > Credential Types > Add

Input configuration:
```yaml
fields:
  - id: ss_token_value
    type: string
    label: Secret Server API Token
    secret: true
required:
  - ss_token_value
```

Injector configuration:
```yaml
extra_vars:
  ss_token_value: '{{ ss_token_value }}'
```

**Step 2 — Create credential:**
Credentials > Add > select your new type
Enter the token value from SS User Preferences > Generate API Token

**Step 3 — Attach to Job Template**

**Step 4 — group_vars/all.yml:**
```yaml
ss_auth_mode: token
```

---

### Option 2 — Username and Password (ss_auth_mode: credential_reauth)

Full re-authentication on each token refresh.
Use when service account is approved.

**Step 1 — Create Machine Credential in AWX:**
Credentials > Add > Machine
- Username: your SS service account username
- Password: your SS service account password

**Step 2 — Attach to Job Template**

**Step 3 — group_vars/all.yml:**
```yaml
ss_auth_mode: credential_reauth
```

---

### Option 3 — Refresh Token (ss_auth_mode: refresh_token)

Cleanest long-term option. Authenticates once with credentials,
then uses the refresh token for all subsequent refreshes.
Requires SS Admin to enable refresh tokens.

**Step 1 — Enable in SS:**
SS Admin > Configuration > General >
Enable Refresh Tokens for Web Services = true

**Step 2 — Same credential setup as Option 2 (Machine Credential)**

**Step 3 — group_vars/all.yml:**
```yaml
ss_auth_mode: refresh_token
```

---

## 3. AWX API Credentials for Job Lease (optional)

The job lease prevents two AWX jobs rotating the same secret simultaneously.
It is **disabled by default** (`ss_job_lease.enabled: false`).

To remove entirely: delete all `job_lease_*.yml` files in
`roles/state_store/providers/*/tasks/`. Everything else works unchanged.

To enable: configure one of the two auth options below, then set
`ss_job_lease.enabled: true` in group_vars/all.yml.

---

### AWX API Option A — Username and Password (recommended)

Gets a short-lived session token at the start of each lease check,
uses it for one API call, immediately revokes it. Cleanest security.

**Step 1 — Create custom credential type:**
Administration > Credential Types > Add

Input configuration:
```yaml
fields:
  - id: awx_username
    type: string
    label: AWX Username
  - id: awx_password
    type: string
    label: AWX Password
    secret: true
required:
  - awx_username
  - awx_password
```

Injector configuration:
```yaml
extra_vars:
  awx_username: '{{ awx_username }}'
  awx_password: '{{ awx_password }}'
```

**Step 2 — Create credential with your AWX service account**

**Step 3 — Attach to Job Template**

**Step 4 — group_vars/all.yml:**
```yaml
ss_job_lease:
  enabled: true
  awx_base_url: "https://your-olam-instance.example.com"
  awx_api_auth_mode: username_password
  stale_threshold_hours: 24
```

---

### AWX API Option B — Personal Access Token

Use a long-lived PAT created in AWX User Preferences.
Simpler setup, but token lives longer than needed.

**Step 1 — Create PAT in AWX:**
User icon (top right) > User Details > Tokens > Add
- Description: password rotation job lease
- Application: (leave blank)
- Scope: Read

**Step 2 — Create custom credential type:**
Administration > Credential Types > Add

Input configuration:
```yaml
fields:
  - id: awx_api_token
    type: string
    label: AWX Personal Access Token
    secret: true
required:
  - awx_api_token
```

Injector configuration:
```yaml
extra_vars:
  awx_api_token: '{{ awx_api_token }}'
```

**Step 3 — Create credential with your PAT value**

**Step 4 — Attach to Job Template**

**Step 5 — group_vars/all.yml:**
```yaml
ss_job_lease:
  enabled: true
  awx_base_url: "https://your-olam-instance.example.com"
  awx_api_auth_mode: token
  stale_threshold_hours: 24
```

---

## 4. Notification Credentials

Only needed if `notification_strategy: email`.

**Create custom credential type:**

Input configuration:
```yaml
fields:
  - id: smtp_server
    type: string
    label: SMTP Server
  - id: smtp_port
    type: integer
    label: SMTP Port
    default: 25
  - id: email_sender
    type: string
    label: From Email Address
required:
  - smtp_server
  - email_sender
```

Injector configuration:
```yaml
extra_vars:
  smtp_server:  '{{ smtp_server }}'
  smtp_port:    '{{ smtp_port }}'
  email_sender: '{{ email_sender }}'
```

For Slack: set `notification_strategy: slack` and add `slack_webhook_url`
to group_vars/all.yml or via a custom credential.

---

## 5. State Store Setup

Default is `mock` — safe for testing, no SS dependency.

**To switch to production (ss_current/field):**

Step 1 — Confirm the staging custom field exists on your SS secrets:
SS UI > Secret > Edit > Add Custom Field
- Field Name: staging_password
- Type: Password (encrypted)
- Required: No

Step 2 — group_vars/all.yml:
```yaml
state_store:
  source:    ss_current
  mechanism: field
  field_name: staging_password
```

**To use SS history API instead (no custom field needed):**

Step 1 — Confirm history is enabled in SS Admin
Step 2 — group_vars/all.yml:
```yaml
state_store:
  source:    ss_current
  mechanism: history
```

---

## 6. First Run Checklist

```
□ Set secret_server_base_url in group_vars/all.yml
□ Set real secret_id values in inventory/group_vars/<group>.yml
□ Create AWX credential for SS auth (Option 1, 2, or 3)
□ Attach credential to Job Template
□ Set Allow Simultaneous = No on Job Template
□ Set Limit = Prompt on Launch on Job Template
□ Test run 1: Limit=Cen_NonProd_OS, extra var ss_provider=mock
  (mock SS and mock state store — no live SS needed)
□ Test run 2: Limit=Cen_NonProd_OS with real SS credentials
  (state_store: mock, ss_provider: delinea)
□ Test run 3: Full production — switch state_store to ss_current/field
```

---

## 7. Common Extra Vars

Pass these in AWX Job Template > Extra Variables or at launch:

```yaml
# Use mock SS provider (no live SS calls)
ss_provider: mock

# Override state store for one run
state_store:
  source: mock
  mechanism: mock

# Human-provided password
password_generator_engine: human_provided
new_password_override: "MySecurePass123!"

# Diceware human-readable password
password_generator_engine: diceware

# Test with specific state store
state_store:
  source: ss_current
  mechanism: field
```

---

## 8. Switching Between Auth Modes

Only one change required — `ss_auth_mode` in group_vars/all.yml.
No other files change. The connector handles all three paths.

```
token            → credential_reauth: change ss_auth_mode, swap credential
credential_reauth → refresh_token:    change ss_auth_mode, enable SS refresh tokens
token            → refresh_token:     change ss_auth_mode, add machine credential, enable SS refresh tokens
```

---

## 9. Project Directory Structure (OLAM)

```
/var/lib/awx/projects/password_rotation/
├── password_rotation.yml
├── ansible.cfg
├── requirements.yml
├── group_vars/
│   └── all.yml
├── inventory/
│   ├── hosts.yml
│   └── group_vars/
│       ├── Cen_NonProd_APP.yml
│       ├── Cen_NonProd_DB.yml
│       ├── Cen_NonProd_OS.yml
│       └── Cen_NonProd_WLS.yml
├── roles/
│   ├── orchestrate/
│   ├── ss_connector/
│   ├── state_store/
│   ├── password_generator/
│   ├── rotation_strategies/
│   ├── notification/
│   └── drift_report/
└── awx/
    ├── README_AWX_SETUP.md   ← this file
    └── awx_credential_types.yml
```
