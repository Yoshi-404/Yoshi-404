<!-- ============================================================ -->
<!-- HEADER BANNER: Native Light / Dark theme support via SVG     -->
<!-- ============================================================ -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/header-light.svg">
    <img src="./assets/header-dark.svg" alt="Yan Yoshinori Arakaki (@yoshi-404) - Banner" width="100%">
  </picture>
</p>

<p align="center">
  <b>English</b> &nbsp;|&nbsp;
  <a href="./README.pt-BR.md">Português</a> &nbsp;|&nbsp;
  <a href="./README.ja.md">日本語</a>
</p>

<div align="center">

# Yan Yoshinori Arakaki (良典)
### Software Engineer (Flutter · Next.js · Django) — Trilingual PT / EN / JP

`UFGD (Brazil) ⇄ Wakayama University (和歌山大学)` &nbsp;•&nbsp; `JLPT N1` &nbsp;•&nbsp; `TOEIC 840`

<p>
  Building web, mobile, and custom software products for <b>Brazilian and Japanese companies</b>.
</p>

<p>
  <a href="#what-i-build">What I Build</a> &nbsp;•&nbsp;
  <a href="#selected-projects">Projects</a> &nbsp;•&nbsp;
  <a href="#tech-stack">Stack</a> &nbsp;•&nbsp;
  <a href="#languages--education">Languages</a> &nbsp;•&nbsp;
  <a href="#contact">Contact</a>
</p>

</div>

---

### What I Build

- **Mobile Apps (Flutter & Dart):** Production-oriented apps with clean state management, offline-first flows, and automated test suites.
- **Web Products (Next.js, TypeScript & Tailwind):** Multilingual web applications, responsive editorial layouts, and edge-deployed platforms.
- **Custom Systems (Django, Node.js & SQLite):** Internal management tools, SNMP/hardware monitoring, and operational workflows tailored for organizations.

> **Industry Experience:** Built a **12×36 shift-scheduling system for a hospital environment** (replacing manual spreadsheets with versioned publishing, shift swaps, and A4 printing across **11 departments** using **Node.js + SQLite** on an internal network).

---

### Selected Projects

<table width="100%">
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/Yoshi-404/gradea">Gradea</a></h4>
      <p><i>Academic routine &amp; schedule management app (UniFluxo TCC/UFGD → commercial product)</i></p>
      <p><b>Problem → Delivery:</b> University students juggle fragmented schedules and deadlines. Built an offline-ready mobile app centralizing timetables and tasks, validated with <b>131 automated tests</b>. <i>UniFluxo</i> is the UFGD thesis project; <i>Gradea</i> is the commercial product.</p>
      <p>
        <img src="https://img.shields.io/badge/Flutter-161b22?style=flat&logo=flutter&logoColor=02569B" alt="Flutter" />
        <img src="https://img.shields.io/badge/Dart-161b22?style=flat&logo=dart&logoColor=0175C2" alt="Dart" />
        <img src="https://img.shields.io/badge/131_Tests-161b22?style=flat" alt="131 Tests" />
      </p>
      <sub><a href="https://github.com/Yoshi-404/gradea"><b>Product Showcase</b></a> &nbsp;•&nbsp; Status: <b>Commercial Beta</b></sub>
    </td>
    <td width="50%" valign="top">
      <h4>Taiko Studio</h4>
      <p><i>Desktop &amp; web score editor for taiko and taishōgoto</i></p>
      <p><b>Problem → Delivery:</b> Traditional Japanese percussion and taishōgoto groups lack dedicated notation tools. Built a trilingual (PT/EN/JP) desktop &amp; web score editor with <b>PDF, MIDI, and audio export</b>, backed by <b>22 automated tests</b>.</p>
      <p>
        <img src="https://img.shields.io/badge/React-161b22?style=flat&logo=react&logoColor=61DAFB" alt="React" />
        <img src="https://img.shields.io/badge/TypeScript-161b22?style=flat&logo=typescript&logoColor=3178C6" alt="TypeScript" />
        <img src="https://img.shields.io/badge/Tauri-161b22?style=flat&logo=tauri&logoColor=FFC131" alt="Tauri" />
      </p>
      <sub>Status: <b>Commercial Product</b></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://kutsu-lab.vercel.app">KutsuLab</a></h4>
      <p><i>Editorial product concept &amp; sneaker curation platform</i></p>
      <p><b>Problem → Delivery:</b> Designed a complete UI system in Figma and shipped a fast, responsive editorial web application focused on classic footwear reviews and storytelling.</p>
      <p>
        <img src="https://img.shields.io/badge/Next.js-161b22?style=flat&logo=nextdotjs&logoColor=white" alt="Next.js" />
        <img src="https://img.shields.io/badge/Figma-161b22?style=flat&logo=figma&logoColor=F24E1E" alt="Figma" />
        <img src="https://img.shields.io/badge/Vercel-161b22?style=flat&logo=vercel&logoColor=white" alt="Vercel" />
      </p>
      <sub><a href="https://kutsu-lab.vercel.app"><b>Live on Vercel ↗</b></a></sub>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/Yoshi-404/Printer_Toner_manage_system">Printer Toner Management System</a></h4>
      <p><i>Corporate SNMP/SNMPv3 printer fleet &amp; toner monitoring</i></p>
      <p><b>Problem → Delivery:</b> Replaced reactive toner checks with a centralized Django dashboard that polls network printers over SNMP/SNMPv3 and alerts before supplies run out, packaged with Docker.</p>
      <p>
        <img src="https://img.shields.io/badge/Django-161b22?style=flat&logo=django&logoColor=092E20" alt="Django" />
        <img src="https://img.shields.io/badge/Python-161b22?style=flat&logo=python&logoColor=3776AB" alt="Python" />
        <img src="https://img.shields.io/badge/Docker-161b22?style=flat&logo=docker&logoColor=2496ED" alt="Docker" />
      </p>
      <sub><a href="https://github.com/Yoshi-404/Printer_Toner_manage_system"><b>GitHub Repository</b></a></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/Yoshi-404/digital-meishi">Digital Meishi (デジタル名刺)</a></h4>
      <p><i>High-performance trilingual digital business card</i></p>
      <p><b>Problem → Delivery:</b> Built a fast, shareable business card in Portuguese, English, and Japanese with an editorial responsive layout deployed on Vercel's edge network.</p>
      <p>
        <img src="https://img.shields.io/badge/Next.js-161b22?style=flat&logo=nextdotjs&logoColor=white" alt="Next.js" />
        <img src="https://img.shields.io/badge/i18n-161b22?style=flat" alt="i18n" />
        <img src="https://img.shields.io/badge/TailwindCSS-161b22?style=flat&logo=tailwindcss&logoColor=06B6D4" alt="Tailwind" />
      </p>
      <sub><a href="https://github.com/Yoshi-404/digital-meishi"><b>GitHub Repository</b></a> &nbsp;•&nbsp; <a href="https://digital-meishi-yosh.vercel.app"><b>Live on Vercel ↗</b></a></sub>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/Yoshi-404/the_shining_maze">The Shining Maze</a></h4>
      <p><i>3D OpenGL maze game with automated CI/CD pipeline</i></p>
      <p><b>Problem → Delivery:</b> Engineered a first-person 3D horror game in Python and OpenGL implementing projection math, dynamic lighting, and automated GitHub Actions builds.</p>
      <p>
        <img src="https://img.shields.io/badge/Python-161b22?style=flat&logo=python&logoColor=3776AB" alt="Python" />
        <img src="https://img.shields.io/badge/OpenGL-161b22?style=flat&logo=opengl&logoColor=5586A4" alt="OpenGL" />
        <img src="https://img.shields.io/badge/CI%2FCD-161b22?style=flat&logo=githubactions&logoColor=white" alt="GitHub Actions" />
      </p>
      <sub><a href="https://github.com/Yoshi-404/the_shining_maze"><b>GitHub Repository</b></a> &nbsp;•&nbsp; <a href="https://yoshi-hiro.itch.io/the-shining-maze"><b>Play on Itch.io ↗</b></a></sub>
    </td>
  </tr>
