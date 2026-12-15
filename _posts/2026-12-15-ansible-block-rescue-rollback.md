---
title: "Rolling back failed changes with Ansible block, rescue and always"
tags: Automation
---

A playbook pushes a new reverse proxy config to twenty hosts. The template renders, the file lands, the reload fails on host seven because an upstream name does not resolve there. Ansible marks the host failed, moves on, and leaves you with a box that has the new file on disk and the old config in memory. The next unrelated reboot or reload takes it down. Nobody connects the outage to a playbook run from three days earlier.

The default Ansible failure model is "stop on this host and report". That is fine for read-only tasks and bad for changes. What you want for anything that touches a running service is closer to a transaction: back up, change, verify, and if any step fails, put the old state back before you report the failure. Ansible has had the primitive for this for years: `block`, `rescue` and `always`.

## The pattern

`block` groups tasks. If any task in it fails, execution jumps to `rescue`. `always` runs regardless. Combined with a backup taken before the change, you get a rollback path that runs on the same host, in the same play, with the same facts.

```yaml
- name: Update nginx config with rollback
  hosts: proxies
  serial: 5
  become: true
  vars:
    conf_path: /etc/nginx/conf.d/app.conf
    backup_path: /etc/nginx/conf.d/app.conf.pre-ansible
  tasks:
    - name: Change with rollback
      block:
        - name: Back up current config
          ansible.builtin.copy:
            src: "{{ conf_path }}"
            dest: "{{ backup_path }}"
            remote_src: true
            mode: "0644"

        - name: Render new config
          ansible.builtin.template:
            src: app.conf.j2
            dest: "{{ conf_path }}"
            mode: "0644"

        - name: Test config syntax
          ansible.builtin.command: nginx -t
          changed_when: false

        - name: Reload nginx
          ansible.builtin.systemd:
            name: nginx
            state: reloaded

        - name: Verify service answers
          ansible.builtin.uri:
            url: http://127.0.0.1/healthz
            status_code: 200
          register: health
          retries: 5
          delay: 2
          until: health.status == 200

      rescue:
        - name: Restore previous config
          ansible.builtin.copy:
            src: "{{ backup_path }}"
            dest: "{{ conf_path }}"
            remote_src: true
            mode: "0644"

        - name: Reload with previous config
          ansible.builtin.systemd:
            name: nginx
            state: reloaded

        - name: Fail loudly after rollback
          ansible.builtin.fail:
            msg: >-
              Rolled back {{ inventory_hostname }}. Failed task:
              {{ ansible_failed_task.name }} -
              {{ ansible_failed_result.msg | default('see output') }}

      always:
        - name: Remove backup file
          ansible.builtin.file:
            path: "{{ backup_path }}"
            state: absent
```

A few details make this work in practice rather than just on paper.

**The explicit `fail` at the end of `rescue`.** Without it, a successful rescue counts as a recovered host. The play summary shows `rescued=1`, nothing is red, and your CI job passes. You rolled back, which is good, but the change did not happen, and someone needs to know. Re-raising the failure keeps the signal while still leaving the host in a working state. `ansible_failed_task` and `ansible_failed_result` are set inside `rescue` and tell you which step broke.

**Verify after the reload, not just before.** `nginx -t` catches syntax. It does not catch a backend that is unreachable from this host, a port already in use, or a certificate path that exists on the build box and not on the target. The `uri` check against a local health endpoint is what actually proves the change worked. Any check that can fail goes inside the block, so its failure triggers rollback.

**Pair it with `serial`.** Rescue handles one host. `serial: 5` with a `max_fail_percentage` stops the run from rolling a bad change across the whole fleet, where every host dutifully rolls itself back and you learn nothing new after the first five.

**Handlers do not belong here.** A common version of this pattern uses `notify: reload nginx`. Handlers run at the end of the play, outside the block, so a reload failure never reaches `rescue`. For changes you want to roll back, reload inline inside the block. Keep handlers for low-risk tasks where a delayed, batched restart is fine.

## Where it falls short

`rescue` only restores what you explicitly back up. If the block also installed a package, created a user or opened a firewall port, the rollback has to undo those too, or the host ends up half-changed in a different way. Keep each block to one logical change. If a change spans several resources, write the rescue for each of them or split it into separate blocks with separate verification.

It also cannot help when the failure removes your access. If the change is to sshd, the firewall or the management interface, a lost connection marks the host unreachable, and `rescue` is not reached for unreachable hosts. For those changes you need something on the device that reverts without Ansible: a timed `at` job that restores the old file unless cancelled, or the device's own commit-confirm feature on network gear.

## Why this matters

Most config outages I have been called into were not caused by a bad change. They were caused by a bad change that half-landed and sat there until something else restarted the service. Linting and check mode reduce how often that happens, but they cannot prove that a change works on a specific host. A block with an in-place verification and a tested rollback turns "the playbook failed on seven" into "seven is still on the old config and here is the reason", which is something you can deal with in working hours instead of at night.
