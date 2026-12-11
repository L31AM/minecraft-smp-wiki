# 📦 ChunkSync: copy builds to creative

[← Back to pages](README.en.md) ・ [中文](chunksync.md)

> 🎬 Video guide: coming soon

Want to redesign your home or try new ideas in creative, without building it again from scratch? Use `/sync` to copy chunks from survival to creative.

## First: what is a "chunk"?

The Minecraft world is made of **chunks**. Each chunk is **16 × 16 blocks**, from the bottom of the world all the way to the sky. Press `F3 + G` to see chunk borders.

ChunkSync always copies **whole chunks** (from the very bottom to the very top).

**It works in every dimension**: the Overworld, the Nether and the End. Chunks are copied into the **same dimension** in creative.

## Steps (in survival)

**1. Pick chunks**

Stand inside the chunk you want to copy and type:

```
/sync add
```

You will see walls made of particles:

| Color | Meaning |
|---|---|
| 🟩 Green | Picked. Picked chunks next to each other join into one big box |
| 🟨 Yellow | The chunk you are standing in (not picked yet) |
| 🟥 Red | Someone locked it in creative. You can't pick it |

Walk to the next chunk and `/sync add` again, until you are done.

- Up to **16 chunks**, and they must fit inside a **4 × 4 chunk** area
- Picked the wrong one? Stand in it and type `/sync remove`. Start over: `/sync clear`
- See what you picked: `/sync list`

**2. Send**

```
/sync send
```

A summary pops up in chat. Click **[Confirm]**. (If you don't click within 60 seconds, run `/sync send` again.)

**3. Wait a few seconds**

When it's done, you get a message saying the sync to creative has finished.

**4. Go look in creative**

```
/server creative
```

Your build will be at the **same coordinates**.

## ⚠️ Important

- Anything already at that spot in creative will be **replaced**, including mobs and chests
- What gets copied: blocks, items in chests, signs, mobs, item frames, armor stands. **Players and the Ender Dragon are not copied**
- After sending, you must wait **60 seconds** before you can send again
- The chunks must be near you (loaded) to send. If they are too far, it will ask you to move closer
- Sent the wrong thing? Ask an admin to run `/sync undo` in creative

## 🔒 Lock your land in creative

Built something that only exists in creative? Lock it, so other people's syncs can't replace it.

In **creative**, stand inside the chunk you want to protect:

| Command | What it does |
|---|---|
| `/sync lock` | Lock this chunk. Only you can sync into it now |
| `/sync unlock` | Remove the lock here |
| `/sync locks` | List your locked chunks. For 30 seconds, yours are shown with a 🟦 blue box and other people's with a 🟥 red box |

- Each player can lock up to **16 chunks**
- If someone sends chunks that include your locked ones, your chunks are **skipped**. The rest still sync
- A lock only stops "being replaced by a sync". It does **not** stop people from building or breaking things in creative directly

## Forgot a command?

Type `/sync help` in the game for a step-by-step guide. (It shows Chinese if your game language is Chinese, and English for every other language.)

## Source code

ChunkSync is a mod made for this server. The code is public on GitHub: [L31AM/minecraft-chunk-sync](https://github.com/L31AM/minecraft-chunk-sync). Players **don't** need to install it. It only runs on the server.
