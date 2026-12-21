![Mohammed Izhan — Full-stack engineering, AI projects and selected work.](banner.svg)

![React](https://img.shields.io/badge/React-16283f?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-164963?logo=typescript&logoColor=white)
![TanStack](https://img.shields.io/badge/TanStack-286480?logo=tanstack&logoColor=white)
![Framer Motion](https://img.shields.io/badge/Framer_Motion-523c83?logo=framermotion&logoColor=white)

**[Visit izhan.in](https://izhan.in/)** · [Projects and experience](src/routes/index.tsx) · [Run locally](#run-locally)

My portfolio brings together the software I’ve built, the problems I’ve worked on and the milestones behind them. Start in the interactive developer cabin, then browse the projects or open my résumé.

## Explore the work

| Area | Featured projects |
| --- | --- |
| Machine learning | [Lung CT subtype classification](https://github.com/IzhanRuaif/Automated-Lung-Cancer-Subtype-Classification) and Mindora |
| Web applications | FamCare, OSSVVEL Tiles and Wholesale Abaya Hijabs |
| Cloud security | Deception-Driven Cloud Auditing |

## How the page fits together

The [home route](src/routes/index.tsx) combines the [cabin hero](src/components/DeveloperCabinHero.tsx) with animated sections for skills, projects, experience and achievements. TanStack Router maps the file to `/`. Framer Motion handles the transitions.

| To update | Edit |
| --- | --- |
| Project cards and links | `PROJECTS` in the home route |
| Experience and awards | `TIMELINE` and `ACHIEVEMENTS` in the same file |
| Portrait and icons | [Public assets](public/) |

## Run locally

Use Node.js and npm from the repository root.

~~~bash
npm ci
npm run dev
~~~

Open the URL printed by Vite. After editing a project, check its link on both a narrow screen and a desktop window. Run `npm run lint` and `npm run build` before publishing.

[LinkedIn](https://www.linkedin.com/in/mohammedizhan/) · [GitHub](https://github.com/IzhanRuaif)

<!-- Repository listing refresh. -->
