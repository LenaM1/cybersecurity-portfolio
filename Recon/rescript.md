#!/usr/bin/env bash
# recon.sh - subdomain + port recon for an authorized target
# usage: ./recon.sh test.co.ke

D="$1"                      # take the domain from the first argument
RESOLVER="192.168.92.2"     # VMware NAT gateway (the only DNS that works here)

# Stop if no domain was given
if [ -z "$D" ]; then
    echo "Usage: $0 <domain>"
    exit 1
fi

echo "[*] Finding subdomains for $D"
subfinder -d "$D" -all -silent -o subs.txt

echo "[*] Mapping subdomains to IPs"
dnsx -l subs.txt -a -resp-only -silent -r "$RESOLVER" | sort -u > ips.txt

echo "[*] Keeping only subdomains that resolve"
dnsx -l subs.txt -a -silent -r "$RESOLVER" -o resolved.txt
wc -l subs.txt resolved.txt

echo "[*] Scanning ports"
naabu -list resolved.txt -top-ports 1000 -rate 500 -r "$RESOLVER" -o ports.txt

echo "[*] Fingerprinting services with nmap"
ports=$(cut -d: -f2 ports.txt | sort -un | paste -sd,)
echo "    ports found: $ports"
sudo nmap -sV -sC -p "$ports" -iL resolved.txt -oA services

echo "[*] Done. See services.nmap"