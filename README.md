# c4c-setup

Code for Creatives skill that guides students through first-time setup to ship websites: Homebrew, GitHub CLI, Node, Wrangler, and account auth on GitHub + Cloudflare.

## Install

```
mkdir -p ~/.claude/skills && git clone https://github.com/alexdobrenko/c4c-setup-skill ~/.claude/skills/c4c-setup
```

## Use

In Claude Code, type:

```
/c4c-setup
```

The skill walks through 8 steps over 15 to 30 minutes the first time. After each step it verifies the install or auth worked before moving on.

## Update

```
cd ~/.claude/skills/c4c-setup && git pull
```
