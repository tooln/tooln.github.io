### Subfinder
```
go install -v github.com/projectdiscovery/subfinder/v2/cmd/subfinder@latest
```

### Sublist3r
```
sudo apt install sublist3r -y
```

### Amass
```
snap install amass
```

### Assetfinder
```
go install -v github.com/tomnomnom/assetfinder@latest
```

## Chaos
```
go install -v github.com/projectdiscovery/chaos-client/cmd/chaos@latest
```

### crt.sh
```
go install github.com/az7rb/crt.sh/v3@latest
```

### Findomain
```
curl -LO https://github.com/findomain/findomain/releases/latest/download/findomain-linux.zip
unzip findomain-linux.zip
chmod +x findomain
sudo mv findomain /usr/bin/findomain
findomain --help
rm findomain-linux.zip 
```


# Onliner Installer
```
go install github.com/az7rb/crt.sh/v3@latest
curl -LO https://github.com/findomain/findomain/releases/latest/download/findomain-linux.zip && unzip findomain-linux.zip && chmod +x findomain && sudo mv findomain /usr/bin/findomain && findomain --help && rm findomain-linux.zip
go install -v github.com/projectdiscovery/subfinder/v2/cmd/subfinder@latest
sudo apt install sublist3r -y
snap install amass
go install -v github.com/tomnomnom/assetfinder@latest
```
```
for tool in amass chaos assetfinder crt.sh findomain subfinder; do command -v "$tool" >/dev/null 2>&1 && echo "[INSTALLED] $tool" || echo "[MISSING] $tool"; done
```
```
tmux attach -t SUBEnumCycleAmassA
tmux attach -t SUBEnumCycleAmassP
tmux attach -t SUBEnumCycleAssetfinder
tmux attach -t SUBEnumCycleCrtsh
tmux attach -t SUBEnumCycleFindomain
tmux attach -t SUBEnumCycleSubfinder
```
