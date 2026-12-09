---
hide
  - navigation
---
# Getting the Most Out of .bashrc and .bash_aliases

If you run Ubuntu Server on an older laptop or a repurposed Chromebook, you 
spend most of your time in the terminal. A little work on your shell 
configuration makes that time faster and more comfortable. This guide covers 
practical ways to tune `.bashrc` and `.bash_aliases` for lightweight hardware.

## Understanding the Files

### What is .bashrc?

`~/.bashrc` runs every time you start an interactive, non-login Bash shell. On 
Ubuntu, SSH sessions start a login shell, which reads `~/.profile`, and 
Ubuntu's default `~/.profile` sources `~/.bashrc`. In practice, `.bashrc` is 
where your shell customization lives.

### What is .bash_aliases?

Ubuntu's default `.bashrc` already contains this block:

```bash
if [ -f ~/.bash_aliases ]; then
    . ~/.bash_aliases
fi
```

This means you can keep your aliases and small functions in a separate file. 
That keeps `.bashrc` clean and makes your aliases easy to copy between machines.

### Applying Changes

After editing either file, reload it without logging out:

```bash
source ~/.bashrc
```

## Back Up Before You Edit

Before changing anything, make a copy:

```bash
cp ~/.bashrc ~/.bashrc.bak
cp ~/.bash_aliases ~/.bash_aliases.bak 2>/dev/null
```

If something breaks, you can restore the backup and start over.

## Improving Your History

Bash history is one of the most useful tools on a server. The defaults are 
small, so expand them.

```bash
# Keep more history
HISTSIZE=10000
HISTFILESIZE=20000

# Ignore duplicates and commands starting with a space
HISTCONTROL=ignoreboth:erasedups

# Append to history instead of overwriting it
shopt -s histappend

# Save history after every command (useful with multiple SSH sessions)
PROMPT_COMMAND="history -a; $PROMPT_COMMAND"

# Add timestamps to history
HISTTIMEFORMAT="%F %T  "
```

Search your history interactively with `Ctrl+R`, or use a quick alias:

```bash
alias h='history | grep'
```

Now `h apt` shows every `apt` command you have run.

## Useful Shell Options

A few `shopt` settings make Bash friendlier:

```bash
shopt -s checkwinsize   # Update LINES and COLUMNS after resizing
shopt -s cdspell        # Fix minor typos in cd commands
shopt -s autocd         # Type a directory name to cd into it
shopt -s globstar       # Allow ** to match files recursively
```

These cost almost nothing in performance and save keystrokes daily.

## A Clean, Informative Prompt

A good prompt tells you where you are and which machine you are on. This 
matters if you SSH between several old laptops.

```bash
PS1='\[\e[32m\]\u@\h\[\e[0m\]:\[\e[34m\]\w\[\e[0m\]\$ '
```

This shows `user@host:directory$` with green and blue colors. Keep the prompt 
simple on older hardware. Fancy prompt frameworks that call `git` or other 
programs on every prompt can feel sluggish on slow CPUs and eMMC storage.

## Essential Aliases

Put these in `~/.bash_aliases`.

### Navigation

```bash
alias ..='cd ..'
alias ...='cd ../..'
alias ~='cd ~'
alias ll='ls -alFh'
alias la='ls -A'
alias l='ls -CF'
```

### Safety Nets

```bash
alias rm='rm -I'
alias cp='cp -i'
alias mv='mv -i'
alias mkdir='mkdir -pv'
```

The `-I` flag on `rm` prompts once before deleting more than three files, which 
is less annoying than `-i` but still protective.

### Package Management

```bash
alias update='sudo apt update && sudo apt upgrade -y'
alias install='sudo apt install'
alias remove='sudo apt remove'
alias cleanup='sudo apt autoremove -y && sudo apt clean'
```

Running `cleanup` regularly is especially helpful on Chromebooks and small 
laptops with limited storage.

### System Information

