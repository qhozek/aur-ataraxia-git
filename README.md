# aur-ataraxia-git

AUR package for [ataraxia](https://git.break.wtf/xenside/ataraxia) — a modular Telegram userbot built on ataraxia-tl.

## Install without the AUR

```bash
git clone https://github.com/qhozek/aur-ataraxia-git
cd aur-ataraxia-git
makepkg -si
ataraxia            # first run: it asks for api_id/api_hash and the phone
```

Data (config.json, .atsession, ataraxia.key, loaded_modules/) lands in
`$XDG_DATA_HOME/ataraxia` (default `~/.local/share/ataraxia`), never in the package tree.
Override with `ATARAXIA_DATA_ROOT=/path` or `ataraxia --data-root /path`.

Systemd user unit:

```bash
systemctl --user enable --now ataraxia
journalctl --user -u ataraxia -f
```

## What the PKGBUILD does

* sources: `git+https://git.break.wtf/xenside/ataraxia.git`, `git+.../ataraxia-tl.git`, `meval-2.5` sdist
* `ataraxia-tl` and `meval` are not in the repos, so both are vendored under
  `/usr/lib/ataraxia/vendor_ataraxia{tl}` / `vendor_meval` — the package runs on the
  distro python with no virtualenv and no `uv`
* `pkgver()` tracks `r<commits>.<short-sha>`

## Push to the AUR

Registration on the AUR is currently closed, so the package cannot be created there yet.
Once an account with this SSH key exists, publishing is one push. `.github/workflows/aur-publish.yml`
does it automatically on every change to `PKGBUILD` — add the private key as the
`AUR_SSH_KEY` repository secret and the workflow regenerates `.SRCINFO` and pushes.

Manual:

```bash
git clone ssh://aur@aur.archlinux.org/ataraxia-git.git aur && cd aur
cp ../PKGBUILD ../.SRCINFO .
git add PKGBUILD .SRCINFO && git commit -m "ataraxia-git: initial upload"
git push
```

## License

AGPL-3.0-only. ataraxia-tl is MIT.
