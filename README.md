# Nex Engine (Friday Night Funkin')

A hybrid, crash-resistant **Friday Night Funkin' (FNF)** engine built for both **Desktop (Windows)** and **Android**, featuring multi-key support (1K–4K), a revamped ribbon-style Chart Editor, and built-in Psych Engine chart conversion.

🔗 **Latest Releases:** [Download Nex Engine](https://github.com)

---

## ✨ Key Features

* **3-Layer Hybrid State System (`StateConfig/`):** Never suffer random state crashes again. Nex Engine checks your mod's `StateConfig/` Lua files first, safely falls back to `assets/StateConfig/`, and uses hardcoded states as a final safety net.
* **Revamped Ribbon-Style Chart Editor (Desktop & Android):**
  * **Pre-Chart Setup (`Chart Options`):** Configure Chart Name, Difficulty, Key Count (**4K, 3K, 2K, 1K**), and custom note assignments before loading in.
  * **GF Strum & Gameplay Controls:** Toggle GF chart access, GF health contribution (Player, Enemy, or None), GF score contribution, and GF strum visibility/alpha.
  * **Built-in Load & Autosave:** Easily recover charts or load existing ones right from the setup screen, complete with ambient editor background music.
* **Built-in Psych-to-Nex Chart Converter:** Import standard Psych Engine charts and export Nex-compatible charts directly inside the engine on both Desktop and Android (`/0/NexEngineDatas/Converted/`).
* **Android Asset Verification & Auto-Restore:** Accidentally deleted required engine files on mobile? Nex Engine verifies extracted assets on startup and restores missing files directly from the APK without overwriting your custom mod files.
* **Softcoding Documentation Included:** Comes bundled with Windows and Android Lua softcoding guides so you can customize states without compiling Haxe source code.

---

## 🚀 Roadmap for V1.0
* In-engine **State Editor** & **Stage Editor**
* **Psych Lua to Nex Lua Converter** (Desktop & Android)
* Expanded **Nex Broad Lua API** (e.g., `Created()` lifecycle hooks)

---

## 🐛 Testing & Bug Reports
Currently in **Pre-Release (`0.7.3`)**! Please test the Android Asset Verification system, 1K–4K charting, and chart converter, and open an Issue on GitHub if you run into any bugs.
