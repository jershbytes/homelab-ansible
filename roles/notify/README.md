# notify

Sends a notification about a completed run to [ntfy](https://ntfy.sh) and/or
Discord. The role renders the payloads on the control node and posts them with
`ansible.builtin.uri`; it writes nothing to the remote host. ntfy receives plain
text, Discord receives a rich embed. When neither channel is configured the
role is a no-op and does not fail.

## Requirements

None beyond `ansible-core`. The role runs on the control node, so no extra
Python packages are needed on managed hosts.

## Role Variables

| Variable | Default | Description |
| --- | --- | --- |
| `notify_enabled` | `true` | Master switch. When `false`, no message is sent. |
| `notify_title` | `Patching complete on {{ inventory_hostname }}` | Title used for the ntfy message heading and the Discord embed title. Newlines are replaced with spaces for the ntfy `Title` header. |
| `notify_message` | `""` | Optional full override for the ntfy message. When non-empty, this text is sent verbatim and `ntfy.j2` is not rendered. It does not affect the Discord embed. |
| `notify_severity` | `info` | Severity shown in the Discord embed and used to pick its color (`info`, `success`, `warning`, `error`). |
| `notify_fields` | `{}` | Extra Discord embed fields as a dict of display name to value, e.g. `{Type: backup, Job ID: "42"}`. Rendered inline before the timestamp. |
| `notify_timestamp` | `""` | Unix epoch used for the Discord `<t:…>` timestamp. Empty uses `ansible_date_time.epoch`, falling back to the current time. |
| `notify_ntfy_url` | `https://ntfy.sh` | Base URL of the ntfy server. Trailing slashes are stripped. |
| `notify_ntfy_topic` | `""` | ntfy topic. Empty skips ntfy. |
| `notify_ntfy_priority` | `default` | ntfy `Priority` header (`min`, `low`, `default`, `high`, `urgent`). |
| `notify_ntfy_tags` | `""` | ntfy `Tags` header, comma-separated. |
| `notify_ntfy_token` | `""` | Optional bearer token. When set, an `Authorization: Bearer` header is sent. |
| `notify_discord_webhook_url` | `""` | Discord webhook URL. Empty skips Discord. |
| `notify_username` | `Ansible` | Discord webhook `username` override. |
| `notify_discord_avatar_url` | `""` | Optional Discord webhook `avatar_url`. Omitted when empty. |
| `notify_discord_color` | `""` | Embed color as an integer. Empty derives the color from `notify_severity`. |
| `notify_discord_colors` | see `defaults/main.yml` | Mapping of severity to embed color integer. |
| `notify_discord_content` | `""` | Optional plain-text `content` sent alongside the embed. |
| `notify_discord_content_limit` | `1900` | Maximum number of characters sent as Discord `content`. |
| `notify_discord_description` | `{{ notify_details \| default('') }}` | Discord embed description. Defaults to `notify_details` when that is set. |

The templates also read these optional variables:

| Variable | Description |
| --- | --- |
| `update_summary` | Dict with `changed` and `rebooted` keys, set by the `update_pve_packages` role. When defined, both messages report whether packages changed and whether the host rebooted. |
| `notify_details` | Extra free-form text appended to the ntfy message and used as the Discord embed description when `notify_discord_description` is not set. |

## Message

Two templates are rendered:

- `templates/ntfy.j2` produces the plain-text ntfy body: title, host, playbook
  name, finish timestamp, and (when `update_summary` is defined) whether
  packages changed and whether the host rebooted. `notify_details` is appended
  when set. Set `notify_message` to replace the whole body.
- `templates/discord.j2` produces the Discord webhook JSON payload: an embed
  with the title, a severity field, any `notify_fields` entries, the update
  summary, and a `<t:…>` timestamp, with the hostname as the embed author.

ntfy receives the full plain-text message. Discord `content` is optional and
hard-truncated to `notify_discord_content_limit` characters (1900 by default)
because Discord enforces a 2000-character limit.

## Example Playbook

Supply secrets from `group_vars`, host vars, or an encrypted vault file. Never
commit webhook URLs or tokens.

```yaml
- name: Patch and notify
  hosts: pve
  become: true
  roles:
    - role: update_pve_packages
    - role: notify
  vars:
    notify_ntfy_topic: homelab-alerts
    notify_ntfy_token: "{{ vault_ntfy_token }}"
    notify_discord_webhook_url: "{{ vault_discord_webhook_url }}"
    notify_severity: success
    notify_fields:
      Type: patching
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
        notify_severity: success
        notify_fields:
          Type: backup
          Job ID: "42"
        notify_ntfy_topic: homelab-alerts
```

With no topic and no webhook URL set, the role still renders the message fact
but sends nothing, so it is safe to include in shared playbooks.
