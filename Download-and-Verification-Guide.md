# Download + Verification Guide

CAps prioritizes user trust and download integrity. This guide walks you through how to confirm your download hasn’t been tampered with—and that it came directly from the CAps author.

---

## ✅ What You'll Need

- `CAps_v2.1.1.exe` — the executable you're verifying  
- `CAps_v2.1.1.exe.sig` — the GPG signature file  
- `CAps_public.asc` — our public key (used for verification)  
- `Verify_Hashes_2.1.1.txt` — a list of SHA256/SHA512 hashes for the release

---

## Step 1: Import the Public Key

Use GPG or Kleopatra to add the CAps public key to your keyring:

```bash
gpg --import CAps_public.asc
```

This allows your system to recognize signatures made by CAps and validate their authenticity.

## Step 2: Verify the Signature

Once the CAps public key is imported (from Step 1), you can confirm that the binary file was signed by that key—proving it hasn’t been altered.

Verification Command
Run:
```gpg --verify CAps_v2.1.1.exe.sig CAps_v2.1.1.exe```


This tells GPG to check the detached signature (.sig) against the actual executable. If everything matches, you’ll see something like:
```
gpg: Signature made [timestamp]
gpg: using RSA key [fingerprint]
gpg: Good signature from "CAps Trust <toshon.tech@gmail.com>"
```

#### ⚠️ If you see a “WARNING: This key is not certified with a trusted signature,” that’s normal unless you've manually set the key as trusted. The signature itself is still valid.

## Step 3: Check the Hash
Confirm the downloaded file matches our published hash values:
On Windows:
certutil -hashfile CAps_v2.1.1.exe SHA256


Compare the result to Verify_Hashes_2.1.1.txt.
On macOS/Linux:
shasum -a 256 CAps_v2.1.1.exe


If the hash output matches what’s in the verification file, you’re good to go.


## Related Files

- **CAps_v2.1.1.exe** — The main application
- **CAps_v2.1.1.exe.sig** — GPG signature for verification
- **CAps_public.asc** — CAps public key (import into GPG/Kleopatra)
- **Verify_Hashes_2.1.1.txt** — Official hash values for all downloads| 



## (Coming Soon): Verify Timestamp
Future CAps releases may include ```.ots``` timestamp files to prove when an asset was cryptographically sealed. Stay tuned for instructions.

## Additional Resources

- 🌐 [Homepage & Download Portal](https://toshon-jennings.github.io/DoubleCapsCorrect/)  
  Primary download zone with trust-first onboarding

- 🔐 [verify.html Trust Guide](https://toshon-jennings.github.io/DoubleCapsCorrect/verify.html)  
  Step-by-step verification instructions in plain HTML

- 💻 [CAps GitHub Repository](https://github.com/toshon-jennings/DoubleCapsCorrect)  
  Source code, issues, and release packages