#### Submit questions to toshon.tech@gmail.com

## Frequently Asked Questions

<details class="faq-entry" id="what-does-caps-do">
<summary><h3>What does CAps™ actually do?</h3></summary>
<p><strong>It fixes the "double caps" problem.</strong> When you hold Shift too long and end up with two capital letters at the start of a word—like <em>COrrection</em> or <em>DEvice</em>—CAps™ steps in and repairs them instantly. No highlighting, no fuss.</p>
</details>

<details class="faq-entry" id="how-to-start-caps">
<summary><h3>How do I start CAps™?</h3></summary>
<p><strong>Just double-click the executable.</strong> CAps™ runs quietly in the background and won't alter your text unless you trigger it. You'll know it's working when your corrections fire instantly—no splash screens, no distractions.</p>
</details>

<details class="faq-entry" id="how-to-trigger-caps">
<summary><h3>How do I trigger a correction?</h3></summary>
<p><strong>Press</strong> <code>Win + `</code> <strong>(backtick) whenever you make a double-capitalization mistake.</strong> CAps™ scans your entire document and corrects all double-caps errors in one go—no cursor dragging required.</p>
<p><strong>Note:</strong> The backtick shares a key with the tilde, which is to the left of the number 1 key.</p>
</details>

<details class="faq-entry" id="is-caps-safe">
<summary><h3>Is CAps™ safe to run?</h3></summary>
<p><strong>Yes.</strong> CAps™ is open-source and digitally signed. You can verify the executable using the  
<a href="/verify.html" target="_blank" rel="noopener noreferrer">trust guide</a>, which includes hashes and signature instructions.</p>
<p>CAps™ won't collect data, phone home, or modify your system—it's designed for transparency and user control.</p>
</details>

<details class="faq-entry" id="windows-compatibility">
<summary><h3>Does CAps™ work on Windows 10 and 11?</h3></summary>
<p><strong>Absolutely.</strong> CAps™ is tested on both Windows 10 and Windows 11, and works with most applications that accept standard keyboard input.</p>
<p>If you run into an edge case (like a sandboxed app or elevated window), let me know—I'm always striving to improve compatibility.</p>
</details>

<details class="faq-entry" id="autohotkey-required">
<summary><h3>Do I have to have AutoHotkey installed to use CAps™?</h3></summary>
<p><strong>Nope.</strong> CAps™ is a fully self-contained executable—no need to install AutoHotkey separately.</p>
<p>I compiled CAps™ using AutoHotkey's standalone compiler, which bundles the interpreter directly into the <code>.exe</code>. That means:</p>
- ✅ You can run CAps™ on any Windows system without installing anything else  
- ✅ No background dependencies, registry changes, or system-wide hooks  
- ✅ Just download, run, and you're good to go  

<p>If you're curious or want to inspect the source, I do provide the original <code>.ahk</code> script in my  
<a href="https://github.com/toshon-jennings/DoubleCapsCorrect" target="_blank" rel="noopener noreferrer">GitHub repo</a>, but it's totally optional.</p>
</details>

<details class="faq-entry" id="antivirus-false-positive">
<summary><h3>Why does CAps™ sometimes get flagged by antivirus software?</h3></summary>
<p><strong>It's a false positive.</strong> A few antivirus engines (typically around 5 out of 100) flag unsigned executables by default, especially when distributed outside major app stores.</p>
<p>CAps™ is completely open-source and digitally signed. You can verify its authenticity using our  
<a href="/verify.html" target="_blank" rel="noopener noreferrer">trust guide</a>, which includes hashes and GPG signature instructions.</p>
</details>

<details class="faq-entry" id="digital-signature">
<summary><h3>Is CAps™ digitally signed?</h3></summary>
<p><strong>Yes.</strong> Each release includes a GPG signature (<code>.sig</code>) and public key (<code>CAps_public.asc</code>), so you can confirm that your download hasn't been tampered with.</p>
<p>I also include a reference hash list—see <code>Verify_Hashes_2.1.1.txt</code> on the verification page.</p>
</details>

<details class="faq-entry" id="browser-warning">
<summary><h3>Can I trust CAps™ if my browser shows a warning?</h3></summary>
<p><strong>Yes.</strong> Browser warnings can appear when downloading software from personal sites or GitHub repos. They aren't based on the actual file contents.</p>
<p>CAps™ doesn't contain malware and provides multiple ways for users to verify its integrity. Check our  
<a href="/verify.html" target="_blank" rel="noopener noreferrer">trust guide</a> to confirm that the download matches the expected hashes and signatures.</p>
</details>

<details class="faq-entry" id="notarization-whitelisting">
<summary><h3>Why isn't CAps™ notarized or whitelisted?</h3></summary>
<p><strong>Because it's independent and open-source.</strong> CAps™ doesn't pay for app store validation, antivirus whitelisting, or Windows branding.</p>
<p>Instead, it's built around user trust—clean code, reproducible builds, and cryptographic verification you can do yourself.</p>
</details>

<details class="faq-entry" id="manual-verification">
<summary><h3>How can I verify the download before installing?</h3></summary>
<p><strong>I recommend using Kleopatra or GPG.</strong> Just import the public key, then check the accompanying <code>.sig</code> file for signature match.</p>
<p>You can also compare hash outputs manually using tools like <code>certutil</code> or <code>Get-FileHash</code> in PowerShell.</p>
</details>

<details class="faq-entry" id="taskmanager-32bit">
<summary><h3>Why is CAps™ showing up as 32-bit in Task Manager?</h3></summary>
<p>CAps™ is built using AutoHotkey v2, which compiles scripts into 32-bit executables by default—even on 64-bit systems. This doesn't affect performance or compatibility. CAps™ runs smoothly on both 32-bit and 64-bit Windows environments, and its integrity is verified regardless of architecture.</p>
</details>

<details class="faq-entry" id="background-running">
<summary><h3>Is CAps™ running in the background?</h3></summary>
<p>CAps™ is a portable, on-demand tool and <strong>only runs when launched manually, exiting cleanly when closed.</strong> It doesn't install services, background processes, or auto-start behavior. You can confirm this by checking Task Manager or using CAps™'s own verification guide.</p>
</details>
