# HoloHeroes — Dynamic Tokens (5e) for Foundry VTT

Cloud-backed animated, static, and portrait tokens with multi-color variants, **Character Ideas** tables, dynamic HP bloodied/dead effects, Patreon tier sync, and one-click legacy world migration for **Foundry VTT (v12 / v13)** and the **5e (`dnd5e`)** system.

---

## Installation (Foundry VTT)

1. Open Foundry VTT Setup → **Add-on Modules** → **Install Module**.
2. Paste the **Manifest URL** below at the bottom of the window and click **Install**:
   ```text
   https://github.com/holoheroes/holoheroes-tokens/releases/latest/download/module.json
   ```
3. Launch your **5e (`dnd5e`)** world, go to **Game Settings → Manage Modules**, and enable **HoloHeroes — Dynamic Tokens (5e)**.

---

## Key Features

- **Cloud Token Vault (~0.8 MB install)**: Free tokens stream directly via Cloudflare CDN; Patron tier tokens download on demand into your Foundry `Data/holoheroes/tokens/` folder without bloating your world backups.
- **3 Formats & Color Variants**: Instant switching between **Top-Down Animated (`.webm`)**, **Top-Down Static (`.webp`)**, and **Portrait (`.webp`)** (with automatic *Lock Artwork Rotation* for portraits) plus up to 3 color schemes per token.
- **Patreon Integration**: Connect your Patreon account directly inside **Token Vault** or **Configure Settings → HoloHeroes → Manage Patreon Connection** (`Free`, `Warrior`, `Knight`, `Hero` / `Early Bird` / `King`).
- **One-Click Canvas Placement**:
  - **Sticky** batch placement, **Random Color** (Hero+ tiers), **HP Presets** (`Standard`, `Roll Dice`, `50%`, `75%`, `150%`), and transform controls (**`[R]`** rotate, **`[X]`/`[Y]`** flip).
  - **`Place As...`**: Spawn any HoloHeroes token art using stats from any other 5e Actor in your world or installed compendiums.
- **Character Ideas & GM Anti-Spoiler Controls**: Built-in randomized NPC names & personality traits (`Roll` or auto-roll on drop, with optional GM-only flags + chat whispers), plus configurable **Dynamic HP Visuals** (`Everyone`, `GM Only`, or `Disabled`).
- **Token HUD & Hotkeys**:
  - Click the HoloHeroes icon in the **Token HUD** (right-click token) for rapid variant switching without closing the HUD.
  - **`Alt + H`** — Open Token Vault *(GM only)*
  - **`Alt + C`** — Cycle unlocked colors on selected tokens
  - **`Alt + A`** — Toggle `Anim` / `Static` on selected tokens
- **Legacy Module Migrator**: Existing tokens from `holoheroes-animated-tokens-dandd-5e` are automatically recognized in the Token HUD (`Legacy`), and **Configure Settings → HoloHeroes → Open Legacy Migrator** upgrades scenes or your entire world in one click.

---

## Open Gaming Content & Attribution (CC-BY-4.0)

This work includes material taken from the System Reference Document 5.1 ("SRD 5.1") by Wizards of the Coast LLC and available at https://dnd.wizards.com/resources/systems-reference-document. The SRD 5.1 is licensed under the Creative Commons Attribution 4.0 International License available at https://creativecommons.org/licenses/by/4.0/legalcode.

All HoloHeroes token artwork, animations, UI code, and Character Ideas tables are © HoloHeroes.
