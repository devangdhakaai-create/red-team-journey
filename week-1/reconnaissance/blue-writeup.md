# Blue (TryHackMe) — Recon & Enumeration Writeup

**Room:** Blue | **Target:** `10.49.132.168` | **Attacker:** TryHackMe AttackBox

---

## Target Info
- **IP:** 10.49.132.168
- **Hostname:** WIN-JO6REVNMMMP
- **OS:** Windows Server 2012 R2 Datacenter (Build 9600)
- **Workgroup:** WORKGROUP (standalone machine, Active Directory domain nahi hai)

---

## What We Did & Why

### 1. Full port scan
```bash
nmap -sS -p- --min-rate=1000 10.49.132.168
```
**Kyun:** Sabse pehla step hamesha yahi hota hai — poore 65535 ports check karna ki kaunse open hain. Bina ye kiye, pata hi nahi chalega target pe kya-kya attack surface hai.

**Mila:** 13 open ports — jisme SMB (445), RDP (3389), WinRM (5985), aur kai RPC ports (49xxx range) shaamil hain.

---

### 2. Service/version detection
```bash
nmap -sC -sV -p<ports> 10.49.132.168
```
**Kyun:** Sirf "port open hai" kaafi nahi — exact version jaane bina pata nahi chalega konsi vulnerability apply hoti hai. Yahi step hai jo "guessing" ko "targeted attack" me badalta hai.

**Mila:** Windows Server 2012 R2 confirm hua, aur do important security details:
- **SMB message signing: disabled** — ye tool ne khud flag kiya "(dangerous, but default)"
- NetBIOS name aur workgroup info bhi exposed thi (anonymous recon se hi mil gaya)

---

### 3. SMB share enumeration
```bash
smbclient -L //10.49.132.168/ -N
```
**Kyun:** Pata karna tha ki SMB pe koi publicly accessible shares hain ya nahi, bina kisi credential ke (`-N` = null/anonymous session).

**Mila:** Anonymous login **successful** hua (login allow hua bina password ke) — lekin SMB1 disabled hone ki wajah se share list empty aayi.

---

### 4. SMB vulnerability scan (MS17-010 / EternalBlue check)
```bash
nmap --script smb-vuln* -p445 10.49.132.168
```
**Kyun:** "Blue" room ka naam hi is specific vulnerability se jud chuka hai — MS17-010, jo 2017 ke EternalBlue exploit aur WannaCry ransomware ki wajah bana tha. Ye script check karta hai ki target us exact weakness ke against vulnerable hai ya nahi.

**Mila:** **VULNERABLE** — `CVE-2017-0143` confirm hua, Risk factor: **HIGH**.

---

## Red Flags Found (Causes & Impact)

| Red Flag | Cause | Impact |
|---|---|---|
| **Anonymous SMB login allowed** | SMB server null session restrict nahi kar raha | Attacker bina kisi credential ke server se connect ho sakta hai, further info-gathering possible |
| **SMB message signing disabled** | Default/insecure server configuration | Man-in-the-middle attacks possible — attacker SMB traffic ko intercept/relay kar sakta hai (jaise NTLM relay attacks) |
| **MS17-010 (EternalBlue) — CVE-2017-0143** | 2017 me patch release hua tha, par ye system **unpatched** hai | **Critical** — ye Remote Code Execution (RCE) vulnerability hai, matlab attacker bina kisi authentication ke seedha system pe code execute kar sakta hai (yahi vulnerability WannaCry worldwide ransomware outbreak ki wajah bani thi) |
| **Old Windows Server 2012 R2** | End-of-support ke kareeb / legacy OS | Legacy systems me patches miss hona common hota hai, attack surface naturally bada hota hai |

---

## Next-Step Hypothesis (exploitation abhi nahi kiya)

Target **MS17-010 (EternalBlue)** ke against clearly vulnerable hai — ye ek well-documented, publicly-known RCE vulnerability hai. Agle step me (authorized lab environment me hi) is vulnerability ka use karke initial access lene ka attempt hoga — ye Week 3 (Exploitation) ka topic hai, isliye abhi yahi documentation tak limit rakhte hain.

---

## Key Lesson (80/20 Takeaway)

Is poore exercise ne dikhaya ki **real-world findings kitni jaldi layer-by-layer khulte hain**:
1. Port scan se pata chala **kya chal raha hai**
2. Version detection se pata chala **exact OS/version kya hai**
3. Anonymous SMB access se pata chala **weak configuration hai**
4. Targeted vulnerability scan se confirm hua **exploitable weakness hai**

Yahi exact flow — **recon → enum → vulnerability identification** — har real red team engagement ka core hota hai, chahe target chhota ho ya bada.
