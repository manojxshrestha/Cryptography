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
7. [Quick Reference](#6-quick-reference)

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

tfTool
```### RsaCbash
# Attack weak RSA
python3 RsaCtfTool.py --publickey key.pem --uncipherfile cipher.txt

# Wiener's attack
python3 RsaCtfTool.py --publickey key.pem --attack wiener

# Factor with FactorDB
python3 RsaCtfTool.py --publickey key.pem --attack factordb
```

---

## 6. Quick Reference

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
