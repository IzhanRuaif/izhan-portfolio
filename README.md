![Mohammed Izhan — Full-stack engineering, AI projects and selected work.](banner.svg)

![React](https://img.shields.io/badge/React-16283f?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-164963?logo=typescript&logoColor=white)
![TanStack](https://img.shields.io/badge/TanStack-286480?logo=tanstack&logoColor=white)
![Framer Motion](https://img.shields.io/badge/Framer_Motion-523c83?logo=framermotion&logoColor=white)

**[Visit izhan.in](https://izhan.in/)** · [Projects and experience](src/routes/index.tsx) · [Run locally](#run-locally)

My portfolio brings together the software I’ve built, the problems I’ve worked on and the milestones behind them. Start in the interactive developer cabin, then browse the projects or open my résumé.

## Explore the work

[Browse the project gallery](https://izhan.in/#projects) or open the source repositories and client sites below.

| Area | Projects |
| --- | --- |
| AI & data | [CreatorFlow AI](https://github.com/IzhanRuaif/CreatorFlow-AI), [Pneumocast](https://github.com/IzhanRuaif/Automated-Lung-Cancer-Subtype-Classification), [Flam AI Research Audit](https://github.com/IzhanRuaif/flam-ai-internship-assignment), [Crime Vision](https://github.com/IzhanRuaif/Crime-Vision-Real-Time-Crime-Prediction-and-Hotspot-Visualization-System), [YOLOv8 Object Detection](https://github.com/IzhanRuaif/YOLOv8-Object-Detection), [Rainfall Prediction](https://github.com/IzhanRuaif/Rainfall-Prediction-Using-ML), [Mindora](https://github.com/IzhanRuaif/Mindora) |
| Frontend | [Adaptive Layout Engine](https://github.com/IzhanRuaif/flam-adaptive-layout-engine), [Adaptive Traffic Signals](https://github.com/IzhanRuaif/Smart-Real-Time-Adaptive-Traffic-Signal), [Glassify](https://github.com/IzhanRuaif/Glassify), [Developer Portfolio](https://github.com/IzhanRuaif/izhan-portfolio) |
| Security | [Deception-Driven Cloud Auditing](https://github.com/IzhanRuaif/Deception-Driven-Cloud-Auditing), [ThreatSafe](https://github.com/IzhanRuaif/Ransomware) |
| Full stack | [FamCare](https://github.com/IzhanRuaif/FamCare), [FestFusion](https://github.com/IzhanRuaif/FestFusion), [SportsFiesta](https://github.com/IzhanRuaif/SportsFiesta) |
| Client | [OSSVVEL Tiles](https://ossvveltiles.com/), [Wholesale Abaya Hijabs](https://wholesaleabayahijabs.in/) |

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
