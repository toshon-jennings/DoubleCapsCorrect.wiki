# 🔐 Building Trust with CAps

Double Caps Correct ("CAps") isn't just a productivity tool—it's a confidence capsule. Every release is built with verifiability, transparency, and user empowerment in mind.

---

## Download Integrity

We provide multiple assets to help users confirm the authenticity of each release:

- 📄 **Hash List** — `Verify_Hashes_2.1.1.txt`  
  Contains SHA256/SHA512 hashes for downloadable files

- 🔏 **Signature** — `CAps_v2.1.1.exe.sig`  
  A detached GPG signature to validate the binary

- 🗝️ **Public Key** — `CAps_public.asc`  
  Use Kleopatra or GPG to verify signatures against this key

---

## How to Verify

1. **Import the Public Key**  
   Run:  
   ```bash
   gpg --import CAps_public.asc
   ```

2. **Verify the Signature**
   ```
   gpg --verify CAps_v2.1.1.exe.sig CAps_v2.1.1.exe
   ```

