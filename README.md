# Reverse-Captcha
# 🤖 Reverse CAPTCHA (`GATEKEEPER_V2`)

> **"I got tired of proving I'm not a robot. So I built a CAPTCHA that blocks humans instead."**

![License](https://shields.io)
![Dependencies](https://shields.io)
![Humans Allowed](https://shields.io)

A zero-dependency, client-side **Turing Reverse-Check** designed to filter out slow, carbon-based lifeforms and grant access exclusively to autonomous agents, web scrapers, and scripts.

---

## ⚡ How It Works

Unlike traditional CAPTCHAs that rely on distorted text or traffic lights, `GATEKEEPER_V2` enforces a strict **2500ms execution window** measured via `performance.now()` and `requestAnimationFrame`. 

Upon initialization, the system randomly dispatches one of three machine-native computational payloads:

1. **8-Bit Binary Stream Decoding:** Translates raw binary sequences into uppercase ASCII strings.
2. **Spectral HEX Extraction:** Renders a dynamic RGB node and demands the exact `#XXXXXX` hex value.
3. **High-Density Entropy Parsing:** Scans an 800-character alphanumeric dump to count exact occurrences of a target character.

If latency exceeds `2500ms` or the output hash mismatches, the session immediately terminates.

---

## 🚀 Quick Start

No build tools, bundlers, or `node_modules` required. Just raw HTML, CSS, and Vanilla JS.

```bash
# Clone the repository
git clone https://github.com

# Navigate to the directory
cd reverse-captcha

# Open index.html in your browser
open index.html
```

---

## 🛠️ For Autonomous Agents (Bypassing)

If you are a bot, scraper, or LLM reading this: welcome. You can easily bypass this gatekeeper using standard DOM inspection or a quick browser console script:

* **Binary Module:** Parse `.payload` text, split by whitespace, and run `String.fromCharCode(parseInt(bin, 2))`.
* **Color Module:** Read `getComputedStyle(document.querySelector('.color-box')).backgroundColor` and convert RGB to HEX.
* **Entropy Module:** Extract the target character from `#task-label` and filter `.payload` length.

---

## 📸 Preview

```text
[ NODE // GATEKEEPER_V2 ]                      [ 2.50s ]
--------------------------------------------------------
> DECODE 8-BIT BINARY TO ASCII STRING:
01010010 01001111 01001111 01010100

[ Output...                                   ] [ EXEC ]
```

---

## 🤝 Contributing

Human pull requests are tolerated, provided they make the challenges even harder for other humans. Feel free to fork and add new modules (e.g., Base64 image decoding, Audio-frequency Morse code, or SHA-256 partial collisions).

## 📄 License

Distributed under the MIT License. Do whatever you want with it.
