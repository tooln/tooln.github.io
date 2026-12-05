
## Installation
```
sudo apt update && sudo apt install -y pipx && pipx ensurepath && pipx install waymore && waymore --version
```
```
go install github.com/tomnomnom/waybackurls@latest
go install github.com/lc/gau/v2/cmd/gau@latest
go install github.com/projectdiscovery/subfinder/v2/cmd/subfinder@latest
go install github.com/projectdiscovery/httpx/cmd/httpx@latest
go install github.com/projectdiscovery/katana/cmd/katana@latest
```
```
snap install amass
```

## Checking:
```
for t in waybackurls subfinder amass httpx katana waymore gau curl sort timeout grep xargs tr wc date; do command -v "$t" >/dev/null 2>&1 || { [[ "$t" == gau && -x "$HOME/go/bin/gau" ]]; } && echo "[✓] Installed $t" || echo "[✗] Missing $t"; done
```
