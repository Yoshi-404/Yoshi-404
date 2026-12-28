<!-- ============================================================ -->
<!-- HEADER BANNER: Suporte nativo a Tema Claro / Escuro via SVG   -->
<!-- ============================================================ -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/header-light.svg">
    <img src="./assets/header-dark.svg" alt="Yan Yoshinori Arakaki (@yoshi-404) - Banner" width="100%">
  </picture>
</p>

<p align="center">
  <a href="./README.md">English</a> &nbsp;|&nbsp;
  <b>Português</b> &nbsp;|&nbsp;
  <a href="./README.ja.md">日本語</a>
</p>

<div align="center">

# Yan Yoshinori Arakaki (良典)
### Engenheiro de Software (Flutter · Next.js · Django) — Trilíngue PT / EN / JP

`UFGD (Brasil) ⇄ Wakayama University (和歌山大学)` &nbsp;•&nbsp; `JLPT N1` &nbsp;•&nbsp; `TOEIC 840`

<p>
  Construindo produtos web, mobile e sistemas sob medida para <b>empresas brasileiras e japonesas</b>.
</p>

<p>
  <a href="#o-que-eu-construo">O que construo</a> &nbsp;•&nbsp;
  <a href="#projetos-selecionados">Projetos</a> &nbsp;•&nbsp;
  <a href="#tecnologias">Stack</a> &nbsp;•&nbsp;
  <a href="#idiomas--formação">Idiomas</a> &nbsp;•&nbsp;
  <a href="#contato">Contato</a>
</p>

</div>

---

### O que eu construo

- **Apps Mobile (Flutter & Dart):** Aplicativos orientados a produto com arquitetura limpa, suporte offline e suítes de testes automatizados.
- **Produtos Web (Next.js, TypeScript & Tailwind):** Aplicações web multilíngues, interfaces responsivas e deploy otimizado na edge.
- **Sistemas Sob Medida (Django, Node.js & SQLite):** Ferramentas internas de gestão, monitoramento SNMP/hardware e fluxos operacionais para empresas.

> **Experiência em Produção:** Desenvolvimento de um **sistema de escala 12×36 para ambiente hospitalar** (substituindo planilhas manuais por publicação versionada, gestão de trocas e impressão A4 em **11 setores**, usando **Node.js + SQLite** em rede interna).

---

### Projetos Selecionados

