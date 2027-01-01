# ICARUS Breeding Guide & Tracker

An interactive breeding reference database and creature tracker for **ICARUS**, available as both a **Windows desktop app** (with automatic live updates) and a **browser web app**.

## Quick Links

* **Download Desktop App (Windows `.exe`):** [Latest Release](https://github.com/sckalive/icarus-breeding-tracker/releases)
* **Use in Browser (No Download):** [Launch Web App](https://sckalive.github.io/icarus-breeding-tracker/breeding-overview.html)

> **Note on the Browser Version:** Please only use the browser version to **test out the app** or browse the Reference Guide. Logged creatures are stored in browser local storage (`localStorage`), so clearing your browser cache/cookies or using Incognito/Private mode will **erase your saved data**. For regular breeding tracking, download and use the Windows desktop app.

## Features

* **Reference Guide**
  * **Genotypes & Mechanics:** Min (`0`) and max (`10`) effects for all 7 attributes (`VIG`, `FIT`, `PHY`, `REF`, `TGH`, `ADP`, `INS`).
  * **Pacman Breeding Guide:** Quick guide for dumping 1 stat to `0` to push the other 6 stats toward `10` (`60` total points).
  * **Bloodlines & Suggestions:** Full drop weights, `%` chances, growth/fixed stats, and role recommendations.
  * **Phenotypes:** Variant weights and rarities for Boar, Buffalo, Dune Raptor, Gribbler, Moa, Raptor (Geothermal), and Woolly Mammoth.

* **Breeding Tracker**
  * **Naming System Logger:** Auto-generates standardized names (`[Phenotype]-[Sex]-[Stats]-[Bloodline]-[Total]`, using `X` for `10`) with one-click copy.
  * **Breeding Pair Suggester:** Recommends the top Male + Female pairs for **Genotype** (Total, Dump Single Stat / Pacman, Max Single Stat), **Phenotype**, or **Bloodline**.
  * **Sub-Filters & Sorting:** Filter by **Breed**, **Sex**, **Phenotype**, and **Bloodline**, and sort by **Total Points**, **Generated Name**, **Sex**, or **Bloodline**.
  * **Offline-First Local Storage:** Your logged creatures are saved safely on your computer in local storage—no account or login required.

## Installation & SmartScreen Note (Windows)

1. Download **`ICARUS.Breeding.Guide.1.0.0.exe`** from the [Releases page](https://github.com/sckalive/icarus-breeding-tracker/releases).
2. Double-click the `.exe` to run it (no installer required).
3. If Windows displays **"Windows protected your PC"**, click **More info** → **Run anyway**. *(This happens because the app is unsigned and new to Microsoft SmartScreen.)*

### Automatic Updates

The desktop app automatically loads the latest live guide from GitHub Pages whenever you open it, with automatic fallback to the bundled offline copy if you don't have an internet connection. You never need to re-download the `.exe` for guide or tracker updates!
