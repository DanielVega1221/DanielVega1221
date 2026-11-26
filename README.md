<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg" />
  <img alt="Gonzalo Daniel Vega — Full-Stack Developer" src="./assets/banner-dark.svg" width="100%" />
</picture>

<br><br>

<code><a href="https://www.gonzalodanielvega.com/en">Portfolio ↗</a></code> &nbsp;·&nbsp;
<code><a href="https://www.gonzalodanielvega.com/cv-en.pdf">CV (PDF) ↗</a></code> &nbsp;·&nbsp;
<code><a href="https://www.linkedin.com/in/gonzalo-daniel-vega/">LinkedIn ↗</a></code> &nbsp;·&nbsp;
<code><a href="mailto:dvega6442@gmail.com">Email ↗</a></code> &nbsp;·&nbsp;
<code><a href="https://uxnicorp.com.ar">UXnicorp ↗</a></code>

<br>

<sub>English · <a href="./README.es.md">Leer en Español</a></sub>

</div>

---

> **I don't start with the code. I start by figuring out what needs solving.**

I'm a **Full-Stack Developer** from Catamarca, Argentina. I'm currently in my 3rd year of Computer Science (Ingeniería en Informática) at UNCA and co-founder at **[UXnicorp](https://uxnicorp.com.ar)**, a three-person studio with no departments and no middlemen: you talk straight to whoever designs and whoever codes.

I learned React watching a friend code; everything else I picked up project by project, breaking things until I understood them from the inside. Between client work and my own builds, I've shipped **5 real client systems** and **15 documented projects** in my [portfolio](https://www.gonzalodanielvega.com/en).

---

### How I Work &amp; Think

In a small team there's no design department or product layer between you and the user. That shaped how I build software:

<table>
  <tr>
    <td width="50%" valign="top">
      <strong>01 // Full-Stack Development</strong><br><br>
      Frontends, backends when the project calls for it, auth, databases, and integrations. Anything from a lean company site to a booking system handling atomic concurrency.<br><br>
      <kbd>React</kbd> <kbd>Next.js</kbd> <kbd>TypeScript</kbd> <kbd>Node.js</kbd> <kbd>Astro</kbd> <kbd>Tailwind CSS</kbd>
    </td>
    <td width="50%" valign="top">
      <strong>02 // Design &amp; UI Judgment</strong><br><br>
      Before writing code I think through how what we're building should look and feel—palettes, type, visual hierarchy. I'm not a trained designer; I learned because shipping things that make sense to use and look right mattered.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong>03 // Direct With Clients &amp; Users</strong><br><br>
      No middlemen on calls. I listen to what people need, ask about what's unclear, and explain technical decisions in plain language. Most real bottlenecks live in WhatsApp, spreadsheets, or paperwork—not in the framework.
    </td>
    <td width="50%" valign="top">
      <strong>04 // Ownership &amp; Clear Documentation</strong><br><br>
      In a three-person team I organize priorities, unstick whatever is blocked, and stay responsible for what goes live. In my project logbook I also write down limits, trade-offs, and what I'd do differently today.
    </td>
  </tr>
</table>

---

### Technical Stack

| Layer | Daily &amp; Production Use | Currently Deepening |
| :--- | :--- | :--- |
| **Frontend &amp; UI** | <kbd>React</kbd> <kbd>Next.js</kbd> <kbd>TypeScript</kbd> <kbd>Astro</kbd> <kbd>Vite</kbd> <kbd>Tailwind CSS</kbd> <kbd>Figma</kbd> | Interface design &amp; component architecture |
| **Backend &amp; Data** | <kbd>Node.js</kbd> <kbd>PostgreSQL</kbd> <kbd>MySQL</kbd> <kbd>MongoDB</kbd> <kbd>JWT</kbd> | <kbd>Prisma</kbd> <kbd>Drizzle</kbd> Auth &amp; relational modeling |
| **Testing &amp; Infra** | <kbd>Playwright</kbd> <kbd>Vercel</kbd> | <kbd>Docker</kbd> <kbd>GitHub Actions</kbd> |
| **Automation** | <kbd>n8n</kbd> (manual process automation) | Internal tooling |

---

### Selected Projects

A mix of real client systems, internal tools, and technical builds. You can expand the notes below to see the reasoning behind each one:

| Project | Type | Problem &amp; Decision |
| :--- | :--- | :--- |
| **Zabira Studio** | Technical Demo | Custom pilates studio platform built to replace a generic third-party SaaS, featuring an **atomic booking engine** with optimized concurrency. |
| **PATAgenda** | Real Client | Teacher summary system built for a non-technical client, modeling Ministry of Education legal rules with focus on **sensitive-data privacy** and plain UI. |
| **ElectroPower** | Real Client | First website for an industrial electrical company—listening to how they worked showed their whole business ran on WhatsApp, so the site feeds that channel. |
| **Content Studio** | Own Tool | Internal template tool built for UXnicorp so we could produce social content cleanly without relying on heavy external software. |
| **MyVisor** | Own Tool | Local Markdown reader built deliberately without React or a database—just Vanilla JS, Vite, and the browser's **File System Access API**. |

<details>
<summary><strong>Project notes: technical decisions and trade-offs</strong></summary>

<br>

* **Zabira Studio:** Off-the-shelf gym tools force rigid flows and generic branding. I built a custom reservation flow designed to avoid double-booking race conditions (`React` · `Vite` · `React Router`).
* **PATAgenda:** The client is a teacher managing administrative summaries under Ministry of Education regulations. If she couldn't understand every screen on her own, the project failed—so every label and flow was written without technical jargon while keeping personal records protected.
* **ElectroPower:** They came asking for "a website." Had I taken that literally, I would've shipped a generic site nobody used. Understanding how they operated led to a site built to qualify and route inquiries straight into WhatsApp.
* **MyVisor:** It was tempting to use Next.js, auth, and a DB. Using `Vanilla JS`, `Vite`, and the `File System Access API` solved it cleanly with zero unnecessary stack.
* **Other client builds:** Also built production sites for local businesses like **Comercial Río Hondo** and **Jimena Vilte** — all **15 documented projects** are on [gonzalodanielvega.com/en](https://www.gonzalodanielvega.com/en).

</details>

---

### Writing &amp; Outside the Screen

I write about what changes when code leaves university assignments and meets real users:

* **From university TPs to real products** — *[Cómo pasé de hacer TPs de la facultad a productos que facturan](https://www.gonzalodanielvega.com)* *(ES)*
* **Real software needs in local businesses** — *[The 5 management systems most requested by SMEs in northern Argentina](https://www.uxnicorp.com.ar)* *(UXnicorp Blog)*

Four things drive me together: learning, working with curious people, building things that last, and feeling that what I make actually helps someone. In my free time I dig into whatever I don't know yet—lately automating manual processes with **n8n** and sharpening my **interface design** day by day.

> *I've always been after the simplest way to solve a problem, not the most impressive one.*

---

<p align="center">
  <sub>Want to talk or build something together? → <a href="mailto:dvega6442@gmail.com">dvega6442@gmail.com</a> · <a href="https://www.linkedin.com/in/gonzalo-daniel-vega/">LinkedIn</a> · <a href="https://www.gonzalodanielvega.com/en">Portfolio</a></sub>
</p>