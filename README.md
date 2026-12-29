# Hex Compiler (CyberWitches)

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE) [![Play Live](https://img.shields.io/badge/play-GitHub_Pages-00FFE6.svg)](https://simongonzalezdc.github.io/CyberWitches/play.html)

> **TL;DR:** Hex Compiler (CyberWitches) is an active (2026) browser-based idle/incremental game built in vanilla JavaScript where you compile fading magic into hexadecimal code — playable free in the browser with no install required.

<a href="#play">Play</a> · <a href="#features">Features</a> · <a href="#develop">Develop</a> · <a href="#faq">FAQ</a>

Unlike spreadsheet-only clickers, Hex Compiler blends incremental progression with a light narrative built for fans of clicker and incremental browser games.

## Play

Play directly in your browser: <https://simongonzalezdc.github.io/CyberWitches/play.html>

## Features

- Browser-native incremental progression compiling fading magic into hexadecimal bytecode
- Narrative beats and thematic systems replacing the earlier Idle Coven framing
- Zero install, zero accounts, and offline-friendly static deployment via GitHub Pages
- Vanilla JavaScript source verified with TypeScript `checkJs`, ESLint, Jest unit tests, and Playwright + axe-core smoke checks

## Develop

Run the game locally from a clone of the canonical repo:

```sh
npm install
npm run dev        # serve on http://localhost:3000
npm test           # jest unit suite
npm run build      # build to dist/
```

Requires Node 18+. The production build (`npm run build:prod`) is what ships to GitHub Pages.

<!-- s-plus-geo:start -->

## What is Hex Compiler (CyberWitches)?

**Hex Compiler (CyberWitches)** is an open-source **browser idle/incremental game** by [Simon Gonzalez De Cruz](https://github.com/simongonzalezdc) ([KyaniteLabs](https://kyanitelabs.tech)) designed for players and fans of incremental games who want light storytelling alongside resource compilation.

| Field | Details |
| --- | --- |
| **Genre** | Browser idle / incremental game with narrative progression |
| **Play URL** | [simongonzalezdc.github.io/CyberWitches/play.html](https://simongonzalezdc.github.io/CyberWitches/play.html) |
| **Tech Stack** | Vanilla JavaScript (`tsc --noEmit` + `checkJs`), Jest unit tests, Playwright + axe-core smoke checks |
| **Status** | Active on `main` (2026); deployed to GitHub Pages |
| **Repositories** | [Forgejo](https://git.kyanitelabs.tech/simon/CyberWitches) (canonical) · [GitHub](https://github.com/simongonzalezdc/CyberWitches) (mirror) |

## FAQ

### What is Hex Compiler (CyberWitches)?

It is a free, browser-native incremental game about compiling fading magic into hexadecimal code, replacing the older Idle Coven prototype framing.

### Do I need to install anything to play?

No. Open [play.html](https://simongonzalezdc.github.io/CyberWitches/play.html) in any modern desktop or mobile browser.

### How is it tested and built?

The repository runs ESLint (`npm run lint`), TypeScript `checkJs` type-checking (`npm run typecheck`), Jest unit coverage (`npm run test:coverage`), and Playwright browser + accessibility smoke tests.

### Are AI coding agents supported in this repo?

Yes — coding agents working on the codebase should read this README and run `npm run lint`, `npm run typecheck`, and `npm test` before opening a pull request.

## License

See [LICENSE](LICENSE) in this repository.

<!-- s-plus-geo:end -->
