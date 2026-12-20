# 🧵 ARA 3129 · Process Guardian · Queues

![ARA 3129](docs/banner.svg)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

Work waits its turn, so nothing gets lost in the rush.

## What it does
A queue is a waiting line for tasks: producers add jobs, workers take them one by one. It smooths out bursts, protects fragile systems, and makes it clear what is still pending. Almost every reliable automation has a queue hiding somewhere inside it.

Searchable field facts, a quiz with a saved score, favourites, notes and an interactive challenge (Queue simulator). Full interface in English, Portuguese and Spanish, with a saved language preference. Everything is stored only in your browser (localStorage).

## Run it
Open `index.html` in any browser. No build, no account, no server. Repository: https://github.com/allyxzs/ara3129

## Tests
`node tests/run.mjs`

## Limits
A small curated fact set for learning and play, not a complete reference. The interactive tool is a local simulation in your browser: it does not connect to real services, accounts or credentials, and does not automate anything outside this page. Scores, favourites and notes live in this browser only and disappear if site data is cleared. CI and GitHub Pages are not claimed as live. If `.github/workflows/` is present in this repository, check the Actions tab for its status; if it is absent, that publication route was refused by the GitHub integration and remains a pending item. This README does not claim a live page.

MIT · ARA 31xx · Family hub: https://github.com/allyxzs/ara3199
