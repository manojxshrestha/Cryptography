# 🕵️ Cryptography Cheatsheet
## Basic to Advanced for CTF & pentesting

---

## 📌 Table of Contents
1. [Encoding Basics](#1-encoding-basics)
2. [Hashing](#2-hashing)
3. [Hashcat Modes](#hashcat-modes)
4. [Classical Ciphers](#3-classical-ciphers)
5. [Modern Encryption](#4-modern-encryption)
6. [CTF Techniques](#5-ctf-techniques)
7. [pwnthebox Crypto Suite](#6-pwnthebox-crypto-suite)
8. [Quick Reference](#7-quick-reference)

---

## 1. Encoding Basics

### Base64
```bash
# Encode
echo "hello" | base64
# Output: aGVsbG8=

# Decode
echo "aGVsbG8=" | base64 -d
# Output: hello
```

### Base32
```bash
echo "hello" | base32
echo "JBSWY3DPEHPK3PXP" | base32 -d
```

### Base16 (Hex)
```bash
echo "hello" | xxd -p
# Output: 68656c6c6f0a

echo "68656c6c6f" | xxd -r -p
# Output: hello
```

### URL Encoding
```bash
python3 -c "import urllib.parse; print(urllib.parse.quote('hello world'))"
# Output: hello%20world

python3 -c "import urllib.parse; print(urllib.parse.unquote('hello%20world'))"
# Output: hello world
```

### HTML Encoding
```bash
echo "<script>" | python3 -c "import html; print(html.escape('<script>'))"
# Output: &lt;script&gt;
```

### ASCII
```bash
# Text to ASCII
echo -n "A" | od -An -tx1 | tr -d ' '
# Output: 41

# ASCII to Text
python3 -c "print(chr(65))"
# Output: A
```

---

## 2. Hashing

### Common Hash Types by Length
| Length | Possible Hashes |
|--------|-----------------|
| 32 | MD4, MD5, NTLM, MD2 |
| 40 | SHA1, RIPEMD160 |
| 56 | SHA224, SHA3-224 |
| 64 | SHA256, SHA3-256, GOST |
| 96 | SHA384, SHA3-384 |
| 128 | SHA512, SHA3-512, Whirlpool |

### Special Formats
```bash
# Bcrypt starts with $2a$, $2b$, or $2y$
$2a$10$...

# Argon2
$argon2i$, $argon2d$, $argon2id$

# scrypt
$scrypt$...

# Linux shadow
$6$...
```

### Hash Identification
```bash
# Using hashid
hashid "$hash"

# Using hash-identifier
hash-identifier
```

---

## Hashcat Modes Reference

### ═══════════════════════════════════════════════════════════════════

### MD5 Family
| Mode | Algorithm |
|------|------------|
| 0 | MD5 |
| 3 | MD4 |
| 5 | md5($salt.$pass) |
| 10 | md5(md5(md5($pass))) |
| 20 | md5(md5($salt).$pass) |
| 30 | md5($salt.md5($pass)) |
| 40 | md5($pass.$salt) |
| 50 | md5(md5($pass).$salt) |
| 2100 | MD5(Unix) |

### SHA Family
| Mode | Algorithm |
|------|------------|
| 100 | SHA1 |
| 110 | sha1($salt.$pass) |
| 120 | sha1(md5($pass)) |
| 130 | sha1(sha1($pass)) |
| 140 | sha1($salt.$pass) |
| 150 | sha1($pass.$salt) |
| 500 | SHA256 |
| 600 | sha256($salt.$pass) |
| 1300 | SHA512 |
| 1700 | sha512($salt.$pass) |

### Windows
| Mode | Algorithm |
|------|------------|
| 1000 | NTLM |
| 300 | LM |
| 1100 | Domain Cached Credentials (MSDCC2) |
| 2100 | Domain Cached Credentials2 |

### Modern Hashes
| Mode | Algorithm |
|------|------------|
| 3200 | bcrypt ($2*$, Blowfish) |
| 4000 | phpBB3 |
| 1800 | sha512crypt |
| 12400 | Django (PBKDF2-HMAC-SHA256) |
| 10000 | Django (MD5) |
| 8800 | Android FDE |
| 12900 | Android FDE (Samsung) |
| 13711 | Argon2 |
| 13721 | Argon2 |
| 13722 | Argon2 |
| 12500 | RAR3 |
| 23800 | RAR5 |
| 5600 | RAdmin v2.x |
| 15000 | FileVault 2 |
| 16900 | Ansible Vault |
| 18800 | InfluxDB |
| 13400 | KRB5 |
| 15600 | WinSCP |
| 20600 | Oracle TNS |

### Databases
| Mode | Algorithm |
|------|------------|
| 200 | MySQL323 |
| 300 | MySQL4.1/MySQL5 |
| 3100 | Oracle H: |
| 11200 | MySQL OAUTH |
| 17100 | SSHA256 |
| 17200 | SSHA512 |
| 17300 | SHA3-256 |
| 17400 | SHA3-512 |
| 14000 | DES (Unix) |
| 12400 | BSDi |

### Hash Cracking Examples
```bash
# Basic crack
hashcat -m 0 hash.txt wordlist.txt

# Show results
hashcat -m 0 hash.txt wordlist.txt --show

# With rules
hashcat -m 0 hash.txt wordlist.txt -r rules/best64.rule

# Common modes
-m 0     # MD5
-m 100    # SHA1
-m 500    # SHA256
-m 1300   # SHA512
-m 3200   # bcrypt
-m 13711  # Argon2
-m 1000    # NTLM
-m 300     # MySQL
```

---

## 3. Classical Ciphers

### ROT13
```bash
echo "hello" | tr 'A-Za-z' 'N-ZA-Mn-za-m'
# Output: uryyb
```

### Caesar Cipher
```bash
# Try all shifts
echo "KHOOR" | python3 -c "
import sys
c = sys.stdin.read().strip()
for i in range(26):
    print(i, ''.join(chr((ord(x)-65-i)%26+65) if x.isupper() else chr((ord(x)-97-i)%26+97) if x.islower() else x) for x in c))
"
```

### Atbash
```bash
echo "HELLO" | tr 'A-Z' 'ZYXWVUTSRQPONMLKJIHGFEDCBA'
# Output: SVOOL
```

### Vigenère
```python
# Known key - decrypt
key = "KEY"
```

### XOR
```bash
python3 -c "
data = bytes.fromhex('1c0111001f010100061a024b53535009181d')
key = 0x00
print(''.join(chr(b ^ key) for b in data))
"
```

---

## 4. Modern Encryption

### RSA
```bash
# Generate key
openssl genrsa -out private.pem 2048
openssl rsa -in private.pem -pubout -out public.pem

# Encrypt
openssl rsautl -encrypt -pubin -inkey public.pem -in plaintext.txt -out encrypted.bin

# Decrypt
openssl rsautl -decrypt -inkey private.pem -in encrypted.bin -out decrypted.txt
```

### AES
```bash
# CBC mode
openssl enc -aes-256-cbc -salt -in file.txt -out file.enc

# Decrypt
openssl enc -aes-256-cbc -d -in file.enc -out file.txt
```

---

## 5. CTF Techniques

### CTF-CryptoTool
```bash
cd ~/Tools/CTF-CryptoTool
python3 decoder.py -c "ciphertext"
python3 decoder.py -c "ciphertext" --cipher caesar
```

### RsaCtfTool
```bash
# Attack weak RSA
python3 RsaCtfTool.py --publickey key.pem --uncipherfile cipher.txt

# Wiener's attack
python3 RsaCtfTool.py --publickey key.pem --attack wiener

# Factor with FactorDB
python3 RsaCtfTool.py --publickey key.pem --attack factordb
```

---

## 6. pwnthebox Crypto Suite

### Overview
The pwnthebox framework includes a comprehensive **Crypto Suite** with 12+ tools for cryptography challenges in CTFs and penetration testing.

### Menu Structure

```
Auto Decoders
   C1.  ciphey - Auto decode (base, hex, classical ciphers)
   C2.  codext - Exotic encodings (base91, base65536)

Classical Ciphers
   C3.  ciphey - Classical cipher decoder
   C4.  ctfcryptotool - Multi-cipher brute force

RSA Attacks
   C5.  rsactftool - RSA attack toolkit

Hash Identification
   C6.  hash-identify - Identify hash type

Hash Cracking (Hashcat)
   C7.  MD5/MD4 cracking
   C8.  SHA1/SHA2 cracking
   C9.  bcrypt/scrypt/Argon2
   C10. NTLM/Net-NTLM cracking
   C11. MySQL/PostgreSQL cracking
   C12. Custom hash mode

Tools
   CA.  Install/Update Crypto Tools
```

---

### C1. Ciphey - Auto Decoder

| Aspect | Details |
|--------|---------|
| **What is it?** | Automated decryption tool that automatically detects and decodes encoded text |
| **Why use it?** | Saves time - you paste encrypted text and it automatically detects the encoding/cipher |
| **Supported** | Base64, Base32, Hex, URL encoding, HTML entities, ROT13, Caesar cipher, and many more |
| **How to use** | Run `ciphey.sh`, paste or enter the encoded string, it auto-detects and decodes |
| **CTF Use** | Quick decode challenge text without manually trying each encoding |

**Usage:**
```bash
# Basic usage
ciphey -t "encoded_text"

# From file
ciphey -f file.txt

# Pipe usage
echo "encoded_text" | ciphey -
```

**Example:**
```bash
$ ciphey -t "aGVsbG8="
The answer is: hello
```

---

### C2. Codext - Exotic Encodings

| Aspect | Details |
|--------|---------|
| **What is it?** | Decoder for uncommon/non-standard encodings |
| **Why use it?** | CTFs often use unusual encodings to increase difficulty |
| **Supported** | Base91, Base65536, Base58, Z85, and other esoteric encodings |
| **How to use** | Run `codext.sh`, select encoding type, paste text |
| **CTF Use** | When Ciphey fails, try these exotic encodings |

**Usage:**
```bash
# Decode base91
codext -d base91 "encoded_text"

# Encode to base58
codext -e base58 "plaintext"

# List all available codecs
codext --list
```

**Common Exotic Encodings:**
| Encoding | Characteristics | Use Case |
|----------|-----------------|----------|
| Base91 | Uses 91 chars (more compact than base64) | CTF challenges |
| Base58 | No 0OIl chars (Bitcoin addresses) | Cryptocurrency CTFs |
| Base65536 | Uses Unicode chars | Steganography |
| Z85 | ZeroMQ encoding | Specialized CTFs |

---

### C3. Ciphey - Classical Cipher Decoder

| Aspect | Details |
|--------|---------|
| **What is it?** | Same tool as C1, focused on classical substitution ciphers |
| **Why use it?** | CTFs love ROT13, Caesar, Atbash - these are common crypto challenges |
| **Supported** | ROT13, ROT47, Caesar (all shifts), Atbash, Vigenère (with key) |
| **How to use** | Enter ciphertext, auto-tries all possible shifts |
| **CTF Use** | Decode "Gur pbtengvba vf grfgfuvc" → "The password is secret" |

**Classical Cipher Types:**
| Cipher | Description | Example |
|--------|-------------|---------|
| ROT13 | Rotate 13 positions | hello → uryyb |
| Caesar | Rotate N positions (N=1-25) | hello (N=3) → khoor |
| Atbash | Reverse alphabet | hello → svool |
| ROT47 | Rotate ASCII 33-126 | hello → 2@JJ: |

---

### C4. CTF-CryptoTool - Multi-Cipher Brute Force

| Aspect | Details |
|--------|---------|
| **What is it?** | Tries multiple classical ciphers automatically |
| **Why use it?** | You don't know which cipher was used - let it try all of them |
| **Supported** | 20+ classical ciphers (Affine, Bacon, Bifid, etc.) |
| **How to use** | `echo -e "ciphertext\n\n" \| python3 ctf-cryptotool.sh` |
| **CTF Use** | Paste unknown cipher, get all possible plaintexts |

**Usage:**
```bash
# Auto-detect and decode
echo "ciphertext" | python3 decoder.py

# Specify cipher
echo "ciphertext" | python3 decoder.py --cipher caesar

# Try all ciphers
echo "ciphertext" | python3 decoder.py --all
```

**Supported Ciphers:**
- Caesar (all shifts)
- ROT13, ROT47
- Atbash
- Vigenère
- Affine
- Bacon
- Bifid
- Playfair
- Hill
- ADFGVX
- And 15+ more...

---

### C5. RsaCtfTool - RSA Attack Toolkit

| Aspect | Details |
|--------|---------|
| **What is it?** | Swiss army knife for attacking RSA encryption |
| **Why use it?** | RSA has many attack vectors - this tool tries them all |

**Attack Methods:**
| Attack | Use When |
|--------|----------|
| Wiener's Attack | Weak private exponent (d) |
| Boneh-Durfee | Small private exponent |
| Hastad's Broadcast | Same message, multiple keys |
| Common Factor | Shared prime between keys |
| Franklin-Reiter | Related message attack |
| PKCS#1 v1.5 | Padding oracle |
| FactorDB | Known primes in database |

**Usage:**
```bash
# Decrypt with private key
python3 RsaCtfTool.py --publickey pub.pem --decrypt --uncipherfile cipher.txt

# Extract private key from weak parameters
python3 RsaCtfTool.py --publickey pub.pem --private

# Wiener's attack
python3 RsaCtfTool.py --publickey pub.pem --attack wiener

# Factor using FactorDB
python3 RsaCtfTool.py --publickey pub.pem --attack factordb

# All attacks
python3 RsaCtfTool.py --publickey pub.pem --attack all
```

---

### C6. Hash-Identifier

| Aspect | Details |
|--------|---------|
| **What is it?** | Identifies unknown hash types by analyzing characteristics |
| **Why use it?** | You can't crack a hash if you don't know its type! |
| **How it works** | Analyzes length, character set, format |
| **Supported** | 50+ hash types (MD5, SHA1, SHA256, bcrypt, NTLM, MySQL, etc.) |
| **How to use** | Run `hash-identify.sh`, paste hash, get possible types |
| **CTF Use** | Hash in password capture challenge → identify → crack with correct tool |

**Usage:**
```bash
# Interactive mode
hash-identifier
# Enter hash when prompted

# Non-interactive
hashid -m "5d41402abc4b2a76b9719d911017c592"  # -m shows mode numbers
```

**Hash Identification by Format:**
| Hash | Format | Example |
|------|--------|---------|
| MD5 | 32 hex chars | 5d41402abc4b2a76b9719d911017c592 |
| SHA1 | 40 hex chars | aaf4c61ddcc5e8a2dabede0f3b482cd9 |
| SHA256 | 64 hex chars | 2cf24dba5fb0a30e26e83b2ac5b9e29e1 |
| bcrypt | Starts $2a$/$2b$/$2y$ | $2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p |
| NTLM | 32 hex chars | b4b9b02e6f09a9bd760f388b95051e63 |

---

### C7-C12. Hash Cracking (Hashcat)

| Option | Hash Type | Hashcat Mode | Command |
|--------|-----------|--------------|---------|
| C7 | MD5 | 0 | `hashcat -m 0 hash.txt wordlist.txt` |
| C7 | MD4 | 3 | `hashcat -m 3 hash.txt wordlist.txt` |
| C8 | SHA1 | 100 | `hashcat -m 100 hash.txt wordlist.txt` |
| C8 | SHA256 | 500 | `hashcat -m 500 hash.txt wordlist.txt` |
| C8 | SHA512 | 1300 | `hashcat -m 1300 hash.txt wordlist.txt` |
| C9 | bcrypt | 3200 | `hashcat -m 3200 hash.txt wordlist.txt` |
| C9 | scrypt | 15700 | `hashcat -m 15700 hash.txt wordlist.txt` |
| C9 | Argon2 | 13711 | `hashcat -m 13711 hash.txt wordlist.txt` |
| C10 | NTLM | 1000 | `hashcat -m 1000 hash.txt wordlist.txt` |
| C10 | Net-NTLMv1 | 5500 | `hashcat -m 5500 hash.txt wordlist.txt` |
| C10 | Net-NTLMv2 | 5600 | `hashcat -m 5600 hash.txt wordlist.txt` |
| C11 | MySQL323 | 200 | `hashcat -m 200 hash.txt wordlist.txt` |
| C11 | MySQL4.1/5 | 300 | `hashcat -m 300 hash.txt wordlist.txt` |
| C11 | PostgreSQL | 12 | `hashcat -m 12 hash.txt wordlist.txt` |
| C12 | Custom | varies | Define custom mode |

**Hashcat Options:**
```bash
# Basic crack
hashcat -m 0 hash.txt wordlist.txt

# Show cracked passwords
hashcat -m 0 hash.txt wordlist.txt --show

# Use rules
hashcat -m 0 hash.txt wordlist.txt -r rules/best64.rule

# GPU acceleration
hashcat -m 0 hash.txt wordlist.txt -D 1

# Dictionary attack
hashcat -m 0 hash.txt wordlist.txt -a 0

# Brute force
hashcat -m 0 hash.txt -a 3 ?a?a?a?a
```

---

### CA. Install/Update Crypto Tools

| Aspect | Details |
|--------|---------|
| **What it does** | Installs all crypto tools and dependencies |
| **Tools installed** | Ciphey, RsaCtfTool, CTF-CryptoTool, hashcat |
| **Dependencies** | Python3, pip, various Python modules |
| **How to use** | Run `install.sh` from crypto suite |

**Installation:**
```bash
cd Crypto
bash install.sh
```

---

## 7. Quick Reference

### Common Encoding Patterns
```bash
# Base64: A-Z, a-z, 0-9, +, / (ends with == or =)
# Base32: A-Z, 2-7 (ends with === or =)
# Hex: 0-9, a-f
# URL: %XX format
```

### Quick Commands
```bash
# 1. Identify encoding
file suspicious.txt
xxd suspicious.txt

# 2. Try base64
echo "string" | base64 -d

# 3. Try hex
echo "string" | xxd -r -p

# 4. Try ROT13
echo "string" | tr 'A-Za-z' 'N-ZA-Mn-za-m'

# 5. Identify hash
hashid "hash"

# 6. Crack with hashcat
hashcat -m 0 hash.txt wordlist.txt

# 7. Crack with john
john --wordlist=wordlist.txt hash.txt

# 8. Auto decode
echo "encoded" | ciphey -

# 9. RSA attack
python3 RsaCtfTool.py --publickey key.pem --attack all
```

### Online Tools
- CyberChef: https://gchq.github.io/CyberChef/
- CrackStation: https://crackstation.net/
- FactorDB: https://factordb.com/

### Essential Tools
```bash
# Install
pip3 install pycipher requests
pip3 install base58 pycryptodome
pip3 install ciphey --break-system-packages
pip3 install codext --break-system-packages
sudo apt install hashcat john
```

---

## 🎯 Quick Hashcat Menu

| Need to crack | Use mode |
|---------------|----------|
| MD5 hash | `-m 0` |
| SHA1 hash | `-m 100` |
| SHA256 hash | `-m 500` |
| SHA512 hash | `-m 1300` |
| bcrypt | `-m 3200` |
| Argon2 | `-m 13711` |
| NTLM (Windows) | `-m 1000` |
| MySQL | `-m 300` |
| Unix DES | `-m 1500` |
| Oracle | `-m 3100` |

---

*Quick Reference Card - For CTF & Live Events*
*Good luck! 🎉*
