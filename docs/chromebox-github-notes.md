# chomebox github notes

Git, shortcuts and backup for this machine.

Repos live in `~/github/`:

```
~/github/jacober-calc.github.io   public   website (MkDocs), push to main publishes
~/github/chromebox-backup         private  this repo: backup.sh, files/, lists/, notes
```

---

## Quick reference

```sh
# post to the site
cd ~/github/jacober-calc.github.io
gitupdate
micro docs/my-post.md
gitcommit Add my post

# back up this machine
cd ~/github/chromebox-backup
gitupdate
./backup.sh
git status
gitcommit Backup

# look, change nothing
git status
git log --oneline -5
```

Shortcuts only run from the top folder of a repo.

---

## Git setup

```sh
git config --global user.name  "YOUR NAME"
git config --global user.email "ID+jacober-calc@users.noreply.github.com"
git config --global pull.ff only
git config --global core.editor micro
git config --global init.defaultBranch main
git config --global --list                      # check
```

Settings live in `~/.gitconfig`. Noreply address is at github.com/settings/emails.

### SSH key

```sh
ssh-keygen -t ed25519 -C "chromebox"            # Enter for default path
cat ~/.ssh/id_ed25519.pub                       # add at github.com/settings/ssh/new
ssh -T git@github.com                           # "Hi jacober-calc! ..."
```

- GitHub host fingerprint: `SHA256:+DiY3wvvV6TuJJhbpZisF/zLDA0zPMSvHdkr4UvCOqU`
- Auth is this key: `~/.ssh/id_ed25519` (private, never share) checked against
  the `.pub` on GitHub. Works for every repo on the account, from any network.
- Revoke: delete the key at github.com/settings/keys.
- New machine = new key. Don't copy keys between machines.

### Port 22 blocked

```sh
ssh -T -p 443 git@ssh.github.com                # test
```

If that works, add to `~/.ssh/config`:

```
Host github.com
  Hostname ssh.github.com
  Port 443
  User git
```

---

## How it moves

```
edit ──git add──▶ staged ──git commit──▶ local history ──git push──▶ GitHub
                                               ▲
                             GitHub ──git pull─┘
```

- `git add -A` stages everything: new, changed, deleted. `.gitignore` matches are skipped.
- Commit is local only. Push sends it.
- Pull before working, push when done.
- Pull never discards local work. It refuses if local edits would clash.

---

## Shortcuts (in ~/.bashrc)

All three refuse to run unless `$PWD` is the top folder of a repo. They never `cd`.

```sh
gitcommit() {
  if [ -z "$1" ]; then
    echo "usage: gitcommit <message>"
    return 1
  fi
  if [ "$(git rev-parse --show-toplevel 2>/dev/null)" != "$PWD" ]; then
    echo "gitcommit: run this from the top folder of a repo"
    return 1
  fi
  git add -A
  git status --short
  git commit -m "$*" && git push
}

gitupdate() {
  if [ "$(git rev-parse --show-toplevel 2>/dev/null)" != "$PWD" ]; then
    echo "gitupdate: run this from the top folder of a repo"
    return 1
  fi
  git pull --ff-only && git log --oneline -3
}

gitsync() {
  if [ "$(git rev-parse --show-toplevel 2>/dev/null)" != "$PWD" ]; then
    echo "gitsync: run this from the top folder of a repo"
    return 1
  fi
  git pull --rebase && git push
}
```

```sh
bash -n ~/.bashrc && echo OK                    # check for typos
source ~/.bashrc                                # load
type gitcommit                                  # show definition
```

| Shortcut | Does | Long way |
|---|---|---|
| `gitupdate` | pull | `git pull --ff-only && git log --oneline -3` |
| `gitcommit msg` | stage all, commit, push | `git add -A && git commit -m "msg" && git push` |
| `gitsync` | pull + push | `git pull --rebase && git push` |

- Quote the message if it has `' ! # & ;` → `gitcommit "Fix Eric's notes"`
- `gitupdate` says "Already up to date": nothing new, fine.
- `gitupdate` says "Not possible to fast-forward": both sides have commits → `gitsync`.
- Push rejected ("fetch first") → `gitsync`.
- Paste code into `.bashrc`, don't retype.

Commit only some files:

```sh
git add backup.sh docs/one-post.md
git commit -m "message"
git push
```

---

## Looking (changes nothing)

```sh
git status                      # changed / staged / ahead / behind
git status --short              # M changed  A added  D deleted  ?? untracked
git diff                        # unstaged line changes
git diff --cached               # staged line changes
git log --oneline -10
git log --stat -3               # files per commit
git log -p -- backup.sh         # full history of one file
git show HEAD                   # last commit
git remote -v                   # where it pushes/pulls
git branch                      # current branch
```

