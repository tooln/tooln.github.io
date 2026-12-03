### Print the diff
```
grep -Fvx -f old.txt new.txt > nuclei.txt
```

---

### Prepare VENV
```
python3 -m venv venv && source venv/bin/activate && pip install tldextract
```

### Sort same host together: secretFuzzer
```
sed -E $'s/\x1B\\[[0-9;]*[[:alpha:]]//g' nuclei.txt | python3 -c 'import sys,tldextract; [(lambda r,l: print(f"{r}\t{l}"))(tldextract.extract(next(x for x in l.split() if x.startswith(("http://","https://")))).top_domain_under_public_suffix,l.rstrip()) for l in sys.stdin]' | sort -t $'\t' -k1,1 | cut -f2- > tmp.txt && mv -f tmp.txt nuclei.txt
```

### Make Output colorful: secretFuzzer
```
awk '{line=$0;match(line,/^\[[^]]+\]/);f=substr(line,RSTART,RLENGTH);sub(/^\[/,"",f);sub(/\]$/,"",f);split(f,p,":");printf "\033[1;35m[%s\033[0m:\033[1;36m%s]\033[0m ",p[1],p[2];line=substr(line,RSTART+RLENGTH+1);match(line,/^\[[^]]+\]/);line=substr(line,RSTART+RLENGTH+1);match(line,/^\[[^]]+\]/);line=substr(line,RSTART+RLENGTH+1);match(line,/^https?:\/\/[^ ]+/);printf "\033[1;33m%s\033[0m ",substr(line,RSTART,RLENGTH);line=substr(line,RSTART+RLENGTH+1);match(line,/^\[[^]]+\]/);printf "\033[32m%s\033[0m ",substr(line,RSTART,RLENGTH);line=substr(line,RSTART+RLENGTH+1);printf "\033[1;95m%s\033[0m\n",line}' nuclei.txt > tmp.txt && mv -f tmp.txt nuclei.txt
```

---

### Sort same host together: Nuclei
```
python3 -c 'import sys,re,tldextract;e=tldextract.TLDExtract(suffix_list_urls=None);a=set();[(lambda h,l:a.add((e(h).top_domain_under_public_suffix if h else "zzzz",h,l)))(re.sub(r":\d+$","",((m.group(1) if (m:=re.search(r"https?://([^/\s]+)",l)) else p.group(1) if (p:=re.match(r"^\[[^]]+\]\s+\[[^]]+\]\s+\[[^]]+\]\s+(\S+)",l)) else ""))),l.rstrip("\n")) for l in sys.stdin];[print(l) for _,_,l in sorted(a)]' < <(sed -E $'s/\x1B\[[0-9;]*[[:alpha:]]//g' nuclei.txt) > tmp.txt && mv -f tmp.txt nuclei.txt
```

### Make Output colorful: Nuclei
```
awk '{line=$0;match(line,/^\[[^]]+\]/);n=RLENGTH;printf "\033[1;35m%s\033[0m ",substr(line,1,n);line=substr(line,n+2);match(line,/^\[[^]]+\]/);n=RLENGTH;printf "\033[1;36m%s\033[0m ",substr(line,1,n);line=substr(line,n+2);match(line,/^\[[^]]+\]/);n=RLENGTH;s=substr(line,2,n-2);c="\033[1;32m";if(s=="critical")c="\033[1;31m";else if(s=="high")c="\033[1;33m";else if(s=="medium")c="\033[1;35m";else if(s=="unknown")c="\033[1;90m";printf "%s[%s]\033[0m ",c,s;line=substr(line,n+2);match(line,/(\[.*\])$/);if(RSTART>0){e=substr(line,RSTART);line=substr(line,1,RSTART-1);sub(/[[:space:]]+$/,"",line);printf "\033[1;33m%s\033[0m",line;printf " \033[1;95m%s\033[0m\n",e}else printf "\033[1;33m%s\033[0m\n",line}' nuclei.txt > tmp.txt && mv -f tmp.txt nuclei.txt

```

---

### Extract only URLs:
```
grep -oE 'https?://[^[:space:]]+' nuclei.txt
```

### Calculate Hosts count in nuclei.txt
```
sed -E $'s/\x1B\\[[0-9;]*[[:alpha:]]//g' nuclei.txt | awk '{for(i=1;i<=NF;i++) if($i ~ /^https?:\/\//){print $i; break}}' | sed -E 's#https?://([^/]+).*#\1#' | python3 -c 'import sys,tldextract; from collections import Counter; c=Counter(tldextract.extract(x.strip()).top_domain_under_public_suffix for x in sys.stdin if x.strip()); print("\n".join(f"{n:6} {d}" for d,n in c.most_common()))'
```

### Resume ./run.sh
```
tmux new-session -d -s vpsMesh_V2secretFuzzer "./run.sh"
```

### Count Bugs based on Name:
```
sed -E 's/\x1B\[[0-9;]*[[:alpha:]]//g' output.txt | grep -oE '^\[[^]]+\]' | tr -d '[]' | sort | uniq -c | sort -rn
```
