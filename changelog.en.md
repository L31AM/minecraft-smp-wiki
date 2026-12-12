# 📝 Update log

[← Back to pages](README.en.md) ・ [中文](changelog.md)

Server changes are listed here, newest first.

---

## 2026-12-12: Datapacks replaced with mods (a lot less lag)

### Why?

The server has been laggy lately (TPS dropped to around 16). A spark profile showed that **about a quarter of the server's time was spent on datapacks**. Datapacks can only use commands, so they have to check every player and mob **20 times a second**.

Mods only do work **when something actually happens** (for example, when you break a log), so they cost almost nothing the rest of the time.

**You still don't need to install anything** to play.

### What changed

| Feature | Before (datapack) | Now (mod) |
|---|---|---|
| ⛏️ Vein mining | Veinminer datapack | **Veinminer** mod (same author) |
| 🪓 Chop whole trees | TreeCapitator | **TreeCapitator Lite** |
| 💀 Mob heads | All Mob Heads | **Just Mob Heads** |
| 🧑 Player heads | Players Drop Heads | **Just Player Heads** |
| 📦 Open shulker boxes in hand | Quick Shulker Boxes datapack | **Quick Shulker Boxes** mod version |
| 🔧 Small vanilla improvements | Vanilla Refresh datapack | **Vanilla Refresh** mod version |
| 🪑 Sit anywhere | Sit Anywhere (`/trigger sit`) | The sitting feature built into **Vanilla Refresh** |

**Not changed**: 💤 AFK Display is still a datapack and works the same. 🛋️ FurniCraft is still here too, but it's **planned to be removed in the next version**, so don't build too much furniture with it.

### New

- **Let Me Despawn**: in vanilla, a mob (zombie, skeleton…) that **picks up an item never despawns**. They pile up and the server gets slower. Now they despawn normally, and **the items they picked up drop on the ground**, so nothing is lost.

### ⚠️ What's different now

- **🏆 The Head Hunter advancements are gone.** They came with the All Mob Heads datapack, so they went away with it. Heads you already have still work as normal.
- **🪓 Tree chopping works differently:**
  - Still the same idea: **break a trunk with an axe** and the whole tree is cut
  - **There is no falling-tree animation anymore.** The tree just breaks and drops its logs
  - **Sneak (hold `Shift`) to break only one log.** Handy when you want to trim a tree
  - The `/trigger TreeCapitator` settings menu **is gone**
- **🪑 Sitting works differently:** `/trigger sit` no longer works. With an **empty hand**, **look straight down**, sneak (hold `Shift`) and right-click to sit. Sneak again to stand up.
- **🐾 Name the mobs you want to keep:** Let Me Despawn also lets **mobs that picked up items** despawn. If there's a mob you want to keep (for example a zombie or fox that picked something up), **put a name on it with a Name Tag**. Named mobs never despawn.

> If anything else seems wrong, please report it on Discord.
