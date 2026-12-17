## VPS Reboot Command:
```
sudo apt update --fix-missing && sudo apt full-upgrade -y && sudo apt autoremove -y && sudo apt clean && sudo journalctl --vacuum-time=3d && sudo reboot
```

## vpsMesh Loop Runner:
```
for n in V2secretFuzzer secretFuzzer DBsecretFuzzer NMsecretFuzzer; do s="vpsMesh_$n"; if ! tmux has-session -t "$s" 2>/dev/null; then d=$(find ~ -type d -name "$n*" -print -quit); [ -z "$d" ] && continue; (cd "$d" && tmux new-session -d -s "$s" "./run.sh"); fi; while tmux has-session -t "$s" 2>/dev/null; do sleep 5; done; done
```

## Zip/Unzip all folder into each name:
```
7z a -t7z -mx=9 -m0=lzma2 -mmt=on folder.7z folder/
```
```
for d in */; do 7z a -t7z -mx=9 -m0=lzma2 -mmt=on "${d%/}.7z" "$d"; done
```
```
printf '%s\0' *.7z | xargs -0 -n1 -P8 7z x -y -bd
```

## Merge multiple big files at once
```
LC_ALL=C sort -u -S 24G -T /tmp *.txt -o all
```

## Filter out all non-html urls
```
grep -Eiv '\.(js|css|jpg|jpeg|png|gif|svg|webp|ico|woff|woff2|ttf|eot|mp3|mp4|avi|mov|pdf|zip|rar|7z|tar|gz|json|xml)(\?|$)' urls.txt > all_valid_urls.txt
```

## Remove SMTP related templates from Nuclei Templates
```
grep -R -l -i -E "smtp|ehlo|helo|mail from|rcpt to|port 25" . | xargs rm -f
```

## WEBIntel Commands:
```
for d in Spider*/; do echo "$d: $(find "$d" -mindepth 1 | wc -l) items"; done
```

## Filter Nuclei Output:
```
cat output.txt | grep -vE "weak-cipher-suites|self-signed-ssl|untrusted-root-certificate|kubernetes-fake-certificate|expired-ssl|cloudflare-transform-via-url-injection|tomcat-stacktraces"
```

## Find specific dir and run command
```
cd "$(find ~ -type d -name "vpsMeshFolder*" -print -quit)" && tmux new-session -d -s vpsMeshFolderSessionName "./run.sh"
```
```
cd "$(find ~ -type d -name worker* -print -quit)" && ls
```