<table width="100%">
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/Yoshi-404/gradea">Gradea</a></h4>
      <p><i>Gestão de rotina acadêmica (UniFluxo TCC/UFGD → produto comercial)</i></p>
      <p><b>Problema → Entrega:</b> Estudantes universitários lidam com horários e prazos fragmentados. App mobile offline-first que centraliza grades e tarefas, validado com <b>131 testes automatizados</b>. <i>UniFluxo</i> é o projeto de TCC na UFGD; <i>Gradea</i> é o produto comercial.</p>
      <p>
        <img src="https://img.shields.io/badge/Flutter-161b22?style=flat&logo=flutter&logoColor=02569B" alt="Flutter" />
        <img src="https://img.shields.io/badge/Dart-161b22?style=flat&logo=dart&logoColor=0175C2" alt="Dart" />
        <img src="https://img.shields.io/badge/131_Testes-161b22?style=flat" alt="131 Testes" />
      </p>
      <sub><a href="https://github.com/Yoshi-404/gradea"><b>Showcase do Produto</b></a> &nbsp;•&nbsp; Status: <b>Beta Comercial</b></sub>
    </td>
    <td width="50%" valign="top">
      <h4>Taiko Studio</h4>
      <p><i>Editor desktop e web de partituras de taiko e taishōgoto</i></p>
      <p><b>Problema → Entrega:</b> Grupos de taiko e taishōgoto não contavam com editores de notação dedicados. Editor desktop/web trilíngue (PT/EN/JP) com <b>exportação para PDF, MIDI e áudio</b>, validado com <b>22 testes automatizados</b>.</p>
      <p>
        <img src="https://img.shields.io/badge/React-161b22?style=flat&logo=react&logoColor=61DAFB" alt="React" />
        <img src="https://img.shields.io/badge/TypeScript-161b22?style=flat&logo=typescript&logoColor=3178C6" alt="TypeScript" />
        <img src="https://img.shields.io/badge/Tauri-161b22?style=flat&logo=tauri&logoColor=FFC131" alt="Tauri" />
      </p>
      <sub>Status: <b>Produto Comercial</b></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://kutsu-lab.vercel.app">KutsuLab</a></h4>
      <p><i>Conceito editorial e curadoria de sneakers</i></p>
      <p><b>Problema → Entrega:</b> Design system desenhado no Figma e transformado em aplicação web responsiva focada em reviews e histórias de modelos clássicos.</p>
      <p>
        <img src="https://img.shields.io/badge/Next.js-161b22?style=flat&logo=nextdotjs&logoColor=white" alt="Next.js" />
        <img src="https://img.shields.io/badge/Figma-161b22?style=flat&logo=figma&logoColor=F24E1E" alt="Figma" />
        <img src="https://img.shields.io/badge/Vercel-161b22?style=flat&logo=vercel&logoColor=white" alt="Vercel" />
      </p>
      <sub><a href="https://kutsu-lab.vercel.app"><b>Deploy na Vercel ↗</b></a></sub>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/Yoshi-404/Printer_Toner_manage_system">Printer Toner Management System</a></h4>
      <p><i>Monitoramento corporativo de impressoras e toner via SNMP/SNMPv3</i></p>
      <p><b>Problema → Entrega:</b> Substituiu checagens reativas por um painel centralizado em Django que consulta impressoras em rede via SNMP/SNMPv3 e alerta antes do fim dos suprimentos, empacotado com Docker.</p>
      <p>
        <img src="https://img.shields.io/badge/Django-161b22?style=flat&logo=django&logoColor=092E20" alt="Django" />
        <img src="https://img.shields.io/badge/Python-161b22?style=flat&logo=python&logoColor=3776AB" alt="Python" />
        <img src="https://img.shields.io/badge/Docker-161b22?style=flat&logo=docker&logoColor=2496ED" alt="Docker" />
      </p>
      <sub><a href="https://github.com/Yoshi-404/Printer_Toner_manage_system"><b>Repositório GitHub</b></a></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/Yoshi-404/digital-meishi">Digital Meishi (デジタル名刺)</a></h4>
      <p><i>Cartão de visitas digital trilíngue de alta performance</i></p>
      <p><b>Problema → Entrega:</b> Cartão digital rápido e compartilhável em Português, Inglês e Japonês, com layout editorial responsivo na edge da Vercel.</p>
      <p>
        <img src="https://img.shields.io/badge/Next.js-161b22?style=flat&logo=nextdotjs&logoColor=white" alt="Next.js" />
        <img src="https://img.shields.io/badge/i18n-161b22?style=flat" alt="i18n" />
        <img src="https://img.shields.io/badge/TailwindCSS-161b22?style=flat&logo=tailwindcss&logoColor=06B6D4" alt="Tailwind" />
      </p>
      <sub><a href="https://github.com/Yoshi-404/digital-meishi"><b>Repositório GitHub</b></a> &nbsp;•&nbsp; <a href="https://digital-meishi-yosh.vercel.app"><b>Deploy na Vercel ↗</b></a></sub>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/Yoshi-404/the_shining_maze">The Shining Maze</a></h4>
      <p><i>Labirinto 3D em OpenGL com pipeline CI/CD automatizado</i></p>
      <p><b>Problema → Entrega:</b> Jogo de terror 3D em primeira pessoa em Python e OpenGL com matemática de projeção, iluminação dinâmica e builds automatizados via GitHub Actions.</p>
      <p>
        <img src="https://img.shields.io/badge/Python-161b22?style=flat&logo=python&logoColor=3776AB" alt="Python" />
        <img src="https://img.shields.io/badge/OpenGL-161b22?style=flat&logo=opengl&logoColor=5586A4" alt="OpenGL" />
        <img src="https://img.shields.io/badge/CI%2FCD-161b22?style=flat&logo=githubactions&logoColor=white" alt="GitHub Actions" />
      </p>
      <sub><a href="https://github.com/Yoshi-404/the_shining_maze"><b>Repositório GitHub</b></a> &nbsp;•&nbsp; <a href="https://yoshi-hiro.itch.io/the-shining-maze"><b>Jogar no Itch.io ↗</b></a></sub>
    </td>
  </tr>
</table>

---

### Tecnologias

- **Mobile:** Flutter · Dart
- **Web:** Next.js · React · TypeScript · Tailwind CSS · Figma
- **Backend & Infra:** Django · Python · Node.js · SQLite · Supabase · Docker · GitHub Actions · Vercel
- **Também:** OpenGL · C++ · C

---

### Idiomas &amp; Formação

<table width="100%">
  <tr>
    <td width="33%" valign="top">
      <b>Português</b><br>
      <sub><b>Nativo</b></sub>
      <p>Graduando em Engenharia da Computação na <b>UFGD</b> (Dourados, Brasil).</p>
    </td>
    <td width="33%" valign="top">
      <b>日本語 (Japonês)</b><br>
      <sub><b>JLPT N1 (2020)</b></sub>
      <p>Autonomia acadêmica e técnica. Intercâmbio em Engenharia de Sistemas na <b>Universidade de Wakayama</b>.</p>
    </td>
    <td width="33%" valign="top">
      <b>English</b><br>
      <sub><b>TOEIC 840 (C1)</b></sub>
      <p>Comunicação profissional, documentação técnica e colaboração com equipes globais.</p>
    </td>
  </tr>
</table>

---

### Contato

<p align="center">
  <b>Disponível para vagas de engenharia de software e projetos sob medida (web/mobile)</b> para empresas brasileiras e japonesas, clínicas, escolas e comércios.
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
    <img src="./assets/ascii-cat-dark.svg" alt="Gatinho ASCII dormindo" width="210">
  </picture>
</p>
