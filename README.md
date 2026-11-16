<img src="https://raw.githubusercontent.com/sahandsorouri/sahandsorouri/main/assets/banner.svg" alt="Sahand Sorouri" width="100%">

# Claude RTL Fix

A Chrome and Brave extension that fixes text direction for Persian text on claude.ai.

## What it does

- Spots Persian characters in chat messages and the input box.
- Sets right-to-left direction and right alignment on them.
- Leaves fonts alone.
- Runs only on `claude.ai`. For a fixer that works on every site, see [FlowDir](https://github.com/sahandsorouri/flowdir-rtl-extension).

## Install

1. Open `chrome://extensions` or `brave://extensions`.
2. Turn on Developer mode.
3. Click "Load unpacked" and pick this folder.

## Files

- `manifest.json`: MV3, runs `content.js` on `claude.ai`
- `content.js`: detects Persian text and applies right-to-left direction

## Tech

Manifest V3 content script, plain JavaScript.

---

Built by [Sahand Sorouri](https://sahand.sorouri.com) · platforms, bots and AI tools for businesses in Dubai.