</table>

---

### Tech Stack

- **Mobile:** Flutter · Dart
- **Web:** Next.js · React · TypeScript · Tailwind CSS · Figma
- **Backend & Infra:** Django · Python · Node.js · SQLite · Supabase · Docker · GitHub Actions · Vercel
- **Also:** OpenGL · C++ · C

---

### Languages &amp; Education

<table width="100%">
  <tr>
    <td width="33%" valign="top">
      <b>Português (Portuguese)</b><br>
      <sub><b>Native</b></sub>
      <p>Computer Engineering undergraduate at <b>UFGD</b> (Dourados, Brazil).</p>
    </td>
    <td width="33%" valign="top">
      <b>日本語 (Japanese)</b><br>
      <sub><b>JLPT N1 (2020)</b></sub>
      <p>Full academic &amp; technical autonomy. Systems Engineering exchange at <b>Wakayama University</b>.</p>
    </td>
    <td width="33%" valign="top">
      <b>English</b><br>
      <sub><b>TOEIC 840 (C1)</b></sub>
      <p>Professional communication, technical documentation, and global team collaboration.</p>
    </td>
  </tr>
</table>

---

### Contact

<p align="center">
  <b>Available for software engineering roles and custom web/mobile projects</b> for Brazilian and Japanese companies, clinics, schools, and local businesses.
</p>

<p align="center">
  <a href="mailto:arakaki.yan.jp@gmail.com">
    <img src="https://skillicons.dev/icons?i=gmail" height="40" alt="Email" />
  </a>&nbsp;&nbsp;
  <a href="https://www.linkedin.com/in/yan-arakaki">
    <img src="https://skillicons.dev/icons?i=linkedin" height="40" alt="LinkedIn" />
  </a>&nbsp;&nbsp;
  <a href="https://github.com/Yoshi-404">
    <img src="https://skillicons.dev/icons?i=github" height="40" alt="GitHub" />
  </a>&nbsp;&nbsp;
  <a href="https://digital-meishi-yosh.vercel.app">
    <img src="https://skillicons.dev/icons?i=vercel" height="40" alt="Digital Meishi" />
  </a>&nbsp;&nbsp;
  <a href="https://x.com/yosh1_te">
    <img src="https://skillicons.dev/icons?i=twitter" height="40" alt="X / Twitter" />
  </a>
</p>

<p align="right">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/ascii-cat-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/ascii-cat-light.svg">
    <img src="./assets/ascii-cat-dark.svg" alt="ASCII sleeping cat" width="210">
  </picture>
</p>
