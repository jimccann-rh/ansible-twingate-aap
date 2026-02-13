# Twingate Ansible (replaces twingate.ps1)

Ansible playbook and tasks that mirror the PowerShell script: list Twingate groups and create users (with optional group assignment) from a CSV or variable list.

## Requirements

- Ansible 2.10+
- `community.general` collection (for `read_csv` when using a CSV)

Install the collection:

```bash
ansible-galaxy collection install -r requirements.yml
```

## Configuration

- **API key**: Set `TWINGATE_API_KEY` in the environment, or pass `-e twingate_api_key=YOUR_KEY`.
- **Subdomain**: In `vars/defaults.yml`, set `twingate_subdomain` (e.g. `twname` for `twname.twingate.com`).
- **Users source**: Either a CSV file path or a `twingate_users` list (see below).

## Usage

### List groups

```bash
export TWINGATE_API_KEY=your_api_key
ansible-playbook playbook.yml -i inventory.yml --tags list_groups
```

### Create users from CSV

**With header:** CSV must have a column **Email** and optionally **Group** or **GroupName**.

**Headerless (e.g. usernames-devqe.csv):** No header row; column 2 = email, column 6 = group. Set `twingate_csv_headerless: true`. Example line: `kerboid,flast@email.com,DEVQE,First,Last,IBMC-devqe,DPP-00000`.

**Inline CSV line via `-e`:** Pass a single line (or newline-separated lines) with `twingate_csv_line`. Same column layout: Col2=email, Col6=group.

```bash
export TWINGATE_API_KEY=your_api_key
# Single line from CLI (add flast@email.com to group IBMC-devqe)
ansible-playbook playbook.yml -i inventory.yml \
  -e 'twingate_csv_line=kerboid,flast@email.com,DEVQE,First,Last,IBMC-devqe,DPP-00000' \
  --tags create_users
```

```bash
# Headerless CSV file (e.g. add flast@email.com to group IBMC-devqe)
ansible-playbook playbook.yml -i inventory.yml \
  -e "twingate_csv_path={{ playbook_dir }}/usernames-devqe.csv" \
  -e "twingate_csv_headerless=true" \
  --tags create_users
```

```bash
# CSV with Email (and optional Group) header
ansible-playbook playbook.yml -i inventory.yml \
  -e "twingate_csv_path={{ playbook_dir }}/new-users-passwords.csv" \
  --tags create_users
```

### Create users from a variable list

```bash
ansible-playbook playbook.yml -i inventory.yml \
  -e "twingate_users=[{email: 'u1@example.com', group: 'MyGroup'},{email: 'u2@example.com'}]" \
  --tags create_users
```

Or in `group_vars/all.yml` (copy from `group_vars/all.yml.example`):

```yaml
twingate_users:
  - email: user1@example.com
    group: MyGroup
  - email: user2@example.com
```

## Behavior (vs twingate.ps1)

| PS1 | Ansible |
|-----|--------|
| `-ListGroups` | `--tags list_groups` |
| `-CsvPath path` | `-e twingate_csv_path=path` or `twingate_users` list |
| `$env:TWINGATE_API_KEY` | `TWINGATE_API_KEY` or `-e twingate_api_key=...` |
| CSV with "Email" (+ optional Group/GroupName) | Same; or use `twingate_users` |
| Headerless CSV (col2=email, col6=group) | Use CSV with header "Email" (and "Group") or use `twingate_users` |

Headerless CSV from the script is not supported; use a CSV with an `Email` header or define users in `twingate_users`.

## Layout

- `playbook.yml` – entry point (localhost, list_groups / create_users via tags)
- `vars/defaults.yml` – subdomain, GraphQL URL, queries/mutations
- `tasks/list_groups.yml` + `tasks/list_groups_page.yml` – list groups (paginated)
- `tasks/load_users.yml` – load users from CSV or `twingate_users`
- `tasks/build_group_map.yml` – fetch groups and build name → ID map
- `tasks/fetch_all_users.yml` + `tasks/fetch_users_page.yml` – fetch users (for resolving existing by email)
- `tasks/create_users.yml` + `tasks/create_one_user.yml` – create users and add to groups
- `inventory.yml` – localhost
- `group_vars/all.yml.example` – example vars
