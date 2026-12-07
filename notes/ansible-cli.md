# Ansible CLI for DevOps

Ansible is one binary with a family of subcommands. This is the set I actually type:
inventory, ad-hoc checks, playbook runs that do not surprise anyone, and the vault work
that keeps secrets out of Git.

## Contents

1. Inventory and config, before any task runs
2. Connectivity and facts
3. Ad-hoc commands worth knowing
4. Running a playbook without surprises
5. Vault
6. Galaxy and collections
7. Debugging a playbook
8. Lint, and proving idempotency
9. Recipes and safety

## 1. Inventory and config, before any task runs

```bash
ansible-inventory -i inventory/hosts.ini --list
ansible-inventory -i inventory/hosts.ini --graph
ansible-inventory -i inventory/hosts.ini --host web01
```

`--graph` shows the groups as a tree, which is the fastest way to see why a host is or
is not in `webservers`. `--host` prints that host's merged variables, including the
ones inherited from group_vars.

```bash
ansible-config dump --only-changed
ansible-config view
```

Ansible reads `ANSIBLE_CONFIG`, then `./ansible.cfg`, then `~/.ansible.cfg`, then
`/etc/ansible/ansible.cfg`, and uses the first one it finds. `dump --only-changed` shows
what is actually in effect, which settles most "but I set it in the config" arguments.

## 2. Connectivity and facts

```bash
ansible all -i inventory/hosts.ini -m ping
ansible webservers -i inventory/hosts.ini -m setup -a 'filter=ansible_distribution*'
ansible all -i inventory/hosts.ini -m ping -u deploy -b --become-user=root
```

`ping` here is the Ansible module, not ICMP: it proves SSH, Python and the module path
work. Run it before a playbook, so a failure points at connectivity instead of at the
task that happens to run first.

```bash
ansible web01 -i inventory/hosts.ini -m setup | jq '.ansible_facts.ansible_default_ipv4.address'
```

`setup` collects facts. Piping it through `jq` is the quickest way to see the exact
variable name you need, instead of guessing between `ansible_hostname` and
`ansible_facts.hostname`.

## 3. Ad-hoc commands worth knowing

```bash
ansible webservers -i inventory/hosts.ini -m command -a 'uptime'
ansible webservers -i inventory/hosts.ini -m shell -a 'df -h / | tail -1'
ansible webservers -i inventory/hosts.ini -m service -a 'name=nginx state=restarted'
ansible webservers -i inventory/hosts.ini -m copy -a 'src=./nginx.conf dest=/etc/nginx/nginx.conf'
```

`command` does not go through a shell, so pipes and redirects need `shell`. That is a
feature: `command` is safer and idempotency-friendly, `shell` is for the cases where you
genuinely need a shell, and it is worth noticing when you reach for it.

```bash
ansible all -i inventory/hosts.ini -m reboot -a 'reboot_timeout=600'
ansible all -i inventory/hosts.ini -m setup -a 'filter=ansible_uptime_seconds'
```

`reboot` waits for the host to come back before returning, which is why it beats a
`shell: reboot` that hangs the connection. Check uptime afterwards to confirm it
actually restarted.

## 4. Running a playbook without surprises

```bash
ansible-playbook -i inventory/hosts.ini site.yml --syntax-check
ansible-playbook -i inventory/hosts.ini site.yml --list-tasks
ansible-playbook -i inventory/hosts.ini site.yml --check --diff
```

`syntax-check` parses the playbook and its includes without connecting to anything.
`--list-tasks` shows what would run, in order. `--check --diff` is the dry run: it shows
what would change, and `--diff` is what makes the change readable instead of a wall of
`ok` and `changed`.

```bash
ansible-playbook -i inventory/hosts.ini site.yml --limit webservers
ansible-playbook -i inventory/hosts.ini site.yml --limit @site.retry
ansible-playbook -i inventory/hosts.ini site.yml --tags config,deploy
ansible-playbook -i inventory/hosts.ini site.yml --start-at-task="Reload nginx" --step
```

