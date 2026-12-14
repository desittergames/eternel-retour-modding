<!--
  THE PLAYER-FACING MODDING GUIDE. This file IS the README of the public
  https://github.com/desittergames/eternel-retour-modding repo — CI copies it there verbatim on a v* tag,
  alongside the generated reference and the examples.

  So: edit it HERE. An edit made in the public repo will be overwritten by the next release. It used to be the
  other way round (see docs/plan/mods-client-and-shared.md and PR #382), because that repo's README carried the
  examples index; the index now lives in examples/README.md and generates itself, so there is nothing left
  there that this file cannot own.
-->

# Modding L'Éternel Retour: Death Gamble

A mod is a folder. It can add creeps, bosses, items, heroes, sprites, sounds, translations and behaviour —
without touching the game's files, without compiling anything, and without the game being rebuilt.

**Start here:** copy an example out of [`examples/`](examples), drop it in your `mods/` folder, and turn it on.
They are meant to be read in order — each adds one idea to the one before it, and the list of what each shows
is in [`examples/`](examples) itself. Fork the repo and edit them.

> **Scope of this page.** This is the guide: layout, rules, worked examples, and the mistakes that cost real
> time. The exhaustive *key → type → default* tables are **generated from the game's own config classes** and
> live in the reference (see [Reference](#reference)) — hand-maintained schema tables rot, and a wrong reference
> is worse than none.

---

## 1. Your first mod in two minutes

Next to the game executable there is a `mods/` folder (the Mods manager can open it for you — see below).
Create this inside it:

```
mods/
  hello-mod/
    mod.yaml
    config/
      combat.yaml
```

`mod.yaml` — the manifest. Every field is optional:

```yaml
name: "Hello Mod"
version: "1.0.0"
description: "Makes grunts enormous."
```

`config/combat.yaml` — your changes, in the same shape as the game's own config:

```yaml
creeps:
  grunt:
    scale: 3.0        # everything else about the grunt is left alone
```

Now start the game → **Options → Mods**, turn `hello-mod` **ON**, and back out. Grunts are enormous.

**Mods are off until you turn them on.** Dropping a folder in never changes your game by itself.

---

## 2. Installing mods

Three ways, all equivalent:

- **Drag** a mod folder or `.zip` onto the game window.
- **Copy** a `.zip` into `mods/` — it is unpacked on the next scan.
- Unzip it into `mods/` yourself.

On Steam there is a fourth: **subscribe** on the game's Steam Workshop page (`B` / `Select` in the Mods manager
opens it). Steam downloads the mod and keeps it updated; it shows in the Mods manager with a **WORKSHOP** tag.
Unsubscribe and it is gone. To share your own mod this way, see
[Sharing your mod on the Steam Workshop](#10-sharing-your-mod-on-the-steam-workshop).

In the Mods manager, **`O`** (or **`Y`** on a pad, or the folder icon) opens the `mods/` folder. If you add a
mod while the game is running, it appears when you alt-tab back — no need to reopen the panel.

An installed mod always arrives **disabled**. Installing is not the same as agreeing to run it.

---

## 3. Enabling, load order, and applying

The Mods manager lists every mod it found.

| | |
|---|---|
| **Toggle** | `Enter` / `A`, or click the `[ ]` box |
| **Reorder** | `←`/`→`, or drag the row with the mouse |
| **Apply now** | `R` / `X` |
| **Open folder** | `O` / `Y` |
| **Publish to the Workshop** (Steam) | `P` / `RB` — see [section 10](#10-sharing-your-mod-on-the-steam-workshop) |
| **Open the Workshop** (Steam) | `B` / `Select` — the selected mod's page if it has one |

**Order is priority, and later wins.** If two mods change the same thing, the one further down the list wins.

Changes apply when you **return to the save menu** (leaving a run is enough) — or immediately with `R`. You
never have to restart the game.

---

## 4. What goes in a mod

```
mods/my-mod/
  mod.yaml                 manifest
  config/                  YAML overlays — same filenames as the game's config
    combat.yaml            creeps, attacks, bosses, skills
    items.yaml             items and artefacts
    heroes.yaml            heroes, starting items
    biomes.yaml            which creeps spawn where
    animations.yaml        sprite sheets and clips
    story.yaml             memory scenes and flashbacks, dialogue exchanges
    campaign.yaml, level.yaml, sfx.yaml, …
  assets/                  your own files, mirroring the game's asset tree
    stranded/sprites/creep/my_creep.png
    audio/sfx/my_sound.ogg
  i18n/                    your text
    strings.xml            English (also the fallback for every language)
    strings_fr.xml         French
  scripts/                 Lua behaviour (optional)
    verbs.lua
```

Nothing is required except `mod.yaml`. Ship only the folders you use.

---

## 5. The merge rules

Your config is **merged into** the game's, not swapped for it. Four rules, and they are the whole model:

**Maps merge by key, recursively.** Set one field, leave everything else alone:

```yaml
creeps:
  grunt:
    maxHealth: 40      # grunt keeps its art, speed, attacks, drops…
```

**A new key adds new content.** This is how you add a creep rather than change one:

```yaml
creeps:
  my_slime:            # a name the game has never heard of
    maxHealth: 35
    attacks: [{ attack: claw, priority: 1 }]
```

**`~` deletes.** A tombstone removes the base entry entirely:

```yaml
creeps:
  spitter: ~           # this creep no longer exists
```

**Lists replace — unless you use `+`.** A plain list wipes what was there; `key+` appends:

```yaml
heroes:
  vanguard:
    startItems: [my_item]     # REPLACES the hero's starting items
    startItems+: [my_item]    # adds to them — and lets other mods add too
```

> Prefer `+` when you mean "also this". Plain replacement silently discards content you never meant to touch,
> and makes your mod incompatible with any other mod extending the same list.

---

## 6. Adding content

### A creep with its own sprite

`config/combat.yaml` — the creep:

```yaml
creeps:
  my_slime:
    maxHealth: 35
    chaseSpeed: 2.2
    attackRange: 1.5
    scale: 2.4
    xpValue: 3
    attacks: [{ attack: claw, priority: 1 }]
```

`config/animations.yaml` — its art. The entity key is `creep_` + the creep's name:

```yaml
entities:
  creep_my_slime:
    sheet: { image: "stranded/sprites/creep/my_slime.png", cellWidth: 26, cellHeight: 21 }
    clips:
      idle:   { from: 0,  to: 4,  fps: 6,  loop: true }
      walk:   { from: 8,  to: 11, fps: 10, loop: true }
      attack: { from: 16, to: 22, fps: 14, loop: false }
      dead:   { from: 24, to: 31, fps: 16, loop: false }
    actions: { IDLE: "idle", MOVE: "walk", WINDUP: "attack", ATTACK: "attack", DEAD: "dead" }
```

…and put the image at `assets/stranded/sprites/creep/my_slime.png`.

> Two things about creep sprites that surprise everyone:
>
> - **`color:` does nothing.** The field exists and is ignored — creeps draw their sprite's own colours. To
>   recolour one, ship a recoloured sheet.
> - **Size comes from `scale`, not your cell dimensions.** Art drawn edge-to-edge in its cell renders much
>   larger than a character sprite of the same `scale`, because character art sits in its cell with margins. If
>   your creep dwarfs the player, pad the art rather than fighting it with `scale`.

Then make it spawn — `config/biomes.yaml`:

```yaml
biomes:
  wasteland:
    phases:
      - until: 0.5
        label: "Slime Tide"
        alive: 30           # how many are around you at once — a POPULATION, not a spawn rate
        refillEvery: "1s"   # how often the game tops that back up…
        refillBatch: 3      # …and how many it may add each time
        mix: { my_slime: 6, grunt: 2 }
```

> **`alive` is the dial you actually want.** It is a *target concurrent count*: the game keeps topping the field
> back up toward it as the player kills, so a strong build gets faster turnover rather than an empty screen, and
> a weak one can't be buried under an ever-growing flood. `refillBatch / refillEvery` is how fast the top-up can
> happen — which also makes it the **fastest anyone can kill in this phase**, and therefore how quickly the best
> build can push the boss gauge along.

Packs and surges — the scheduled threats — are a separate stream, defined once in `events:` and referenced by
name from a phase's `events.cycle` (fired in order, on the phase's own clock) or from `beats` (fired once,
guaranteed, at a point on the boss gauge):

```yaml
biomes:
  wasteland:
    events:
      slime_knot:  { kind: pack,  mix: { my_slime: 4 }, spread: 2.5 }
      slime_tide:  { kind: surge, mix: { my_slime: 12 }, arcDeg: 90, holdArc: "8s" }
    phases:
      - until: 1.0
        alive: 60
        refillEvery: "0.8s"
        refillBatch: 4
        mix: { my_slime: 6, grunt: 2 }
        events: { every: "15s", cycle: [slime_knot, slime_tide] }
```

A `pack` lands as one cluster around a single point, `spread` metres wide — a position problem. A `surge` pours
in from **one direction** (an arc `arcDeg` wide, behind the player), and for `holdArc` afterwards the normal
creep stream keeps coming from that same side — a build problem with a guaranteed way to run.

> **Everything you didn't write carries over.** `phases` and `beats` are lists, so writing either replaces the
> biome's wholesale; `events` is a **map**, so your entries merge in beside the biome's own and you can add one
> pack without restating the rest.
>
> Two keys are worth knowing about even if you never write them: `minDuration` is the soonest the boss can
> arrive (a *ceiling* on the gauge — the player can't rush the phase spine by killing faster), and `maxDuration`
> is the latest (a *floor* — a run that stalls still ends in a boss fight). The opener falls out of the first:
> `phases[0].until × minDuration` is how long your first phase lasts, so `until: 0.5` above puts the player in
> the slime tide for half of the biome's `minDuration`. `"0s"` switches either wall off.

### How creeps move

`behavior:` chooses the movement:

| | |
|---|---|
| `CHASER` | walks straight at you (the default) |
| `KITER` | holds `preferredRange`, backing off when you close |
| `ORBITER` | closes, then circles instead of converging |

```yaml
creeps:
  my_skirmisher:
    behavior: KITER
    preferredRange: 5.0
    attackRange: 8.0
    attacks: [{ attack: spit, priority: 1 }]
```

> **A stand-off creep needs a ranged attack.** Give a `KITER` a melee attack with `chargeSpeed` (like `claw`)
> and it will lunge at you regardless — charging is what that attack *does*. Give it one whose `range` is
> shorter than `preferredRange` and it will hold position and never fire. The game warns about both; see
> [Troubleshooting](#9-when-something-doesnt-work).

### A boss fight

Bosses normally run a built-in script. Author `phases:` and yours runs instead — a cycle of phases, each firing
its actions on independent timers:

```yaml
bossVariants:
  mech:
    phases:
      - label: "Bombardment"
        duration: "6s"
        actions:
          - { action: RING_AT_PLAYER, every: "1400ms" }
          - { action: RING, every: "900ms", count: 2, delay: "400ms" }
      - label: "Swarm"
        duration: "7s"
        actions:
          - { action: ADDS, every: "2s", count: 5 }
```

Actions: `RING`, `RING_AT_PLAYER`, `FAN`, `RADIAL`, `TWIN_GUNS`, `ADDS`. Use `delay` to stagger actions so they
don't all fire on the same beat — that's the difference between a pattern and a metronome.

> `FAN`, `RADIAL` and `TWIN_GUNS` need the boss to have a `projectileAttack`. Without one they fire nothing,
> silently. The game warns.

### Names and descriptions

Write them in the entry itself, English in its own fields and French in its `fr:` map — the same way the game's
own configs do:

```yaml
items:
  my_item:
    name: "Shock Line"
    desc: "Slain foes erupt in a line of blasts"
    fr: { name: "Ligne de choc", desc: "Les ennemis abattus éclatent en une ligne d'explosions" }
```

Items take `name`, `desc`, `prompt` and `lore`; skills and heroes `name` and `desc`; creeps `name`, `bossName` and
`lore`; Seams and Strains `name` and `desc`; achievements `label` and `desc`; campaign nodes `name` and `beat`.

Or `i18n/strings.xml` — merged into the game's text by key, so you only supply your own. A key there wins over the
config text, yours or the game's, so a mod can also rename the game's own content:

```xml
<resources>
    <string name="item.my_item.name">Shock Line</string>
    <string name="item.my_item.desc">Slain foes erupt in a line of blasts</string>
</resources>
```

Add `strings_fr.xml` for French. English is always merged, so a mod shipping only `strings.xml` still names its
content in every language.

---

## 7. Scripting (Lua)

For behaviour no config can express. **Optional** — most mods never need it.

`scripts/verbs.lua`:

```lua
function shockLine(x, y)
  local base = world.damage()          -- already scaled by the player's Power
  for i = -2, 2 do
    local falloff = 1.0 - (math.abs(i) * 0.25)
    world.damageArea(x + i * 2.2, y, 2.4, base * falloff)
    world.fx("fx_gamma_explosion", x + i * 2.2, y, 3.4 * falloff)
  end
end
```

Attach it to an item in `config/items.yaml`:

```yaml
items:
  my_artefact:
    icon: "shockwave"
    rarity: COMMON
    hooks:
      - { effect: SCRIPT, trigger: KILL, script: "my-mod:shockLine", damage: 60 }
```

`script` is `"<your mod's folder name>:<function name>"`. Triggers: `KILL`, `HIT`, `CRIT`.

### What scripts can do

| | |
|---|---|
| `world.damageArea(x, y, radius, amount)` | damage enemies in a circle |
| `world.damage()` | the verb's damage, already scaled by the player's build |
| `world.fx(name, x, y, size)` | play a visual effect (any animation entity, yours or the game's) |
| `world.log(msg)` | write to the console — your main debugging tool |

### What scripts cannot do

Scripts run **sandboxed**, and this is not configurable:

- **No `io`, no `os`, no filesystem, no network, no processes.** Nothing outside the game.
- **No Java/Kotlin access.**
- **No `require` of files outside your mod.**
- **It's Lua 5.2**, not 5.4 — no integer division `//`, no bitwise operators (use `bit32`), no integer subtype.
- **No per-frame callbacks.** Scripts fire on events, never every tick.
- **No UI or HUD scripting.** Scripts run inside the simulation, not the interface.

A script that crashes, or loops forever, is stopped and *its* mod is muted for the session. The game keeps
running, and other mods are unaffected.

---

## 8. What mods cannot do (yet)

Worth knowing before you plan something:

- **Custom UI / HUD elements**, including damage meters.
- **New stats, new skill types, or new item-effect kinds** — these come from fixed lists you can pick from but
  not extend.
- **New boss *mechanics*** — `phases:` composes the existing set-pieces into new sequences; it can't invent an
  attack that doesn't exist.
- **Replacing art inside the game's packed atlases.** Your mod's *own* files always work.
- **Multiplayer:** the host's mods drive the game. Everyone should install the same set.

---

## 9. When something doesn't work

**Open Options → Mods first.** It tells you two different things:

- **`ERROR`** (red) — the mod failed to load and was **disabled automatically**. Usually broken YAML. The
  detail line names the file and the parser's complaint. Fix it and re-enable to retry.
- **`warning`** — the mod loaded, but something in it almost certainly won't do what you meant (a `KITER` that
  can't shoot; a boss phase that fires nothing). The mod stays **on**; this is advice, not a failure.

**A broken mod never takes the game down**, and never takes another mod with it.

**Check the console output.** Mod problems print with a `Mods:` prefix, and `world.log()` from your scripts
appears as `Mods[lua]:`. When an effect is off-screen or you're not sure a script ran, a log line is the only
evidence that survives — put one in early.

**Common surprises:**

| Symptom | Cause |
|---|---|
| Nothing changed | The mod is off, or you didn't apply — leave the run, or press `R` |
| Creep is the default sprite | No `creep_<name>` entry in `animations.yaml`, or the image path is wrong |
| Creep is enormous / tiny | Size comes from `scale`, **not** your cell size — art drawn edge-to-edge in its cell renders far bigger than a character sprite with margins. Pad the art, or lower `scale` |
| Recolour did nothing | `color:` is ignored for creeps — ship a recoloured sheet |
| A hero lost its starting item | You used `startItems:` (replaces) instead of `startItems+:` (appends) |
| A `KITER` charges you | Its attack has `chargeSpeed` — give it a ranged attack |
| Boss phase does nothing | Projectile actions with no `projectileAttack` on the boss |
| Your item has no name | No `name:` in its `items.yaml` entry (or `item.<id>.name` in `i18n/strings.xml`) |
| Two mods fight | Load order — the lower one wins. Reorder them |

---

## 10. Sharing your mod on the Steam Workshop

If you play on Steam, you can publish a mod straight from the game — no website upload, no separate tool.

### Publishing

1. Your mod must be a folder in your `mods/` folder. Mods you subscribed to belong to their author and can't
   be published.
2. In **Options → Mods**, select it and press **`P`** (**`RB`** on a pad).
3. Pick a **visibility** with `←`/`→`: **Private** (only you), **Friends only**, or **Public**. A new item
   starts on Private, so nothing goes public by accident.
4. Press **`Enter`** / **`A`** to upload. **`H`** / **`LB`** opens the Steam Workshop terms — submitting an item
   means agreeing to them.

When the upload finishes, the item's page opens in the Steam overlay. **On your first upload, accept the
Workshop agreement there** — until you do, the item stays hidden from everyone but you. New items also go
through Steam's automatic content check, which hides them for a few minutes.

### What gets uploaded

| | |
|---|---|
| **Files** | the **whole mod folder**, as it is — leave out test files and anything you don't mean to share |
| **Title** | `name:` from `mod.yaml` |
| **Description** | `description:` from `mod.yaml` |
| **Preview image** | `preview.png` or `preview.jpg` in the mod folder, **under 1 MB** (optional) |
| **Change note** | `v` + `version:` from `mod.yaml` |

The title and description are rewritten from `mod.yaml` **every time you publish**, so edit them there, not on
the Steam page. Screenshots, videos and tags are added on the Steam page and are left alone.

### Updating

The first upload writes a line into your `mod.yaml`:

```yaml
workshopId: 3843870241
```

**Keep it.** It is how the next publish knows to update that item instead of creating a new one. To update,
change your files, raise `version:`, and press `P` again — visibility now starts on **Keep current**.
Subscribers get the update the next time Steam syncs.

- To publish a **separate** item from a copy of a mod, delete the `workshopId:` line in the copy first.
- If you subscribe to your own item, the Mods manager shows only your local folder while it is there, so the
  mod never loads twice.

### Workshop mods in play

A subscribed mod behaves like one you installed by hand: it arrives **off**, you turn it on and order it in
the Mods manager, and its scripts run under the same sandbox. Everything in this guide applies to it.

| Message | What to do |
|---|---|
| *Only your own mods, in the mods folder, can be published.* | The selected row is a subscribed mod. Copy it into `mods/` only if its licence allows, and remove its `workshopId:` |
| *Publish failed: not your Workshop item* | The `workshopId:` belongs to someone else's item — delete the line to publish as new |
| *Publish failed: Workshop item gone* | The item was deleted on Steam — delete the line to publish again |
| No `P` / `B` prompts in the Mods manager | The game isn't running through Steam |

---

## Reference

**[reference.md](reference.md)** — every key the game accepts, its type, and its default, plus the full Lua API
and the accepted values for every setting that takes a fixed set (`behavior`, boss `action`, hook `trigger`…).

It is **generated from the game's own config classes**, and a test fails the build if the committed copy drifts
from them — so it describes what the game actually accepts, not what someone remembered to write down.

## A note on assets

**Ship art and audio you have the right to distribute.** Don't extract or redistribute the game's bundled
assets — they're licensed to the game, not to mods built on it. Your mod's own files, or assets you're licensed
for, only.

The examples look like coloured blobs for the same reason: their art is generated rather than borrowed. See
[`examples/`](examples) for how, and replace it with real art in your own mod.

## Contributing

Corrections and better examples are welcome — open an issue or a PR. Note that the **reference is generated**,
so fixes to it belong in the game's source rather than here. The guide is generated-adjacent: it is published
from the game repository, so a PR against it here will be overwritten — raise an issue instead and it will be
fixed at the source.

## Licence

The examples and documentation are [CC0](LICENSE) — public domain. Copy, paste and adapt them freely; you don't
need to credit anything. This applies to the contents of this repository only, **not** to the game or its
assets.
