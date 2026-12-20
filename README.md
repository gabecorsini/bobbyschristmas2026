# Bobby's Christmas 2026 🎄

A little Christmas gift from Gabe: an M5StickC Plus and a challenge to bring AI agents into the physical world.

**Gift site:** https://bobbyschristmas2026.com

## What's here

A standalone, responsive HTML page with an illustrative desktop buddy simulator, firmware setup, reference links, and project ideas. No server, API keys, build tools, or dependencies are needed for the website.

## Run locally

Open `index.html` in a browser, or use `python3 -m http.server 8000` and visit `http://localhost:8000`.

## Project Zero

1. Run a mock agent in a Proxmox container.
2. Expose a local status endpoint with job state and a short label.
3. Write ESP32 firmware that displays those events on the stick.
4. Acknowledge alerts using a button; keep privileged operations behind authenticated approvals.
5. Fork this repository to document your build and add your own projects.

The mock-agent version needs no paid API or work data. These are development ideas, not capabilities included in the stock firmware.

## Hardware & firmware

- [Anthropic's Claude Desktop Buddy reference firmware](https://github.com/anthropics/claude-desktop-buddy)
- [Bluetooth wire protocol](https://github.com/anthropics/claude-desktop-buddy/blob/main/REFERENCE.md)
- [M5StickC Plus hardware documentation](https://docs.m5stack.com/en/products/sku/K016-P)
- [Proxmox API](https://pve.proxmox.com/pve-docs/api-viewer/)

This is an independent gift project, not affiliated with Anthropic or M5Stack. The simulator is an original visual demonstration, not a live Claude connection.

## Deployment

GitHub Pages: deploy from `main`, root directory. The custom domain is configured in repository Pages settings.

Merry Christmas, Bobby. Go build something cool.