Pager: space = next page, q = quit.

Old versions:

```sh
git log --oneline -- backup.sh
git show abc1234:backup.sh                  # view
git restore --source abc1234 backup.sh      # bring back, then commit
```

---

## Undo

```sh
git restore file                    # drop uncommitted edits to file
git restore .                       # drop all uncommitted edits
git restore --staged file           # unstage, keep edits
git clean -nd                       # preview deleting untracked files
git clean -fd                       # delete untracked files/folders
git reset --soft HEAD~1             # undo last commit, keep edits (not pushed)
git commit --amend -m "msg"         # fix last commit message (not pushed)
git revert abc1234 && git push      # undo a pushed commit with a new commit
```

Match GitHub exactly, discard everything local (no undo, `git status` first):

```sh
git fetch
git reset --hard origin/main
git clean -fd
```

- Pushed = in history forever. Never commit secrets, private repo or not.
- Leaked key: delete it at github.com/settings/keys, make a new one.
- Experiment in `~/scratch`, not in a repo.
- `git status` before `gitcommit`.

### Conflict (during gitsync)

```
<<<<<<< HEAD
their version
=======
my version
>>>>>>> my commit
```

```sh
micro path/to/file              # keep what you want, delete the 3 marker lines
git add path/to/file
git rebase --continue           # repeat per conflicted commit
git push
git rebase --abort              # or: give up, back to before the pull
```

---

## Repos

Clone (always the SSH address):

```sh
cd ~/github
git clone git@github.com:jacober-calc/REPO.git
```

New repo: github.com/new, tick "Add a README file", then clone.

Existing folder → new empty repo on GitHub (no README):

```sh
cd ~/github/folder
git init
git add -A
git commit -m "First commit"
git branch -M main
git remote add origin git@github.com:jacober-calc/REPO.git
git push -u origin main
```

HTTPS → SSH (if git asks for a password):

```sh
git remote -v
git remote set-url origin git@github.com:jacober-calc/REPO.git
```

Edited on github.com? `gitupdate` before working here again.

### Website repo

- Pages: `docs/*.md`. Home page: `docs/index.md`. Title = first `# Heading`.
- New pages go in the nav automatically, not on the home page. Link them in `docs/index.md`.
- `README.md`, `mkdocs.yml`, `requirements.txt`, `.github/` are outside `docs/`. `gitcommit` gets them anyway (`add -A`).
- Push to `main` runs Actions → Publish site. Red X = open the failed step.
- Strict build: a broken link or missing image fails the publish.
- Guides: `~/github/github-posting-guide.md`, `~/github/markdown-guide.md`.

---

## Backup

```sh
cd ~/github/chromebox-backup
gitupdate
./backup.sh                     # or ~/github/chromebox-backup/backup.sh from anywhere
git status
gitcommit Backup
```

- Asks for sudo once.
- Ends with `Done: N files and N lists ...` and `Size: ...`.
- Copies only. Commit is separate.
- `files/` and `lists/` are wiped and rebuilt every run. Nothing else in the repo is touched.
- Don't edit `files/` or `lists/` by hand.
- Run after changing settings, installing things, editing `.bashrc`.

Layout:

```
backup.sh
.gitignore                  key/secret names git must never stage
README.md                   this
files/                      copies at real paths: files/etc/..., files/home/jacober/..., files/usr/local/...
lists/apt-manual.txt        packages installed on purpose
lists/dpkg-selections.txt   all packages
lists/snaps.txt             snaps (if any)
lists/crontab-user.txt      (if any)
lists/crontab-root.txt      (if any)
lists/enabled-services.txt
lists/ufw.txt               (if ufw installed)
lists/permissions.txt       mode owner:group path, for every copied path
lists/system-info.txt       hostname, os, kernel, user
```

### Configuring backup.sh

Edit the lists at the top: `micro backup.sh`. Commit after changing it.

- `HOME_ITEMS`: paths relative to `~`. A folder includes everything under it.
- `SYSTEM_ITEMS`: full paths.
- Missing paths are skipped.
- `EXCLUDES`: never copied (`id_*` keys, `ssh_host_*_key`, `*.pem`, `*.key`,
  `.env`, `shadow`, `.bash_history`, `.venv`, `node_modules`, micro backups).
- `MAX_SIZE=15M`: bigger files skipped.
- `DEST="$HOME/github/chromebox-backup"`.

Default home: `.bashrc .bash_aliases .profile .gitconfig .selected_editor
.config/micro .ssh/config .ssh/authorized_keys bin scripts` (+ anything added).

