<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg" />
  <img alt="Gonzalo Daniel Vega — Full-Stack Developer" src="./assets/banner-dark.svg" width="100%" />
</picture>

<br><br>

<code><a href="https://www.gonzalodanielvega.com">Portfolio ↗</a></code> &nbsp;·&nbsp;
<code><a href="https://gonzalodanielvega.com/cv-es.pdf">CV (PDF) ↗</a></code> &nbsp;·&nbsp;
<code><a href="https://www.linkedin.com/in/gonzalo-daniel-vega/">LinkedIn ↗</a></code> &nbsp;·&nbsp;
<code><a href="mailto:dvega6442@gmail.com">Email ↗</a></code> &nbsp;·&nbsp;
<code><a href="https://uxnicorp.com.ar">UXnicorp ↗</a></code>

<br>

<sub><a href="./README.md">Read in English</a> · Español</sub>

</div>

---

> **No empiezo por el código. Empiezo por entender qué hay que resolver.**

Soy **Full-Stack Developer** desde Catamarca, Argentina. Actualmente curso 3.° año de Ingeniería en Informática en la UNCA y soy co-founder en **[UXnicorp](https://uxnicorp.com.ar)**, un estudio de tres personas donde no hay departamentos ni intermediarios: hablás directo con quien diseña y con quien programa. Trabajamos con cercanía y buena onda.

Aprendí React viendo a un amigo codear; el resto lo fui agarrando proyecto a proyecto, rompiendo cosas y entendiéndolas desde adentro. Entre trabajos para clientes y desarrollos propios llevo entregados **5 sistemas con clientes reales** y **15 proyectos documentados** en mi [portfolio](https://www.gonzalodanielvega.com).

---

### Qué hago y cómo trabajo

En un estudio chico no existe el "departamento de diseño" ni un equipo aparte para hablar con el usuario. Eso define cómo encaro cada proyecto:

<table>
  <tr>
    <td width="50%" valign="top">
      <strong>01 // Desarrollo Full-Stack</strong><br><br>
      Frontends, backends cuando el caso lo necesita, autenticación, bases de datos e integraciones. Desde sitios livianos hasta un sistema de reservas con concurrencia atómica.<br><br>
      <kbd>React</kbd> <kbd>Next.js</kbd> <kbd>TypeScript</kbd> <kbd>Node.js</kbd> <kbd>Astro</kbd> <kbd>Tailwind CSS</kbd>
    </td>
    <td width="50%" valign="top">
      <strong>02 // Diseño y criterio visual</strong><br><br>
      Antes de escribir una línea de código pienso cómo se va a ver y usar lo que estamos construyendo: paletas, tipografías, jerarquías. No soy diseñador de formación, pero aprendí con criterio porque me importaba que lo que entregamos funcione bien y se vea bien de verdad.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong>03 // Trato directo con clientes y usuarios</strong><br><br>
      Sin intermediarios en las llamadas. Escucho qué necesitan, pregunto lo que no me quedó claro y explico cada decisión en términos que cualquiera entienda. Casi siempre el problema real está en WhatsApp, en planillas o en el día a día del negocio, no en el framework.
    </td>
    <td width="50%" valign="top">
      <strong>04 // Organización y criterio</strong><br><br>
      En un equipo de tres ordeno tareas, defino prioridades y cuando algo se traba lo destrabo. En mi bitácora también documento los límites de cada proyecto y qué haría distinto hoy, porque me importa que el software sirva en serio, no que parezca complejo.
    </td>
  </tr>
</table>

---

### Stack técnico

| Capa | Uso habitual / en producción | Capacitándome y profundizando |
| :--- | :--- | :--- |
| **Frontend y UI** | <kbd>React</kbd> <kbd>Next.js</kbd> <kbd>TypeScript</kbd> <kbd>Astro</kbd> <kbd>Vite</kbd> <kbd>Tailwind CSS</kbd> <kbd>Figma</kbd> | Diseño de interfaces y sistemas de componentes |
| **Backend y Datos** | <kbd>Node.js</kbd> <kbd>PostgreSQL</kbd> <kbd>MySQL</kbd> <kbd>MongoDB</kbd> <kbd>JWT</kbd> | <kbd>Prisma</kbd> <kbd>Drizzle</kbd> Auth y modelado relacional |
| **Testing e Infra** | <kbd>Playwright</kbd> <kbd>Vercel</kbd> | <kbd>Docker</kbd> <kbd>GitHub Actions</kbd> |
| **Automatización** | <kbd>n8n</kbd> (automatización de procesos manuales) | Herramientas internas livianas |

---

### Proyectos seleccionados

Combinación de sistemas para clientes reales, herramientas internas y desarrollos propios. Podés desplegar abajo las decisiones detrás de cada uno:

| Proyecto | Tipo | El caso y la decisión |
| :--- | :--- | :--- |
| **Zabira Studio** | Demo técnica | Plataforma para estudio de pilates pensada para reemplazar un SaaS genérico, con **motor de reservas atómico** y concurrencia optimizada. |
| **PATAgenda** | Cliente real | Sistema de sumarios docentes para una clienta sin perfil técnico; modela normativa del Ministerio de Educación cuidando **privacidad de datos sensibles**. |
| **ElectroPower** | Cliente real | Primera web de una empresa eléctrica industrial; escuchando el caso entendí que todo su negocio pasaba por WhatsApp, así que la web alimenta ese canal. |
| **Content Studio** | Herramienta propia | Aplicación interna armada para que UXnicorp produzca contenido de redes a medida sin depender de herramientas pesadas. |
| **MyVisor** | Herramienta propia | Lector de Markdown local hecho a propósito sin React ni base de datos: alcanzó con Vanilla JS, Vite y la **File System Access API**. |

<details>
<summary><strong>Notas de proyecto: decisiones y límites técnicos</strong></summary>

<br>

* **Zabira Studio:** Los sistemas genéricos para gimnasios imponen flujos rígidos y marca impersonal. Armé un flujo propio de reservas pensado para evitar condiciones de carrera y dobles turnos (`React` · `Vite` · `React Router`).
* **PATAgenda:** La clienta es docente y gestiona sumarios bajo conceptos legales del Ministerio de Educación. Si ella no entendía lo que estaba viendo, el proyecto fracasaba; por eso cada pantalla y cada término está pensado sin jerga técnica y resguardando datos personales.
* **ElectroPower:** Llegaron pidiendo "una página web". Si les hacía caso sin preguntar, entregaba un sitio genérico que nadie iba a usar. Escuchando vi que vendían por WhatsApp, así que la web se pensó para derivar y ordenar ese canal.
* **MyVisor:** Podía haber usado React, Next.js y una base de datos. Con `Vanilla JS`, `Vite` y la `File System Access API` alcanzó y sobró. A veces la mejor solución es la más simple que resuelve bien.
* **Otros clientes reales:** También construí sitios en producción para **Comercial Río Hondo** y **Jimena Vilte** — los **15 proyectos documentados** están en [gonzalodanielvega.com](https://www.gonzalodanielvega.com).

</details>

---

### Notas y fuera de la pantalla

Cada tanto escribo sobre lo que cambia cuando el código sale de la facultad y lo empieza a usar gente real:

* **De TPs en consola a software real** — *[Cómo pasé de hacer TPs de la facultad a productos que facturan](https://www.gonzalodanielvega.com)*
* **Sistemas reales en negocios locales** — *[Los 5 sistemas de gestión que más piden las pymes del norte argentino](https://www.uxnicorp.com.ar)* *(Blog de UXnicorp)*

Me mueven cuatro cosas juntas: aprender, trabajar con gente curiosa, construir cosas que duren y sentir que lo que hago tiene impacto real. En los ratos libres me meto con lo que todavía no conozco —como automatizar procesos manuales con **n8n** o seguir puliendo **diseño de interfaces**— porque siempre busqué la manera más simple de resolver un problema, no la más impresionante.

> *Siempre busqué la manera más simple de resolver un problema, no la más impresionante.*

---

<p align="center">
  <sub>¿Charlamos? → <a href="mailto:dvega6442@gmail.com">dvega6442@gmail.com</a> · <a href="https://www.linkedin.com/in/gonzalo-daniel-vega/">LinkedIn</a> · <a href="https://www.gonzalodanielvega.com">Portfolio</a></sub>
</p>