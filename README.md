# Cybersecurity-at-Networkwalks-Week-03-Project-
# PDF Password Cracking Lab — John the Ripper / Johnny

A walkthrough of cracking a password-protected PDF using John the Ripper (JTR), its GUI front-end Johnny, and two free online tools from Networkwalks Academy. Completed as part of a cybersecurity/ethical hacking learning exercise.

## 📖 Background

Password cracking is the process of recovering a password from stored data or a protected file. Security professionals use it to test how strong a password is and to demonstrate why weak passwords are risky — if a password is short or common, it can be found quickly, which proves the need for strong, unique passwords.

Many file types — PDF, ZIP, and Office documents — can be password-protected. When a file is locked, its password isn't stored in plain text; instead a **hash** (a scrambled representation of the password) is stored. To recover the password, you:

1. Extract the hash from the locked file.
2. Run the hash through a cracking tool that tries candidate passwords until it finds a match.

### Tools used

- **John the Ripper (JTR)** — a widely used password cracking tool for security testing. Originally built for Unix, it now runs on Windows, Linux, and macOS, and can crack many hash types as well as unlock password-protected PDF, ZIP, and Office files.
- **Johnny** — the graphical front-end for John the Ripper, giving a point-and-click interface so beginners can use JTR without memorizing command-line syntax.
- **Networkwalks Hash Calculator** — a free, browser-based tool that extracts a crackable (pdf2john/hashcat-compatible) hash from a locked PDF, parsed locally in the browser.
- **Networkwalks Password Cracker** — a free, browser-based tool that brute-forces/dictionary-attacks the extracted hash to recover the original password.

## 🧪 Lab Walkthrough

### 1. Load the locked PDF into Johnny
Opened the password-protected PDF in Johnny, which identified the PDF format and displayed the extracted hash (`$pdf$4*4*128*...`), initially showing 0% progress with the password uncracked.

![Johnny loaded with hash](https://github.com/mkssekoala-pixel/Cybersecurity-at-Networkwalks-Week-03-Project-/blob/ed5fef278d3b983f7f3490f28f7713002cfe6c69/-01-jonny.png)

### 2. Crack the hash with Johnny
Ran the attack in Johnny. It successfully cracked the password, reaching 100% (1/1 cracked) and recovering the password `good-luck`.

![Johnny cracked password](https://github.com/mkssekoala-pixel/Cybersecurity-at-Networkwalks-Week-03-Project-/blob/ed5fef278d3b983f7f3490f28f7713002cfe6c69/-02-jonny.png)

### 3. Extract the hash using an online tool
As an alternative/verification method, uploaded the same locked PDF to the **Online HashCrack** PDF Hash Extractor, which produced the same `$pdf$4*4*128*-1028*1*16*...` hash used by pdf2john/hashcat.

![Online hash extractor](https://github.com/mkssekoala-pixel/Cybersecurity-at-Networkwalks-Week-03-Project-/blob/ed5fef278d3b983f7f3490f28f7713002cfe6c69/-03-hashcrack.png)

### 4. Unlock the PDF and capture the flag
Using the recovered password, opened the PDF to reveal the completion flag:
```
nw{cybersecurity_flag_captured_2608}
```

![Flag captured](https://github.com/mkssekoala-pixel/Cybersecurity-at-Networkwalks-Week-03-Project-/blob/ed5fef278d3b983f7f3490f28f7713002cfe6c69/-04-flag.png)

### 5. Cross-check with Networkwalks Hash Calculator
Used the Networkwalks Hash Calculator (runs entirely client-side — the PDF is parsed locally, nothing is uploaded) to extract the same hash and confirm the PDF's revision/version/key length details (R4, V4, 128-bit).

![Networkwalks hash calculator](https://github.com/mkssekoala-pixel/Cybersecurity-at-Networkwalks-Week-03-Project-/blob/ed5fef278d3b983f7f3490f28f7713002cfe6c69/-05-Nwhachcrack.png)

### 6. Crack the password with Networkwalks Password Cracker
Fed the extracted hash into the Networkwalks Password Cracker, which tried a wordlist of common passwords and matched `good-luck` as the correct password — confirming the result from Johnny.

![Networkwalks password cracker result](https://github.com/mkssekoala-pixel/Cybersecurity-at-Networkwalks-Week-03-Project-/blob/ed5fef278d3b983f7f3490f28f7713002cfe6c69/-06-Nwpasscrack.png)

## ✅ Key Takeaways

- A locked PDF's password is never stored directly — it's represented by a hash that must be extracted before it can be cracked.
- Common or short passwords (like `good-luck`) are cracked almost instantly against a small wordlist, which is exactly why weak passwords are a security risk.
- The same result can be reached two ways — a local GUI tool (Johnny/JTR) or free browser-based tools — which is useful for verifying findings in an authorized test.
- All tools here should only be used on files you own or have explicit permission to test.

## ⚠️ Disclaimer

This repository is for **educational purposes only**, documenting a personal cybersecurity training exercise. Only attempt password recovery on files and systems you own or are explicitly authorized to test.

## 🛠️ Tools Referenced

- [John the Ripper](https://www.openwall.com/john/)
- [Johnny (JTR GUI)](https://openwall.info/wiki/john/johnny)
- [Networkwalks Academy](https://networkwalks.com/) — free Hash Calculator and Password Cracker tools
