<!-- ==================== CUSTOM VECTOR HERO CARD ==================== -->
<div align="center">
  <img src="./assets/hero-banner.svg" width="100%" alt="ThumbCheck Pro Studio Banner" />
</div>
<div align="center">
  <h3>🎥 Watch My GitHub Profile & Projects Walkthrough</h3>
  <a href="https://www.youtube.com/watch?v=YOUR_VIDEO_ID" target="_blank">
    <img src="https://img.youtube.com/vi/YOUR_VIDEO_ID/maxresdefault.jpg" width="75%" alt="Watch Full Project Walkthrough on YouTube" />
  </a>
  <br/>
  <sub><i>Click the thumbnail above to watch the full demo on YouTube</i></sub>
</div>
<br/>

<!-- ==================== LIVE DEMO & QUICK LINKS ==================== -->
<div align="center">
  <a href="https://maheshwarofficial.github.io/thumbcheck/" target="_blank">
    <img src="https://img.shields.io/badge/🚀_LAUNCH_LIVE_APP-E11D48?style=for-the-badge&logo=youtube&logoColor=white" height="32" />
  </a>
  <img src="https://img.shields.io/badge/AUTH-Google_%26_Gmail-16A34A?style=for-the-badge&logo=firebase&logoColor=white" height="32" />
  <img src="https://img.shields.io/badge/SECURITY-Firestore_Rules-0F172A?style=for-the-badge" height="32" />
  <img src="https://img.shields.io/badge/ADMIN-Private_Control_Panel-2563EB?style=for-the-badge" height="32" />
</div>

<br/>

> **🔒 Public Showcase Notice:** This repository documents the product architecture, security model, and feature workflow of **ThumbCheck Pro**. Live app access is available via the button above, while Admin controls remain strictly restricted to the verified owner account via server-side Firebase Security Rules.

---

### 🎯 What Is ThumbCheck Pro?
**ThumbCheck Pro** is a browser-based **YouTube Thumbnail Studio & Creator Growth Platform** designed to help creators test, improve, and export high-CTR thumbnails before publishing.

It uses a **tier-gated Firebase architecture**:
* **Free Guest Mode:** Anyone can upload a thumbnail and preview it inside realistic **Desktop, Mobile, and Suggested YouTube feeds** (Dark/Light mode, Safe-Zones, Grayscale, Squint Blur, and 1.5s Glance Test).
* **Registered Pro Mode (Google / Gmail Sign-In):** Unlocks **1280×720 HD PNG Export**, **3×3 Spatial Design Improver**, **Callout Badge Builder**, **Side-by-Side A/B Battle**, **Title Hook Lab (English + Hinglish)**, **Channel AI Growth Kit**, and **YouTube HD Link Hub**.
* **Private Admin Control Center:** A dedicated admin dashboard restricted via Firebase Auth + Firestore Security Rules for live user analytics, search/filtering, user block/unblock management, site controls, and 1-click CSV/Excel export.

---

### ⚙️ System & Security Architecture

```mermaid
flowchart LR
    U["👤 Creator / Visitor"] -->|No Login| G["📺 Free Preview Mode<br/>(Desktop • Mobile • Suggested)"]
    U -->|Google / Gmail Sign-In| A["🔐 Firebase Auth"]
    A -->|Verified Session| P["✨ Pro Studio Unlocked<br/>(Improver • A/B • Export PNG • AI Kit)"]
    P -->|Own UID Only| F[("🔥 Cloud Firestore<br/>(Strict Security Rules)")]
    M["🛡️ Verified Admin Gmail"] -->|Admin Rule Check| D["📊 Private Admin Panel<br/>(Users • CSV Export • Live Controls)"]
    D -->|Full Read / Config Write| F
