# DungeonsHUD

**A customizable Minecraft Java HUD inspired by Minecraft Dungeons II.**

DungeonsHUD is a client-side Fabric mod that redesigns the Minecraft interface, combining a Dungeons-inspired visual style with animated HUD elements, contextual information, and extensive customization options.

The mod is designed to enhance the visual experience without altering vanilla gameplay mechanics.

---

## Screenshots

### Full Hotbar
![Full Hotbar](images/full_hotbar.png)

### Compact Hotbar
![Compact Hotbar](images/compact_hotbar.png)

### Player Effects Bar
![Player Effects Bar](images/party_effects.png)

### Party System
![Party System](images/party_system.png)

### Radial Menu
![Radial Menu](images/radial_menu.png)

### Settings
![Settings](images/settings.png)

---

## Features

### HUD Customization

- **HUD Style:** Dungeons 2 / Vanilla.
- **Independent HUD Scale:** AUTO / X1 / X2 / X3 / X4.
- **Background Opacity:** Adjustable Hotbar background transparency.
- **Customizable Hotbar:** Configure individual HUD elements according to your preferences.
- **HUD Values Key:** Temporarily reveal numerical HUD information using a configurable keybind.

### Hotbar

Two different slot layouts are available:

- **FULL:** Traditional 9-slot Hotbar.
- **COMPACT:** Compact 3-slot Hotbar.

The Hotbar integrates Health, Soul, Armor, Hunger, Sprint Indicator, Ammo, Locator Bar, and Contextual Bar into a unified interface.

### Health Bar

A redesigned and animated Health Bar that dynamically represents the player's current health.

- Smooth health transitions.
- Support for Absorption and increased maximum health.
- Visual feedback for critical health.
- Animated damage and healing numbers.
- Damage numbers follow randomized curved trajectories.
- Healing numbers rise vertically.
- Optional numerical health display.

### Soul Bar

The Soul Bar is a multifunctional HUD element that allows players to choose which information they want to display.

| Mode | Description |
|---|---|
| Hunger | Displays the player's current hunger using the standard 20 hunger points. |
| Combat Points | A visual combat counter based on Minecraft Java's attack cooldown system. Fully charged melee attacks and bow releases consume Combat Points, which gradually regenerate over time. |
| Durability | Displays the remaining durability of the weapon held in the player's main hand. |

Durability mode is particularly useful when using weapons enchanted with Mending, allowing players to visually monitor their durability being restored while collecting experience.

Combat Points is a purely visual feature and does not modify damage, attack speed, or gameplay mechanics.

**Default Mode: Durability.**

### Armor

The Armor indicator supports three different display modes:

- **None:** Disables the Armor display.
- **Armor Points:** Displays the player's current armor points.
- **Armor Durability:** Displays the durability condition of the player's equipped armor.

### Hunger

The Hunger indicator represents the player's current food level, ranging from 0 to 20 points.

Three numerical display modes are available:

- **Top Number:** Displays the value above the Hunger icon.
- **Item Number:** Displays the value in the bottom-right corner, similar to a vanilla item stack counter.
- **OFF:** Disables the numerical display.

Numerical values appear when hunger changes and gradually disappear through an animated transition.

### Sprint Indicator

A dedicated visual indicator representing the player's hunger-based sprint availability.

- **Blue:** Hunger is between 7 and 20 points.
- **White Flash:** A brief 381 ms visual notification when sprinting begins.
- **Gray:** Hunger is 6 points or below.

The Sprint Indicator does not introduce a stamina system, change movement speed, or modify sprint mechanics.

### Ammo

Displays the available ammunition when using ranged weapons.

The Ammo display can be enabled or disabled independently through the Settings Menu.

### Locator Bar

A redesigned version of Minecraft's Locator Bar, integrated directly above the Hotbar slots.

- Preserves distance-based LocatorObject states.
- Preserves directional and height information.
- Can be enabled or disabled independently.
- Integrated positioning with other Hotbar elements.

### Contextual Bar

A unified contextual bar that automatically adapts to the player's current situation.

- **Experience Bar:** Displays experience progression.
- **Vehicle Jump Bar:** Displays jump charge when riding compatible vehicles.
- **Oxygen Bar:** Displays remaining oxygen when required.

The player's experience level remains visible regardless of which contextual bar is currently active.

---

## Player Effects Bar

A customizable status effect display that separates beneficial effects from neutral and harmful effects.

Available display positions:

- Hotbar
- Top-Left
- Top-Right
- OFF

Status effects are organized into separate rows, with dynamic positioning and animated expiration indicators.

---

## Experimental Client-Side Party System

DungeonsHUD introduces an experimental Party System that operates entirely on the client side, without requiring additional server-side mods or plugins.

Players can create and manage a local party to monitor other players during exploration and combat.

### Party Features

