# 🧪 Download + Verification Guide

CAps prioritizes user trust and download integrity. This guide walks you through how to confirm your download hasn’t been tampered with—and that it came directly from the CAps author.

---

## ✅ What You'll Need

- `CAps_v2.1.1.exe` — the executable you're verifying  
- `CAps_v2.1.1.exe.sig` — the GPG signature file  
- `CAps_public.asc` — our public key (used for verification)  
- `Verify_Hashes_2.1.1.txt` — a list of SHA256/SHA512 hashes for the release

---

## 🔐 Step 1: Import the Public Key

Use GPG or Kleopatra to add the CAps public key to your keyring:

```bash
gpg --import CAps_public.asc
```

This allows your system to recognize signatures made by CAps and validate their authenticity.

## 📍 Step 2: Verify the Signature
Run this command to confirm the .sig file matches the binary:
gpg --verify CAps_v2.1.1.exe.sig CAps_v2.1.1.exe


If the signature is valid and tied to the CAps public key, you’ll see an output like:
Good signature from "CAps Release Key <caps@trust.local>"


⚠️ If you see a “WARNING: This key is not certified with a trusted signature,” that’s normal unless you've manually set the key as trusted. The signature itself is still valid.


🧪 Step 3: Check the Hash
Confirm the downloaded file matches our published hash values:
On Windows:
certutil -hashfile CAps_v2.1.1.exe SHA256


Compare the result to Verify_Hashes_2.1.1.txt.
On macOS/Linux:
shasum -a 256 CAps_v2.1.1.exe


If the hash output matches what’s in the verification file, you’re good to go.


📎 Related Files
| File Name | Purpose | 
| CAps_v2.1.1.exe | The main application | 
| CAps_v2.1.1.exe.sig | GPG signature for verification | 
| CAps_public.asc | CAps public key (import into GPG/Kleopatra) | 
| Verify_Hashes_2.1.1.txt | Official hash values for all downloads | 



🕰️ Optional (Coming Soon): Verify Timestamp
Future CAps releases may include .ots timestamp files to prove when an asset was cryptographically sealed. Stay tuned for instructions.

📘 Additional Resources
- Homepage & Download Portal
- verify.html Trust Guide
- CAps GitHub Repo