`--limit` is the flag that keeps a typo from touching production. `@site.retry` re-runs
only the hosts that failed last time, which is how a retry stays small. `--step` asks
before every task, and `--start-at-task` resumes from a named task during a debugging
session, not in a pipeline.

## 5. Vault

```bash
ansible-vault create group_vars/prod/vault.yml
ansible-vault edit group_vars/prod/vault.yml
ansible-vault view group_vars/prod/vault.yml
ansible-vault rekey group_vars/prod/vault.yml
```

`view` decrypts to the terminal without writing a plaintext copy, which is the safe way
to check a secret on a shared box. `rekey` rotates the password without re-encrypting by
hand.

```bash
ansible-playbook -i inventory/hosts.ini site.yml --ask-vault-pass
ansible-playbook -i inventory/hosts.ini site.yml --vault-password-file ~/.ansible/vault-pass
ansible-playbook -i inventory/hosts.ini site.yml --vault-id prod@prompt --vault-id dev@prompt
```

`--vault-id` lets prod and dev use different passwords in the same run, which is what
you want once a laptop password is not allowed near production. The password file must
be outside the repository and readable only by you; a vault password committed next to
the vault is just base64 with extra steps.

## 6. Galaxy and collections

```bash
ansible-galaxy install -r requirements.yml
ansible-galaxy collection install community.general ansible.posix
ansible-galaxy collection list
ansible-galaxy init roles/nginx
```

```yaml
roles:
  - name: geerlingguy.docker
    version: 7.4.1
collections:
  - name: community.general
    version: ">=8.0.0"
```

Pin every version. An unpinned role means today's playbook and next month's playbook are
different software, and the difference shows up during an incident. Modules like
`ufw`, `timezone` and `docker_container` live in collections now, not in the core
install.

## 7. Debugging a playbook

```bash
ansible-playbook -i inventory/hosts.ini site.yml -vvv
ansible web01 -i inventory/hosts.ini -m debug -a 'var=hostvars[inventory_hostname]'
ansible localhost -m debug -a "msg={{ ansible_facts['default_ipv4']['address'] }}"
ansible-doc apt | head -40
```

`-vvv` prints the SSH command and the module arguments that were actually sent, which is
where a quoting problem becomes obvious. `debug` with `var=` dumps a whole structure
without writing a temporary task. `ansible-doc` is version-correct: it documents the
modules installed here, not the ones in a blog post.

## 8. Lint, and proving idempotency

```bash
ansible-lint site.yml
ansible-playbook -i inventory/hosts.ini site.yml --check --diff
```

`ansible-lint` catches the things that work once and hurt later: shell where a module
exists, missing `changed_when`, tasks with no `name`. `--check --diff` is the dry run
that shows the change rather than just the word `changed`.

The real idempotency test is running the same playbook twice against the same host: the
second run should report `changed=0`. When it does not, the task needs `state:` instead
of a command, a `creates:` guard, or an explicit `changed_when:`.

```bash
molecule test          # for a role, not a whole playbook
```

## 9. Recipes and safety

```yaml
- hosts: webservers
  serial: 1
  max_fail_percentage: 0
  tasks:
    - name: Reload nginx
      ansible.builtin.service:
        name: nginx
        state: reloaded
```

`serial: 1` restarts one host at a time and `max_fail_percentage: 0` stops the whole
rollout the moment one host fails. Together they are the difference between a deploy and
an outage that reaches every node.

Habits that keep the CLI boring:

- `--limit` on anything that touches production, every time. A typo in a host pattern is
  the most expensive typo in this file.
- `--check --diff` first, then the real run, from the same commit.
- `--syntax-check` and `ansible-lint` in CI, so a broken playbook never reaches a host.
- `export ANSIBLE_STDOUT_CALLBACK=yaml` for output a human can read, and `-f` to control
  parallelism instead of hoping.
- Do not turn off host key checking globally to make one host work: fix the key, or set
  it for that host only.
- The playbook is the artifact and Git is the record. An ad-hoc `ansible -m shell` that
  fixes something is a note to write down, not a change to leave behind.
