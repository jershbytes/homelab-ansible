# notify

Sends a single plain-text notification about a completed run to
[ntfy](https://ntfy.sh) and/or Discord. The role renders the message on the
control node and posts it with `ansible.builtin.uri`; it writes nothing to the
remote host. When neither channel is configured the role is a no-op and does
not fail.

## Requirements

None beyond `ansible-core`. The role runs on the control node, so no extra
Python packages are needed on managed hosts.

## Role Variables

| Variable | Default | Description |
| --- | --- | --- |
| `notify_enabled` | `true` | Master switch. When `false`, no message is sent. |
| `notify_title` | `Patching complete on {{ inventory_hostname }}` | Title used for the message heading and the ntfy `Title` header. Newlines are replaced with spaces for the header. |
| `notify_message` | `""` | Optional full override. When non-empty, this text is sent verbatim and the template is not rendered. |
| `notify_ntfy_url` | `https://ntfy.sh` | Base URL of the ntfy server. Trailing slashes are stripped. |
| `notify_ntfy_topic` | `""` | ntfy topic. Empty skips ntfy. |
| `notify_ntfy_priority` | `default` | ntfy `Priority` header (`min`, `low`, `default`, `high`, `urgent`). |
| `notify_ntfy_tags` | `""` | ntfy `Tags` header, comma-separated. |
| `notify_ntfy_token` | `""` | Optional bearer token. When set, an `Authorization: Bearer` header is sent. |
| `notify_discord_webhook_url` | `""` | Discord webhook URL. Empty skips Discord. |
| `notify_username` | `Ansible` | Discord webhook `username` override. |
| `notify_discord_content_limit` | `1900` | Maximum number of characters sent as Discord `content`. |

The template also reads these optional variables:

| Variable | Description |
| --- | --- |
| `update_summary` | Dict with `changed` and `rebooted` keys, set by the `update_linux_packages` and `update_pve_packages` roles. When defined, the message reports whether packages changed and whether the host rebooted. |
| `notify_details` | Extra free-form text appended to the message when defined and non-empty. |

## Message

The same rendered text is sent to both services. The default template contains
the title, host, playbook name, finish timestamp, and (when `update_summary` is
defined) whether packages changed and whether the host rebooted. Set
`notify_message` to replace the whole body, or `notify_details` to append extra
lines.

ntfy receives the full message. Discord enforces a 2000-character limit on
`content`, so the message is hard-truncated to `notify_discord_content_limit`
characters (1900 by default) before it is posted. Keep the default template
output well under that limit, or supply a shorter `notify_message`.

## Example Playbook

Supply secrets from `group_vars`, host vars, or an encrypted vault file. Never
commit webhook URLs or tokens.

```yaml
- name: Patch and notify
  hosts: linux
  become: true
  roles:
    - role: update_linux_packages
    - role: notify
  vars:
    notify_ntfy_topic: homelab-alerts
    notify_ntfy_token: "{{ vault_ntfy_token }}"
    notify_discord_webhook_url: "{{ vault_discord_webhook_url }}"
```

## Standalone Usage

Include the role from any play or task list, for example to announce a backup
job:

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
        notify_message: "Nightly backups completed successfully."
        notify_ntfy_topic: homelab-alerts
```

With no topic and no webhook URL set, the role still renders the message fact
but sends nothing, so it is safe to include in shared playbooks.
