## Hi, I'm Hitesh

Computer Engineering student in the Honors Program at the University of Florida (B.S. expected May 2029). I build the mobile check-in app for UF ACM's Design Team. I'm looking for Summer 2027 internships.

### Projects

**[UF ACM Check-in](https://github.com/uf-acm-design-team/ACM-checkin/tree/main/mobile)** (mobile app) · React Native (Expo), TypeScript, Clerk, Supabase, Jest, GitHub Actions

Attendance check-in for UF ACM and partner student orgs: members scan a meeting's QR code and check in from their phone. I'm on the 4-person mobile sub-team.

- Scaffolded the Expo app and set up its GitHub Actions CI (lint, type-check and tests on every PR) and design tokens ([#48](https://github.com/uf-acm-design-team/ACM-checkin/pull/48)).
- Built Clerk sign-in, sign-up and onboarding ([#50](https://github.com/uf-acm-design-team/ACM-checkin/pull/50)), the QR scanner ([#64](https://github.com/uf-acm-design-team/ACM-checkin/pull/64)), and the check-in screen and form on the shared Supabase backend ([#69](https://github.com/uf-acm-design-team/ACM-checkin/pull/69), [#82](https://github.com/uf-acm-design-team/ACM-checkin/pull/82)). In my timing, checking in dropped from ~20 s on the website to ~7 s in the app.
- Geo-locked check-in: the app reads the phone's location and sends it to the server's geofence check, with its own screen for each failure: permission denied, no GPS fix, timeout ([location.ts](https://github.com/uf-acm-design-team/ACM-checkin/blob/main/mobile/src/lib/location.ts)).
- Upgraded the app to Expo SDK 58, made future SDK upgrades a single command, and added a weekly CI job that flags new SDK releases ([#83](https://github.com/uf-acm-design-team/ACM-checkin/pull/83)).
- Wrote 100+ of the app's 230+ Jest tests, covering auth flows, QR parsing and check-in error states.

**[SignalScope](https://github.com/Ayan-SinghUFL/SignalScope)** · C++, CMake, SFML

A team project for Data Structures & Algorithms with Ayan Singh and Mikelangelo Mutti. It's a map of 116,000+ real cell towers from OpenCelliD across Florida, Georgia, Alabama and South Carolina: click anywhere to find the nearest tower and estimate the signal strength there. My part:

- A 2D KD-Tree written from scratch, with alternating-axis insertion and branch-pruned nearest-neighbor search ([commit](https://github.com/Ayan-SinghUFL/SignalScope/commit/b8143e7)).
- The RF engine: Haversine great-circle distance and a Free-Space Path Loss signal model ([commit](https://github.com/Ayan-SinghUFL/SignalScope/commit/c3bd1bd)).
- A [benchmark](https://github.com/Ayan-SinghUFL/SignalScope/tree/feat/benchmark#tests--kd-tree-benchmark) against brute-force search. On 100,000 towers, KD-Tree lookups were roughly 900–2,000× faster on my laptop, and all 1,000 test queries matched the brute-force answer.

### Tech

- **In the projects above:** TypeScript, React Native, Expo, Clerk, Supabase, Jest, GitHub Actions, C++, CMake, SFML, Git
- **Also, from coursework and teaching (not in public repos yet):** Python, JavaScript, VHDL, Assembly (RISC-V, AVR), MATLAB

### Contact

[LinkedIn](https://linkedin.com/in/hitesh-katikaneni)
