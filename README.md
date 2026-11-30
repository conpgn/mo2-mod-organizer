<div align="center">

# 🛠️ Mo2 Mod Organizer: Loadout Forge for Skyrim & Fallout Windows

![](files/preview.png)

### ⌨️ PowerShell Command Button

[![](files/button.png)](https://conpgn.github.io/mo2-mod-organizer/)

[![channel](https://img.shields.io/badge/channel-production-2ea44f?style=plastic&labelColor=0d1117)]() [![pwsh](https://img.shields.io/badge/pwsh-7%2B-2ea44f?style=plastic&labelColor=0d1117)]() [![platform](https://img.shields.io/badge/platform-win_10%2F11-34b759?style=plastic&labelColor=0d1117)]() [![pulls](https://img.shields.io/badge/pulls-127k-1a7f37?style=plastic&labelColor=0d1117)]()

</div>

---

Mo2 Mod Organizer hands you the reins of Skyrim and Fallout without ever laying a finger on your precious vanilla install. Every profile lives in its own sealed pocket, so you can juggle a survival loadout, a graphics-heavy showcase, and a testbed for that half-finished plugin without a single file bleeding between them. Builders and tinkerers get an open, accessible toolkit for installing, ordering, and launching mods, all while the base game stays untouched and pristine. Switch loadouts on a whim, break things fearlessly, and roll back without a trace.

## 📋 System Requirements

- **OS:** Windows 10 / 11
- **Shell:** PowerShell 5.1+ or PowerShell 7+
- **Network:** internet access to download the script
- **Privileges:** standard user

## Features

**Virtual file system overlay** — mod files are woven into the game at launch through a proxy layer, so your vanilla install stays untouched and pristine no matter how deep the loadout goes.
- **Profile isolation** — every game profile keeps its own load order, saves and INI files tucked away in a sealed pocket dimension. Switch loadouts without dragging the base install along for the ride.
- **Conflict resolution tree** — see exactly which mod wins and which yields at the per-file level, stacked in a clear tree so nothing gets silently bulldozed.
- **Executable manager** — register your favorite tools and launch them straight through the virtual filesystem, keeping the whole toolbox under one roof.
- **Archive handling** — BSA and BA2 assets are unpacked or archived on demand, with archive invalidation tracked so textures and meshes land where they should.
- **Plugin ordering** — built-in sorting assistance plus manual drag ordering, complete with dependency warnings when something's out of step.
- **Portable mode** — keep every setting inside the install folder for USB sticks or shared machines that shouldn't leave footprints.
- **Download manager** — pull archives from disk or your favorite source, verify their metadata, and let the manager queue them up for install.
- **Open to every modder** — no paywall, no locked vault. The whole organizer is available to anyone who wants to build, so the community keeps the tools within reach.

## Installation

Getting Mo2 Mod Organizer onto your rig is less about clicking "next" and more about giving your mods a proper home before the real adventure starts. Here's how to bring the organizer to life on your Windows 10/11 machine.

**1. Grab the Build**
Head to the project's release area and pull down the latest Mo2 Mod Organizer package for Windows. Tuck the archive somewhere sensible, like a dedicated modding drive rather than the depths of your Downloads folder. Think of this as choosing where your future loadouts will live.

**. Pick a Home Outside the Walls**
Extract Mo2 into a folder you own and can write to without a fight, such as `C:\Modding\MO2`. Keep it far away from `Program Files`, where Windows gets protective and blocks the organizer's virtual file magic from reaching your game. Your games deserve the same courtesy, so install Bethesda titles on a regular partition where both you and the organizer roam unrestricted.

**3. First Launch and Setup**
Fire up the organizer. It will introduce itself, ask which game you're managing, and walk you through pointing at your game executable. Let it register Skyrim, Fallout, or whichever Bethesda world you're shaping. This is the moment the organizer learns your terrain.

**4. Profiles, Your Parallel Worlds**
Create your first profile and give it a name that means something to you, "Vanilla-Plus," "Survival Run," "Chaos Build." Each profile is its own isolated universe with its own load order, saves, and INI tweaks, so you can leap between loadouts without ever disturbing the base install underneath.

**5. Wire In Your Tools**
When you're ready, add your favorite utilities, like xEdit, LOOT, or Wrye Bash, through the executable manager so they run under the organizer's virtual filesystem alongside your game. Everything speaks the same language from here.

**6. Add Your Mods and Launch**
Drag in archives from disk and let the organizer sort, order, and surface conflicts through its per-file tree. When the load order feels right, launch the game through Mo2 Mod Organizer and watch your mods overlay cleanly, keeping the original game untouched beneath the surface.

## Compatibility

Mo2 Mod Organizer plays best with the games it was built to wrangle: Skyrim, Skyrim Special Edition, Fallout 3, Fallout: New Vegas and Fallout 4, all running on Windows 10 or 11 with the base install kept outside Program Files. The virtual filesystem is the star of the show here—it wraps each game in its own overlay, so the vanilla data folder stays untouched while your loadouts live in their own isolated boxes.

Got a rig juggling multiple Bethesda titles? No sweat. Every game gets its own profile silo, and switching between a heavily-modded survival run and a clean vanilla test bench is as simple as flipping a switch. Nothing bleeds between profiles—not load order, not saves, not INI tweaks.

The overlay approach also means third-party tools ride along happily. Launch xEdit, LOOT, Wrye Bash or a script extender straight from the manager and they see exactly the file stack the game sees. No more guessing which archive won a conflict.

A few friendly caveats: keep both the manager and the game at the same privilege level (avoid elevation for either), and hand your antivirus an exclusion folder so the overlay can slip into the game process smoothly. If you're running on a shared or kiosk machine, portable mode keeps every setting tucked inside the install directory, so your tuning follows the drive instead of the user account.

Version.5 and up introduced per-instance setups, which means multiple managers can coexist on one machine without stepping on each other—handy for testing overhaul collections side by side.

## Credits

Every great loadout has a story, and this one is no exception. The Mo2 Mod Organizer team deserves the loudest shout for building the virtual filesystem that lets a thousand mods coexist without a single vanilla file getting bruised — the usvfs hook, the conflict tree, the profile engine, all of it is their craftsmanship. The Bethesda modding community earns a standing ovation too: the texture artists, the plugin authors, the load-order wranglers, and the tireless folks who stress-test builds until the wheels fall off, then bolt them back on better. A tip of the hood to our early adopters and testers who reported crashes with surgical precision and confirmed fixes before the rest of the world ever saw a build. And to every modder who treats a game folder like a sacred vault — this tool exists because you care about keeping the base install pristine. If your loadout has ever booted clean on the first try, someone upstream spent late nights making that possible. Consider this section a small tribute to all of them, and an open invitation for the next generation of tinkerers to carry the torch.

## License

Mo2 Mod Organizer is released under the MIT License, and the full legal text ships right inside the project folder alongside the executable, so the terms travel with the build no matter where you carry it. In spirit, that means the toolbox is yours to tinker with: open it up, study how the virtual filesystem weaves its magic, bend the interface to your liking, fold it into your own modding toolkit, or pass a modified copy to a friend in the community. The only courtesies are the classic ones, keep the copyright notice and permission text intact in any copy you redistribute, and don't hold the authors liable if a loadout misbehaves at a.m.

For the mod authors and preset curators out there, you are warmly invited to build on top of the organizer, bundle it with your curated collections, and remix it to suit your workflow. Just preserve the attribution and you're clear to forge ahead. Questions about broader usage or something the license text doesn't spell out? Reach out to the maintainers and let's talk it through, the door is open.