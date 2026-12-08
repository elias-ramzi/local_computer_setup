# Install

sudo apt-get update

## Packages

sudo apt-get -y install curl

sudo apt-get -y install htop

sudo apt-get -y install tree

## Git

sudo apt-get install -y git

cp configs/gitconfig ~/.gitconfig

## GitHub CLI

(type -p wget >/dev/null || (sudo apt update && sudo apt install wget -y)) \
	&& sudo mkdir -p -m 755 /etc/apt/keyrings \
	&& out=$(mktemp) && wget -nv -O$out https://cli.github.com/packages/githubcli-archive-keyring.gpg \
	&& cat $out | sudo tee /etc/apt/keyrings/githubcli-archive-keyring.gpg > /dev/null \
	&& sudo chmod go+r /etc/apt/keyrings/githubcli-archive-keyring.gpg \
	&& sudo mkdir -p -m 755 /etc/apt/sources.list.d \
	&& echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" | sudo tee /etc/apt/sources.list.d/github-cli.list > /dev/null \
	&& sudo apt update \
	&& sudo apt install gh -y

gh auth login

## Claude Code CLI

curl -fsSL https://claude.ai/install.sh | bash

### Claude memory

<!-- Restore memories from the private backup repo (needs gh auth login) -->
gh repo clone elias-ramzi/claude-memory ~/claude-memory && rsync -a ~/claude-memory/projects/ ~/.claude/projects/

<!-- gitleaks: secret scanner used by sync.sh before each commit (installed to ~/.local/bin, no sudo) -->
GITLEAKS_VERSION=$(curl -fsSL https://api.github.com/repos/gitleaks/gitleaks/releases/latest | grep -m1 '"tag_name"' | cut -d'"' -f4 | sed 's/^v//') \
	&& mkdir -p ~/.local/bin \
	&& curl -fsSL "https://github.com/gitleaks/gitleaks/releases/download/v${GITLEAKS_VERSION}/gitleaks_${GITLEAKS_VERSION}_linux_x64.tar.gz" | tar -xz -C ~/.local/bin gitleaks

<!-- Auto-sync: add a SessionEnd hook to ~/.claude/settings.json running ~/claude-memory/sync.sh -->

### Machine configuration (private)

<!-- The real ssh config, Claude Code settings/CLAUDE.md/hooks, wsl.conf, .wslconfig and the inventory of tools,
     MCP servers and repos are kept in the private claude-memory repo (machine/files, refreshed by each sync).
     Follow claude-memory/machine/RESTORE.md after this README. -->

## SSH key

mkdir ~/.ssh
<!-- Enter pass phrase when asked -->
ssh-keygen -t rsa -C "elias.ramzi@gmail.com"

eval `ssh-agent`

ssh-add

## Terminal

sudo apt-get install -y terminator

sudo apt-get install -y screen

sudo apt-get install -y tmux

sudo apt-get install -y zsh

cp configs/zshrc ~/.zshrc

cp configs/bash_aliases ~/.bash_aliases

cp configs/antigenrc ~/.antigenrc

cp configs/tmux.conf ~/.tmux.conf

sh -c "$(curl -fsSL https://raw.github.com/robbyrussell/oh-my-zsh/master/tools/install.sh)" --unattended

curl -L git.io/antigen > antigen.zsh

chsh -s /usr/bin/zsh

## Python

### miniforge

wget "https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-$(uname)-$(uname -m).sh" -O /tmp/miniforge.sh

bash /tmp/miniforge.sh -b -u -p ~/miniforge3

rm -f /tmp/miniforge.sh

~/miniforge3/bin/conda init zsh

## Node

<!-- nvm, then node 22 (Claude Code plugins, web-latex-mcp) -->
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/master/install.sh | bash

nvm install 22 && nvm alias default 22

## Git LFS

sudo apt-get install -y git-lfs && git lfs install

## TeX Live (user install, no sudo)

<!-- full scheme in ~/texlive/current, binaries linked into ~/.local/bin -->
wget https://mirror.ctan.org/systems/texlive/tlnet/install-tl-unx.tar.gz -O /tmp/install-tl.tar.gz && mkdir -p /tmp/install-tl && tar -xzf /tmp/install-tl.tar.gz -C /tmp/install-tl --strip-components=1

/tmp/install-tl/install-tl --no-interaction --texdir ~/texlive/current --texuserdir ~/.texlive

ln -s ~/texlive/current/bin/x86_64-linux/* ~/.local/bin/

## step-cli (certificate ssh logins, e.g. CINECA)

wget https://dl.smallstep.com/cli/docs-ssh-login/latest/step-cli_amd64.deb -O /tmp/step-cli_amd64.deb && sudo dpkg -i /tmp/step-cli_amd64.deb

## WSL

<!-- Windows side, %USERPROFILE%\.wslconfig: more memory and swap for WSL, give cached memory back to Windows -->
<!--
[wsl2]
memory=18GB
swap=8GB
[experimental]
autoMemoryReclaim=dropCache
-->

<!-- Then `wsl --shutdown` from Windows. Network settings (/etc/wsl.conf) depend on the employer's VPN: see the private notes. -->
