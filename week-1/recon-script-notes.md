# recon.sh — Automated Recon Script (Week 1, Day 5)

## Purpose
Manual recon me baar-baar same 2 commands (full port scan, fir service detection) type karna padta hai. Ye script dono steps ek hi command me automate karta hai — sirf target IP dena hai.

## Usage
```bash
chmod +x recon.sh
./recon.sh <target-ip>
```

## Full Script
```bash
#!/bin/bash

if [ -z "$1" ]; then
  echo "Usage: $0 <target-ip>"
  exit 1
fi

TARGET=$1
echo "[+] Starting recon on $TARGET"

echo "[+] Running full port scan..."
nmap -sS -p- --min-rate=1000 -oN nmap-allports.txt $TARGET

echo "[+] Extracting open ports..."
PORTS=$(grep -oP '\d+(?=/tcp open)' nmap-allports.txt | tr '\n' ',' | sed 's/,$//')
echo "[+] Open ports found: $PORTS"

if [ -z "$PORTS" ]; then
  echo "[!] No open ports found. Skipping service detection."
else
  echo "[+] Running service/version detection on open ports..."
  nmap -sC -sV -p$PORTS -oN nmap-services.txt $TARGET
fi

echo "[+] Recon complete. Results saved in nmap-allports.txt and nmap-services.txt"
```

## Line-by-Line Explanation (80/20 — samajhna, rata nahi maarna)

| Line | Kya karta hai | Kyun zaroori hai |
|---|---|---|
| `#!/bin/bash` | Shebang — batata hai ye file bash shell se run hogi | Script ko bina `bash recon.sh` likhe, seedha `./recon.sh` se chalane ke liye zaroori |
| `if [ -z "$1" ]; then ... exit 1; fi` | Check karta hai koi argument (target IP) diya gaya ya nahi | Input validation — bina target ke script run hone se error/confusion bachata hai |
| `TARGET=$1` | Pehla argument ek variable me store karta hai | Baar-baar `$1` likhne ke bajaye readable naam use karna (`$TARGET`) |
| `nmap -sS -p- --min-rate=1000 -oN nmap-allports.txt $TARGET` | Full TCP port range scan karta hai, result file me save karta hai | `-oN` se output save hota hai taaki next step isi file se data nikaal sake |
| `grep -oP '\d+(?=/tcp open)' nmap-allports.txt` | Saved output me se sirf wahi lines pakadta hai jisme "/tcp open" likha hai, aur unme se sirf port number nikaalta hai | `-oP` = Perl regex mode, `\d+` = ek ya zyada digits, `(?=/tcp open)` = lookahead (match tabhi hoga jab aage "/tcp open" likha ho, par usko output me include nahi karega) |
| `tr '\n' ','` | Line breaks ko comma me convert karta hai | Nmap ke `-p` flag ko ports comma-separated chahiye hote hain (jaise `22,80,445`), har port alag line pe nahi |
| `sed 's/,$//'` | Aakhri extra comma hata deta hai | Agar comma end me reh jaye (jaise `22,80,445,`), nmap error de sakta hai |
| `PORTS=$(...)` | Poora command ka output ek variable me store karta hai | Taaki aage usi list ko doosre nmap command me use kar sakein |
| `if [ -z "$PORTS" ]; then ... else ... fi` | Check karta hai PORTS variable khaali hai ya nahi | **Bug fix:** Agar koi open port na mile, dusra nmap command crash hone se bachta hai (empty `-p` flag se error aata hai) |
| `nmap -sC -sV -p$PORTS ...` | Sirf mile hue open ports pe service/version detection karta hai | Pura dobara `-p-` scan karne ke bajaye, sirf relevant ports pe deep scan — time bachata hai |

## Key Lesson from Today's Debugging
Script pehli baar crash hua jab target ke saare ports "filtered" aaye (0 open ports mile) — kyunki code sirf "ports milenge" wala case handle kar raha tha. **Real-world lesson:** Automation scripts me hamesha "edge case" (jaise empty result) handle karna chahiye, warna real engagement me unexpected target behavior pe tool crash ho sakta hai.

## Result on Target (192.168.1.17 — home router)
Is baar scan me saare 65535 ports "filtered" aaye (Day 1 ke 11 open ports is baar nahi dikhe) — router ka firewall/rate-limiting time ke saath differently behave kar raha hai. Ye batata hai ki **ek single scan ka result final nahi maanna chahiye** — network conditions change hoti rehti hain.