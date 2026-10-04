# Installing

1. In Foundry, open **Add-on Modules > Install Module**, paste this manifest URL and click **Install**:

   `https://github.com/KonteiKeisei/kg-transit/releases/latest/download/module.json`

   Or download `kg-transit.zip` from the [latest release](https://github.com/KonteiKeisei/kg-transit/releases/latest) and extract it into your Foundry `Data/modules` folder (the zip holds the `kg-transit` folder at its top).
2. Install and enable **Calendaria**. KG Transit needs it for its clock and weather and warns you if it is missing.
3. Start your world and enable **KG Transit** in **Manage Modules**.
4. Optional: install **[KG Cities](https://github.com/KonteiKeisei/kg-cities)** for real city scenes, automatic metros and flights (see [[KG Cities]]), from its manifest URL:

   `https://github.com/KonteiKeisei/kg-cities/releases/latest/download/module.json`

## First things to set

Open **Configure Settings > KG Transit**:

- **Default theme**: how every network looks unless a scene, line or stop picks its own (Modern, Industrial, Fantasy or Future). See [[Themes and Platforms]].
- **Subway car / Steam coach: ride sound**: a sound file looped during rides. Empty is silent. City networks come with the subway loop already.
- **Ride sound volume** and **Terminal ambiance volume** (each player sets their own).

Everything else is in [[Settings]].

## Updating

Installed from the manifest URL, Foundry offers updates itself (**Check for Updates**). Networks are stored on your scenes, so they survive updates.
