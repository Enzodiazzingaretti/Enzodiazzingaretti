<h1 align="center">Enzo Diaz Zingaretti</h1>

<p align="center">
  <b>Creative Frontend Developer</b><br>
  3D artist and motion designer who ships production React. I build the kind of interface<br>
  that a designer sketches and most teams say can't be done on the web.
</p>

<p align="center">
  <a href="https://portfolio-kexxy.vercel.app"><img src="https://img.shields.io/badge/Portfolio-portfolio--kexxy.vercel.app-E8E4DC?style=for-the-badge&labelColor=111111" alt="Portfolio"></a>
  <a href="https://www.linkedin.com/in/enzo-diaz-zingaretti"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=111111" alt="LinkedIn"></a>
  <a href="mailto:enzodiazzingaretti27@gmail.com"><img src="https://img.shields.io/badge/Email-Say_hi-FF3B3B?style=for-the-badge&logo=gmail&logoColor=white&labelColor=111111" alt="Email"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Argentina-UTC--3-2d7d9a?style=flat-square" alt="Argentina UTC-3">
  <img src="https://img.shields.io/badge/Open_to-Remote_work-2ea043?style=flat-square" alt="Open to remote work">
  <img src="https://img.shields.io/badge/Spanish-Native-6e5494?style=flat-square" alt="Spanish native">
  <img src="https://img.shields.io/badge/English-Advanced-6e5494?style=flat-square" alt="English advanced">
  <img src="https://img.shields.io/badge/5_sites-in_production-111111?style=flat-square" alt="5 sites in production">
</p>

---

### What I do

I came to code from 3D and motion design, which is why my work tends to live in the gap between the two: a WebGL hero that runs at 60fps on a mid-range phone, an image pipeline that takes a gallery from 20 MB to 3.6 MB, an admin panel a non-technical client can actually use without calling me.

Everything below is live, in production, and used by real people — three of these were built for someone else, to their brief.

- 🎛️ **Building:** generative work in `/lab` and an iCal sync service that merges Airbnb + Booking reservations into one calendar
- 🌎 **Remote from Argentina (UTC−3)** — full overlap with US hours, mornings with Europe. Advanced English, comfortable in client calls and code review
- 💬 **Ask me about:** custom Three.js post-processing, animation that respects `prefers-reduced-motion`, or making a codebase reusable across clients
- 🎨 **Also:** I make music and visuals as **Kexxy** — the reason I care this much about how a page *feels*

---

### Selected work

#### 🌑 [Kexxy Portfolio](https://github.com/Enzodiazzingaretti/portfolio) — [live ↗](https://portfolio-kexxy.vercel.app)

My own portfolio, and the most technically involved thing here. A custom **Three.js ASCII post-processing pass** renders the hero scene to a render target, then rewrites it as a character grid — each cell averages the luminance of the region it covers and picks a glyph from an atlas generated at runtime.

The per-cell averaging isn't decoration: sampling a single texel made thin swarm particles flicker in and out depending on where the cell centre landed. The density ramp has 14 levels because 10 banded the sculpture's gradients into flat patches.

Also here: generative canvas pieces with seeded determinism and a static fallback for reduced motion, four category routes, i18n, AA contrast, and a gallery that went from 20 MB to 3.6 MB.

`React` `Vite` `Three.js` `d3-delaunay` `Tailwind` `Lenis`

---

#### 🎧 [Press Kit Digital](https://github.com/Enzodiazzingaretti/presskit_digital) — [live ↗](https://presskit-digital.vercel.app)

An electronic press kit for artists — bio, riders, dates, SoundCloud sets, YouTube videos — with a password-protected admin panel that lets the artist edit every section, upload images and publish without touching code.

