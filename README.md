# Rilcle Saraiva

Independent developer based in Belém, Brazil. I build free, open-source apps and web tools, with privacy as a starting point.

[Email](mailto:saraivarilcle@gmail.com) · [Support my work](https://buymeacoffee.com/saraivarilcle)

---

## Principles

What I aim for in every project.

| Principle | In practice |
|---|---|
| Free to use | The core of every project is free |
| Private by default | Collect as little as possible, keep data on your device when I can, and say exactly what leaves it |
| Open source | Licensed under GPLv3. Anyone can read, study and improve the code |
| Transparent | About AI: I use it to write most of the code, and I decide what gets built, review it and test it on real devices. About money: if a project ever uses ads or paid extras, its README and privacy policy say so |

---

## Android apps

| Project | What it does | Built with | Status |
|---|---|---|---|
| [**Boom, listener!**](https://github.com/rilclesaraiva/BoomListener) | Local music player: Material 3 Expressive design, tag editor, synced lyrics, artist pages and a new-release radar | Kotlin, Jetpack Compose, Media3 | Released |
| [**Babel Manager**](https://github.com/rilclesaraiva/Babel-Manager) | Password manager with an encrypted local vault, autofill, biometric unlock, and backups to a place you choose | Kotlin, Jetpack Compose | In development |
| [**Joule Arc**](https://github.com/rilclesaraiva/Joule-Arc) | Battery and charging monitor: live current, charging session history, capacity and wear, usage by app | Kotlin, Jetpack Compose | Early release |
| [**Intruphon**](https://github.com/rilclesaraiva/Intruphon) | Lightweight, tracker-free app that saves audio and video from links, with tags and cover art. For content you own or have permission to download | Kotlin, Jetpack Compose | Early release |
| [**BusBus**](https://github.com/rilclesaraiva/BusBus) | Real-time bus tracking for Belém (PA), with the official route of more than 160 lines. A regional app, in Portuguese | JavaScript, Leaflet, Capacitor | Released |

## Web tools

| Project | What it does | Built with | Status |
|---|---|---|---|
| [**SNAP**](https://github.com/rilclesaraiva/SNAP) | Simple conversion tools that run in your browser: HEIC to JPG or PNG, image format conversion and compression, QR code generator. Files are not uploaded to a server | JavaScript, Cloudflare Workers | [Live](https://snap.saraivarilcle.workers.dev/) |

---

## Engineering notes

A few things worth reading in the code.

- **Boom, listener!** is split into more than 25 Gradle modules (`core`, `data`, `feature`) with a one-way dependency rule. Logic that matters, such as play counting and shuffle, lives in plain classes with unit tests.
- **Babel Manager** derives the vault key with PBKDF2-HMAC-SHA256 (600,000 iterations) and encrypts with AES-256-GCM. Leaked-password checks use k-anonymity, so only a 5-character hash prefix leaves the device.
- **Joule Arc** learns, per device, how the battery current is reported (unit and sign differ between manufacturers), by collecting votes instead of trusting a single reading. Its charts and gauges are drawn from scratch.
- **Intruphon** writes MP4 and ID3 tags itself, reading the file structure and adjusting the offsets.
- **SNAP** has no runtime dependencies to install, and its build is covered by tests.

---

## How I work

- **Written rules.** Each repository keeps its architecture, privacy limits and process in the open (`CLAUDE.md`, `ARCHITECTURE.md`), and updates them with every decision.
- **Tested and automated.** Every change goes through CI. A failing test means no build, and release builds are signed in CI.
- **Honest releases.** Changelogs say what changed, including what is still broken. Open questions from code reviews go in an `ACHADOS.md` file as hypotheses until they are proven.
- **Privacy is checked against the code.** Each app lists its permissions and network requests in its README and privacy policy.

---

## Stack

**Android**<br>
![Kotlin](https://img.shields.io/badge/Kotlin-30363d?style=flat-square&logo=kotlin&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-30363d?style=flat-square&logo=jetpackcompose&logoColor=white)
![Material Design](https://img.shields.io/badge/Material%203-30363d?style=flat-square&logo=materialdesign&logoColor=white)
![Android](https://img.shields.io/badge/Android-30363d?style=flat-square&logo=android&logoColor=white)
![Gradle](https://img.shields.io/badge/Gradle-30363d?style=flat-square&logo=gradle&logoColor=white)

**Web**<br>
![JavaScript](https://img.shields.io/badge/JavaScript-30363d?style=flat-square&logo=javascript&logoColor=white)
![HTML](https://img.shields.io/badge/HTML-30363d?style=flat-square&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-30363d?style=flat-square&logo=css3&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-30363d?style=flat-square&logo=vite&logoColor=white)
![Leaflet](https://img.shields.io/badge/Leaflet-30363d?style=flat-square&logo=leaflet&logoColor=white)
![Capacitor](https://img.shields.io/badge/Capacitor-30363d?style=flat-square&logo=capacitor&logoColor=white)

**Infrastructure**<br>
![Cloudflare Workers](https://img.shields.io/badge/Cloudflare%20Workers-30363d?style=flat-square&logo=cloudflare&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-30363d?style=flat-square&logo=githubactions&logoColor=white)
![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-30363d?style=flat-square&logo=githubpages&logoColor=white)

---

Found a bug or have an idea? Open an issue on any project or send me an email. If one of my projects helped you, you can [chip in](https://buymeacoffee.com/saraivarilcle). It is always optional.

*Português: faço apps e ferramentas gratuitos e de código aberto, com a privacidade como ponto de partida. Feito em Belém.*