Default system: `/etc/hostname /etc/hosts /etc/fstab /etc/netplan
/etc/ssh/sshd_config /etc/ssh/sshd_config.d /etc/apt/sources.list
/etc/apt/sources.list.d /etc/systemd/system /etc/crontab /etc/cron.d
/etc/sudoers.d /etc/default/grub /usr/local/bin /usr/local/sbin /srv`

Left out on purpose:

- `~/github` (already on GitHub; never list a folder containing `.git`)
- `/opt` (whole programs; add specific subfolders if needed)
- `/usr /boot /var /lib` (reinstalled by packages)
- `/proc /sys /dev /run /tmp` (not real files)

Safety:

- Netplan `password:`/`psk:` replaced with `"REDACTED"`.
- If any copied file contains a private key, it prints the file and WARNING. Don't commit. Delete it, add to `EXCLUDES`, rerun.
- `.gitignore` blocks key/secret names a second time.
- `./backup.sh: Permission denied` → `chmod +x backup.sh` or `bash backup.sh`.

Never commit: `~/.ssh/id_ed25519`, `/etc/shadow`, `/etc/gshadow`,
`/etc/ssh/ssh_host_*_key`, Wi-Fi passwords, `.bash_history`, tokens.

---

## Rebuild on a fresh install

Settings backup, not a disk image. Order matters.

1. Install Ubuntu Server (version in `lists/system-info.txt`), user `jacober`, enable OpenSSH server.

2. Tools:

    ```sh
    sudo apt update && sudo apt upgrade -y
    sudo apt install -y git micro rsync
    ```

3. Git setup + new SSH key (see Git setup). Delete the old machine's key on GitHub.

4. Clone:

    ```sh
    mkdir -p ~/github && cd ~/github
    git clone git@github.com:jacober-calc/chromebox-backup.git
    git clone git@github.com:jacober-calc/jacober-calc.github.io.git
    cd chromebox-backup
    ```

5. Packages:

    ```sh
    xargs -a lists/apt-manual.txt sudo apt install -y
    ```

    If one no longer exists, remove it from a copy of the list and rerun.
    Snaps: `sudo snap install NAME` per line of `lists/snaps.txt`.

6. Home files:

    ```sh
    cp -a files/home/jacober/. ~/
    source ~/.bashrc
    ```

7. System files, one at a time, compare first:

    ```sh
    diff files/etc/hosts /etc/hosts
    sudo cp files/etc/hosts /etc/hosts
    ```

    - `hostname`, `hosts`: copy back.
    - `fstab`: don't copy blindly, UUIDs differ. Add only your extra lines, check `lsblk -f`, test `sudo mount -a`.
    - `netplan`: check interface names (`ip link`), put the real Wi-Fi password back in, `sudo netplan try`.
    - `sshd_config`: `sudo sshd -t` then `sudo systemctl restart ssh`. Keep the current session open until a new login works.
    - `sudoers.d`: `sudo visudo -c` after copying.
    - `apt/sources.list.d`: copy, `sudo apt update` (may need signing keys again).
    - `systemd/system`: copy own units, `sudo systemctl daemon-reload`, `sudo systemctl enable --now NAME`. Compare `lists/enabled-services.txt`.
    - `default/grub`: copy, `sudo update-grub`.
    - `/usr/local/bin` etc.: `sudo cp -a files/usr/local/bin/. /usr/local/bin/`

8. Owners and permissions (git doesn't keep them):

    ```sh
    while read -r mode owner path; do
      [ -e "$path" ] && [ ! -L "$path" ] || continue
      sudo chown "$owner" "$path"
      sudo chmod "$mode" "$path"
    done < lists/permissions.txt
    ```

    Check: `ls -l /etc/sudoers.d ~/.ssh`. `~/.ssh` 700, `authorized_keys` and `config` 600.

9. Cron and firewall:

    ```sh
    crontab lists/crontab-user.txt
    sudo crontab lists/crontab-root.txt
    sudo ufw allow OpenSSH              # first, then the rest from lists/ufw.txt
    sudo ufw enable
    ```

10. `sudo reboot`, then `ssh -T git@github.com`, `gitupdate` in each repo, `./backup.sh`.

---

## Troubleshooting

```
Permission denied (publickey)       ssh -T git@github.com; check key on GitHub
push/pull hangs                     port 22 blocked, use 443 config
push rejected "fetch first"         gitsync
Not possible to fast-forward        gitsync
asks for username/password          remote is HTTPS, set-url to SSH
"run this from the top folder"      cd to repo root; git rev-parse --show-toplevel
nothing to commit                   nothing changed, fine
syntax error sourcing .bashrc       bash -n ~/.bashrc; missing ( or space or quote
site publish red X                  Actions > run > failed step; broken link/image
site shows old version              hard refresh / private window
```
