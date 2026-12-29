<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/rnclang/.github/main/profile/assets/profile-dark.png">
    <img src="https://raw.githubusercontent.com/rnclang/.github/main/profile/assets/profile.png" width="810" alt="Runcil. Runi points to the gold node in a network of machines.">
  </picture>
</p>

<h2 align="center">See the diff before you change a server.</h2>

<p align="center">
  Run a scenario locally or over SSH without installing an agent on the server.<br>
  Compile the same file into a standalone program for Linux or macOS.
</p>

<p align="center">
  <a href="https://github.com/rnclang/runcil#install"><strong>Install</strong></a>&nbsp;·
  <a href="https://github.com/rnclang/rnclang#the-language-in-short"><strong>Tour</strong></a>&nbsp;·
  <a href="https://github.com/rnclang/runcil/tree/master/examples"><strong>Examples</strong></a>&nbsp;·
  <a href="https://github.com/rnclang/runcil/blob/master/docs/ansible.md"><strong>Ansible</strong></a>
</p>

### Try a dry run

The gold node under Runi’s paw is `web01`. Preview its login message locally.
Save this as `hello.rcl` in an empty directory.

```rcl
param host: string = "web01"

file "motd.txt":
    content: "Welcome to $host.\n"
```

```sh
runcil check hello.rcl
runcil run --dry-run hello.rcl
```

The first command checks names and types. The second shows `+Welcome to web01.`
without creating `motd.txt`. Remove `--dry-run` to write the file. Run the same
command again and Runcil reports `0 changed`.

Already using Ansible? [Run a supported playbook or role](https://github.com/rnclang/runcil/blob/master/docs/ansible.md)
directly, or [convert it to Runcil](https://github.com/rnclang/runcil/blob/master/docs/convert.md) and review the result.

---

[**CLI and compiler**](https://github.com/rnclang/runcil) · [**Language**](https://github.com/rnclang/rnclang) · [**Rust runtime**](https://github.com/rnclang/runtime) · [**Agent proposal**](https://github.com/rnclang/runcil-agent)
