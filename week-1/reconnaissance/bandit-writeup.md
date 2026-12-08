# OverTheWire Bandit Writeup — Levels 0 to 10

**Goal:** Linux fundamentals (permissions, file handling, search, encoding) hands-on practice karna — Week 1, Day 4 ka task.

---

## Level 0 → 1: Basic login + file read
```bash
ssh bandit0@bandit.labs.overthewire.org -p 2220
cat readme
```
**Why:** Pehla step hamesha simple hota hai — login karo, directory dekho, file padho. `cat` kisi bhi text file ka content print karta hai.

---

## Level 1 → 2: Filename jo `-` se start hota hai
```bash
cat ./-
```
**Why:** Agar filename `-` se start ho, shell usse command flag samajh sakti hai. `./` prefix explicitly batata hai "ye current directory ki file hai, flag nahi."

---

## Level 2 → 3: Filename me spaces
```bash
cat "./--spaces in this filename--"
```
**Why:** Space wale filenames quotes ke bina multiple separate arguments ban jaate hain shell ke liye. Quotes use karke poora naam ek single argument banta hai. `./` bhi zaroori tha kyunki naam `--` se shuru ho raha tha.

---

## Level 3 → 4: Hidden file dhoondhna
```bash
cd inhere
ls -la
cat ...Hiding-From-You
```
**Why:** `ls -la` hidden files bhi dikhata hai (jo `.` se start hote hain) — normal `ls` unhe skip kar deta hai.

---

## Level 4 → 5: Sahi file type pehchanna
```bash
cd inhere
file ./-file*
cat ./-fileXX
```
**Why:** Directory me kai files thi, lekin sirf ek "ASCII text" (human-readable) thi, baaki binary/garbage data. `file` command har file ka type batata hai — isse galat file padhne ka time waste nahi hota.

---

## Level 5 → 6: Size + permission ke basis pe file dhoondhna
```bash
find . -type f -size 1033c ! -executable
```
**Why:** 20+ nested folders manually check karna waste hai. `find` deep search karta hai:
- `-type f` → sirf files (directories nahi)
- `-size 1033c` → exactly 1033 bytes
- `! -executable` → executable files exclude karo

---

## Level 6 → 7: Poore filesystem me search (ownership ke basis pe)
```bash
find / -user bandit7 -group bandit6 -size 33c 2>/dev/null
```
**Why:** Is baar password poore system (`/`) me kahi bhi ho sakta tha. `-user` aur `-group` se owner/group match kiya, `-size 33c` se exact size. `2>/dev/null` zaroori tha kyunki `/` me search karte waqt bahut saari "permission denied" errors aati hain — unhe hide karke sirf useful output dekhna.

---

## Level 7 → 8: Bade text file me specific word dhoondhna
```bash
grep millionth data.txt
```
**Why:** File bahut badi thi, `cat` se poora dikhana impractical. `grep` sirf wahi lines dikhata hai jisme diya gaya word/pattern match ho — fast aur targeted search.

> **Real-life note:** Pattern/word kya use karna hai, ye level ke description/clue se mila (yahan "millionth" diya gaya tha). Real scenarios me ye context se aata hai — jaise logs me error dhoondhna ho toh `grep "error"`, config me password dhoondhna ho toh `grep "password"`. `grep` sirf filtering tool hai; **kya dhoondhna hai** ye task/context decide karta hai, random guessing nahi.

---

## Level 8 → 9: Sirf ek baar aane wali unique line dhoondhna
```bash
sort data.txt | uniq -u
```
**Why:** `uniq -u` sirf **adjacent (paas-paas wali)** duplicate lines compare karta hai. Agar data unsorted ho, same line file me alag jagah bikhri ho sakti hai aur `uniq` unhe duplicate nahi pehchanega. Isliye pehle `sort` se same lines ko ek saath laaya, phir `uniq -u` se sirf wo line nikaali jo sirf ek hi baar aayi.

---

## Level 9 → 10: Binary file me readable text + pattern dhoondhna
```bash
strings data.txt | grep "="
```
**Why:** File mostly binary/garbage data thi. `strings` sirf human-readable (printable) text nikaalta hai binary data me se. Level ka clue tha "preceded by several `=` characters" — isliye `grep "="` se sirf wahi lines filter ki jisme `=` signs the.

---

## Level 10 → 11: Base64 decode karna
```bash
base64 -d data.txt
```
**Why:** Base64 ek encoding scheme hai (encryption nahi) jo text ko letters/numbers me convert karta hai readability chhupane ke liye. `-d` flag se wapas original readable text milta hai — koi key/password nahi chahiye, sirf decode karna hai.

---

## Overall 80/20 Takeaways (Levels 0–10)

| Concept | Command(s) | Real-World Use |
|---|---|---|
| Special filenames (`-`, spaces) | `./`, quotes | Scripts/filenames handle karna jo normal commands confuse karte hain |
| Hidden files | `ls -la` | Config files, dotfiles dhoondhna jo normal listing me nahi dikhte |
| File type identification | `file` | Galat file type pe time waste na karna |
| Targeted search (size/owner) | `find` | Specific files poore filesystem me dhoondhna (privesc me bhi kaam aata hai) |
| Pattern search | `grep` | Logs, configs, output me specific info dhoondhna — **pattern context se aata hai** |
| Duplicate/unique detection | `sort` + `uniq` | Data cleaning, log analysis |
| Binary analysis | `strings` | Binary files me chhupi readable info nikaalna |
| Encoding vs encryption | `base64 -d` | Encoded (not encrypted) data ko samajhna — security assessments me common |

**Core lesson:** Linux fundamentals sirf commands rata ke nahi, **"kya chahiye, kaunsa tool sahi hai"** samajh ke seekhna chahiye — yahi approach privesc aur real red teaming me transfer hoti hai.
