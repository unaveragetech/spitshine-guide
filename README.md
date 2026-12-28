<p align="center">
  <img src="assets/icon.png" alt="Spit Shine app icon" width="120">
</p>

<h1 align="center">Spit Shine</h1>

<p align="center">
  A casino table game for 1–4 players against the dealer, plus the Android app and the full presentation guide.
</p>

<p align="center">
  <a href="https://github.com/unaveragetech/spitshine-guide/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/unaveragetech/spitshine-guide?label=latest%20release&color=1d5c3f"></a>
  <a href="https://github.com/unaveragetech/spitshine-guide/releases"><img alt="APK downloads" src="https://img.shields.io/github/downloads/unaveragetech/spitshine-guide/total?label=downloads&color=1d5c3f"></a>
  <img alt="Platform: Android" src="https://img.shields.io/badge/platform-Android-1d5c3f">
  <a href="./SPIT_SHINE_CASINO_PRESENTATION_GUIDE.pdf"><img alt="Guide: 63 pages" src="https://img.shields.io/badge/guide-63%20pages-1d5c3f"></a>
</p>

## Download the app

**[⬇ SpitShine-v1.15.apk](https://github.com/unaveragetech/spitshine-guide/releases/download/v1.15/SpitShine-v1.15.apk)** — Android, 9.6 MB, version 1.15

- Release page and notes: [v1.15](https://github.com/unaveragetech/spitshine-guide/releases/tag/v1.15) · [all releases](https://github.com/unaveragetech/spitshine-guide/releases)
- Same package and signing key as v1.13, so v1.15 installs straight over it. No uninstall needed.
- The same APK also sits in this repo root: [`SpitShine-v1.15.apk`](./SpitShine-v1.15.apk)

To install: download the APK on your phone, open it, and allow installs from your browser if Android asks.

## The game

Spit Shine is a point-comparison table game played with a 104-card shoe (two standard 52-card decks). Each seat gets four cards and builds the highest-scoring two-card hand across seven phases: Private Reveal, Showing, Bow Out, Spit, Shine, Selection, and Showdown. The signature moves are the Spit card exchange and the Shine redraw.

Seats are variable — one to four players against the dealer, join or drop out between rounds, each seat antes what it wants within the published 1–500 chip range. There is a competitive mode (the standard game) and a cooperative specialty mode.

## What's in this repo

- **[`SPIT_SHINE_CASINO_PRESENTATION_GUIDE.pdf`](./SPIT_SHINE_CASINO_PRESENTATION_GUIDE.pdf)** — the complete guide, 63 pages, US Letter, print-ready (open it and hit Print, or Ctrl+P / Cmd+P). Deal-and-play procedures, canonical rules and tie-breaks, payout math, exact odds, Monte Carlo audit data, and the integrity controls for a regulated floor.
- **[`SpitShine-v1.15.apk`](./SpitShine-v1.15.apk)** — the Android app, current version.
- **[Releases](https://github.com/unaveragetech/spitshine-guide/releases)** — versioned APK downloads with notes.
- **`assets/icon.png`** — the app icon, taken from the APK.

The canonical engine, audit report, and analysis harness live in a private source repository, available on request from the development team.

## Guide at a glance

- Document ID `SS-GUIDE-2026-001`, version 1.9
- Audited hold 24.462% in competitive mode (25% pot rake)
- Every figure in the guide is reproducible from the seeded Monte Carlo and exact combinatorics behind it — the audit sections show the work, including the scenarios where the house loses.
