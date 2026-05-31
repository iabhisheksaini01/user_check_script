# User Check Ansible Role

Enterprise-grade, fully dynamic Ansible role to verify user existence on Linux hosts.

---

## Project Structure

```
user_check_script/
├── ansible.cfg
├── site.yml
├── inventory/
│   └── hosts.yml
└── roles/
    └── user_check/
        ├── meta/main.yml
        ├── defaults/main.yml
        └── tasks/main.yml
```

---

## Usage

### 1. Run with users defined in inventory (`hosts.yml`)
```bash
ansible-playbook site.yml
```

### 2. Pass users dynamically at runtime (override inventory)
```bash
ansible-playbook site.yml -e '{"users_to_check": ["alice", "bob", "root"]}'
```

### 3. Run on a specific host only
```bash
ansible-playbook site.yml --limit server1
```

### 4. Fail the play if any user is missing
```bash
ansible-playbook site.yml -e 'fail_on_missing=true'
```

### 5. Check only a specific user quickly
```bash
ansible-playbook site.yml -e '{"users_to_check": ["deploy"]}' --limit server2
```

---

## Variables

| Variable             | Default  | Description                                    |
|----------------------|----------|------------------------------------------------|
| `users_to_check`     | `[]`     | List of usernames to verify (required)         |
| `fail_on_missing`    | `false`  | Fail play if any user does not exist           |
| `report_output_path` | `/tmp/…` | Path to save JSON report on controller         |

---

## Output per user

```
[server1] user='alice' | exists=True  | uid=1001 | home=/home/alice | shell=/bin/bash
[server1] user='ghost' | exists=False | uid=N/A  | home=N/A         | shell=N/A
```

---

## FQCN Modules Used

| Module                    | Purpose                      |
|---------------------------|------------------------------|
| `ansible.builtin.assert`  | Input validation             |
| `ansible.builtin.getent`  | Query `/etc/passwd` per user |
| `ansible.builtin.set_fact`| Build result structure       |
| `ansible.builtin.debug`   | Display results              |
| `ansible.builtin.fail`    | Conditional failure          |
