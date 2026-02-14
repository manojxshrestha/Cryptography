# 🕵️ Cryptography Cheatsheet
## Basic to Advanced for CTF & pentesting

---

## 📌 Table of Contents
1. [Encoding Basics](#1-encoding-basics)
2. [Hashing](#2-hashing)
3. [Classical Ciphers](#3-classical-ciphers)
4. [Modern Encryption](#4-modern-encryption)
5. [CTF Techniques](#5-ctf-techniques)
6. [Quick Reference](#6-quick-reference)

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
# Python
python3 -c "import urllib.parse; print(urllib.parse.quote('hello world'))"
# Output: hello%20world

python3 -c "import urllib.parse; print(urllib.parse.unquote('hello%20world'))"
# Output: hello world
```

### HTML Encoding
```bash
echo "<script>" | python3 -c "import html; print(html.escape('<script>'))"
# Output: &lt;script&gt;

echo "&lt;script&gt;" | python3 -c "import html; print(html.unescape('&lt;script&gt;'))"
# Output: <script>
```

### ASCII
```bash
# Text to ASCII
echo -n "A" | od -An -tx1 | tr -d ' '
# Output: 41

# ASCII to Text
python3 -c "print(chr(65))"
# Output: A

# String to ASCII array
echo "ABC" | python3 -c "import sys; print([ord(c) for c in sys.stdin.read().strip()])"
# Output: [65, 66, 67]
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

### Hash Cracking

#### Hashcat
```bash
# Basic crack
hashcat -m 0 hash.txt wordlist.txt

# Common modes
-m 0    # MD5
-m 100   # SHA1
-m 1400  # SHA256
-m 1700  # SHA512
-m 3200  # bcrypt
-m 13711 # Argon2

# Show results
hashcat -m 0 hash.txt wordlist.txt --show
```

#### John the Ripper
```bash
# From hash file
john --wordlist=wordlist.txt hash.txt

# Format detection
john --format=raw-md5 hash.txt
```

---

## 3. Classical Ciphers

### ROT13
```bash
# Encode/Decode
echo "hello" | tr 'A-Za-z' 'N-ZA-Mn-za-m'
# Output: uryyb

echo "uryyb" | tr 'A-Za-z' 'N-ZA-Mn-za-m'
# Output: hello
```

### Caesar Cipher
```bash
# Try all shifts (1-25)
echo "KHOOR" | python3 -c "
import sys
c = sys.stdin.read().strip()
for i in range(26):
    print(i, ''.join(chr((ord(x)-65-i)%26+65) if x.isupper() else chr((ord(x)-97-i)%26+97) if x.islower() else x) for x in c))
"

# Quick test with shift 3
echo "KHOOR ZRUOG" | python3 -c "
import sys
c = sys.stdin.read().strip()
print(''.join(chr((ord(x)-3)%26+65) if 'A'<=x<='Z' else chr((ord(x)-3)%26+97) if 'a'<=x<='z' else x for x in c))
"
# Output: HELLO WORLD
```

### Atbash
```bash
# A->Z, B->Y, ..., Z->A
echo "HELLO" | tr 'A-Z' 'ZYXWVUTSRQPONMLKJIHGFEDCBA'
# Output: SVOOL
```

### Vigenère Cipher
```bash
# Known key - decrypt
echo " ciphertext" | python3 -c "
import sys
c = sys.stdin.read().strip()
key = 'KEY'
klen = len(key)
print(''.join(chr((ord(c[i])-ord(key[i%klen])+26)%26+65) if c[i].isupper() else chr((ord(c[i])-ord(key[i%klen])+26)%26+97) if c[i].islower() else c[i]) for i in range(len(c))))
"
```

### XOR
```bash
# Single byte XOR
echo "1c0111001f010100061a024b53535009181d" | xxd -r -p | python3 -c "
import sys
data = sys.stdin.buffer.read()
key = 0x00  # Try 0x00-0xff
for b in data:
    print(chr(b ^ key), end='')
"
```

---

## 4. Modern Encryption

### RSA

#### Generate Key Pair
```bash
# Generate RSA key
openssl genrsa -out private.pem 2048

# Extract public key
openssl rsa -in private.pem -pubout -out public.pem

# View key details
openssl rsa -in private.pem -text -noout
```

#### Encrypt/Decrypt
```bash
# Encrypt with public key
openssl rsautl -encrypt -pubin -inkey public.pem -in plaintext.txt -out encrypted.bin

# Decrypt with private key
openssl rsautl -decrypt -inkey private.pem -in encrypted.bin -out decrypted.txt
```

#### Convert PEM to Different Formats
```bash
# PEM to DER
openssl rsa -in private.pem -outform DER -out private.der

# PEM to Hex
openssl rsa -in private.pem -text -noout | head -20
```

### AES

#### Encrypt
```bash
# CBC mode
openssl enc -aes-256-cbc -salt -in file.txt -out file.enc

# Decrypt
openssl enc -aes-256-cbc -d -in file.enc -out file.txt

# CTR mode (no IV needed)
openssl enc -aes-256-ctr -in file.txt -out file.enc -iv 00000000000000000000000000000000 -K $(xxd -p key)
```

---

## 5. CTF Techniques

### Known Plaintext Attack
```bash
# When you know part of plaintext
# XOR ciphertext with known plaintext to recover key
```

### Padding Oracle
```bash
# Use padding-oracle tools
# Such as padbuster
padbuster http://target url encrypted_cookie 16
```

### Hash Length Extension
```bash
# Use hashpump
hashpump -s <known_hash> -d <known_data> -a <additional_data> -k <key_length>
```

### CTF-CryptoTool
```bash
# Multi-cipher decoder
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

## 6. Quick Reference

### Common Encoding Patterns
```bash
# Base64: A-Z, a-z, 0-9, +, / (ends with == or =)
# Base32: A-Z, 2-7 (ends with === or =)
# Hex: 0-9, a-f
# URL: %XX format
# HTML: &lt; &gt; &amp; format
```

### Common Hash Formats
```bash
# MD5: 32 chars hex
# SHA1: 40 chars hex  
# bcrypt: $2a$10$...
# NTLM: 32 chars hex
```

### Online Tools
- CyberChef: https://gchq.github.io/CyberChef/
- Hashes.com: https://hashes.com/
- CrackStation: https://crackstation.net/
- FactorDB: https://factordb.com/

### Essential Tools
```bash
# Install
pip3 install pycipher requests
pip3 install base58 pycryptodome
pip3 install ciphey --break-system-packages
pip3 install codext --break-system-packages

# Tools
# - Ciphey: Auto decode
# - CyberChef: Web-based decode
# - Hashcat: GPU hash cracking
# - John: CPU hash cracking
# - RsaCtfTool: RSA attacks
# - CTF-CryptoTool: Classical ciphers
```

---

## 🎯 Quick Commands During CTF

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

# 8. Auto decode with Ciphey
echo "encoded" | ciphey -

# 9. RSA attack
python3 RsaCtfTool.py --publickey key.pem --attack all
```

---

## 📚 Learning Resources
- [Crypto101](https://www.crypto101.io/)
- [OWASP Cryptographic Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cryptographic_Storage_Cheat_Sheet.html)
- [CTF Wiki Crypto](https://ctf-wiki.org/en/crypto/)
- [HackTricks Crypto](https://book.hacktricks.xyz/cryptography)

---

*Quick Reference Card - For CTF & Live Events*
