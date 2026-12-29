<div align="center">

# 🦅 Ayn Al-Laith Pro (عين الليث)
### Autonomous On-Premises AI Video Search, Facility Security & Smart Traffic Intelligence Platform

**Vendor-Agnostic, 100% On-Premises / Air-Gapped Visual Intelligence — Created by [Eng. Mutasim Makin Alkamil (معتصم مكين الكامل)](https://mutasim-s-murex.vercel.app/)**

[العربية](README.md) · [English](README.en.md) · [Capabilities & Use Cases](docs/CAPABILITIES_AND_USE_CASES.md) · [Request Live Demo](https://wa.me/966599151905)

[![Product](https://img.shields.io/badge/Product-Ayn%20Al--Laith%20Pro-0284C7?style=for-the-badge)](https://mutasim-s-murex.vercel.app/)
[![Deployment](https://img.shields.io/badge/Deployment-100%25%20On--Premises%20%2F%20Air--Gapped-059669?style=for-the-badge)](#executive-overview)
[![Response](https://img.shields.io/badge/Search%20Latency-214--287%20ms%20(GPU)-4F46E5?style=for-the-badge)](#verified-real-world-e2e-benchmarks)
[![Author](https://img.shields.io/badge/Creator-Eng.%20Mutasim%20Makin%20Alkamil%20(SCE)-0F172A?style=for-the-badge)](https://mutasim-s-murex.vercel.app/)

<br/>

<img src="assets/soc_command_center_daylight.jpg" alt="Ayn Al-Laith Pro Executive Daylight SOC Command Center" width="100%"/>

</div>

---

> **IP & Confidentiality Notice:**  
> This public repository is an **executive product showcase** documenting the operational capabilities, business value, and verified real-world performance of **Ayn Al-Laith Pro (عين الليث)**, created by **Eng. Mutasim Makin Alkamil**. To protect proprietary intellectual property, **all source code, internal models, libraries, and architectural blueprints are strictly excluded.**

---

## Executive Overview

Security and traffic teams face thousands of hours of unindexed surveillance video daily. **Ayn Al-Laith Pro** transforms **any existing IP camera infrastructure** or uploaded forensic footage into a **real-time Arabic-first and English AI Operations Command Center** — running **100% on-premises** with zero cloud dependency or vendor lock-in.

## Core Operational Capabilities

- **Natural-Language & Semantic Exclusion Video Search:** Find exact moments in seconds using specific descriptions (clothing, colors, actions, objects) in Arabic dialects or English — including semantic negation (e.g., *"red car, NOT white"*), voice search, image-to-image lookup, and spatial ROI filtering.
- **Smart Traffic & Automated Violation Detection:** Vehicle category & color profiling, bilingual Arabic/English license plate lookup, and automated detection of emergency-lane intrusion, illegal parking (with dwell time), wrong-way driving, and restricted truck zones — complete with auto-generated evidence snapshots and printable traffic reports.
- **Enterprise SOC Command Center & Digital Forensics:** Executive Daylight & Night command interface featuring a multi-camera live wall, interactive tactical corridor map, cross-camera target storyline, interactive timeline dock, AI visual scene Q&A, evidence basket, clip export, and 1-click official case reports.
- **Proactive Prompt-to-Alert & Governance:** Convert natural-language descriptions into live monitoring rules with instant notifications (WhatsApp, Telegram, Webhooks) and full security audit trails.

## Verified Multi-Scenario E2E Suite (4 Live HD Screencasts · 6 Cameras · 926 Semantic Vectors)

<div align="center">
  <img src="assets/e2e_real_footage_demo.gif" alt="Ayn Al-Laith Pro Full Live Dashboard E2E Screencast" width="100%"/>
</div>

### Live Full-Length HD Dashboard Screencasts (`1440×900`)

| # | Live Dashboard Demonstration | Verified Capabilities | HD Video |
| :---: | :--- | :--- | :---: |
| **1** | **Compound Vehicle + Color + License Plate (`ANPR`) Search** | Typing *"Black SUV with license plate 1318RG20 on road"* → **Top-1 `99%` match** + Evidence Player + AI Frame Inspector + direct plate lookup | [🎬 Watch MP4 (33s)](assets/demo_01_anpr_compound_search.mp4) |
| **2** | **Smart Traffic Violations & Official Printable Report** | **32 profiled vehicles**, **15 automated violations** (`Emergency Lane`) with annotated evidence snapshots + **Printable Traffic Report** | [🎬 Watch MP4](assets/demo_02_traffic_violations_report.mp4) |
| **3** | **Industrial Safety & Facility Forensics + Case Manager** | Industrial safety prompt (*worker in safety vest & helmet in warehouse*) + indoor corridor prompt + Evidence Basket | [🎬 Watch MP4 (34s)](assets/demo_03_forensic_facility_case.mp4) |
| **4** | **Executive SOC Command + Semantic Negation Walkthrough** | Continuous 43s live dashboard tour across Arabic prompts, semantic negation & traffic intelligence | [🎬 Watch MP4 (43s)](assets/ayn_al_laith_full_e2e_demo.mp4) |

<br/>

<div align="center">
  <img src="assets/anpr_plate_1318_search.jpg" alt="Ayn Al-Laith Live ANPR License Plate Search — 1318RG20 Top-1 99%" width="100%"/>
  <br/>
  <sub>Live ANPR Plate Search (<code>1318</code> / <code>1318RG20</code>) returning the exact physical license plate at <b>#1 (99% match)</b> across 6 live cameras &amp; 926 semantic vectors</sub>
</div>

<br/>

<table>
  <tr>
    <td width="50%" align="center">
      <img src="assets/traffic_violations_evidence.jpg" alt="Automated Traffic Violations Evidence" width="100%"/>
      <br/>
      <sub>Automated <b>Emergency-Lane Violations</b> with annotated evidence snapshots, vehicle class/color tags &amp; audit approval controls</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/traffic_official_report.jpg" alt="Official Printable Traffic Report" width="100%"/>
      <br/>
      <sub><b>Official Printable Traffic Report</b> with corridor metrics, vehicle breakdown &amp; violation snapshots</sub>
    </td>
  </tr>
</table>

Validated end-to-end on real indoor building, street/pedestrian/cyclist, and traffic surveillance footage on local GPU hardware:
- **7 / 7 verified scenarios** with Top-1 accuracy across compound ANPR, industrial safety, attribute/action, and semantic-negation Arabic queries.
- **214 – 287 ms** end-to-end live search response time.
- **100% on-premises execution** with zero external data transfer.

## 1-Hour Footage Processing & Search Performance

Ayn Al-Laith Pro separates one-time indexing from instant retrieval:

- **Scene Recognition / Query Latency (Post-Indexing):** Under **0.5 seconds (`0.15 – 0.50 s`)** regardless of whether the indexed archive spans **1 hour**, **24 hours**, or **an entire month**.
- **Live IP Cameras (`RTSP / ONVIF`):** Indexed continuously in real time as footage arrives — **`0 seconds` wait time** for live search.
- **One-Time Forensic Upload Indexing (1-Hour Recording):** Performed once upon upload, with intelligent static-scene skipping saving **`40% – 65%`** of processing time on typical CCTV feeds:

| Hardware Tier | 1-Hour Indexing *(Balanced `0.5 FPS`)* | 1-Hour Indexing *(High-Detail `1.0 FPS`)* | Search Latency After Indexing |
| :--- | :---: | :---: | :---: |
| **Standard GPU *(e.g., RTX 4060 / 3060 / T4 class)*** | **`45 – 90 sec`** | **`1.5 – 3 min`** | **`~0.2 s`** |
| **Enterprise GPU *(e.g., RTX 4090 / L40 / A10 class)*** | **`20 – 40 sec`** | **`45 – 90 sec`** | **`~0.15 s`** |
| **CPU-Only *(4–8 cores, no GPU)*** | **`12 – 22 min`** | **`25 – 40 min`** | **`~0.35 s`** |

> Once indexed, operators can run unlimited natural-language, plate, image, or negation queries and export trimmed evidence clips in milliseconds with zero re-indexing.

## Creator & Demo / Licensing Inquiries

**Eng. Mutasim Makin Alkamil (المهندس معتصم مكين الكامل)** — *Saudi Council of Engineers (SCE) Accredited Computer & Control Engineer · Software Engineering, AI, E-Commerce, Intelligent Automation & Robotics Specialist (Riyadh, Saudi Arabia)*

- **Official Portfolio:** [mutasim-s-murex.vercel.app](https://mutasim-s-murex.vercel.app/)
- **WhatsApp (Demo & Inquiries):** [+966 59 915 1905](https://wa.me/966599151905)
- **Email:** [mutasimalkamil@gmail.com](mailto:mutasimalkamil@gmail.com)
- **LinkedIn:** [linkedin.com/in/mutasim-al-kamil-40a299318](https://www.linkedin.com/in/mutasim-al-kamil-40a299318)
- **GitHub:** [@Asoomkamel](https://github.com/Asoomkamel)
