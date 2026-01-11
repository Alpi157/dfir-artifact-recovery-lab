# Digital Forensics: Blackmail Investigation (Windows + Android Images)

## Overview

This repository documents a complete digital forensics investigation conducted as part of **ECE 570 (Project II: Investigating Blackmailing)**. The work focuses on examining a Windows forensic image and a supporting Android image to identify, validate, and correlate artifacts related to a blackmail scenario.

---

## Learning Objectives (What This Project Demonstrates)

This project demonstrates practical DFIR (Digital Forensics and Incident Response) skills commonly expected in SOC, incident response, and digital forensics roles:

- Evidence integrity verification using supplied MD5/SHA1 and tool-based validation.
- Repeatable investigative workflow: keyword search > artifact pivoting > filesystem triage > timeline analysis.
- Detection of file masquerading and concealment (extensions vs. true file signatures; hidden containers; renamed user folders).
- Webmail artifact hunting (browser cache + WebCacheV01 ESE database review).
- Recovery attempts from unallocated space using carving and bulk search at scale.
- Cross-device correlation by locating supporting message fragments on an Android image when Windows artifacts were incomplete.

---

## Repository Contents

- `Digital forensics project.pdf` — Full write-up of investigation methodology and findings (this README is based on it).

---

## Scope of the Investigation

### Evidence Sources

1. **Windows forensic image (primary)** — Examined for user activity, suspicious content, and communication artifacts.
2. **Android forensic image (supporting)** — Examined when relevant evidence was incomplete or missing on Windows.

### Constraints and Reality of Forensics

Not all investigations end with “perfect” recovery of every target artifact. This project intentionally reflects that reality:

- Some webmail artifacts were present only as partial references (e.g., URLs without recoverable cached message bodies).
- A large portion of potential evidence existed only in deleted space, requiring carving and high-volume filtering.

This is the same problem SOC/DFIR analysts face in real cases: you pivot based on what the artifacts actually give you, not what you wish they contained.

---

## Tools Used

- **FTK Imager** — Hash verification and basic image handling.
- **Autopsy (Sleuth Kit)** — Primary investigation platform: keyword search, browsing, timeline, deleted file visibility, and artifact review.
- **HxD (Hex Editor)** — Validating file signatures and performing controlled byte-level recovery when file content was malformed or misleading.
- **QuickStego** — Steganography triage; used to test whether “noisy” images were being used as concealment carriers.
- **ESEDatabaseView** — Parsing `WebCacheV01.dat` for web activity traces.
- **PhotoRec** — File carving from unallocated space at scale.
- **Agent Ransack** — Bulk content search across tens of thousands of carved files (practical triage technique).

---

## Methodology (Step-by-Step Investigation Flow)

### 1) Integrity Verification (Establishing Trust in the Evidence)

The first step was validating the forensic image using the supplied MD5 and SHA1 hashes, and confirming they matched the computed values in FTK Imager. This establishes that the evidence was not altered during acquisition or handling.

**Why this matters in real investigations:**
- Without hash verification, every downstream conclusion can be challenged.

---

### 2) Initial Triage: Keyword Search and Identity Pivoting

Using Autopsy, the investigation started with targeted keyword searches (example pivots included names and relevant identifiers). This revealed normal email content and established links to a suspicious address by showing it appeared in communications and lists of stored emails.

**Why this matters:**
- SOC/DFIR work often begins with a single indicator (email address, username, file name), and the analyst must pivot outward.

---

### 3) Filesystem Triage: Locating the Most Suspicious User Data

A key filesystem pivot was identifying a renamed user folder (`deleteme`) inside the Users structure, strongly suggesting concealment or attempted cleanup. This folder became the primary focus for evidence discovery.

The investigation then followed a disciplined approach:
- Start with “high-probability” folders like `Documents` and systematically review subfolders.
- Treat empty media folders as signals too: empty `Photos/Videos` can be consistent with staging, relocation, deletion, or concealment.


---

### 4) Anti-Forensics / Masquerading Detection: Extensions Are Not Evidence

A major theme of the case was that file extensions could not be trusted.

#### 4.1 Suspicious “Image” That Was Not an Image

