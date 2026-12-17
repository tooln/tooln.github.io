### PC Shutdown Command:
```
sudo apt update && sudo apt upgrade -y && sudo apt autoremove -y && sudo apt clean && sudo journalctl --vacuum-time=3d && sudo find /tmp /var/tmp -mindepth 1 -delete && sudo systemctl poweroff -i
```

### Necessary Tools:
```
sudo apt update && sudo apt upgrade -y && sudo apt install -y \
build-essential parallel pkg-config cmake gcc g++ make \
python3 python3-pip python3-venv \
git curl wget \
unzip zip 7zip tar xz-utils p7zip-full \
net-tools dnsutils iputils-ping traceroute whois nmap \
htop iftop iotop lsof tree \
fail2ban unattended-upgrades \
tmux screen jq socat moreutils \
toilet lolcat bc net-tools \
libcurl4-openssl-dev libssl-dev zlib1g-dev
```

### Change SHELL to Gnome:
```
sudo apt update
sudo apt upgrade -y
sudo apt install gnome-terminal -y
gnome-terminal --version
```
```
sudo update-alternatives --config x-terminal-emulator
```

### Golang Installation:
```
sudo apt install golang-go
go version
```

### Install ZSH using zsh_script_pc.md File

```
cat <<'EOF' >> ~/.zshrc

# >>> Go environment setup >>>
export GOROOT=/usr/local/go
export GOPATH=$HOME/go
export PATH=$PATH:$GOROOT/bin:$GOPATH/bin
# <<< Go environment setup <<<
EOF

source ~/.zshrc
```

### Gnom Shell Extension:
```
sudo apt install gnome-tweaks
sudo apt install gnome-shell-extensions
sudo apt install gnome-shell-extension-prefs
sudo apt install gnome-extensions-app
```
