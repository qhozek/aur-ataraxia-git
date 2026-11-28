## ataraxia-git r320.122c269-1

Built in an `archlinux:latest` container from `git.break.wtf/xenside/ataraxia`
(main, `122c269`) + `ataraxia-tl` (`30c4fbf`), and smoke-tested there: package
installed with pacman, `ataraxia --no-auth` exited cleanly and created the data root.

### Install without the AUR

```bash
sudo pacman -U ataraxia-git-r320.122c269-1-any.pkg.tar.zst
ataraxia                      # asks for api_id/api_hash, then the phone
systemctl --user enable --now ataraxia
```

`python-grapheme` and `python-segno` are AUR-only. If they are not installed:

```bash
sudo pacman -U --assume-installed python-grapheme --assume-installed python-segno \
  ataraxia-git-r320.122c269-1-any.pkg.tar.zst
# and pip covers the two imports
python -m pip install --break-system-packages grapheme segno
```

Data lives in `$XDG_DATA_HOME/ataraxia` (`~/.local/share/ataraxia`), or
`ATARAXIA_DATA_ROOT=/path`, or `ataraxia --data-root /path`.