An unopenable `dream.jpg` was examined at the hex level and identified as a **7-Zip archive** by signature, indicating deliberate masquerading. When renamed appropriately, it was confirmed to be password-protected, reinforcing that it likely contained sensitive material.

#### 4.2 Hidden Containers and Alternate Copies

The investigation continued validating file signatures across the folder set. Additional files were found to be **archives or containers disguised** under unrelated extensions, and evidence was also located through **alternate storage paths**, demonstrating thoroughness and duplication-aware analysis.

**Why this matters for SOC/DFIR:**
- Masquerading is common in both malware tradecraft and human concealment behavior.
- Analysts must verify magic bytes/signatures, not filenames.

---

### 5) Timeline Correlation (Connecting Evidence to an Event Window)

A key investigative technique used was Autopsy’s **timeline capability** to inspect file activity around a specific event time. For example, the report notes an email being sent at a specific timestamp and then pivots into what changed around that moment.

**This is directly aligned with DFIR practice:**
- When you know “something happened” at time T, you scope file modifications and artifact creation around **T ± a time window**.

---

### 6) Binary Repair / Recovery of a Malformed Image Artifact

A sensitive image artifact was discovered where the contents **did not match** the expected spreadsheet-type file implied by its name/extension. Hex analysis indicated a JPEG signature, but the internal byte structure was **corrupted with large zero-filled regions**.

The report documents a **byte-level cleanup** approach to restore viewability.

**Why this matters (professionally):**
- It shows the ability to move beyond GUI tools and handle raw artifact recovery when formatting is intentionally broken or damaged.

---

### 7) Webmail Artifact Hunting: WebCacheV01.dat (ESE Database)

Since webmail was suspected, the investigation expanded into browser and system cache artifacts and discovered `WebCacheV01.dat`, a Windows **ESE database** known to store web history and cached session data.

The database was extracted and reviewed with **ESEDatabaseView**, searching for webmail indicators (e.g., Yahoo, Outlook). References were present in URL entries, but the associated cached content fields were **empty**, meaning full message bodies were not recoverable from that source.

**This is a realistic outcome:**
- Webmail often leaves **incomplete traces** depending on browser behavior, cleanup, encryption, and what was cached.


---

### 8) Deleted Data Strategy: Carving + Bulk Search at Scale

Autopsy indicated tens of thousands of deleted files, making manual review impractical. Keyword searching inside Autopsy was insufficient (likely due to fragmentation or missing indexable content), so the workflow pivoted to deeper recovery methods.

- **PhotoRec** was used to carve from unallocated space only, producing ~51,000 recovered files across 103 folders.
- **Agent Ransack** was then used as a pragmatic bulk-search layer to scan carved content quickly for targeted terms.

Even though the specific target message was not fully recovered via carving, this part of the project still demonstrates an important real-world capability:

- Handling high-volume recovery output and building a **scalable filtering approach** instead of manually browsing tens of thousands of artifacts.

---

### 9) Cross-Device Pivot: Android Email Cache Artifact

When Windows artifacts did not yield complete recoverable content, the investigation **pivoted to the Android image**.

A fragment of a relevant message was found via keyword search in Autopsy, and manual navigation was used to locate the underlying storage area. The report identifies an **EmailCache database journal file** as the location where the message fragment was recovered.

**Why this is strong for a portfolio:**
- It shows the analyst is not “stuck” in a single data source.
- In real cases, phones often retain communications that desktops do not.

---

## Key Findings 

This investigation shows:

- Verified **evidence integrity** via hash validation before analysis.
- Used **keyword pivoting** to establish links between identities and suspicious indicators.
- Detected **concealment patterns** (renamed user folder; file masquerading; password-protected containers).
- Used **timeline correlation** to narrow artifact discovery around a known event time.
- Performed **artifact-level recovery** (signature validation and byte-level repair) to restore malformed content.
- Attempted **webmail recovery** via ESE database analysis (`WebCacheV01.dat`) and documented limitations.
- Executed **unallocated-space carving at scale** and applied bulk content search for triage.
- Recovered **supporting evidence from Android** email cache artifacts when Windows sources were incomplete.
