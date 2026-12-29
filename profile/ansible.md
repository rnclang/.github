# One playbook, two ways to run it

Your team maintains an Ansible playbook. A teammate needs to run it on a
machine without your Ansible environment. If Runcil supports the tasks,
you can keep the YAML in Git and give your teammate a single executable.

If a role depends on [custom Python modules or plugins](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_reuse_roles.html#embedding-modules-and-plugins-in-roles),
keep running it with Ansible. Runcil maps [supported tasks](https://github.com/rnclang/runcil/blob/master/docs/convert.md#modules)
to its own operations. It cannot run the Python code in a role.

## Start with one local task

This playbook writes the greeting from the [Runcil overview](https://github.com/rnclang)
to a file in your working directory. Save it as `site.yml` in an empty directory.
You can try either tool on its own.

```yaml
- name: Write a greeting
  hosts: localhost
  connection: local
  gather_facts: false
  tasks:
    - name: Save the greeting
      ansible.builtin.copy:
        dest: "{{ output_path }}"
        content: "Welcome to web01.\n"
        mode: "0644"
```

### Preview with Ansible

Ansible’s [check and diff modes](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_checkmode.html)
show what the [copy task](https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/copy_module.html)
would write.

```sh
ansible-playbook -i localhost, site.yml --check --diff -e "output_path=$PWD/motd.txt"
```

### Preview with Runcil

The [Runcil CLI](https://github.com/rnclang/runcil#install) reads the same
playbook. The variable `output_path` becomes the command-line option `--output-path`.

```sh
runcil check site.yml
runcil lint site.yml
runcil run --dry-run site.yml --output-path "$PWD/motd.txt"
```

Both previews show `+Welcome to web01.` without creating `motd.txt`.

Pay attention to the lint notes. If the destination were a symbolic link,
Ansible’s default `copy` behavior would replace the link. Runcil would write
to the file it points to. That difference matters even when the text matches.

## Give the program to a teammate

Build the playbook for your machine and run the resulting program twice.

```sh
runcil build -o greet site.yml
./greet --output-path "$PWD/motd.txt"
./greet --output-path "$PWD/motd.txt"
```

The first run writes `motd.txt`. The second reports `0 changed`.
Your teammate needs only `greet` for this task. If their operating system
or CPU architecture differs, [build for their target](https://github.com/rnclang/runcil/blob/master/docs/build.md).

## When to switch to Runcil source

Keep the YAML if your team still edits it in Ansible. If you want to maintain
the scenario in Runcil, [convert it once](https://github.com/rnclang/runcil/blob/master/docs/convert.md)
and review the generated `converted/site.rcl`.

```sh
runcil convert site.yml -o converted
runcil check converted/site.rcl
```

For a larger playbook, start with [the compatibility notes](https://github.com/rnclang/runcil/blob/master/docs/ansible.md#what-to-read-before-the-first-run).
The converter marks unsupported tasks with an explicit `fail` step, so
check the conversion report even when the generated file passes type checking.
