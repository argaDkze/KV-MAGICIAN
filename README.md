# KV-MAGICIAN — Chatlog Magician

Web-based SA-MP roleplay chatlog formatter built to turn raw chatlogs into clean, transparent PNG overlays for screenshot editing.

## What It Does

- **Automatic Timestamp Stripping** — Cleans `HH:MM:SS` timestamps from pasted SA-MP chatlog lines.
- **Roleplay Chat Color Detection** — Styles `/me` emotes, `says:`, `[low]:`, whispers, phone calls, radio channels, department messages, and SAN interviews automatically.
- **Multi-Line Continuation Support** — Preserves the previous line's color on wrapped SA-MP lines starting with `..`.
- **Inline HEX Color Tags** — Supports `{RRGGBB}` color codes directly inside your chatlog text (use the built-in Accent Color picker to grab HEX codes).
- **Custom Font Sizing** — Adjust output font size from `10px` to `64px` with proportional line spacing and persistent settings.
- **Transparent PNG Export** — Renders crisp outlined text onto a transparent background ready to layer over your screenshots.

## Quick Start

1. Open `index.html` in your browser (or visit the hosted page).
2. Paste your SA-MP chatlog into the editor box.
3. Adjust **Font Size** (`10`–`64px`) if needed.
4. Check the **Live Output Preview** below and click **Download PNG**.

## Supported Formatting

| Type | Example |
| :--- | :--- |
| Emote (`/me`) | `* Character Name checks the surroundings.` |
| Speech | `Character Name says: ...` / `Character Name says [low]: ...` |
| Whisper | `Character Name whispers: ...` |
| Radio / Dep | `**[CH: ...] ...` / `** [...] ...` |
| Custom HEX | `{ffffff}Text {d4af37}Colored` |

## Contact

Need help or have feedback? Reach out on [Discord](https://discord.com/users/688551803654373415).
