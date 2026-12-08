---
title: "Ansible handlers that actually fire when you need them"
tags: Automation
---

A playbook pushes a new nginx config, the task reports `changed`, and then a later task in the same play fails on an unrelated host check. The run aborts. Next run, the config task reports `ok` because the file is already in place, so the `reload nginx` handler never gets notified. The server keeps serving the old config until someone restarts it by hand weeks later and gets a surprise.

That is the most common handler failure I see in infra repos, and it has nothing to do with syntax. It comes from how handlers are queued and when they run.

## How handlers really work

A handler is a task that only runs when another task notifies it and that task reports `changed`. Three details matter in practice:

1. Handlers run at the end of each play section (`pre_tasks`, `roles`/`tasks`, `post_tasks`), not right after the notifying task.
2. A handler notified several times runs once.
3. If the play fails for a host before the flush point, queued handlers for that host are dropped by default.

Point 3 is the one from the opening example. The change landed on disk, the notification was lost, and idempotence then hides the problem forever.

## Fix one: force handlers on failure

Ansible has a setting for exactly this. Either on the play:

```yaml
- hosts: web
  force_handlers: true
  tasks:
    - name: Deploy nginx config
      ansible.builtin.template:
        src: nginx.conf.j2
        dest: /etc/nginx/nginx.conf
        validate: nginx -t -c %s
      notify: Reload nginx

  handlers:
    - name: Reload nginx
      ansible.builtin.service:
        name: nginx
        state: reloaded
```

or globally in `ansible.cfg`:

```ini
[defaults]
force_handlers = True
```

With this set, notified handlers still run for a host even when a later task fails on it. The exception is an unreachable host; you cannot reload a service on a box you cannot reach. I set it globally in every repo I own and have not found a case where I wanted the default behaviour.

## Fix two: flush when order matters

Sometimes waiting until the end of the play is wrong. Typical case: you change a service's config and then run a health check against that service in the same play. Without a flush, the check tests the old config and passes.

```yaml
- name: Deploy haproxy config
  ansible.builtin.template:
    src: haproxy.cfg.j2
    dest: /etc/haproxy/haproxy.cfg
    validate: haproxy -c -f %s
  notify: Reload haproxy

- name: Apply pending reloads now
  ansible.builtin.meta: flush_handlers

- name: Check backend is up after reload
  ansible.builtin.uri:
    url: "http://127.0.0.1:8404/health"
    status_code: 200
  register: health
  retries: 5
  delay: 3
  until: health.status == 200
```

`meta: flush_handlers` runs everything queued so far, then continues. The health check now tests what you actually deployed.

## Fix three: listen instead of name-matching

Handlers are matched by name, and a renamed handler with an old `notify` string fails loudly only in recent Ansible versions; in roles that include each other it gets messy fast. Use `listen` to decouple the trigger from the implementation:

```yaml
handlers:
  - name: Validate and reload nginx
    ansible.builtin.service:
      name: nginx
      state: reloaded
    listen: "web config changed"

  - name: Purge local cache
    ansible.builtin.file:
      path: /var/cache/nginx/app
      state: absent
    listen: "web config changed"
```

Tasks notify `web config changed`. You can add or rename the handlers behind that topic without touching every task that triggers them. Handlers listening on the same topic run in the order they are defined in the handlers section, not in notify order, so define them in the order you want.

## Fix four: do not rely on handlers for the first deploy only

If the state was ever left half-applied, a handler cannot help, because nothing reports `changed` anymore. For services where stale config is dangerous, I add a cheap convergence check that does not depend on notifications:

```bash
# compare config mtime with service start time
cfg=$(stat -c %Y /etc/nginx/nginx.conf)
start=$(date -d "$(systemctl show -p ActiveEnterTimestamp --value nginx)" +%s)
[ "$cfg" -gt "$start" ] && echo "nginx config newer than running process"
```

Run that as a task with `changed_when` on its output and notify the same handler topic, or ship it to monitoring. It catches the lost-notification case regardless of how it happened, including someone editing the file by hand.

## Checklist for a repo review

- `force_handlers = True` in `ansible.cfg`.
- Every config template has `validate:` so a handler never reloads a broken file.
- `flush_handlers` before any task that tests the service it just changed.
- Handlers use `listen` topics where more than one task or role triggers them.
- `reloaded` over `restarted` where the service supports it.

## Why this matters

Lost handler notifications are quiet. The run is green on the second attempt, the file on disk is correct, and the running process is still on old config. You find out during an incident, when a restart for an unrelated reason suddenly activates weeks of pending changes at once, and nobody can tell which of them broke things. Setting `force_handlers`, flushing before health checks and adding one drift check costs an hour per repo and removes a whole class of "but Ansible said it was fine" postmortems.
