<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/rnclang/.github/main/profile/assets/profile-dark.png">
    <img src="https://raw.githubusercontent.com/rnclang/.github/main/profile/assets/profile.png" width="810" alt="Runcil. Runi points to the gold node in a network of machines.">
  </picture>
</p>

<h2 align="center">Welcome to Runcil</h2>

<p align="center">
  We’re building a statically typed language for infrastructure automation.<br>
  Use Runcil to set up a workstation, configure a server, or roll out a release across a fleet.
</p>

<p align="center">
  <a href="https://github.com/rnclang/rnclang#the-language-in-short"><strong>Language tour</strong></a>&nbsp;·
  <a href="https://github.com/rnclang/runcil#install"><strong>Install</strong></a>&nbsp;·
  <a href="https://github.com/rnclang/runcil/tree/master/examples"><strong>Examples</strong></a>&nbsp;·
  <a href="https://github.com/rnclang/.github/blob/main/profile/ansible.md"><strong>Runcil and Ansible</strong></a>
</p>

<a name="hello-web01"></a>

### One website, six servers

You’re rolling out a new version of a website. All six servers need the new
pages. Only `web01`, the server under Runi’s paw, needs a new nginx
configuration. That’s the only place you want nginx to reload.

Here’s the publishing step on a local machine. Runcil writes two pages,
leaves them alone on the next run, then repairs one after a manual edit.

<p align="center">
  <a href="https://github.com/rnclang/rnclang/blob/63039412384ee357108ca1ca3ae262ba85912624/tools/demo/README.md"><img alt="Runcil previews two pages, writes them once, and builds a standalone program that repairs just the edited page." width="810" src="https://raw.githubusercontent.com/rnclang/rnclang/63039412384ee357108ca1ca3ae262ba85912624/.github/assets/site.gif"></a>
</p>

<p align="center">
  <a href="https://github.com/rnclang/rnclang/blob/63039412384ee357108ca1ca3ae262ba85912624/tools/demo/README.md">Run the example or read the transcript</a>
</p>

### How the rollout works in Runcil

- **Configure each server.** The [nginx scenario](https://github.com/rnclang/rnclang#runcil)
  installs the package, writes the configuration, and keeps the service running.
  With `notify: reload` on the configuration file, only `web01` runs the reload handler.
- **Update two servers at a time.** Take an [inventory of hosts](https://github.com/rnclang/rnclang/blob/master/spec/inventory.md#4-a-parameter-of-the-type-inventory)
  as an input, split it into pairs, and check each pair’s health before moving on.
  Use [`on failure`](https://github.com/rnclang/rnclang#conditions-groups-and-failures) to specify how to recover.
- **Choose where to run it.** Run the scenario locally or over SSH with the
  [CLI](https://github.com/rnclang/runcil). You can also [build a native program](https://github.com/rnclang/runcil/blob/master/docs/build.md)
  for Linux or macOS with the [Rust runtime](https://github.com/rnclang/runtime) built in.

### Why Runcil if I already use Ansible?

**Ansible** can orchestrate the entire release. An inventory plugin can
discover the servers. With `serial: 2`, a playbook applies your web role to
two hosts at a time. A handler reloads nginx on `web01`. Ansible’s
[collections](https://docs.ansible.com/projects/ansible/latest/collections_guide/index.html)
also let you provision cloud resources, configure network devices, and
manage traffic at the load balancer.

**Runcil** gives your deployment code a typed interface. Several services
can [call the same rollout module](https://github.com/rnclang/rnclang#modules)
with their own hosts and release versions, then use its output in later
steps. Static typing helps when that shared code evolves. Say the module
now takes a list of pages instead of a single name. Before you deploy,
`runcil check` flags calls that still pass a string.

**Already have a playbook?** Keep host discovery and traffic management
in Ansible while you try Runcil for the site setup. Runcil can
[run supported playbooks and import roles](https://github.com/rnclang/runcil/blob/master/docs/ansible.md)
directly. To maintain them in Runcil, [convert them to `.rcl`](https://github.com/rnclang/runcil/blob/master/docs/convert.md)
and review the result. You’ll need to express batching rules such as `serial` yourself.

[**Compare the website deployment in Runcil and Ansible**](https://github.com/rnclang/.github/blob/main/profile/ansible.md)

---

[**CLI and compiler**](https://github.com/rnclang/runcil) · [**Language**](https://github.com/rnclang/rnclang) · [**Rust runtime**](https://github.com/rnclang/runtime) · [**Agent proposal**](https://github.com/rnclang/runcil-agent)
