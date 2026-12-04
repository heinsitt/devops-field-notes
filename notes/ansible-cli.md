# Ansible CLI for DevOps

Ansible is one binary with a family of subcommands. This is the set I actually type:
inventory, ad-hoc checks, playbook runs that do not surprise anyone, and the vault work
that keeps secrets out of Git.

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
