# 💫 ARA 5845 · Planner · Comets & Asteroids

[![CI](https://github.com/allyxzs/ara5845/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5845/actions/workflows/ci.yml)
[![Pages](https://github.com/allyxzs/ara5845/actions/workflows/pages.yml/badge.svg)](https://allyxzs.github.io/ara5845/)
![Crystal](https://img.shields.io/badge/Crystal-core-000000?logo=crystal)
![License](https://img.shields.io/badge/license-MIT-green)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md) · [Live page](https://allyxzs.github.io/ara5845/)

## About
A local-first, trilingual night sky agent for **Comets & Asteroids** in the **Planner** role. **Function:** Schedule of predicted bright comets. Plan dates, targets, tasks and reminders for the night sky.

- 💫 Schedule of predicted bright comets
- 💫 Comets & Asteroids: set the target date and work backwards
- 💫 Pack a red flashlight, warm clothes and your checklist
- 💫 Log what you saw and review the session afterwards

## Screenshot
![ARA 5845 screenshot](docs/screenshot.png)

## Demo
![ARA 5845 demo](docs/demo.gif)

## How to use
Open the live page, pick English, Português or Español (your choice is saved), and use the tools on the page. Your entries are saved automatically in this browser.

## Privacy, safety & limits
Everything runs locally: data stays in your browser (localStorage), with no accounts and no tracking. Sky safety: never look directly at the Sun; solar viewing only with a certified solar filter. Educational tool, not a substitute for official forecasts or observatory guidance.

## Development
Crystal is the primary language: the tested core lives in `src/ara5845.cr` with specs in `spec/ara5845_spec.cr`; `index.html` is the local-first web interface mirroring that logic.

```sh
crystal spec
node tests/run.mjs
```
