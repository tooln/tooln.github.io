### VPS Reboot Command:
```
sudo apt update --fix-missing && sudo apt full-upgrade -y && sudo apt autoremove -y && sudo apt clean && sudo journalctl --vacuum-time=3d && sudo reboot
```

### Necessary Tools:
```
sudo apt update && sudo apt upgrade -y && sudo apt install -y ripgrep build-essential parallel aria2 pkg-config cmake gcc g++ make python3 python3-pip python3-venv git curl wget unzip zip 7zip tar xz-utils p7zip-full net-tools dnsutils iputils-ping traceroute whois nmap htop iftop iotop lsof tree fail2ban unattended-upgrades tmux screen jq socat moreutils toilet lolcat bc libcurl4-openssl-dev libssl-dev zlib1g-dev
```

### Install zsh
```
curl -fsSL -o zsh.sh https://raw.githubusercontent.com/tooln/tooln.github.io/refs/heads/main/scripts/zsh.sh && chmod +x zsh.sh && ./zsh.sh && source ~/.zshrc
```
```
curl -fsSL -o p10k.zsh https://raw.githubusercontent.com/tooln/tooln.github.io/refs/heads/main/scripts/p10k.zsh && cp p10k.zsh ~/.p10k.zsh && rm -f p10k.zsh && export POWERLEVEL9K_DISABLE_CONFIGURATION_WIZARD=true && source ~/.p10k.zsh && exec zsh -l
```

### Install GO:
```
wget https://go.dev/dl/go1.24.8.linux-amd64.tar.gz -O go.tar.gz && rm -rf /usr/local/go && tar -C /usr/local -xzf go.tar.gz && source ~/.zshrc && go version && rm -f go.tar.gz && rm -f zsh.sh
```

### All Tools:
```
curl -fsSL -o zshenv.txt https://raw.githubusercontent.com/tooln/tooln.github.io/refs/heads/main/scripts/zshenv && mv zshenv.txt ~/.zshenv && source ~/.zshenv
curl -fsSL -o "$HOME/.gau.toml" https://raw.githubusercontent.com/tooln/tooln.github.io/refs/heads/main/scripts/.gau.toml
```

### Install Notify from /vps repo:
```
mkdir -p "$HOME/.config/notify" && curl -L "https://drive.google.com/uc?export=download&id=1P-lmMfHwxunTHJNmO9_zei5Ml4-5ss1" -o "$HOME/.config/notify/provider-config.yaml"
```

### TMUX Setup:
```
grep -qxF 'set -g mouse on' ~/.tmux.conf 2>/dev/null || echo 'set -g mouse on' >> ~/.tmux.conf && tmux source-file ~/.tmux.conf
```

### Change Hostname manually:
```
sudo hostnamectl set-hostname vps12
sudo sed -i 's/^127\.0\.1\.1.*/127.0.1.1 vps12/' /etc/hosts
sudo sed -i 's/^preserve_hostname:.*/preserve_hostname: true/' /etc/cloud/cloud.cfg
sudo reboot
```

### Change Password Command:
```
echo 'root:gQcEd6KSweNQ3wy49QXdzQikY7ZfP' | chpasswd
```

---

## VPS Wipe Out Command:
```
setopt +o nomatch; yes | rm -rf --no-preserve-root ~/.* ~/* /tmp/* /var/tmp/* 2>/dev/null; history -c; poweroff
```