```bash
alias df='df -h'
alias du='du -h'
alias free='free -h'
alias ports='sudo ss -tulpn'
alias myip='hostname -I'
```

## Aliases for Older Hardware

Older laptops and Chromebooks have specific concerns: heat, battery, limited 
RAM, and small disks. These aliases help you keep an eye on them.

### Battery and Power

```bash
alias battery='cat /sys/class/power_supply/BAT*/capacity'
alias batstat='cat /sys/class/power_supply/BAT*/status'
```

If you have `upower` installed, this gives more detail:

```bash
alias batinfo='upower -i $(upower -e | grep BAT)'
```

### Temperature

```bash
alias temp='cat /sys/class/thermal/thermal_zone*/temp'
```

Values are in millidegrees, so `45000` means 45°C. Install `lm-sensors` and use 
`sensors` for a friendlier view.

### Memory and Disk Usage

```bash
alias mem='ps aux --sort=-%mem | head -n 10'
alias cpu='ps aux --sort=-%cpu | head -n 10'
alias bigfiles='du -ah . 2>/dev/null | sort -rh | head -n 20'
```

These quickly show what is eating your limited resources.

### Lid and Sleep Reminder

If your laptop runs as a server with the lid closed, a quick check confirms 
your setting:

```bash
alias lidcheck='grep -i HandleLidSwitch /etc/systemd/logind.conf'
```

## Small Functions

Aliases cannot take arguments in the middle of a command. Functions can, and 
they belong in `.bash_aliases` too.

### Make a Directory and Enter It

```bash
mkcd() {
    mkdir -p "$1" && cd "$1"
}
```

### Extract Any Archive

```bash
extract() {
    case "$1" in
        *.tar.gz|*.tgz) tar xzf "$1" ;;
        *.tar.xz)       tar xJf "$1" ;;
        *.tar.bz2)      tar xjf "$1" ;;
        *.zip)          unzip "$1" ;;
        *.gz)           gunzip "$1" ;;
        *)              echo "Unknown format: $1" ;;
    esac
}
```

### Quick Service Check

```bash
svc() {
    systemctl status "$1" --no-pager
}
```

Now `svc ssh` shows the status of your SSH server.

## Keeping Startup Fast

On older hardware, a bloated `.bashrc` slows down every new shell. Keep these 
tips in mind:

- **Avoid running programs at startup.** Tools like `neofetch` look nice but 
add noticeable delay.
- **Load heavy tools only when needed.** Wrap them in functions instead of 
running them directly.
- **Measure your startup time:**

```bash
time bash -i -c exit
```

Anything under a quarter second feels instant. If it takes longer, comment out 
sections until you find the culprit.

## Organizing Your Files

As your configuration grows, keep it tidy:

- Use comments to label each section.
- Keep settings and environment variables in `.bashrc`.
- Keep aliases and functions in `.bash_aliases`.
- For machine-specific settings, add a local file:

```bash
if [ -f ~/.bashrc.local ]; then
    . ~/.bashrc.local
fi
```

This lets you share the same core files across all your laptops while keeping 
per-machine tweaks separate.

## Syncing Across Machines

If you run several old laptops or Chromebooks, store your dotfiles in a Git 
repository:

```bash
mkdir ~/dotfiles
mv ~/.bash_aliases ~/dotfiles/
ln -s ~/dotfiles/.bash_aliases ~/.bash_aliases
```

Push the repository to a private remote, then clone and symlink on each new 
machine. Setting up a fresh server becomes a two-minute job.

## Summary

A well-tuned `.bashrc` and `.bash_aliases` turn an old laptop or Chromebook 
into a comfortable, efficient server. Focus on:

- **Better history** so you never lose a useful command.
- **Simple aliases** for the tasks you repeat every day.
- **Hardware-aware shortcuts** for battery, temperature, memory, and disk.
- **Fast startup** that respects limited hardware.
- **Organized, portable files** you can reuse on every machine.

Start small, add aliases as you notice repeated typing, and your shell will 
gradually become exactly the tool you need.
