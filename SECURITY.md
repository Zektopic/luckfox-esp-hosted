# Security Policy

## Reporting a Vulnerability

If you discover a security vulnerability, exposed credential, or safety issue in this repository (scripts, kernel patches, device tree configuration, or build artifacts), please report it responsibly:

1. **Do not** open a public GitHub issue for sensitive security findings or exposed secrets.
2. Use GitHub's private vulnerability reporting (**Security → Advisories → Report a vulnerability**) on `Zektopic/luckfox-esp-hosted`, or contact the repository maintainer directly.
3. Include a clear description of the issue, affected file(s), and reproduction steps.

## Operational Security & Hardware Safety Guidelines

- **Wi-Fi credentials & NVS backups:** Never commit `wpa_supplicant.conf` files, plaintext PSKs, or ESP32 flash/NVS backups (which may contain `nvs.net80211` `sta.ssid`/`sta.pswd` entries). On the Luckfox board, keep `/userdata/esp-hosted/wpa_supplicant.conf` restricted to mode `0600` (enforced by `luckfox-sdk/board/esp-hosted.sh`).
- **Firmware & image integrity:** Always verify downloaded release images (`update.img`, `boot.img`) and archived binaries against the `SHA256SUMS.txt` files under `firmware/` before flashing.
- **Power backfeed:** When wiring the Luckfox Pico Max and ESP32-C6 SuperMini, do not connect Luckfox pin 40 (5 V VBUS) to the SuperMini's 5 V pin while the SuperMini is simultaneously powered over USB; share GND only to avoid dual-supply backfeed.
