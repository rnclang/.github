# Runcil and Ansible

Imagine you run a website on six servers. A release updates two pages and
changes the nginx configuration on one host. You want that host to reload
nginx, the others to keep serving traffic, and the rollout to stop if a
health check fails.

Both tools can manage that deployment over SSH without a resident agent.
[Ansible](https://docs.ansible.com/projects/ansible/latest/getting_started/introduction.html)
uses YAML playbooks to coordinate work from a control node.
[Runcil](https://github.com/rnclang/rnclang#the-language-in-short) combines
desired state, control flow, and error handling in a statically typed
language. The CLI compiles each scenario to native code.

## How would you organize the deployment?

| Decision | Ansible | Runcil |
| --- | --- | --- |
| Find the web servers | Select a group from an inventory. An [inventory plugin](https://docs.ansible.com/projects/ansible/latest/inventory_guide/intro_dynamic_inventory.html) can discover hosts from a cloud account. | Select hosts from an [inventory file](https://github.com/rnclang/rnclang/blob/master/spec/inventory.md). A scenario can also take the selected hosts as a typed `Inventory` value. |
| Reuse the web setup | A [role](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_reuse_roles.html) groups tasks, defaults, templates, and handlers. Collections distribute roles, modules, and plugins. | Import a [scenario as a module](https://github.com/rnclang/rnclang#modules). Its parameters become arguments, and the caller can use its output in later steps. |
| Reload nginx on a configuration change | The template task notifies a [handler](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_handlers.html) when it changes the configuration. | The configuration file step uses [`notify`](https://github.com/rnclang/rnclang#runcil) to trigger the reload handler. Page updates can notify a different handler. |
| Update two servers at a time | Set [`serial: 2`](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_strategies.html) on the play. Each pair completes the play before the next pair starts. | Loop over [batches of hosts](https://github.com/rnclang/rnclang/blob/master/spec/inventory.md#4-a-parameter-of-the-type-inventory) with `chunk(inventory.hosts, 2)`. Run the two updates within each batch concurrently. |
| Stop if a health check fails | Set [`any_errors_fatal: true`](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_error_handling.html) on the play. An unhandled failure stops the rollout once the current batch finishes that task. | Check the pair at the end of each iteration. By default, a failed check stops the loop. The enclosing group can run [`on failure` steps](https://github.com/rnclang/rnclang#conditions-groups-and-failures). |

**Choose Ansible** when your deployment ties together cloud APIs,
network equipment, and servers through [existing collections](https://docs.ansible.com/projects/ansible/latest/collections_guide/index.html).
For example, one playbook can take a host out of a load balancer, apply your
web role, check the site, and return the host to service.

**Choose Runcil** when you want the deployment to be a program with
typed inputs and outputs. You can run it over SSH from your workstation,
[build an executable](https://github.com/rnclang/runcil/blob/master/docs/build.md)
for a host that has no Runcil installation, or call it from an application
through the [experimental library interface](https://github.com/rnclang/runcil/blob/master/docs/library.md).

### When do you catch a mistake?

Ansible can [check playbook syntax and list target hosts](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_intro.html)
before you run the playbook. A role can also [validate its arguments](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_reuse_roles.html#role-argument-validation)
when the role starts.

In Runcil, suppose a publishing module declares `param pages: list[string]`.
If a caller passes `pages: "home"`, `runcil check` points to that call before
the scenario runs. The caller needs a list such as `pages: ["home", "about"]`.

In either tool, you still need a health check to tell you whether nginx
serves the new pages.

### What happens after recovery?

Suppose the health check fails on `web01` and you restore the previous
release. Should the rollout reach `web03`?

- In Ansible, a successful [`rescue` block](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_blocks.html)
  can let the play advance to the next batch even with `any_errors_fatal`.
  To stop after recovery, end the block with `ansible.builtin.fail`.
- In Runcil, the group [still reports the failure](https://github.com/rnclang/rnclang/blob/master/spec/language.md#273-failure-handling)
  after its `on failure` steps run. By default the rollout stops.
  Setting [`policy.allowFail: true`](https://github.com/rnclang/rnclang/blob/master/spec/language.md#155-failure-limits)
  on the group that loops over batches lets later batches run. Without a
  `maxFailures` limit, this policy tolerates every failed batch.

## Publish the same two pages locally

This exercise covers the file and handler behavior in the
[recording](https://github.com/rnclang/rnclang/blob/63039412384ee357108ca1ca3ae262ba85912624/tools/demo/README.md).
Start in an empty directory on Linux or macOS with `ansible-playbook` or
a [full Runcil installation](https://github.com/rnclang/runcil#install).
Each version writes to its own folder. You can try either one independently.
The handler prints a message so you can see when it runs without starting
a web server.

### Ansible

Create a [Jinja template](https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/template_module.html)
for the page title.

```sh
mkdir templates
printf '<h1>{{ item }}</h1>\n' > templates/page.html.j2
```

Save this playbook as `site.yml`.

```yaml
- name: Publish the site
  hosts: localhost
  connection: local
  gather_facts: false
  tasks:
    - name: Create the site directory
      ansible.builtin.file:
        path: "{{ site_root }}"
        state: directory
        mode: "0755"

    - name: Render the pages
      ansible.builtin.template:
        src: page.html.j2
        dest: "{{ site_root }}/{{ item }}.html"
        mode: "0644"
      loop: [home, about]
      notify: Publish

  handlers:
    - name: Publish
      ansible.builtin.debug:
        msg: Website updated
```

Run the playbook with Ansible. `playbook_dir` puts the output next to `site.yml`.

```sh
ansible-playbook -i localhost, site.yml -e 'site_root="{{ playbook_dir }}/ansible-site"'
```

### Runcil

Save the scenario from the recording as `site.rcl`.

```rcl
handler publish:
    message "Website updated"

directory "site"

file "site/$page.html":
    each: page in ["home", "about"]
    title: "Render $page.html"
    content: "<h1>$page</h1>\n"
    notify: publish
```

Check and run the scenario with the [Runcil CLI](https://github.com/rnclang/runcil#install).

```sh
runcil check site.rcl
runcil run site.rcl
```

### What to look for

| Action | Expected result in either folder |
| --- | --- |
| Run for the first time | Both pages appear. The handler prints `Website updated` once. |
| Repeat the run | Neither file changes. The handler stays quiet. |
| Edit `home.html` by hand and run again | The tool restores `home.html`, leaves `about.html` alone, and runs the handler once. |

The first run shows `changed=2` in Ansible and `3 changed` in Runcil.
Ansible counts the directory task and the looped template task. Runcil
counts the directory and each file separately. Compare the resulting
files and handler calls when you evaluate a migration.

## What can I keep from an Ansible project?

**Keep using YAML.** Runcil can [read supported playbooks and roles](https://github.com/rnclang/runcil/blob/master/docs/ansible.md)
directly. A Runcil scenario can also import a role or task file. To try the
playbook above, run these commands from the directory containing `site.yml`.

```sh
runcil check site.yml
runcil lint site.yml
runcil run site.yml --site-root "$PWD/yaml-site"
```

**Move the source to Runcil.** If the team plans to maintain this automation
in Runcil, [convert it once](https://github.com/rnclang/runcil/blob/master/docs/convert.md).
Read the report and review the generated template and scenario before running them.

```sh
runcil convert site.yml -o converted
runcil check converted/site.rcl
runcil run converted/site.rcl --site-root "$PWD/converted-site"
```

## What needs a separate review?

Runcil translates a [subset of Ansible](https://github.com/rnclang/runcil/blob/master/docs/convert.md#keywords)
into its own operations. It does not load Ansible plugins or execute custom
Python modules. Read the [compatibility notes](https://github.com/rnclang/runcil/blob/master/docs/ansible.md#what-to-read-before-the-first-run)
from `runcil lint`. For example, the tools handle a failed loop item
differently. Ansible normally attempts the remaining items. Runcil stops
the loop at the first failure by default.

The six-server rollout also depends on `serial: 2`, which the converter
reports as unsupported. Setting `--forks 2` limits concurrency but gives
no guarantee that both hosts finish before a third starts. To preserve
the order, define the batches explicitly in a Runcil scenario.

An unsupported step can become an explicit `fail` in generated code that still
passes type checking. Keep the rollout in Ansible until you have verified
the host selection, batching, failure handling, and repeat runs on a
[representative deployment](https://github.com/rnclang/runcil/blob/master/docs/deployments.md).
