<div align="center">

<img src="assets/branding/logo.png" alt="MeWGic logo" width="420">

### A cosy potion-sorting puzzle adventure with a wizard cat

**Sort glowing potions, earn your stars and follow a magical road across a purple-and-gold world.**

![Platform](https://img.shields.io/badge/platform-Android%20%7C%20iOS-7b3fbf)
![Engine](https://img.shields.io/badge/engine-Unity%206-222222?logo=unity)
![Language](https://img.shields.io/badge/language-C%23-5c2d91)
![Status](https://img.shields.io/badge/status-closed%20testing-f0b429)
![Languages](https://img.shields.io/badge/localised-8%20languages-3f8fbf)

</div>

---

> **About this repository.** This is a portfolio showcase. The game's source code and Unity project live in a separate private repository; this repository contains only screenshots, a short screen-flow animation and documentation.

## Overview

**MeWGic** is a portrait mobile puzzle game for Android and iOS. A cheerful wizard cat guides the player through levels in which coloured potion layers have to be poured between glass bottles until every bottle holds a single colour. Each level is a short, calm puzzle with just enough pressure from a move limit to make planning matter.

Between puzzles the player travels along one continuous level map, collects daily gifts, completes missions and spends coins, gems and hearts in a small, balanced economy. The goal is a relaxing but strategic game for all ages that players can return to every day.

<div align="center">

<img src="assets/gameplay-flow.gif" alt="MeWGic screen flow: home, guided level, gameplay, victory and level map" width="300">

<sub>Screen flow built from real captures of the current build (Unity Editor Game View, portrait).</sub>

</div>

## Screenshots

All screenshots are captured from the current build in the Unity Editor Game View at phone aspect ratios (9:19.5 and 9:20).

<table>
  <tr>
    <td align="center"><img src="assets/screenshots/01-home.jpg" width="200" alt="Home screen"><br><sub><b>Home</b></sub></td>
    <td align="center"><img src="assets/screenshots/02-map.jpg" width="200" alt="Level map"><br><sub><b>Level map</b></sub></td>
    <td align="center"><img src="assets/screenshots/03-tutorial.jpg" width="200" alt="First-level tutorial"><br><sub><b>Guided first level</b></sub></td>
    <td align="center"><img src="assets/screenshots/04-gameplay.jpg" width="200" alt="Gameplay with move limit"><br><sub><b>Gameplay</b></sub></td>
  </tr>
  <tr>
    <td align="center"><img src="assets/screenshots/05-victory.jpg" width="200" alt="Victory screen"><br><sub><b>Victory &amp; rewards</b></sub></td>
    <td align="center"><img src="assets/screenshots/06-out-of-moves.jpg" width="200" alt="Out of moves screen"><br><sub><b>Out of moves</b></sub></td>
    <td align="center"><img src="assets/screenshots/07-hearts.jpg" width="200" alt="Hearts panel"><br><sub><b>Hearts</b></sub></td>
    <td align="center"><img src="assets/screenshots/08-settings.jpg" width="200" alt="Settings"><br><sub><b>Settings &amp; accessibility</b></sub></td>
  </tr>
</table>

## Core mechanics

| Mechanic | How it works |
|---|---|
| **Pour to sort** | Tap a bottle to pick up its top colour, tap another to pour. A pour is only legal onto the same colour or into an empty bottle with free space. |
| **Move limit** | Every level has a move budget. Limits were tuned with a simple player simulation so that most levels feel fair while planning still pays off. |
| **Stars** | Finishing with fewer moves earns up to three stars. |
| **Boosters** | *Undo*, *Hint*, *Extra Bottle* and *Shuffle* help when a level gets stuck. |
| **Hearts** | Starting a level costs a heart; hearts refill over time and a won level gives the heart back. |
| **Solvable levels** | Levels are generated from seeds and checked by a solver before they are used, so every puzzle can be completed. |

## Features

- 🗺️ **Continuous level map** – one long winding road with themed regions, an animated cat journey between levels and a "my level" shortcut.
- 🎓 **Guided first level** – a short paw-pointer tutorial that can be skipped or replayed from Settings.
- 🏆 **Result screens** – victory with stars and coin rewards, and an "out of moves" screen with clear options.
- 💰 **Economy** – coins, gems and hearts, with prices and rewards kept in one balance configuration.
- 🛍️ **Shop and costumes** – a magic shop with boosters and cosmetic items for the cat.
- 🎁 **Daily gifts and missions** – a daily reward cycle and daily missions with a countdown.
- 🎉 **Events, clans and league** – event calendar, clan screens and a league (the online backend is a prototype and not yet live).
- 🌍 **8 languages** – English, Turkish, German, French, Spanish, Italian, Polish and Brazilian Portuguese.
- ♿ **Accessibility options** – reduce-motion mode, sound, music and vibration toggles, readable fonts and large touch targets.
- 💾 **Safe local saves** – progress is saved locally with a backup copy and corruption handling.

## Built with

| Area | Technology |
|---|---|
| Engine | Unity 6 (6000.3), Universal Render Pipeline (2D) |
| Language | C# |
| UI | Unity UI (uGUI), TextMesh Pro, Input System |
| Localisation | Unity Localization package, 8 languages |
| Builds | IL2CPP, ARM64; Android App Bundle and iOS Xcode export |
| Monetisation (test mode only) | Google Mobile Ads with UMP consent (rewarded ads only), Unity In-App Purchasing |
| Backend prototype | ASP.NET Core minimal API (.NET), SQLite / PostgreSQL, Docker |
| Tooling | Git and GitHub, gitleaks secret scanning, Unity Editor test probes, AI coding assistants |

## Platform support

| Platform | Details | Status |
|---|---|---|
| **Android** | Android 8.0+ (API 26), target API 36, ARM64 | Closed testing on Google Play |
| **iOS** | iOS 15.0+ | Xcode export prepared; App Store release not started |

Both platforms share one gameplay, economy and progression implementation. Layouts are checked against safe areas and notches at 9:16, 9:19.5 and 9:20 aspect ratios.

## Development process

MeWGic started in October 2026 as a personal project and has grown through more than 200 commits.

1. **Concept and planning** – I defined the game idea, the wizard-cat character, the core loop and the feature list, and wrote down every product decision in a decision log.
2. **AI-assisted prototyping** – I build features together with AI coding assistants (OpenAI Codex in the early phase, Claude Code since December 2026). I describe the behaviour I want, review the results in the running game and iterate until it plays the way I intended.
3. **Design direction** – I set the visual direction (purple-and-gold magical world, character consistency, screen layouts) and approve every screen against reference images. Approved designs are locked so later changes cannot quietly alter them.
4. **Task tracking** – work is organised in a task register, a roadmap with milestones and a project state file that is updated at the end of every working session.
5. **Version control** – work happens on a development branch with small, reviewed commits; every commit is checked for secrets before it is pushed.

## Testing and bug finding

- **Play testing** – I play every change myself in the Editor and on test builds, and collect feedback from closed-test players.
- **Automated Editor checks** – custom test runners cover the economy, hearts, move limits, save compatibility and the rewarded-ad ledger, with hundreds of individual checks per area.
- **End-to-end smoke test** – a scripted run goes from the loading screen through the home screen, a real level, the victory screen and back to the map, then reloads the save.
- **Visual checks** – screens are captured at several phone aspect ratios and compared with the approved references.
- **Text-fit checks** – every translated string is measured in all 8 languages to catch overflowing or cut-off text.

**Examples of issues found and fixed**

- Text overflowing buttons and banners on tall 9:20 screens and in longer languages.
- Visible seams in the loading-screen background on taller phones.
- A Turkish locale issue where upper-casing turned "i" into a dotted "İ" in other languages.
- Shader precision errors that only appeared in Android builds.
- Overlapping panels between the shop and clan screens.
- A progress bug that could accept level claims beyond the unlocked level.

## Challenges

- **Keeping the design consistent** while many screens were built and rebuilt – solved with locked reference images and visual comparisons.
- **Fair difficulty** – choosing move limits that are challenging but not frustrating required simulation and several tuning rounds.
- **Many screen shapes** – supporting notches, safe areas and very tall phones without breaking layouts.
- **Localisation** – fitting 8 languages into a decorative UI with limited space.
- **Working with AI tools responsibly** – checking AI-generated work with real tests instead of trusting it, and keeping evidence of what was actually tested.
- **Child-friendly monetisation** – the game is aimed at all ages, so ads and purchases need consent handling and careful review before going live.

## What I learned

- How a mobile game is structured: core loop, progression, economy and retention features.
- Directing AI coding assistants effectively and reviewing their output critically.
- Writing clear requirements, acceptance criteria and decision records.
- Systematic testing: reproducing bugs, separating test-harness problems from real bugs, and regression testing.
- Git and GitHub workflows: branches, small commits, secret scanning and protecting private code.
- Mobile publishing steps: app bundles, signing, closed testing tracks, store listings and privacy requirements.
- UI/UX for mobile: safe areas, touch targets, readability and reduced motion.

## My role and contributions

I am a third-year **Computer Systems** student at **Riga Technical University** and I am still developing my programming skills. MeWGic is my personal project, built with **AI-assisted development and prototyping tools**. My contributions:

- **Game concept and feature planning** – the idea, the mascot, the core loop and the feature roadmap.
- **AI-assisted prototyping** – turning ideas into working features together with AI coding assistants.
- **UI/UX design direction** – visual style, screen layouts and approval of every design.
- **Gameplay testing** – playing and evaluating every build and change.
- **Bug identification** – finding, describing and verifying fixes for issues.
- **Product iteration** – adjusting difficulty, economy and screens based on testing and player feedback.
- **GitHub workflow** – branches, commits, private repositories and secret scanning.
- **Mobile publishing workflows** – preparing builds and running a Google Play closed test.

## Current status

| | |
|---|---|
| **Version** | 0.8.0 |
| **Phase** | Closed testing and quality improvements |
| **Android** | Closed test on Google Play |
| **iOS** | Xcode export prepared; TestFlight / App Store not yet |
| **Ads and purchases** | Implemented in test mode only; not live |
| **Online features** | Clan / league backend is a prototype and not deployed |

**Next steps:** testing on physical Android and iOS devices, deploying the online backend, server-side verification for rewards and purchases, and preparing the public release.

## Note on artwork and source code

- The game's source code and Unity project are private and are not included here.
- AI image-generation tools were used for parts of the artwork, under my art direction.
- All images in this repository show the real game and may not be reused without permission.

## Licence

© 2026 Edasu Yadık. All rights reserved. This repository is a showcase only; no licence is granted to copy, modify or redistribute its content.
