# humno/data-template

An example data repo for humno. Fork it, or point humno at your own with humno data use owner/repo.

## What is here

- `setups/`: one TOML file per setup, named `<purpose>[-<variant>]` after what the system is for.
  `example.toml` is Arch with i3 and a few apps.
- `catalog/`: your own catalog entries, which replace the catalog's entry with the same `id`.
- `tags/`: your own tags.
- `dotfiles/<window manager>/`: the configuration copied into the user's home.
- `hooks/`: shell scripts a setup runs at one stage of building or installing a system.
  `example.sh` only prints what it was given; `example.toml` runs it at the first boot.
- `devices/<device>.toml`: one overlay per device for [`humno-setup`](https://github.com/humno/setup): the setup
  the device follows and what it adds or removes against it. `humno-setup keep` writes it, `humno-setup init`
  adds the device's `age_recipient`; a device without one follows its setup as it is. `example.toml` adds VS Code
  and `htop`, drops Firefox, and keeps an enabled `sshd` and an edited `/etc/pacman.conf`.
- `settings/<app>/<path>`: the settings `humno-setup` carries between devices with chezmoi, one copy per file
  whatever the OS, keyed by the catalog app and the path inside its location; a secret the catalog lists in
  `files.encrypted` is stored as `<path>.age`, encrypted to every device's recipient. `git/.gitconfig` is Git's
  settings file.

A setup may `extends` another setup of this repo. No secret goes here in plain text: Wi-Fi passwords and
Tailscale keys stay in the stick's `personal/` folder, and a secret setting is only ever stored age-encrypted.

## Hooks

A setup lists its hooks by stage, each a script path inside this repo:

    [[hooks]]
    stage  = "firstboot"   # build | install | firstboot | session
    script = "hooks/example.sh"

`build` runs while the image is built, `install` in the new system as root, `firstboot` once as
root after the network is up on the first boot (again on the next boot if a hook failed, so make
it safe to run twice), `session` at the user's first login. A setup's hooks run after those of
the setup it `extends`. Each script runs with `sh` and gets `HUMNO_SETUP` (the resolved setup
as a JSON file), `HUMNO_DATA` (this repo), `HUMNO_PERSONAL` (the stick's `personal/` folder)
and `HUMNO_STAGE`. Try one with `humno hooks run firstboot example`.

Today `humno hooks install-firstboot` sets up the firstboot stage in an installed system, and
`humno hooks run` runs any stage by hand; the image build and the installer will run the other
stages themselves once they are ported to humno.
