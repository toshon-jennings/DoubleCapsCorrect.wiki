## 🕰️ Overview  
We're preparing to integrate [OpenTimestamps](https://opentimestamps.org/) as a trust-preserving timestamp mechanism for cockpit assets. This will allow tamper-proof anchoring of milestone logs, user-facing edits, and provenance surfaces—without revealing content or committing to third-party storage.

## Intent  
Establish cryptographic timestamping for key documentation updates, while maintaining cockpit-native autonomy and privacy.  
This supports:

- **Milestone authenticity** – Verifiable change logs without third-party validation  
- **User trust** – Readers can confirm when pages were last modified  
- **Future parity** – Builds groundwork for multi-Copilot handoffs and synchronized audit trails  

## How It Works (Preview Mode)  
When active, each key `.md` update will:

- Generate a hash of the file content  
- Submit it to the OpenTimestamps calendar servers  
- Receive a timestamp proof that can be verified later, independently  
- Store the timestamp proof alongside the asset or in a designated `timestamps/` folder  

No content is revealed or stored externally—only a cryptographic fingerprint.

## Affected Modules  
_Once deployed, initial timestamping is expected across:_

- `project-log.md` – Milestone updates  
- `about.html` – CRTA provenance surface  
- `_Sidebar` – Visual trust anchors  
- `docs/` submodules with user-facing updates  

## Status: Milestone Sketching  
- Timestamp logic in draft  
- Folder structure being explored (`timestamps/`, `proofs/`)  
- CAps compatibility and cockpit provenance alignment under review  

---

## 🔒 Trust Note  
This integration will be opt-in for cockpit pages. Timestamped entries will show a visual badge (🕰️) and link to the verification surface. Pages without timestamping remain readable and stable.