- Up to four party members, including yourself.
- Player heads and names.
- Health indicators.
- Beneficial, neutral, and harmful status effects.
- Critical health notifications.
- Out of Reach and disconnection indicators.
- Dedicated Party Management Menu.
- Configurable party visibility and disconnection timer.

### Party Commands

| Command | Description |
|---|---|
| `/dparty add <player>` | Add a player to your party. |
| `/dparty remove <player>` | Remove a player from your party. |
| `/dparty clear` | Clear your party. |
| `/dparty menu` | Open the Party Management Menu. |

Alternatively, the Party Management Menu can be accessed through the Radial Menu or its dedicated configurable keybind.

### Client-Side Limitations

Party membership is managed locally and is not synchronized between players.

Since the system operates entirely on the client side, the availability of player information depends on the data received from the server.

This feature is experimental and may receive further improvements in future updates.

---

## Radial Menu

The Radial Menu transforms the player's Inventory key into a quick-access menu.

Available shortcuts:

- Inventory
- Advancements
- Party Menu
- Options

When riding a compatible vehicle, the Inventory section provides contextual access to both the player's inventory and the mount inventory.

### Interaction Modes

| Mode | Description |
|---|---|
| HOLD | Hold the Inventory key to open the menu and release it to confirm the selected option. |
| TOGGLE | Toggle the Radial Menu using the Inventory key. |
| OFF | Restore the original Inventory key behavior. |

---

## Additional HUD Improvements

### Chat Position

Customize the position of the Minecraft chat interface.

- LEFT
- CENTER
- RIGHT

### Boss Bar

A redesigned Boss Bar that matches the visual style of DungeonsHUD while preserving vanilla boss information.

### Title & Subtitle

Titles and subtitles are repositioned to the upper part of the screen, providing a cleaner and less intrusive display without occupying the center of the player's view.

---

## Settings

DungeonsHUD includes a dedicated configuration menu organized into the following categories.

### General

| Setting | Options |
|---|---|
| HUD Style | Dungeons 2 / Vanilla |
| HUD Scale | AUTO / X1 / X2 / X3 / X4 |

### Hotbar

| Setting | Options |
|---|---|
| Background Opacity | Adjustable |
| Slots | FULL / COMPACT |
| Armor | None / Armor Points / Armor Durability |
| Soul | Hunger / Combat Points / Durability |
| Health Number Visible | ON / OFF |
| Soul Number Visible | ON / OFF |
| Hunger | Top Number / Item Number / OFF |
| Player Effects | OFF / Hotbar / Top-Left / Top-Right |
| Ammo | ON / OFF |
| Locator Bar | ON / OFF |

### Party

| Setting | Options |
|---|---|
| Party | Enabled / Disabled |
| Party Effects | ON / OFF |
| Party Timer Disconnection | Adjustable |

### Others

| Setting | Options |
|---|---|
| Radial Menu | OFF / HOLD / TOGGLE |
| Chat Position | LEFT / CENTER / RIGHT |

---

## Compatibility

- **Minecraft:** Java Edition 26.3
- **Mod Loader:** Fabric
- **Environment:** Client-Side
- **Multiplayer:** No server-side installation required.

## Installation

1. Install Fabric Loader for the supported Minecraft version.
2. Install Fabric API.
3. Download DungeonsHUD.
4. Place the mod JAR file inside your Minecraft `mods` folder.
5. Launch Minecraft using the Fabric profile.

---

## Project History

Previous versions of the project documentation are preserved through GitHub's commit history.

- [Original README](https://github.com/Lostmortal/DungeonsHUD/blob/8abb6e87d0d073daa104def0c685ecaa4e6c0030/README.md)
- [Original README Commit](https://github.com/Lostmortal/DungeonsHUD/commit/8abb6e87d0d073daa104def0c685ecaa4e6c0030)

## Bug Reports & Feedback

Found a bug, visual glitch, or unexpected behavior?

Please report it through our official GitHub Issues page.

[Report a Bug – GitHub Issues](https://github.com/Lostmortal/DungeonsHUD/issues)

When submitting a report, please include:

- Your Minecraft version.
- Your DungeonsHUD version.
- A description of the issue.
- Screenshots, if available.

Feedback, suggestions, and ideas are always welcome!

---

## Developers

- **LostMortal**
- **Wholy**

## Community & Official Links

- 🌐 [LostMortal Official Website](https://lostmortal.com/)
- 🌐 [Wholy Official Website](https://wholy.tv/)
- 💬 [Join Our Discord Server](https://discord.com/invite/4uGXB8T)
- 💻 [DungeonsHUD GitHub Repository](https://github.com/Lostmortal/DungeonsHUD)

---

## Disclaimer

DungeonsHUD is an independent, unofficial Minecraft Java
modification inspired by Minecraft Dungeons II.

This project is not affiliated with or endorsed by Mojang
Studios or Microsoft.

All product names and trademarks belong to their respective owners.

---

*Inspired by Minecraft Dungeons II. An independent, unofficial Minecraft Java modification.*
