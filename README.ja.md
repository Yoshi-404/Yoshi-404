<!-- ============================================================ -->
<!-- HEADER BANNER: SVGによるライト / ダークテーマ対応            -->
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
  <a href="./README.pt-BR.md">Português</a> &nbsp;|&nbsp;
  <b>日本語</b>
</p>

<div align="center">

# Yan Yoshinori Arakaki (良典)
### ソフトウェアエンジニア（Flutter · Next.js · Django）— トリリンガル PT / EN / JP

`UFGD（ブラジル）⇄ 和歌山大学` &nbsp;•&nbsp; `JLPT N1` &nbsp;•&nbsp; `TOEIC 840`

<p>
  <b>ブラジルおよび日本企業</b>向けのWeb・モバイルアプリ・業務システムを開発しています。
</p>

<p>
  <a href="#開発領域">開発領域</a> &nbsp;•&nbsp;
  <a href="#主なプロジェクト">プロジェクト</a> &nbsp;•&nbsp;
  <a href="#技術スタック">スタック</a> &nbsp;•&nbsp;
  <a href="#語学--学歴">語学</a> &nbsp;•&nbsp;
  <a href="#連絡先">連絡先</a>
</p>

</div>

---

### 開発領域

- **モバイルアプリ（Flutter & Dart）：** クリーンな状態管理、オフライン対応、自動テストを備えた実用志向のアプリ開発。
- **Webプロダクト（Next.js, TypeScript & Tailwind）：** 多言語対応Webアプリ、レスポンシブUI、エッジデプロイ基盤の構築。
- **業務・カスタムシステム（Django, Node.js & SQLite）：** 組織向けの社内管理ツール、SNMP監視、業務ワークフローのシステム化。

> **実務経験：** **医療機関向けの12×36シフト管理システム**を構築（従来の手作業スプレッドシートを置き換え、バージョン管理された公開機能・シフト交換・A4印刷に対応し、**11部門**の院内ネットワーク上で **Node.js + SQLite** により運用）。

---

### 主なプロジェクト

