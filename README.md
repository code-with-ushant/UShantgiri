# Ushant Giri — BIT Student & Developer Portfolio

[![Vanilla JS](https://img.shields.io/badge/Architecture-Vanilla%20ES6+-F7DF1E?logo=javascript&logoColor=black)](assets/js/rep.js)
[![CSS3 Design](https://img.shields.io/badge/Design_System-Apple_WWDC_Glass-0071e3)](assets/css/sty.css)
[![Responsive](https://img.shields.io/badge/Responsive-Mobile_360px%20to%204K-30d158)]()
[![Schema.org](https://img.shields.io/badge/Structured_Data-Schema.org_JSON--LD-purple)](https://schema.org)
[![SEO Optimized](https://img.shields.io/badge/SEO-Ranked_for_Itahari_Nepal-blue)]()
[![License: MIT](https://img.shields.io/badge/License-MIT-brightgreen.svg)](LICENSE)

A personal portfolio website built by **Ushant Giri**, a 3rd-semester BIT undergraduate and developer based in **Itahari, Sunsari District, Koshi Province, Nepal**.

The site shares student and team web projects, a campus bus tracking app, a Wi-Fi webcam experiment, C programming coursework, and backend learning projects (FastAPI, Supabase, Firebase, Node.js).

---

## 🌐 Live Production URL

- **Official Website**: [https://ushantgiri.com.np](https://ushantgiri.com.np)
- **GitHub Pages Fallback**: [https://code-with-ushant.github.io/UShantgiri/](https://code-with-ushant.github.io/UShantgiri/)

---

## 📸 Portfolio Preview

![Portfolio Interface](assets/image/webpage.png)

---

## 💎 Core Architecture & Capabilities

- **Apple WWDC Design Language**: Engineered with translucent acrylic materials (`backdrop-filter: blur(28px)`), sub-pixel optical typography tracking, and balanced leading.
- **Micro-Interaction Physics**: Critically damped spring transitions (`cubic-bezier(0.16, 1, 0.3, 1)`), instantaneous tactile touch response (`:active { transform: scale(0.97) }`), and smooth sliding pill indicators.
- **Interactive Developer CLI Terminal**: A functional in-browser UNIX terminal sandbox (`data-terminal-dialog`) supporting commands (`skills`, `kolve`, `cct_bus`, `student_db`, `binary_search`, `fetch_metrics`, `help`, `clear`).
- **Interactive Binary Search Visualizer**: Step-by-step visual simulation of memory pointer arithmetic ($O(\log N)$) with Low, Mid, and High register updates.
- **Spotlight Search (`⌘K` / `Ctrl+K`)**: Rapid global keyboard command palette indexing all projects, milestones, sections, and one-click contact utilities.
- **Client-Side WhatsApp Concierge**: Instant offline concierge drawer answering queries about KOLVE, technical stack, availability, and routing direct prefilled messages to WhatsApp without third-party API exposure.
- **Asynchronous AJAX Contact Pipeline**: FormSubmit submission intercepted via `fetch()` with live status feedback, field validation, and fallback transmission channels.
- **Persistent Dual-Theme Engine**: Auto-detects OS color preferences (`prefers-color-scheme`) with instant toggle persistence in `localStorage`.
- **Zero Heavy External Dependencies**: Pure native web standards (HTML5, CSS3, ES6+ JavaScript, inline SVGs) for sub-100ms first contentful paint and zero CDN vulnerabilities.

---

## Featured Projects

| Project | Role | Core Technologies | Live Scope |
| :--- | :--- | :--- | :--- |
| **[KOLVE \| Digital Service Provider](https://kolv3.github.io/KOLV3/)** | Team Member & Developer | Next.js 16, TypeScript, Tailwind CSS v4 | Digital services website built with 3 friends (Sandesh, Bhishan, Jeshis). |
| **CCT Real-Time Bus Tracker** | Student Project | Node.js, WebSockets, Leaflet.js, Android GPS | Campus bus tracking app built for CCT, Dharan. |
| **[Lord's Home Nepal](https://lords-home-nepal.vercel.app/)** | Developer & Contributor | Node.js Core, HTTP Server, Bilingual Engine, Face-Blur | Website and staff portal for a children's welfare residence in Dharan. |
| **[Wireless Webcam Pro](https://github.com/code-with-ushant/Wireless-Webcam-Pro)** | Personal Project | Python, Android MediaCodec H.264, PyAV, Sockets | Wi-Fi Android-to-PC webcam streaming tool for OBS & Zoom. |
| **[C Student Database](https://github.com/code-with-ushant/learning-c/blob/main/otherproject/student_database.c)** | Coursework / C Project | C, Structs, Binary File I/O | Console-based student record manager with binary file storage. |
| **[C Library Bookkeeping System](https://github.com/code-with-ushant/learning-c/blob/main/otherproject/library_bookkeeping.c)** | Coursework / C Project | C, Dynamic Allocation, File Streams | Console library catalog and author search utility. |

---

## 🔍 Technical SEO & Personal Brand Optimization

- **Verified Entity Schema (JSON-LD)**: Connected Schema.org `@graph` containing `Person`, `WebSite`, and `ProfilePage` models linking verified social channels (GitHub, LinkedIn, X, Facebook, Instagram) and academic credentials (CCT Dharan, Tribhuvan University).
- **Local Geo-Targeting (Itahari / Sunsari / Nepal)**: Built-in `geo.region` (NP-P1), `geo.placename`, and GPS coordinates (`26.6644, 87.2718`) targeting local and regional engineering opportunities.
- **Search Engine Discovery**: Dedicated `robots.txt` and `sitemap.xml` with Google image metadata extensions.
- **Open Graph & Twitter Cards**: Full 1200×630 high-resolution previews for link sharing across WhatsApp, LinkedIn, X/Twitter, and Facebook.
- **Crawlable Navigation**: Standard semantic `<a>` anchors allowing search engine spiders to traverse all content sections while preserving fluid tab physics.

---

## 📂 Repository File Structure

```text
UShantgiri/
├── index.html                  # Semantic single-page application & Schema.org JSON-LD
├── robots.txt                  # Search engine crawler directives & sitemap reference
├── sitemap.xml                 # XML sitemap with image metadata for Google & Bing
├── CNAME                       # Custom domain mapping (ushantgiri.com.np)
├── assets/
│   ├── css/
│   │   └── sty.css             # Apple-inspired design tokens, glassmorphism & responsive layouts
│   ├── js/
│   │   └── rep.js              # State router, Spotlight palette, Terminal CLI, WA Bot & form engine
│   └── image/
│       ├── mypp.png            # Optimized profile portrait
│       ├── kolve_logo.png      # KOLVE Studio official brand logo
│       ├── lordshome_platform.svg # Lord's Home platform vector illustration
│       ├── wireless_webcam.svg # Wireless Webcam architecture vector illustration
│       ├── library_system.svg  # C Library Bookkeeping system vector illustration
│       ├── bustracker.png      # CCT Bus Tracker UI preview
│       ├── Screenshot...png    # C Student Database terminal preview
│       ├── portfolio_preview.jpg # Portfolio design preview
│       └── webpage.png         # Full-page documentation preview
├── LICENSE                     # MIT License
└── README.md                   # Repository documentation
```

---

## 💻 Local Development & Execution

Because this project is built on pure web standards, no compilation or npm build step is required.

### 1. Clone the repository
```bash
git clone https://github.com/code-with-ushant/UShantgiri.git
cd UShantgiri
```

### 2. Start a local HTTP server
Using Python 3:
```bash
python -m http.server 8080
```
Or using Node.js:
```bash
npx serve .
```

### 3. Open in Browser
Navigate to `http://localhost:8080` in your web browser.

---

## 🌐 Deployment to GitHub Pages

This repository is optimized for deployment via **GitHub Pages**:

1. Push your latest commits to the `main` branch.
2. In the GitHub repository settings, navigate to **Pages**.
3. Under **Build and deployment > Source**, select **Deploy from a branch**.
4. Choose the `main` branch and `/ (root)` folder, then click **Save**.
5. Your custom domain `ushantgiri.com.np` will be served with automatic HTTPS certificates.

---

## 📬 Contact & Inquiries

- **Name**: Ushant Giri (BIT 3rd Semester, CCT Dharan)
- **WhatsApp**: [+977 9805315275](https://wa.me/9779805315275)
- **Email**: [ushantgiri3@gmail.com](mailto:ushantgiri3@gmail.com)
- **GitHub**: [@code-with-ushant](https://github.com/code-with-ushant)
- **Location**: Itahari, Sunsari, Koshi Province, Nepal (GMT +5:45)

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).
