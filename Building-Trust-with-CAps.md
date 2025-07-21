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

3. **Check the Hashes**
   ```
   certutil -hashfile CAps_v2.1.1.exe SHA256
   ```

4. **Cross-Reference with ```Verify_Hashes_2.1.1.txt```**
   ```
   certutil -hashfile CAps_v2.1.1.exe SHA256
   ```
🕰️ ###**Coming Soon**

We plan to support OpenTimestamp (.ots) timeproof files in an upcoming release. This will allow users to verify when files were cryptographically sealed.

🧭 ###**Why It Matters**

Your download shouldn’t be a leap of faith. CAps delivers full verification transparency with:
- Plaintext trust guides (verify.html)
- Frictionless homepage onboarding
- Strong identity cues in asset names and structure

🤝 ###**Questions or Contributions**

Want to ask something, suggest refinements/new features, or fork the verification flow for your own tool? Start a GitHub Discussion or open an Issue.
Together, we raise the bar for trust in user-facing software.
