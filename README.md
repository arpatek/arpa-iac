# arpa-iac

[![built by arpatek](.assets/badge.svg)](https://arpatek.dev)

Ansible-managed state for the `home.arpa` homelab.

[`home.arpa`](https://codeberg.org/arpatek/home.arpa) documents the lab — what each component
is, why it was built that way, and what will trip you up. **This repo deploys it.** Docs
describe; code enforces. Neither is generated from the other.

---

## Why this exists

`home.arpa` accumulated config copies that were hand-maintained records of what had been
deployed, with nothing connecting them to the hosts. On 2026-09-14 that produced three findings
in a single evening:

| Finding | Nature |
| --- | --- |
| `smb.conf` section dividers were 79 chars on both Pis, 80 in the repo | silent drift |
| `nas-health` ran on edgerunner only — netrunner's RAID1 was unprobed | coverage gap |
| `alloy` and `node_exporter` ran on netrunner only — edgerunner unmonitored | coverage gap |

Nothing was broken. Everything was invisible. Documentation is a claim; this repo makes the
claim testable.

---

## Layout

```
arpa-iac/
├── ansible.cfg              # run from the repo root
├── inventories/
│   ├── homelab.ini          # every live lab host, grouped
│   ├── group_vars/
│   │   ├── all/vars.yml     # plaintext — maps names onto vault_* vars
│   │   └── <group>/vault.yml  # become credential for that group
│   └── host_vars/<host>/    # per-host vault.yml or plaintext overrides
├── roles/<role>/            # tasks, handlers, templates, defaults
└── playbooks/               # per-component plays; site.yml once the baseline roles land
```

Host names match the [`portal-22`](https://codeberg.org/arpatek/portal-22) aliases in
`~/.ssh/config.local`, so SSH supplies the key and Ansible does not duplicate that config.

---

## Usage

```bash
ansible-inventory --graph                    # verify groups resolve
ansible practice -m ping                    # reachability; vault password via the helper
ansible-playbook playbooks/site.yml --check --diff --limit practice
```

`--check --diff` is the drift check: run it against `prod` and it reports what has changed
underneath you without touching anything.

---

## Conventions

- Run from the repo root — `ansible.cfg` is only picked up there.
- FQCN module names (`ansible.builtin.copy`), tags on every task, handlers for restarts.
- **Never add NOPASSWD sudoers rules to make Ansible convenient.** Become passwords live in the
  vault. Every host requires a sudo password, deliberately.
- Practice VMs before production, always. Roles are proven by snapshot revert and re-run, not by
  a clean second run.

## Host notes

- **`glados` / `wopr`** sit on darwin's UTM shared network and are reachable only from darwin.
- **`blackwall`** logs in as `root` and has no `sudo`. `host_vars/blackwall/vars.yml` sets an
  empty become password, because Ansible resolves it for every task and would otherwise fail.
- **`netrunner`** still logs in as the IPA account `arpatek`, from SSSD's cache. The IPA server
  is gone, so moving it to local `sysadmin` is pending a vault entry for that account.

## Playbooks

| Playbook | What it does |
| --- | --- |
| `nas-backup.yml` | Nightly `tank` snapshots: `nasbackup` on netrunner, the pull key and job on edgerunner, `smb.conf` from home.arpa |
| `pve-stor.yml` | `pve` Samba account on edgerunner and `stor` CIFS ISO storage on blackwall; a re-run rotates the password on both |

`nas-backup.yml` reads its files from `~/Git/home.arpa`, so that clone has to be current.
