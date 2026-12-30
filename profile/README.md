<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/rnclang/.github/main/profile/assets/profile-dark.png">
    <img src="https://raw.githubusercontent.com/rnclang/.github/main/profile/assets/profile.png" width="810" alt="Runcil. Runi points to the gold node in a network of machines.">
  </picture>
</p>

<h2 align="center">Welcome to Runcil</h2>

<p align="center">
  We’re building a programming language for configuring servers and workstations.<br>
  You describe the packages, files, and services each machine needs.<br>
  Runcil checks your code and applies the changes locally or over SSH.
</p>

<p align="center">
  <a href="https://github.com/rnclang/rnclang#the-language-in-short"><strong>Language tour</strong></a>&nbsp;·
  <a href="https://github.com/rnclang/runcil#install"><strong>Install</strong></a>&nbsp;·
  <a href="https://github.com/rnclang/runcil/tree/master/examples"><strong>Examples</strong></a>&nbsp;·
  <a href="https://github.com/rnclang#why-runcil-if-i-already-use-ansible"><strong>Coming from Ansible?</strong></a>
</p>

<p align="center">
  <a href="https://github.com/rnclang/rnclang/blob/63039412384ee357108ca1ca3ae262ba85912624/tools/demo/README.md"><img alt="Runcil previews two pages, writes them once, and builds a standalone program that repairs just the edited page." width="810" src="https://raw.githubusercontent.com/rnclang/rnclang/63039412384ee357108ca1ca3ae262ba85912624/.github/assets/site.gif"></a>
</p>

<p align="center">
  <a href="https://github.com/rnclang/rnclang/blob/63039412384ee357108ca1ca3ae262ba85912624/tools/demo/README.md">Run the two-page example or read the transcript</a>
</p>

### Hello, web01

The gold node under Runi’s paw is `web01`. Let’s give it a welcome message.
To try this on your own computer, save the following as `hello.rcl` in an empty directory.

```rcl
param host: string = "web01"

file "motd.txt":
    content: "Welcome to $host.\n"
```

Check the file and preview the change.

```sh
runcil check hello.rcl
runcil run --dry-run hello.rcl
```

The dry run shows `+Welcome to web01.` without creating `motd.txt`.
Remove `--dry-run` to write the file. Run the same command again and
Runcil reports `0 changed`.

### Why Runcil if I already use Ansible?

You can [preview changes in Ansible](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_checkmode.html) too.
What makes Runcil useful here is the compiler.

- **Static typing.** If you replace `"web01"` with `42`, `runcil check hello.rcl`
  flags the number before anything runs. The `host` parameter expects a string.
- **A standalone program.** `runcil build -o greet hello.rcl` gives you one
  executable. A teammate on the same platform can run `./greet --host web02`
  without installing Runcil or Python.

Keep Ansible for roles that rely on custom Python modules or plugins.
For [supported playbooks and roles](https://github.com/rnclang/runcil/blob/master/docs/ansible.md),
Runcil can compile your existing YAML directly.

[**Try the same playbook with both tools**](https://github.com/rnclang/.github/blob/main/profile/ansible.md)

---

[**CLI and compiler**](https://github.com/rnclang/runcil) · [**Language**](https://github.com/rnclang/rnclang) · [**Rust runtime**](https://github.com/rnclang/runtime) · [**Agent proposal**](https://github.com/rnclang/runcil-agent)