The part I'm proudest of is that it **stopped being one artist's site**: it's built to be cloned and rebranded, and it currently runs a second artist's press kit at [ctrlz-presskit.vercel.app](https://ctrlz-presskit.vercel.app). Vanilla JS on the front, serverless functions on the back, no framework — because a press kit should load instantly on a phone in a venue with bad signal.

`Vanilla JS` `Serverless (Vercel)` `Session auth` `PWA` `64 commits`

---

#### 🐇 [Tamara González — Portfolio](https://github.com/Enzodiazzingaretti/tamara-portfolio) — [live ↗](https://tamara-portfolio-xi.vercel.app)

Client work for a tattoo and visual artist. Project-based gallery with lightbox, video support, and a simple/advanced admin panel so she can add new work herself.

The repo with the most engineering discipline: **component tests with Vitest + Testing Library**, and a local image pipeline (`sharp` + `ffmpeg-static`) that generates thumbnails and prioritises above-the-fold loading.

`React 19` `Vite 6` `Framer Motion` `Vitest` `sharp` `ffmpeg`

---

#### ⚙️ [NewMetals — Portfolio](https://github.com/Enzodiazzingaretti/newmetals-portfolio) — [live ↗](https://newmetals-portfolio.vercel.app)

Client site for a metalwork studio: canvas spark animation, project modals with technical detail sheets, and a serverless admin backend. Includes a hand-rolled `useFocusTrap` hook so the modals are actually keyboard-navigable.

`React` `Framer Motion` `Canvas` `Serverless` `a11y`

---

#### 🏔️ [Aurora — Cecilia Hospedajes](https://github.com/Enzodiazzingaretti/Aurora)

Trilingual (EN/ES/PT) booking site for two rentals in Mendoza, built on **Next.js 16 + TypeScript**. Cinematic landings generated from one shared template driven by typed data — adding a property is one file.

Server-side auth for the admin panel: HMAC-signed httpOnly session cookies, constant-time password comparison, per-IP rate limiting.

`Next.js 16` `TypeScript` `Tailwind 4` `Framer Motion` `i18n`

---

#### 🖥️ [Panel](https://github.com/Enzodiazzingaretti/panel)

A zero-dependency local dashboard I built because I work across two machines. Reads every project folder, shows git status and production thumbnails, and flags what's out of sync: unfetched commits, stale notes, overdue invoices, leftover branches. Plain Node, `node --test`, no `npm install`.

`Node.js` `Zero dependencies` `node:test`

---

### Tech

**Frontend**
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)

**Graphics & motion**
![Three.js](https://img.shields.io/badge/Three.js-000000?style=flat-square&logo=threedotjs&logoColor=white)
![GLSL](https://img.shields.io/badge/GLSL-5586A4?style=flat-square)
![Framer Motion](https://img.shields.io/badge/Framer_Motion-0055FF?style=flat-square&logo=framer&logoColor=white)
![Canvas](https://img.shields.io/badge/Canvas_2D-E8E4DC?style=flat-square&logoColor=black)
![Blender](https://img.shields.io/badge/3D_Motion-FF3B3B?style=flat-square)

**Backend & tooling**
![Node.js](https://img.shields.io/badge/Node.js-5FA04E?style=flat-square&logo=nodedotjs&logoColor=white)
![Vercel](https://img.shields.io/badge/Serverless_Vercel-000000?style=flat-square&logo=vercel&logoColor=white)
![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![ESLint](https://img.shields.io/badge/ESLint-4B32C3?style=flat-square&logo=eslint&logoColor=white)

---

### How I work

Things that show up in every repo here, because I think they're the job and not extras:

- **Accessibility is not a pass at the end.** AA contrast, focus traps on modals, `prefers-reduced-motion` honoured by every animation — including a static composed frame for the generative pieces.
- **Performance is a feature the client can feel.** Thumbnails, lazy priorities, and route splitting, measured in megabytes rather than adjectives.
- **The client has to be able to edit it.** Every site here ships an admin panel with session auth and rate limiting, so content changes don't route through me.
- **Commits explain themselves.** Small, conventional, and written so the reason survives longer than my memory.

---

<details>
<summary><b>🇦🇷 Español</b></summary>

<br>

Llegué al código desde el 3D y el motion design, y por eso mi trabajo suele vivir en el medio de los dos: un hero WebGL que corre a 60fps en un celular de gama media, un pipeline de imágenes que baja una galería de 20 MB a 3,6 MB, un panel de administración que un cliente sin conocimientos técnicos usa sin llamarme.

Todo lo que está arriba está en producción y lo usa gente real — tres de estos los hice para otra persona, con sus requerimientos.

- 🎛️ **Construyendo:** obra generativa en `/lab` y un servicio de sincronización iCal que junta las reservas de Airbnb y Booking en un solo calendario
- 🌎 **Remoto desde Argentina (UTC−3)** — solapamiento completo con EE. UU., mañanas con Europa. Inglés avanzado, cómodo en calls con cliente y en code review
- 💬 **Preguntame sobre:** post-procesado custom en Three.js, animación que respeta `prefers-reduced-motion`, o cómo hacer que un código sirva para varios clientes
- 🎨 **Además:** hago música y visuales como **Kexxy** — la razón por la que me importa tanto cómo *se siente* una página

**Cómo trabajo:** la accesibilidad no es una pasada al final (contraste AA, focus trap en los modales, reduced motion respetado en todas las animaciones). La performance es una feature que el cliente nota, y se mide en megabytes, no en adjetivos. El cliente tiene que poder editar su propio sitio: todos estos proyectos llevan panel de administración con sesión y rate limiting. Y los commits se explican solos.

📫 **Contacto:** [enzodiazzingaretti27@gmail.com](mailto:enzodiazzingaretti27@gmail.com) · [LinkedIn](https://www.linkedin.com/in/enzo-diaz-zingaretti) · [Portfolio](https://portfolio-kexxy.vercel.app)

</details>
