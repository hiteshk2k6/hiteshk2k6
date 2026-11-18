## Hi, I'm Hitesh

Computer Engineering student in the Honors Program at the University of Florida (B.S. expected May 2029). I'm a software engineer on UF ACM's Design Team, where I build the club's mobile and web check-in apps. I'm looking for Summer 2027 internships.

### Projects

**[UF ACM Check-in](https://github.com/uf-acm-design-team/ACM-checkin)** · React Native (Expo), Next.js, Supabase, Clerk, Jest, GitHub Actions

Attendance check-in for UF ACM and partner student orgs. I work on the mobile app and the web app.

- Built the React Native (Expo) check-in app with Clerk auth, QR scanning and Supabase-backed check-in, cutting member check-in from ~20 s to ~7 s.
- Set up the mobile codebase, a GitHub Actions CI pipeline (lint, type-check and tests on every PR) and a design-token system for the 4-person mobile sub-team.
- Upgraded the app to a new Expo SDK and React Native release with 142 Jest tests passing. I wrote 70+ of them, covering auth flows, QR parsing and check-in error states.
- Co-built geofenced, server-validated QR check-in for the Next.js/Supabase web app, used by officers at 5+ organizations.

**[SignalScope](https://github.com/Ayan-SinghUFL/SignalScope)** · C++, CMake, SFML

A team project for Data Structures & Algorithms with Ayan Singh and Mikelangelo Mutti. It's a map of 116,000+ real cell towers from OpenCelliD across Florida, Georgia, Alabama and South Carolina. Click anywhere to find the nearest tower and estimate signal strength there. My part:

- A 2D KD-Tree written from scratch, with alternating-axis insertion and branch-pruned nearest-neighbor search.
- The RF engine: Haversine great-circle distance and a Free-Space Path Loss signal model.
- A [benchmark](https://github.com/Ayan-SinghUFL/SignalScope/tree/feat/benchmark#tests--kd-tree-benchmark) against brute-force search. On 100,000 towers, KD-Tree lookups were roughly 900–2,000× faster on my laptop, and all 1,000 test queries matched the brute-force answer.

### Tech

- **Languages:** TypeScript, JavaScript, Python, C++, SQL, HTML/CSS, VHDL, Assembly (RISC-V, AVR), MATLAB
- **Frameworks:** React, React Native, Expo, Next.js, Node.js, Tailwind CSS, SFML
- **Cloud / databases:** Supabase, PostgreSQL, MongoDB, Docker, Clerk
- **Tools / testing:** Git, GitHub Actions (CI), Jest, Linux, CMake, Jira, Linear, Agile/Scrum, Claude Code

### Contact

[LinkedIn](https://linkedin.com/in/hitesh-katikaneni)
