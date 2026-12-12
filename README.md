# jershbytes.homelab

Ansible collection with roles for homelab provisioning and post-provision
hardening. It currently provides package updates for Proxmox VE hosts and
multi-channel notifications for completed runs.

## Requirements

- `ansible-core >= 2.15.0`
- The roles use only `ansible.builtin` modules, so no extra collections or
  Python packages are needed on managed hosts.

## Installation

Install from Galaxy:

```bash
ansible-galaxy collection install jershbytes.homelab
```

Or clone the repository and point `ANSIBLE_ROLES_PATH` at its `roles` directory:

```bash
git clone https://github.com/jershbytes/homelab-ansible.git
export ANSIBLE_ROLES_PATH="$PWD/homelab-ansible/roles"
```

## Roles

| Role | Description |
| --- | --- |
| [`update_pve_packages`](roles/update_pve_packages) | Upgrades apt packages on Proxmox VE hosts, reboots when required, and records an `update_summary` fact. |
| [`notify`](roles/notify) | Sends a plain-text notification to ntfy and a rich embed to Discord. |

### update_pve_packages

Runs `apt update`, performs a `dist` upgrade, checks for
`/var/run/reboot-required`, reboots the host when the file exists, and sets
`update_summary` with `changed` and `rebooted` booleans. The role has no
variables. Pair it with `notify` to report the result.

```yaml
- name: Patch Proxmox VE hosts
  hosts: pve
  become: true
  roles:
    - role: update_pve_packages
    - role: notify
  vars:
    notify_ntfy_topic: homelab-alerts
    notify_discord_webhook_url: "{{ vault_discord_webhook_url }}"
```

### notify

Renders the message on the control node and posts it with
`ansible.builtin.uri`; it writes nothing to the remote host. ntfy receives
plain text, Discord receives an embed with severity, update summary, and a
timestamp. Either channel is skipped when its URL or topic is empty, and the
role is a no-op when neither is configured.

See [`roles/notify/README.md`](roles/notify/README.md) for the full variable
reference.

```yaml
- name: Announce backup completion
  hosts: localhost
  gather_facts: true
  tasks:
    - name: Send notification
      ansible.builtin.include_role:
        name: notify
      vars:
        notify_title: "Backup finished"
        notify_severity: success
        notify_fields:
          Type: backup
          Job ID: "42"
        notify_ntfy_topic: homelab-alerts
```

## License

MIT. See [LICENSE](LICENSE).