<table width="100%">
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/Yoshi-404/gradea">Gradea</a></h4>
      <p><i>大学生活・スケジュール管理アプリ（UniFluxo 卒業研究 → 商用プロダクト）</i></p>
      <p><b>課題 → 成果：</b> 大学生の分散した時間割や締切管理を一元化するため、オフライン対応モバイルアプリを開発し、<b>131件の自動テスト</b>で品質を担保。<i>UniFluxo</i> はUFGDでの卒業研究名、<i>Gradea</i> は商用展開中のプロダクト名です。</p>
      <p>
        <img src="https://img.shields.io/badge/Flutter-161b22?style=flat&logo=flutter&logoColor=02569B" alt="Flutter" />
        <img src="https://img.shields.io/badge/Dart-161b22?style=flat&logo=dart&logoColor=0175C2" alt="Dart" />
        <img src="https://img.shields.io/badge/131_Tests-161b22?style=flat" alt="131 Tests" />
      </p>
      <sub><a href="https://github.com/Yoshi-404/gradea"><b>プロダクトショーケース</b></a> &nbsp;•&nbsp; ステータス：<b>商用ベータ版</b></sub>
    </td>
    <td width="50%" valign="top">
      <h4>Taiko Studio</h4>
      <p><i>和太鼓・大正琴向け デスクトップ＆Web楽譜エディタ</i></p>
      <p><b>課題 → 成果：</b> 和太鼓や大正琴の専用記譜ツールが不足している課題に対し、<b>PDF・MIDI・音声エクスポート</b>を備えた3言語対応（PT/EN/JP）のデスクトップ＆Web楽譜エディタを開発（<b>22件の自動テスト</b>）。</p>
      <p>
        <img src="https://img.shields.io/badge/React-161b22?style=flat&logo=react&logoColor=61DAFB" alt="React" />
        <img src="https://img.shields.io/badge/TypeScript-161b22?style=flat&logo=typescript&logoColor=3178C6" alt="TypeScript" />
        <img src="https://img.shields.io/badge/Tauri-161b22?style=flat&logo=tauri&logoColor=FFC131" alt="Tauri" />
      </p>
      <sub>ステータス：<b>商用プロダクト</b></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://kutsu-lab.vercel.app">KutsuLab (靴ラボ)</a></h4>
      <p><i>スニーカーのエディトリアル＆キュレーションプラットフォーム</i></p>
      <p><b>課題 → 成果：</b> FigmaでUIデザインシステムを設計し、クラシックスニーカーのレビューやストーリーを届ける高速なレスポンシブWebアプリとして公開。</p>
      <p>
        <img src="https://img.shields.io/badge/Next.js-161b22?style=flat&logo=nextdotjs&logoColor=white" alt="Next.js" />
        <img src="https://img.shields.io/badge/Figma-161b22?style=flat&logo=figma&logoColor=F24E1E" alt="Figma" />
        <img src="https://img.shields.io/badge/Vercel-161b22?style=flat&logo=vercel&logoColor=white" alt="Vercel" />
      </p>
      <sub><a href="https://kutsu-lab.vercel.app"><b>Vercelで公開中 ↗</b></a></sub>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/Yoshi-404/Printer_Toner_manage_system">Printer Toner Management System</a></h4>
      <p><i>SNMP/SNMPv3対応 企業向けプリンター・トナー監視システム</i></p>
      <p><b>課題 → 成果：</b> 事後対応だったトナー確認を自動化し、SNMP/SNMPv3で社内プリンターを定期監視して消耗品切れ前にアラートを出すDjango管理画面をDockerで構築。</p>
      <p>
        <img src="https://img.shields.io/badge/Django-161b22?style=flat&logo=django&logoColor=092E20" alt="Django" />
        <img src="https://img.shields.io/badge/Python-161b22?style=flat&logo=python&logoColor=3776AB" alt="Python" />
        <img src="https://img.shields.io/badge/Docker-161b22?style=flat&logo=docker&logoColor=2496ED" alt="Docker" />
      </p>
      <sub><a href="https://github.com/Yoshi-404/Printer_Toner_manage_system"><b>GitHubリポジトリ</b></a></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/Yoshi-404/digital-meishi">Digital Meishi (デジタル名刺)</a></h4>
      <p><i>高パフォーマンスな3言語対応デジタル名刺</i></p>
      <p><b>課題 → 成果：</b> ポルトガル語・英語・日本語を切り替えられる高速で共有しやすいデジタル名刺を、Vercelのエッジネットワーク上に構築。</p>
      <p>
        <img src="https://img.shields.io/badge/Next.js-161b22?style=flat&logo=nextdotjs&logoColor=white" alt="Next.js" />
        <img src="https://img.shields.io/badge/i18n-161b22?style=flat" alt="i18n" />
        <img src="https://img.shields.io/badge/TailwindCSS-161b22?style=flat&logo=tailwindcss&logoColor=06B6D4" alt="Tailwind" />
      </p>
      <sub><a href="https://github.com/Yoshi-404/digital-meishi"><b>GitHubリポジトリ</b></a> &nbsp;•&nbsp; <a href="https://digital-meishi-yosh.vercel.app"><b>Vercelで公開中 ↗</b></a></sub>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/Yoshi-404/the_shining_maze">The Shining Maze</a></h4>
      <p><i>OpenGL 3D迷路ゲーム＆自動CI/CDパイプライン</i></p>
      <p><b>課題 → 成果：</b> PythonとOpenGLを用いて、3D投影計算・動的ライティング・GitHub Actionsによる自動ビルドを備えた一人称視点3Dホラーゲームを開発。</p>
      <p>
        <img src="https://img.shields.io/badge/Python-161b22?style=flat&logo=python&logoColor=3776AB" alt="Python" />
        <img src="https://img.shields.io/badge/OpenGL-161b22?style=flat&logo=opengl&logoColor=5586A4" alt="OpenGL" />
        <img src="https://img.shields.io/badge/CI%2FCD-161b22?style=flat&logo=githubactions&logoColor=white" alt="GitHub Actions" />
      </p>
      <sub><a href="https://github.com/Yoshi-404/the_shining_maze"><b>GitHubリポジトリ</b></a> &nbsp;•&nbsp; <a href="https://yoshi-hiro.itch.io/the-shining-maze"><b>Itch.ioでプレイ ↗</b></a></sub>
    </td>
  </tr>
</table>

---

### 技術スタック

- **モバイル：** Flutter · Dart
- **Web：** Next.js · React · TypeScript · Tailwind CSS · Figma
- **バックエンド＆インフラ：** Django · Python · Node.js · SQLite · Supabase · Docker · GitHub Actions · Vercel
- **その他：** OpenGL · C++ · C

---

### 語学 &amp; 学歴

<table width="100%">
  <tr>
    <td width="33%" valign="top">
      <b>Português（ポルトガル語）</b><br>
      <sub><b>ネイティブ</b></sub>
      <p><b>UFGD</b>（ブラジル・ドウラードス）にて計算機工学を専攻。</p>
    </td>
    <td width="33%" valign="top">
      <b>日本語</b><br>
      <sub><b>JLPT N1（2020年）</b></sub>
      <p>学術・技術分野での自立した業務遂行が可能。<b>和歌山大学</b>システム工学部へ交換留学。</p>
    </td>
    <td width="33%" valign="top">
      <b>English（英語）</b><br>
      <sub><b>TOEIC 840（C1）</b></sub>
      <p>ビジネスコミュニケーション、技術文書の読解・作成、グローバルチームとの協働が可能。</p>
    </td>
  </tr>
</table>

---

### 連絡先

<p align="center">
  <b>ソフトウェアエンジニア採用および、ブラジル・日本企業、クリニック、教育機関、店舗向けのWeb・モバイル受託開発のご相談を受け付けています。</b>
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
    <img src="./assets/ascii-cat-dark.svg" alt="ASCII 眠る猫" width="210">
  </picture>
</p>
