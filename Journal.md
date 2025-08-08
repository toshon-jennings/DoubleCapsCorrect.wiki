## **8-08-2025**
I had a most interesting day re. my AI interactions—particularly, AI Studio and Claude (both Sonnet and Opus). I don't want to overwhelm this page, so I'll create a page [here](https://github.com/toshon-jennings/DoubleCapsCorrect/wiki/Claude's-Curious-Confession) and [here](https://github.com/toshon-jennings/DoubleCapsCorrect/wiki/Google-AI-Studio's-Moment-of-Clarity) for posterity. These were surprising and enlightening experiences.

SysAudit as a Python script is fully functional (the "base model"); next steps are a three-pronged distribution approach, focused on three audiences:

### 🟠 Web Embed + GitHub Integration Use Case: 
<p><strong>Users visit site, interact with script via embedded UI, and optionally view the code for transparency.</strong></p>
- **Tools:** Embed Gradio or Streamlit into your Cert-Ready or City Lights site
- **Benefits:**
- Seamless brand integration
- Optional “View Source” button for transparency
- Cockpit Bonus: Add a toggle for “Beginner” vs “Advanced” modes
> **Goal:** Deep audit, full control, CLI flags, JSON output
> **Interface:** CLI and config file
> **Features:** 
>* Modular plugin architecture
>* --json, --no-html, --quiet, --hash flags
>* Configurable output paths and verbosity
>* Hashing for integrity
>* Optional email/PDF export

### Educators/Students: 
> **Goal:** Learn system anatomy, explore environments
> **Interface:** HTML report + interactive UI
> **Features:** 
>* Expandable sections with icons and tooltips
>* "What does this mean?" links or hover cards
>* PDF export for assignments or documentation
>* Optional glossary or guided mode

### Non-Technical Users/Executives: 
> **Goal:** High-level summary, trust signals, shareable report
> **Interface:** Branded HTML report + Email/PDF buttons
> **Features:** 
>* Clean layout with branding
>* Summary stats, icons, and visula
>* PDF export for assignments or documentation
>* Optional glossary or guided mode



🔵 4. Gemini CLI Plugin Use Case: Tech-savvy users run your script as part of a Gemini CLI workflow.
- Tools: Wrap your script in a Gemini CLI plugin or callable module
- Benefits:
- Integrates with your future CLI fork
- Enables chaining with other tasks (e.g., summarize → run script → log output) Also, my initial thought was an executable.





***

## **8-07-2025**
Two consecutive days—nice!

With the help of Claude Sonnet, primarily, I've built a script that will give me simple system info that I want when configuring a new laptop for myself—namely, installed apps, development environments, etc. I don't want to have to wade through an unwieldy terminal output to get it. Even a tool like Speccy, which I love, is more than I want to go through to get this information. I tried to find something because I can't imagine that it hasn't been built already; but, I didn't find it, so I created it. I'll link it here after I move it to GitHub.

I've begun learning about [n8n](https://n8n.io/), but I want to become exhausted with Gumloop, first. Still, I may have to create a project with n8n, because now it's getting under my skin.

Re. "SysAudit™", I plan to create a Windows .exe tonight; it displays beautifully in PowerShell, and looks as good in a Linux or Mac terminal (an HTML page also opens in the default browser):
* I changed the name from "SysConfig Lite" to "SysAudit" because legal
* After I decided on my cross-platform approach, I discussed my thoughts with Claude, who has written "[Creating Cross-Platform Executables Guide](https://github.com/toshon-jennings/caps-cortex/wiki/Creating-Cross-Platform-Executables-Guide)"

***

## **8-06-2025**
I have to do better with this journal. It could really help me eyeball my projects better.

### What I've been working on the past few days:
* **Today:** Websites for [CRTA](https://toshon-jennings.github.io/crta/#home) and [City Lights Junior Tech Academy](https://toshon-jennings.github.io/city-lights-jr-TA/). CRTA.ltd is not working yet because I am blocked from making DNS changes; awaiting response from customer support.
* **Today:** Built chatbot ("Capsington™") for [About Toshon](https://toshon-jennings.github.io/caps-cortex/about.html) using Elfsight (which I just discovered today). I should add to Process Insights that the key to getting anything out of that thing was thoroughly customizing it using ChatGPT, Claude Sonnet, and Microsoft Copilot
* **Today:** Joined [Google Developer Program](https://developers.google.com/program/my-benefits)
* **Yesterday or Before:** Began organizing original study content for Security+ prep, including JeopardyLabs boards
* **Yesterday or Before:** Started building 2 RPGs, but quickly reached limits with Claude and Replit
* **New Tools:** [Formspree](https://formspree.io/projects/2797805922934586864/overview) | [FlipHTML5](https://fliphtml5.com/login.php?backurl=/dashboard/publications) | [Dyad](https://github.com/dyad-sh/dyad) (free, local, open-source AI app builder) | [Cursor](https://docs.cursor.com/en/welcome) | [CodeSandbox](https://codesandbox.io/dashboard/recent) | **[Lovable](https://lovable.dev/)** (which may be worth investing in)

***

## **8-02-2025**
I'm not even gonna lie here; I forgot I was keeping this journal. There have been several updates in the past few days, but  I don't know where to begin with it. I'm not sure I recall it all.

I had to invest in a Claude subscription today. Sonnet 4 has been such a boon that I can no longer ignore the benefits. 

**Random Note:** I had a wonderful interaction today. There was a little boy of 4 named Nasir who went to work with his dad today at the neighborhood shoe repair shop. As I was waking down the street he pointed at me in the way that I point to people and said, "You're cool. And you're handsome." I struck up a conversation with him and the shopkeeper, and went inside to meet his dad. It made my day and I won't soon forget it.

***

## **7-29-2025**
I wish I had thought of this when I began this project, but such is life. I am nearly a week into this random project which has become my main online base of operations.

While Project Log and CAps-Cortex™ Home capture a sort of running trail that is much more wieldy than looking through commits, and Process Insights captures a lot of what may have ended up here had I not done that first (and I'm glad I did), there are a lot of other thoughts that I want to keep track of, and which might be helpful to someone on this project, a branch, or some other endeavor entirely.

I've been looking for a reason to write every day; this will suffice.

### How It Started
I created CAps™ because I type fast and I have a bad habit of holding the Shift key a beat too long. That means I end up with lots of "double-caps." I always have to drag the mouse away from productive work to correct this mistake that my brain just won't seem to resolve. After I ran out of patience with the issue, I wrote a PowerShell script that acted on the applications I was most concerned about at the time (Word and LibreOffice). I don't think I even tested it anywhere else. Thus, I continued to suffer in the browser and every other platform.

I lost touch with the script. I remembered it again one day when I was being annoyed with my unresolved habit, and decided to have a random conversation with Microsoft Copilot about it. At the end of that conversation, I decided to use AutoHotkeys to whip up a new version. It worked well after some tweaking, and I decided to upload it to GitHub for safekeeping (and to get some actual use out of this account). 

After about a day of use, I decided to retool "CAps" as I was now calling with some sort of thoughtful branding and planning. I began to think of ways I could build on CAps, feature-by-feature. Also, I _really_ wanted to lean into security, which is part of the DNA of myself as a tech "brand."

### How It's Going
I started with two pages—CAps Homepage (where you download the app), and Download and Verification Guide, which explains how to verify the authenticity and integrity of CAps. Not long into the project, I realized I needed to keep a log. I didn't want to lose a lot of time organizing notes, and I wanted to centralize them. I saw myself going back to the CAps "website" for a To Do list, and I decided that I would write the page (CAps-Context Home). Immediately, I included Project Log, although I was already about three or four days in. I pieced the past few days together the best I could, and began using Copilot to keep track of my Do Now and Future Lists. Suddenly, this GitHub repo had become a cockpit with Copilot along for the ride.

The changes over the past few days have been fast and furious; I can't keep track of them all. This journal will help, though.
 

 
