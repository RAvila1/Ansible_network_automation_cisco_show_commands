# Beginner Cisco Network Automation with Ansible (IOS-XE + Nexus)

This repository is a beginner-friendly Ansible starter project to run **show commands** on Cisco network devices:
- Cisco IOS-XE routers/switches
- Cisco Nexus (NX-OS) switches

It is designed to be safe for a **public GitHub repository**:
- Real credentials are not stored in source control
- Sensitive vault file is ignored by `.gitignore`
- A `vault.yml.example` template is provided and encrypted locally on each engineer machine

## Project Structure

```text
.
├── ansible.cfg
├── requirements.txt
├── requirements.yml
├── inventory/
│   ├── inventory.yml
│   └── inventory.ini
├── group_vars/
│   ├── iosxe.yml
│   ├── nexus.yml
│   └── all/
│       ├── vault.yml.example
│       └── ssh_legacy.yml.example
├── host_vars/
│   ├── csr1k.yml
│   └── n9k1.yml
├── playbooks/
│   ├── cisco_iosxe_show.yml
│   ├── cisco_nxos_show.yml
│   └── cisco_show_all.yml
├── .vscode/
│   └── settings.json
└── README.md
```

## What This Runs

- `playbooks/cisco_iosxe_show.yml`
  - Runs:
    - `show version`
    - `show ip interface brief`
    - `show inventory`
- `playbooks/cisco_nxos_show.yml`
  - Runs:
    - `show version`
    - `show interface brief`
    - `show inventory`
- `playbooks/cisco_show_all.yml`
  - Runs IOS-XE or NX-OS tasks automatically based on `ansible_network_os`

## Prerequisites

- Linux host (Rocky Linux 9 on AWS EC2 is supported)
- SSH connectivity from EC2 to on-prem network devices
- Python 3.9+
- Ansible 2.9.26 (this repo is currently pinned to that version)

## Rocky 9 (AWS EC2) Quick Setup

1. Update packages:

```bash
sudo dnf -y update
```

2. Install Python tooling:

```bash
sudo dnf -y install python3 python3-pip git
```

3. Install Python requirements (user-level):

```bash
python3 -m pip install --user --upgrade pip
python3 -m pip install --user -r requirements.txt
```

4. Ensure local bin is in PATH:

```bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

5. Verify installation:

```bash
ansible --version
ansible-playbook --version
ansible-vault --version
```

6. Verify you are on Ansible 2.9.26:

```bash
ansible --version
```

You should see `ansible 2.9.26`.

## Clone and Initialize

```bash
git clone <YOUR_GITHUB_REPO_URL>
cd Ansible_network_automation_cisco_show_commands
```

## Inventory Configuration

This repo includes both inventory formats:

- YAML: `inventory/inventory.yml` (default in `ansible.cfg`)
- INI: `inventory/inventory.ini`

Edit either inventory file with your real device details:

- `ansible_host`: management IP/FQDN

Network connection variables are defined in:

- `group_vars/iosxe.yml`
- `group_vars/nexus.yml`

These files include:

- `ansible_network_os`: `ios` or `nxos`
- `ansible_connection`: `network_cli`
- `ansible_become` and `ansible_become_method`

Optional host-specific variables are defined in:

- `host_vars/csr1k.yml`
- `host_vars/n9k1.yml`

Examples are included for one IOS-XE and one Nexus device.

## Secure Credentials with Ansible Vault

This repo includes `group_vars/all/vault.yml.example` with placeholder credential variables:

```yaml
vault_username: "REPLACE_WITH_USERNAME"
vault_password: "REPLACE_WITH_PASSWORD"
vault_enable_password: "REPLACE_IF_NEEDED"
```

### Step 1: Update placeholders

Create `group_vars/all/vault.yml` from the example, then set real values:

```bash
cp group_vars/all/vault.yml.example group_vars/all/vault.yml
```

### Step 2: Encrypt into `vault.yml`

Option A (interactive vault password prompt):

```bash
ansible-vault encrypt group_vars/all/vault.yml
```

Option B (using a vault password file):

```bash
printf '%s' 'StrongVaultPasswordHere' > .vault_pass.txt
chmod 600 .vault_pass.txt
ansible-vault encrypt group_vars/all/vault.yml --vault-password-file .vault_pass.txt
```

This creates `group_vars/all/vault.yml` (encrypted).

Important:
- `group_vars/all/vault.yml` is ignored by git
- `.vault_pass.txt` is ignored by git
- Never commit real credentials

## Legacy SSH Compatibility (Older Ciphers/KEX)

Some older IOS-XE/NX-OS devices only support weaker SSHv2 algorithms (for example `ssh-rsa`, older DH groups, or CBC ciphers).

Important for this repo:
- With Ansible 2.9 + `network_cli`, the transport is Paramiko.
- In this workflow, Paramiko does not provide clean per-host cipher/KEX tuning via inventory vars.

Use this compatibility workflow when you hit SSH negotiation errors:

1. Copy optional legacy SSH vars file:

```bash
cp group_vars/all/ssh_legacy.yml.example group_vars/all/ssh_legacy.yml
```

2. On Rocky 9, temporarily relax crypto policy (system-wide) before tests:

```bash
sudo update-crypto-policies --set LEGACY
```

3. Run your playbook test:

```bash
ansible-playbook playbooks/cisco_show_all.yml --ask-vault-pass
```

4. Restore stronger defaults after testing:

```bash
sudo update-crypto-policies --set DEFAULT
```

Security note:
- `LEGACY` allows weaker cryptography and should be used only when required for old devices.
- Prefer upgrading device SSH configuration (or software) to stronger algorithms when possible.

## Run Playbooks

Interactive vault password prompt:

```bash
ansible-playbook playbooks/cisco_iosxe_show.yml --ask-vault-pass
ansible-playbook playbooks/cisco_nxos_show.yml --ask-vault-pass
ansible-playbook playbooks/cisco_show_all.yml --ask-vault-pass
```

Run with INI inventory instead of YAML:

```bash
ansible-playbook -i inventory/inventory.ini playbooks/cisco_show_all.yml --ask-vault-pass
```

Using password file:

```bash
ansible-playbook playbooks/cisco_show_all.yml --vault-password-file .vault_pass.txt
```

Note: If you use a virtual environment, run commands from that active environment so `ansible` and `ansible-playbook` point to your venv binaries.

When you run `playbooks/cisco_show_all.yml`, per-host output logs are also written to:

- `artifacts/<hostname>_ios_<timestamp>.log`
- `artifacts/<hostname>_nxos_<timestamp>.log`

These logs are local files on the Ansible control node and `artifacts/` is git-ignored.

## VS Code Workspace Setting for Large Output

Yes, VS Code supports per-project settings in a local file:

- `.vscode/settings.json`

This repo includes:

```json
{
  "terminal.integrated.scrollback": 200000
}
```

That increases terminal history so very large playbook output is less likely to be truncated in the VS Code terminal.

## ansible.cfg Quick Tuning Guide

This project includes a commented `ansible.cfg`. Use this map when troubleshooting:

- `inventory = ./inventory/inventory.yml`
  - Symptom: playbook runs against wrong hosts or “No hosts matched”.
  - Fix: confirm the default inventory path, or override with `-i inventory/inventory.ini`.

- `host_key_checking = False`
  - Symptom: first-time SSH host key prompts block automation.
  - Fix: keep `False` for beginner labs.
  - Production guidance: switch to `True` once host keys are managed.

- `retry_files_enabled = False`
  - Symptom: extra `.retry` files appear after failed runs.
  - Fix: keep this `False` to reduce repo clutter.

- `stdout_callback = yaml`
  - Symptom: output is hard to read, especially multi-line show command output.
  - Fix: keep `yaml` for readable structured results.

- `interpreter_python = auto_silent`
  - Symptom: noisy Python interpreter warnings.
  - Fix: keep `auto_silent` unless you need explicit interpreter pinning.

- `timeout = 30`
  - Symptom: SSH connect attempts fail too quickly on slow links.
  - Fix: increase to `45` or `60` for high-latency environments.

- `forks = 10`
  - Symptom: runs are slow on larger inventories.
  - Fix: increase `forks` (for example `20`) if your control node/device infrastructure can handle it.
  - Symptom: control node CPU spikes or many concurrent session failures.
  - Fix: reduce `forks` (for example `5`).

- `[persistent_connection] connect_timeout = 30`
  - Symptom: `network_cli` session establishment times out.
  - Fix: increase to `45` or `60` for slower/older devices.

- `[persistent_connection] command_timeout = 60`
  - Symptom: long `show` commands fail before output returns.
  - Fix: increase to `90` or `120` for very large output commands.

## Public GitHub Safety Checklist

Before pushing:

1. Confirm no real secrets are tracked:

```bash
git status
```

2. Confirm only template credentials exist in repo:

```bash
rg "REPLACE_WITH_|vault_password|vault_username" group_vars/all/vault.yml.example
```

3. Confirm sensitive files are ignored:

```bash
git check-ignore group_vars/all/vault.yml .vault_pass.txt
```

4. Confirm output logs are ignored:

```bash
git check-ignore artifacts/
```

5. Push only non-sensitive files.

## Common Troubleshooting

- `ModuleNotFoundError: No module named 'ansible'`
  - Ansible is not installed in your current Python environment.
- `ERROR! couldn't resolve module/action 'ios_command'` or `nxos_command`
  - You are likely not running in the venv where Ansible 2.9.26 is installed.
  - Check with `which ansible-playbook` and `ansible --version`.
- SSH handshake / key-exchange errors with old devices
  - Temporarily set Rocky 9 crypto policy to `LEGACY` (see Legacy SSH section).
  - Use `group_vars/all/ssh_legacy.yml.example` as the compatibility baseline.
- SSH/authentication failures
  - Validate network reachability from EC2 to device management IPs.
  - Confirm username/password/enable password in your encrypted vault.
- Privilege escalation (`enable`) issues
  - Confirm `vault_enable_password` is correct (or remove if not needed in your environment).

## Next Beginner Improvements

- Add separate group vars per site/environment (dev/lab/prod)
- Save show outputs to timestamped files in `artifacts/`
- Add CI checks (lint + syntax checks)
