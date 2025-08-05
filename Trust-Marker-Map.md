### A structured overview of cues and conventions that signal trustworthiness across CRTA systems. This guide defines, categorizes, and standardizes trust markers to reinforce user confidence and auditability.

---

## 1. Overview

Trust markers are deliberate design elements that signal clarity, authenticity, and system integrity. This page catalogs their use, placement logic, and lifecycle to support cockpit-aligned design.

---

## 2. Marker Categories

| Category       | Description                              | Example Markers                         |
|----------------|------------------------------------------|-----------------------------------------|
| ✅ Status       | Indicates progress or readiness          | ✅ Complete, 🚧 In Progress               |
| 📎 Auditability | Ensures traceability and transparency    | GitHub commits, change logs             |
| 🔒 Identity     | Confirms roles or access cues            | Role badges, login banners              |
| 🧭 Orientation  | Guides navigation and expectations       | “Start here”, breadcrumb trails         |
| 🧪 Experiment   | Flags pilot or exploratory elements       | “Beta”, “Experimental” tags             |

---

## 3. Placement Logic

- **Consistency**: Apply markers uniformly across related modules  
- **Frequency**: Use sparingly to avoid visual clutter  
- **Contextual Placement**: Ensure markers appear where decisions are made or friction may arise  

---

## 4. Marker Lifecycle

- **Introduction**: All new markers should be vetted for clarity  
- **Updates**: Changes should be versioned and noted in changelogs  
- **Retirement**: Deprecated markers archived with rationale and removal date  

---

## 5. User Trust Signals

- Signal stacking (e.g., ✅ + 📎 = verified & traceable)  
- Interpretation patterns based on placement and frequency  
- Engagement feedback: markers that drive curiosity, confidence, or caution  

---

## 6. Contributor Guidelines

- Emoji usage must align with rendering logic across platforms  
- Descriptive labels should avoid jargon, prioritize clarity  
- Audit links (e.g., commits or notes) should be clean and active  
- Place visual markers adjacent to relevant actions or statements  

---

## 📎 Sample Marker Entry: Auditability

**Definition**: Signals that users can trace the origin, change history, or status of content.

**Examples**:
- GitHub commit link next to updated table section  
- Version label (e.g., “v3.2.1 – Updated Aug 2025”) below diagrams  
- Footnotes linking to changelogs or original sources

**Placement**:
- Inline with updated text  
- Summary sections in footers or sidebars  
- Wiki edit history panel (if enabled)

**User Effect**:
- Increases confidence during self-directed exploration  
- Encourages collaborative editing through visible stewardship  

---

Let me know if you'd like additional entries scaffolded — maybe for “Status” or “Orientation”? Or I can help weave this into your existing cockpit Wiki layout for seamless integration.