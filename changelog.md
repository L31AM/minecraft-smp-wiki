# 📝 更新紀錄

[← 回目錄](README.md) ・ [English](changelog.en.md)

伺服器有改動時會記在這裡，最新的在最上面。

---

## 2026-12-12：datapack 換成 mod，大幅減少卡頓

### 為什麼要換？

最近伺服器常常卡（TPS 掉到 16 左右）。用 spark 檢查後發現，**大約 1/4 的運算時間都花在 datapack 上**。datapack 只能用指令寫，所以必須**每秒 20 次**檢查所有玩家和生物。

改用 mod 之後，功能只有在**事情發生的時候**才會動（例如你真的砍了一根木頭），平常幾乎不佔效能。

**你還是不用裝任何東西**，進來就能玩。

### 換了什麼

| 功能 | 以前（datapack） | 現在（mod） |
|---|---|---|
| ⛏️ 連鎖挖礦 | Veinminer datapack | **Veinminer** mod（同一個作者） |
| 🪓 一次砍整棵樹 | TreeCapitator | **TreeCapitator Lite** |
| 💀 生物頭顱 | All Mob Heads | **Just Mob Heads** |
| 🧑 玩家頭顱 | Players Drop Heads | **Just Player Heads** |
| 📦 不用放下就能開界伏盒 | Quick Shulker Boxes datapack | **Quick Shulker Boxes** mod 版 |
| 🔧 原版小改善 | Vanilla Refresh datapack | **Vanilla Refresh** mod 版 |
| 🪑 到處坐 | Sit Anywhere（`/trigger sit`） | 改用 **Vanilla Refresh** 內建的坐下功能 |

**沒有換的**：💤 AFK Display 還是 datapack，用法一樣。🛋️ FurniCraft 也還在，但**預計下一個版本會移除**，先不要用它做太多家具。

### 新增

- **Let Me Despawn**：在原版裡，怪物（殭屍、骷髏…）**撿起地上的東西之後就永遠不會消失**，越積越多，伺服器就越卡。現在牠們會正常消失，**撿走的東西會掉回地上**，不會不見。

### ⚠️ 跟以前不一樣的地方

- **🏆 頭顱獵人（Head Hunter）成就不見了**。那些成就是 All Mob Heads datapack 附的，換成 mod 之後就沒有了。已經拿到的頭顱還在，可以照常使用。
- **🪓 砍樹的方式變了**：
  - 一樣是**拿斧頭砍樹幹**，整棵樹會一起被砍掉
  - **沒有樹倒下來的動畫了**，樹會直接消失、掉出木頭
  - **蹲下（按住 `Shift`）砍就只會砍一格**，想慢慢修樹的時候很好用
  - `/trigger TreeCapitator` 設定選單**沒有了**
- **🪑 坐下的方式變了**：`/trigger sit` 不能用了。現在要**空手**、**看正下方**、蹲下（按住 `Shift`）再按右鍵，再蹲下就站起來。
- **🐾 想留住的生物要取名字**：Let Me Despawn 也會讓**撿過東西的生物**正常消失。如果你有想養著的生物（例如撿了東西、還想留下來的殭屍或狐狸），**一定要用命名牌（Name Tag）幫牠取名字**，取了名字的生物不會消失。

> 發現其他怪怪的地方，請到 Discord 回報。
