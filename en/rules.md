# Spell RPG — Rules

---

## Introduction

This is a modified rulebook based on *Spell: The RPG* by Kyle Adams. Core mechanics are preserved; the characteristics system has been redesigned and some rules have been reorganized or adjusted.

**The system** is a lightweight d6-based RPG. Its central mechanic is spellcasting through letter tiles: players draw tiles, spell words, and those words define what the spell does. The same mechanic drives character stats, creature power, and magic items.

**Design intent:** the rules are intentionally minimal. No setting assumptions are built in — the system works for fantasy, sci-fi, horror, or anything else. The lighter the rule, the easier it is to swap it out.

**On rules-as-written:** treat every rule as a starting point. If something doesn't fit the table, change it. The detailed rules — enchantment effects, the Unintended Consequences table, creature stats — are examples and suggestions, not mandates. Creating or adjusting a rule mid-session is expected and encouraged.

---

## Character Creation

### 1. Characteristics

Choose any number of characteristics from the grid. Distribute **12 points** among them. Minimum 0, maximum 6 per characteristic. A characteristic at 0 cannot be used for any roll. Fewer characteristics with higher values are generally more effective than many with low values. So 2-4 characteristics is recommended amount.

For each point invested, assign one **skill tag** — a specific skill, habit, or biographical fact explaining why the character has that level. Tags justify which characteristic applies in a given situation and what kinds of spells can be cast through it.

> **Example:** Athletics 3 might carry the tags: *grew up in the mountains / served in the city guard / tavern arm-wrestling champion.*

### 2. Starting Spells

Characters begin with **two permanent spells**. Their levels must sum to **4** (either 2+2 or 3+1).

- **First spell:** The character's earliest magical manifestation.
- **Second spell:** Their current signature spell.

Generate each as a normal new spell (see **Spells → New Spell**), but with **one die preset to 6** when determining the letter draw.

### 3. Weakness (Optional)

Assign the character a personal flaw — a fear, a vice, an emotional blind spot.

If the character overcomes the weakness through play, it converts into a strength: new characteristic points or a new spell.

---

## Characteristics

Each characteristic combines an **Aspect** (the domain it covers) and a **Method** (how the character engages). It describes both capability and disposition. Characters can combine characteristics of different aspects. Also they can use multiple characteristics from the same method.

|               | Body      | Mind      | Social    | Mystic    |
| ------------- | --------- | --------- | --------- | --------- |
| **Force**     | Athletics | Ingenuity | Charm     | Karma     |
| **Precision** | Agility   | Intellect | Insight   | Intuition |
| **Endurance** | Stamina   | Patience  | Authority | Faith     |

#### Force — Action here and now. Explosive effort, risk, and immediacy. The character doesn't wait for the right moment — they create it.

**Athletics** — Raw physical power and speed.
*Examples: breaking down doors, swimming in a storm, sprinting, wrestling, throwing heavy objects.*

**Ingenuity** — Quick thinking in a crisis. Street smarts. Finding a way out when there's no time to analyze.
*Examples: navigating without a map, improvising tools from junk, gambling, hiding fast.*

**Charm** — Likability, inspiration, and commanding attention. Working a crowd.
*Examples: acting, seduction, fast-talking a merchant, speeches, talking past a guard.*

**Karma** — The tendency to land in trouble and walk out by a miracle. Active luck.
*Examples: fool's luck, fortunate accidents, finding valuables by chance, avoiding lethal traps through sheer coincidence.*

#### Precision — Control and technique. The character acts like a surgeon or engineer. Minimum wasted motion, maximum effect.

**Agility** — Coordination, fine motor skill, and balance.
*Examples: archery, pickpocketing, tightrope walking, calligraphy, stealth movement, lockpicking.*

**Intellect** — Encyclopedic knowledge, logic, and analysis.
*Examples: history, medicine, investigating clues, deciphering languages, tactics, appraising objects.*

**Insight** — Reading hidden motives, empathy, and understanding people.
*Examples: detecting lies, lip-reading, negotiation, psychology, understanding animals.*

**Intuition** — Heightened perception bordering on the supernatural.
*Examples: sensing danger before it arrives, finding hidden passages, tracking by feel, reading the atmosphere of a cursed place.*

#### Endurance — Withstanding pressure and remaining unchanged. The foundation the character stands on.

**Stamina** — The body's capacity to endure hardship and deprivation.
*Examples: long marches, resisting poison or alcohol, working a forge or mine, staying awake for days.*

**Patience** — Mental stability, concentration, and discipline.
*Examples: long stakeouts, meditation, painstaking work, resisting fear or torture.*

**Authority** — Social weight, reputation, and commanding presence.
*Examples: leading a unit, knowledge of law and etiquette, intimidating with a look, rank within a guild or institution.*

**Faith** — An inner core of conviction in ideals or higher powers.
*Examples: keeping oaths, religious ritual, fanaticism, shielding one's mind from outside influence.*

---

## Spells

Spells work by drawing letter tiles and forming a word or phrase — the name or effect of the spell. The player decides what they're trying to do and what the word means in that context. The GM then decides how well it fits and assigns a modifier accordingly. A clever, specific word earns a bonus, a stretch earns a penalty. The dice determine how strong the spell is, the word determines what it actually does.

### New Spell

1. Declare a goal. Choose a characteristic to roll.
2. Roll dice equal to the characteristic's level.
3. Sum all dice. Draw that many letter tiles.
4. Spell one or more words from the drawn letters. Unused letters have no effect.
5. Describe how the spell achieves the goal within the context of the chosen characteristic.
6. The GM assigns a modifier: **+1 or +2** for fitting and creative, **−1 or −2** for vague or ill-fitting.
7. Roll the same characteristic again (**Impact Roll**) with the modifier applied.
8. Each die that meets or exceeds the target's defense deals **1 point of effect** (see **Attack & Defense**).

When a new spell is used offensively, extra 6s on the **defense roll** penalize both the casting roll and the Impact Roll (−1 per extra 6, minimum 1 die on each).

![[new_spell_impact.png]]

### Forced Cast

If a valid word cannot be formed, the player may:
- Reuse a letter multiple times (crossword style)
- Rotate a letter to resemble another
- Deliberately misspell a word

This is a **Forced Cast**. The spell functions, but the GM introduces a negative consequence. Forced casts count as **one tier higher** for Unintended Consequences.

### Held Cast

If no word can be formed at all:
- Keep tiles up to the characteristic's level. Discard the rest.
- On the character's next action, roll again and add the saved tiles to the new draw.
- The goal may change; the characteristic used cannot.
- saved letters persist only untill player's next turn

![[held_cast.png]]

### Permanent Spells

After casting a spell successfully, spend **1 Potential Point** to make it permanent (starts at level 1, max 6). (see **Progression** for costs)

A permanent spell is cast with a standard characteristic roll — no letter tiles required. Roll **characteristic level + spell level** dice. It always uses the same characteristic as when it was first made permanent. If that characteristic is reduced to 0, the spell cannot be cast until it recovers.

Raising a permanent spell's level costs **1 Potential Point per level**. Higher levels allow more difficult or larger-scale effects.

Keeping a spell permanently may leave physical marks on the caster, especially if it targeted themselves.

### Linked Spells

A permanent spell can serve as the base for a linked (child) spell.

- **Improvised:** Roll only the base spell's level. Draw letters and name a variation. No characteristic dice are added.
- **Permanent linked spell:** Costs **2 Potential Points per level**. When casting, roll **base spell level + linked spell level**.

Linked spells carry greater Unintended Consequences risk due to the larger dice pool.

### Co-op Spells

Multiple characters cast together using a crossword mechanic:
- One player places a word. Others add words **connecting** to existing letters.
- Each participant uses their own characteristic for their portion.
- Total impact is the **sum of all participants' Impact Rolls**.
- Making a co-op spell permanent costs **1 Potential Point per participant per level**. All original casters must be present to cast it again.
- Co-op spells count as **one tier lower** for Unintended Consequences.

![[coop_cast.png]]

### Ongoing Spells

Any new or permanent spell can be declared ongoing:
- Gains **Spirit** equal to its level (if permanent) or its Impact (if new).
- Acts once per round in Conflict, or on command outside Conflict (see **Checks & Conflicts**).
- While the caster maintains an ongoing spell, they cannot cast new spells — only standard characteristic rolls.
- The caster can end it at any time without spending an action.

The ongoing spell acts as an independent entity using **Spirit as its only stat**. Standard Conflict rules apply — it rolls Spirit to act, defends with Spirit when attacked. Each success it achieves costs 1 Spirit from its own pool. When Spirit reaches 0, the spell ends.

### Unintended Consequences

Magic rewrites reality. The more dice in a pool, the more reality resists. So powerful spells cause more severe unintended consequences.

**Magnitude** = total dice rolled before penalties.

| Tier | Dice | Effect |
|---|---|---|
| 1 — Safe | 1–6 | Cosmetic only. No mechanical impact. |
| 2 — Risky | 7–12 | Roll d6 or choose from the table below. |
| 3 — Epic | 13–18 | Plot-scale consequence equal in weight to the spell's goal. |

**Tier 2 table:**
(This table is a suggestion, final decision is on GM)

| d6 | Consequence |
|---|---|
| 1 | An Unspeakable appears — hostile |
| 2 | An Unspeakable appears — disruptive |
| 3 | Something important vanishes or breaks |
| 4 | The environment changes permanently |
| 5 | Caster takes d6 unblockable Spirit damage |
| 6 | Caster takes d6÷2 (round up) unblockable Spirit damage |

For Tier 3, scale each option up: one Unspeakable becomes many; a changed room becomes a changed city; damage is permanent.

**Modifiers:**
- Forced cast: +1 tier
- Co-op spell: −1 tier

---

## Checks & Conflicts

### Standard Check

The GM sets difficulty: **Average (4)** or **Hard (6)**. Or any other if they feel so.

The player chooses a characteristic and rolls that many dice. If any single die meets or exceeds the difficulty, the check succeeds. The player must justify why the chosen characteristic applies.

**Equipment modifiers:**
- **+1** for a helpful tool; **+2** for an ideal tool.
- **−1 or −2** for an inadequate or missing tool.

Modifiers are relative — if both sides have comparable equipment, neither gains a modifier. Modifiers apply after difficulty is already set.

![[impulse_test.png]]

### Epic Trials

For exceptional challenges, the GM may require **multiple dice to meet the difficulty simultaneously** (e.g., two 6s required). Used sparingly, for key narrative moments.

### Spirit

A character's **Spirit** is the sum of all their characteristic levels. It represents overall capacity to act.

When a character takes Spirit damage, specific characteristic levels are temporarily reduced. When all characteristics reach 0, the character is **Down**: alive, but unable to make any dice roll. Basic functions — speaking, moving — remain possible.

Spirit damage dealt in the current round applies at the start of the **next round**.

> The GM and group decide before the campaign whether Down can become permanent (death, captivity, etc.).

### Attack & Defense

Any attempt to harm or impose something on an unwilling character triggers a **Conflict**.

**Defense (resolved first):**
1. The defender chooses a characteristic and rolls.
2. The **highest die result** sets the difficulty for the attacker.
3. Each additional 6 beyond the first imposes **−1** on the attacker's roll (minimum 1 die).

**Attack:**
1. The attacker rolls their characteristic against the defender's difficulty.
2. Each die meeting or exceeding the difficulty deals **1 point of Spirit damage**.
3. Damage reduces the **characteristic the defender used**. Cannot go below 0; excess is lost.

Permanent spells used defensively take damage to their associated characteristic, not to the spell level. A permanent spell cannot be used if its characteristic reaches 0.

Each character gets **one action per round**. Defense does not cost an action.

![[attack_defense.png]]

### Special Effects

Spells can produce effects other than direct Spirit damage. State the goal before rolling. The Impact Roll replaces a standard attack roll.

- **Boon:** Each point of effect grants the target **+1 to one upcoming roll**.
- **Curse:** Each point of effect imposes **−1 on one upcoming roll**. Targets cannot defend against a Curse's effect, only against the casting roll itself.
- **Recovery:** Each point of effect restores **1 Spirit**, distributed across characteristics as the players choose. Recovery in Conflict is always Hard difficulty.

Special effect spells can be made permanent and used in any contextually appropriate way.

### Area of Effect

When a spell targets multiple characters:
- Total impact is distributed among targets.
- A die only affects a target if it meets or exceeds **that target's** defense value.

![[aoe_impact.png]]

### Tokens

The GM may award a **token** (a face-down letter tile) for:
- Exceptional teamwork
- A creative solution to a problem
- A particularly inventive spell
- Good roleplay that benefits the group

One token per player at a time. Spent at any point to:
- Add the tile's letter to a spell being cast
- Force a reroll of any die (player's preferred result stands)
- Request a hint or clarification from the GM

> The GM may skip tokens entirely or replace them with a different resource.

---

## Injuries & Recovery

### Natural Recovery

All Spirit damage is fully recovered after **a full day and night of rest**.

### Active Healing

Healing uses the same mechanics as a Boon (see **Special Effects**). The GM sets difficulty. Each point of effect restores 1 Spirit, distributed as desired. Healing in Conflict is always Hard.

### Impulse Limiters (Trauma)

At the GM's discretion, Spirit damage to a characteristic can be declared a **Limiter** — a lasting injury.

- The characteristic is **fixed** at its reduced value until treated.
- Checks with that characteristic **directly related to the injury** become Epic Trials (see **Epic Trials**).
- A characteristic at 0 cannot receive a Limiter.

**Treating a Limiter:**

The GM assigns severity:

| Severity | Defense dice |
|---|---|
| Bad | 4 |
| Severe | 8 |
| Traumatic | 12 |

The GM rolls that many dice as defense. The player attacks using their chosen recovery method. Each success reduces the Limiter by that amount (see **Attack & Defense**), gradually restoring the characteristic level. One treatment attempt per session, starting the session after the Limiter was received.

---

## Progression

Potential Points are awarded at the start of each session. **3 per character** is recommended. Up to 5 for particularly significant sessions.

Points are spent **during play**, at the moment they are needed.

| Purchase | Cost |
|---|---|
| Make a spell permanent (level 1) | 1 PP |
| Raise a permanent spell's level | 1 PP / level |
| Make a linked spell permanent (level 1) | 2 PP |
| Raise a linked spell's level | 2 PP / level |
| Raise a characteristic level | 3 PP |
| Add a Trait to a companion | 6 PP |

A characteristic may only be raised **once per session**. Spells may be raised multiple times per session if points allow.

Companions receive **half** the Potential Points their partner receives (round down).

---

## Equipment & Enchantment

### Equipment

Items do not provide static bonuses. They provide **conditional modifiers** to a specific action.

- **+1** for a helpful tool; **+2** for an ideal or high-quality tool.
- **−1 or −2** for an inadequate or missing tool (or none at all where one is required).

Modifiers are relative between all actors in a task. If both sides have equivalent equipment, neither gains a modifier. A character can carry as much as physical logic allows.

### Enchanted Items

Enchanted items are rare and character-defining. They function as normal equipment but carry an **Enchantment** — a unique magical property. Enchantments can be upgraded with Potential Points.

#### Alteration
Affects the form of a word within any spell. Simple versions change grammatical form (pluralize, change tense, shift part of speech). Advanced versions change a word to its antonym. The player must justify how the altered word functions in context.

#### Catalyzation
The item contains a spell acting as an **additional characteristic** (value 1–6). The player may use it to generate new spells or cast its stored spell directly. Subject to Impulse Limiters (see **Injuries & Recovery**). Only one Catalyzation item may be active at a time.

#### Education
A book, scroll, or tablet containing one or more permanent spells. The player purchases them with Potential Points as if they had cast the spells themselves.

#### Foundation
The item is associated with one specific word. That word cannot be cast alone but is always available to add to any spell the character casts.

#### Impulsion
The item is tied to one characteristic.
- **Variant A:** Grants **+2** to all rolls with that characteristic.
- **Variant B:** Grants **+6 Spirit** (absorbed first, before normal Spirit), no roll bonus. When depleted, the item breaks or needs recharging.

#### Manifestation
The item summons a creature companion.
- The player selects one of their characteristics. That characteristic is now **shared** between the character and the manifestation.
- Roll that characteristic. Each die result becomes the level of one of the manifestation's other characteristics (player's choice).
- Each round the manifestation is present, one non-shared characteristic loses 1 level (the shared one is last).
- The player can dismiss it at any time. When its Spirit is depleted, it returns to the item. The **shared characteristic is not restored**.

![[artifatct_manifestation.png]]

#### Provocation
The item stores a spell with a **preset trigger** (e.g., darkness, falling, fire). When the condition is met, the spell activates automatically. Automatic success with **Impact 6**.

An advanced version accepts new spells with assigned triggers. The stored spell activates when its condition is met rather than immediately.

#### Substitution
The item accumulates letter tiles. Upon activation, roll 1 die and set that many tiles aside. On any subsequent spell, swap drawn letters for stored ones (always keeping the same total). Discarding all stored tiles creates an Unintended Consequence with no spell effect.

#### Transformation
Allows the character to take a physical form defined by a **keyword** (shadow, elemental, beast, etc.). While transformed, characteristics may be used for magical effects appropriate to the new form. The GM sets limits on duration and frequency.

#### Glyphs
A symbol etched into the item representing a letter, syllable, or sound. That element is always available when forming any spell.

#### Charges
Single-use magical objects. Types: Boon, Curse, Damage, Recovery (see **Special Effects**).
- Activation: Roll 1 die. The result is the effect's magnitude.
- Damage: Applied to one characteristic of the GM's choice. No defense roll. Excess is lost.

#### Facets
Crystalline objects that split spells.
- **For the caster:** Cast two separate spells in one action from a single letter pool, distributing letters between two words.
- **Against an enemy:** Split the letters of a spell being cast however the user chooses. The original caster may attempt to salvage the remaining pieces.

### Creating Items

A spell can summon a mundane item into existence. If made permanent, the item either persists indefinitely or can be conjured on command each time the spell is cast again — the caster's choice when making it permanent.

Creating an item without magic is a standard characteristic check. As long as the character has the materials, time, and relevant expertise, the GM sets a difficulty and the item gets made. Long-term projects are broken into multiple actions: gathering materials, planning, building, refining, and so on.

#### Enchanting
Requires a thematically appropriate spell (craft, alchemy, forge, etc.).

The item has a starting **Spirit of 12**. The player attacks it per standard Conflict rules — each success reduces its Spirit. One roll per day or per session. When Spirit reaches 0, the item is complete.

Failed rolls deal Spirit damage back to the crafter.

#### Forging
Creates a lesser magical item (Charges, Glyphs, etc.). Same rules as Enchanting but starting **Spirit is 6**.

---

## Creatures

There are six creature types: **Summon, Companion, Mount, Playable, Hazard,** and **Behemoth**.

### Summons

A Summon is a powerful creature from another realm, called for a single action before disappearing.

A Summon is conjured by spelling its name as a spell. Its name cannot be made permanent — it must be spelled out each time.

**Spirit** is calculated from the rarity of letters in the name:

| Value | Letters |
|---|---|
| 1 | A, E, T |
| 2 | D, H, I, O, L, N, R, S |
| 3 | B, C, F, G, M, P, U, W, Y |
| 4 | J, K, Q, V, X, Z |

The longer and rarer the name, the more powerful the Summon.

Summons perform one action — Boon, Curse, Recovery, or Attack (see **Special Effects**) — then disappear. For contested actions they roll their Spirit. For uncontested actions their Spirit serves as the effect magnitude or defense value.

**Summons never trigger Unintended Consequences**, regardless of dice rolled.

A character may spend Potential Points to partially learn a Summon's name (recorded as a permanent spell). Up to **half the name's letters** (round up) may be pre-learned — those letters are free and don't need to appear in the cast.

A Summon must be met or researched before it can be called. The GM may allow an accidental conjuring if a player generates an original name from tiles — results and loyalty are unpredictable.

### Companions

A Companion is a smaller creature permanently bonded with a character. A character may normally have only one.

**Starting stats:**
- Spirit equal to **half the partner's Spirit** (round down), distributed across characteristics.
- One **Trait** generated from a pool of 10 random letter tiles. The word describes the Companion's passive magical nature.

Companions cannot cast spells. They may use their characteristics for magical actions within the context of their Trait.

Companions receive **half the Potential Points** their partner earns (round down). Raising a characteristic costs 3 PP; a new Trait costs 6 PP (see **Progression**).

**Companion roles:**

- **As Summon:** A Companion may have a True Name or special technique. Spelling it as a spell transforms the Companion into a Summon for one powerful action, then it reverts.
- **As Mount:** A Companion with an appropriate Trait can serve as a Mount.
- **As Playable Character:** If the Companion gains narrative independence, another player may take control — useful when a primary character leaves the campaign.
- **As Behemoth:** At the GM's discretion, through significant narrative development, a Companion may temporarily take a Behemoth form. It reverts afterward.

### Mounts

Mounts provide transportation and enhanced movement. They have no characteristics — only **three Traits** describing how they move and what properties they carry. Traits are chosen descriptively; no tiles needed.

Mounts cannot act independently. They enhance the rider's actions:
- **+2** if a Trait directly and significantly aids the action.
- **+1** if a Trait is only partially applicable.
- Penalty if the Mount's nature hinders the task (GM's discretion).

Spending **3 Potential Points** gives a Mount the **Loyal** Trait. A Loyal Mount will follow into danger and always return after separation.

A Mount can be called without spelling its full name — a simple call or short spell suffices.

A Mount may have a Summon form. It can be activated by spelling summon's full name. After performing its Summon action, it reverts to Mount form.

### Playable Creatures

A player may choose to play a monstrous or non-human character. Character creation follows standard rules, but the character gains **two Monster Traits**:
- One **beneficial** (superstrength, heightened senses): grants **+2** when applicable.
- One **detrimental** (frightening appearance, bulk): imposes **−2** when applicable.

Both may be neutral (horns, tail), each carrying situational benefits and drawbacks.

The GM tracks rough equivalence — bonus and penalty frequency should balance across a session. Instead of a numerical penalty, the GM may introduce a **narrative complication** to offset prior bonuses.

A permanent spell that reaches **level 6** may be converted into a passive Monster Trait. The magic becomes part of the character's physiology and no longer requires a roll.

### Hazards

Hazards are simple threats — traps, aggressive wildlife, environmental dangers. They have no characteristics, only **Spirit**.

Most Hazards have one **Trait** that adds or subtracts from their effective Spirit when attacking or defending.

Hazards act once (a trap) or until their Spirit reaches 0.

**Calculating Spirit:** Roll two dice.
- Standard threat: Spirit = the **higher** value.
- Challenging threat: Spirit = the **sum** of both values.

A subdued Hazard creature can be converted into a Companion. Distribute its remaining Spirit across characteristics. Its Trait carries over.

### Behemoths

Behemoths are major antagonists — physically massive, or narratively significant enough to represent a sequence of challenges. They have full characteristics and Spirit like a normal character, but are represented by **multiple stacked layers**.

Each layer is a separate set of characteristics, abilities, and traits (a new phase, physical form, or stage of their plan). When one layer's Spirit reaches 0, the next is revealed with a full new set of characteristics.

Damage, effects, and Impulse Limiters **do not carry over** between layers.

A layer near depletion may advance to the next before reaching 0, taking a final dramatic action first.

Behemoths rarely cast new spells. They rely on high characteristic values and **layer-specific abilities**. They may create or summon Hazards during a fight.

**After defeat:**
- Characters may learn the Behemoth's name and call it as a **Summon** in the future.
- The Behemoth may revert to a smaller weakened form that can be befriended as a **Companion**. In a critical moment it may briefly return to Behemoth strength.

---

## Appendix: Example Characters

[IMG: example-characters]

These characters demonstrate how characteristics, skill tags, spells, and Weakness work in practice. Stats reflect each character's power level in their source material, not a starting build. Spells use words as they would appear on letter tiles.

---

### Anakin Skywalker — Episode I
*A slave child. Gifted mechanic, racing prodigy, latent Force user.*

**Spirit: 12**

| Characteristic | Level | Tags (one per point) |
|---|---|---|
| Intellect | 5 | assembled C-3PO from scrap / rebuilt and optimised a podracer engine / Watto's junkyard mechanical training / reads complex schematics without instruction / intuitive diagnosis of any machine |
| Intuition | 4 | sees events a moment before they happen / senses Padmé's emotions before she shows them / finds the right part by touch alone / reacts to danger faster than conscious thought |
| Athletics | 3 | G-force endurance from podrace training / heavy labour in Watto's yard / street fighting in Mos Espa |

**Weakness:** Fear of losing those he loves.

**Permanent Spells:**

| Spell | Level | Characteristic | Description |
|---|---|---|---|
| FIX | 2 | Intellect | Intuitive mechanical repair; jury-rigging broken systems on the fly. |
| MOVE | 2 | Intuition | Unconscious telekinesis; pulling tools and parts without thinking. |

---

### Darth Vader — Episode V
*The same person, twenty years later. Trauma, war, and the dark side have reshaped everything.*

**Spirit: 21**

| Characteristic | Level | Tags (one per point) |
|---|---|---|
| Intellect | 5 | full Death Star schematics / Imperial fleet tactical doctrine / Sith lightsaber construction and modification / identifies any system's weak point on inspection / understands unfamiliar technology within minutes |
| Intuition | 6 | battle precognition — moves before attacks land / detects fear, deception, and loyalty through the Force / senses Luke's location across the galaxy / feels disturbances before they manifest / reads enemy intent through stance and breathing / cannot be surprised |
| Athletics | 6 | Djem So form — aggressive counter-striking saber style / cybernetic arms deliver crushing force / deflects blaster bolts without looking / throws enormous objects with brute physical force / survives injuries that would kill anyone else / physical presence alone clears a room |
| Authority | 4 | Commander of the Imperial fleet / speaks with the Emperor's voice / officers obey out of fear of execution / reputation as unstoppable weapon precedes him everywhere |

**Weakness:** Transformed. Fear of loss became rage that fuels his power. New weakness: obsession with his son.

**Permanent Spells:**

| Spell | Level | Characteristic | Description |
|---|---|---|---|
| FIX | 2 | Intellect | Lingering mechanical intuition from his past. Rarely used. |
| MOVE | 4 | Intuition | Force telekinesis; hurling objects, pinning enemies, deflecting bolts. |
| CHOKE | 3 | Intuition | *Linked to MOVE.* Focused telekinetic grip on a target's throat. Remote execution. Roll: MOVE lv4 + CHOKE lv3 = 7 dice. |

---

### Albus Dumbledore
*Headmaster, strategist, the greatest wizard of the age. Wins through knowledge and reputation, not speed.*

**Spirit: 24**

| Characteristic | Level | Tags (one per point) |
|---|---|---|
| Intellect | 6 | co-authored papers on Alchemy with Nicolas Flamel / Transfiguration mastery — former Hogwarts teacher / knows a counter-spell for virtually any curse / reads Ancient Runes fluently / identified all of Voldemort's Horcruxes through deduction / defeated Grindelwald in the greatest duel of the century |
| Authority | 6 | Headmaster of Hogwarts / Supreme Mugwump of the International Confederation of Wizards / Chief Warlock of the Wizengamot / founded and leads the Order of the Phoenix / speaks softly; entire rooms fall silent / loyalty of Fawkes the phoenix — an uncorruptible judge of character |
| Insight | 6 | Legilimency — reads thoughts without a spell / knew when Harry was lying every single time / understood Voldemort's psychology before anyone else did / reads long-term consequences of small decisions / knows what each student needs to hear to grow / identified the Elder Wand's nature at first sight |
| Patience | 6 | planned Voldemort's defeat across two decades / carried the Deathly Hallows without using them / watched Harry suffer, knowing intervention would weaken him / maintained Snape's cover as part of a longer plan / performed as a harmless eccentric headmaster for years / accepted his own death as a calculated strategic move |

**Weakness:** His past — Ariana, Grindelwald, the lure of power. The Hallows still call to him.

**Permanent Spells:**

| Spell | Level | Characteristic | Description |
|---|---|---|---|
| SHIELD | 4 | Authority | Protego variants; barriers that stop spells, curses, and physical force. |
| BIND | 4 | Intellect | Petrificus, Incarcerous, Immobulus — restraining and containing enemies. |
| REVEAL | 3 | Intellect | *Linked to BIND.* Finite Incantatem; exposes hidden things, breaks concealment and illusion. Roll: BIND lv4 + REVEAL lv3 = 7 dice. |
| FLAME | 3 | Authority | Controlled walls of fire that obey his will and do not consume what he wishes to spare. |

---

### Monkey D. Luffy — East Blue (Level 1)
*Rubber idiot. No plan, no sense, no fear. Absolute conviction.*

**Spirit: 12**

| Characteristic | Level | Tags (one per point) |
|---|---|---|
| Athletics | 6 | Gomu-Gomu no Pistol — rubber-arm long-range punch / Gomu-Gomu no Bazooka — double snap-back strike / immune to blunt impact; body absorbs and rebounds hits / Gomu-Gomu no Whip — rotating leg sweep at range / unstoppable in close quarters against most opponents / stretches to grab or reach anything in sight |
| Faith | 3 | "I will become King of the Pirates" — not a goal, a fact / never questions or doubts this even under mortal threat / cannot be broken by fear, pain, or intimidation |
| Karma | 3 | met Shanks by accident; got a Devil Fruit by accident / stumbles into allies exactly when the situation needs them / things work out in the most absurd way possible |

**Weakness:** Cannot swim. Complete helplessness in water.

**Permanent Spells:**

| Spell | Level | Characteristic | Description |
|---|---|---|---|
| STRETCH | 2 | Athletics | Extends limbs to strike, grab, or reach at extreme range. |
| SNAP | 2 | Athletics | Pulls limbs back and releases; whip-crack force on impact. |

---

### Monkey D. Luffy — Post-Timeskip (High Level)
*Two years of training. Three Gears. Haki. Still an idiot. Terrifyingly dangerous.*

**Spirit: 23**

| Characteristic | Level | Tags (one per point) |
|---|---|---|
| Athletics | 6 | Gear 2 — blood-pump speed; everything faster and harder / Gear 3 — bone inflation for giant-scale impact / Gear 4 Boundman — compressed rubber muscle mass / Gear 4 Snakeman — unpredictable curving strikes / Red Hawk — Haki-coated fire punch from speed compression / Kong Gun — maximum force concentrated to a single point |
| Faith | 6 | Conqueror's Haki — willpower knocks out weaker enemies nearby / survived Ace's death and returned stronger / survived Marineford; rang the Ox Bell and came back / "King of the Pirates" has not wavered in twelve years / Armament Haki — will hardened into physical force that bypasses defence / Advanced Observation Haki — glimpses the immediate future |
| Stamina | 5 | tanked Kaido's Thunder Bagua and got up / survived Gear 4 exhaustion and kept fighting / Marineford: took Akainu's magma to the chest and lived / rubber body distributes impact force across the whole body / eats impossibly and recovers proportionally fast |
| Karma | 4 | Will of D — some cosmic force appears to want him alive / Dragon is his father; Garp is his grandfather; both protect him / Shanks set everything in motion by saving him as a child / finds the most important person in any situation by accident |
| Ingenuity | 2 | invented Gear 2 by observing Blueno's powers mid-fight / adapts entirely new combat approaches within a single battle |

**Weakness:** Still can't swim. Emotionally dependent on his crew — losing them would shatter him.

**Permanent Spells:**

| Spell | Level | Characteristic | Description |
|---|---|---|---|
| STRETCH | 4 | Athletics | Full rubber extension at speed; includes Gear 2 acceleration on every attack. |
| SNAP | 3 | Athletics | Red Hawk, Kong Gun — maximum force strikes, some with Haki ignition. |
| INFLATE | 3 | Athletics | *Linked to STRETCH.* Gear 3 / Gear 4 scale shift — body expands, power multiplies. Roll: STRETCH lv4 + INFLATE lv3 = 7 dice. |
| AURA | 3 | Faith | Conqueror's and Armament Haki — coats attacks, knocks out the weak, bypasses defences. |

---

### Gadget Hackwrench
*Genius engineer. Physically small. Takes the problem apart and rebuilds it better.*

**Spirit: 16**

| Characteristic | Level | Tags (one per point) |
|---|---|---|
| Intellect | 6 | self-taught in mechanical engineering, electronics, and physics / built the Ranger Wing from junk parts / designed non-lethal traps from available materials / reads the purpose of any device by inspection alone / reaches solutions in minutes that take engineers years / understands and repairs any mechanical system on sight |
| Ingenuity | 5 | improvises weapons and tools mid-mission from whatever's nearby / switches to Plan B without hesitation when Plan A fails / turns enemy technology against itself / solves mechanical puzzles faster than others can read them / repurposes irrelevant objects into exactly what is needed |
| Agility | 4 | pilots the Ranger Wing through impossible spaces / assembles microscale components by feel / fine motor control for delicate repairs under pressure / catches falling parts mid-assembly |
| Charm | 1 | genuinely, accidentally adorable to everyone she meets |

**Weakness:** Gets so absorbed in technical problems she loses track of the bigger situation.

**Permanent Spells:**

| Spell | Level | Characteristic | Description |
|---|---|---|---|
| BUILD | 2 | Intellect | Assembles functional devices from available materials on the spot. |
| LAUNCH | 2 | Agility | Activates a contraption at exactly the right moment for maximum effect. |

---

### Bugs Bunny
*Trickster. God of chaos. Wins before the other guy realises the game has started.*

**Spirit: 20**

| Characteristic | Level | Tags (one per point) |
|---|---|---|
| Karma | 6 | anvils fall on pursuers, not him / his tunnels emerge exactly where he needs them / pulls objects from nowhere that happen to be exactly right / the universe finds his situation funnier than the enemy's / survives anything because dying would ruin the joke / reality bends toward the funniest outcome |
| Ingenuity | 6 | always knows what the hunter will do before they do it / "What's up, Doc?" — disarms hostility with confusion / trolls with clinical precision; finds the exact nerve and presses it / sets multi-step traps that use the enemy's plan against them / knows every cartoon law and exploits them consciously / reframes any situation until he is suddenly the one in control |
| Charm | 5 | convincing female disguise that fools everyone every time / opera performance that stops a fight cold / smooth-talks out of being shot mid-sentence / kisses enemies who then forget what they were doing / could talk Elmer Fudd out of a loaded gun |
| Athletics | 3 | digs tunnels at cartoonish speed / outruns Elmer and Yosemite Sam without breathing hard / surprisingly solid right hook when he finally bothers |

**Weakness:** Needs an opponent. Outside of conflict he's aimless. He only thrives when someone is trying to get him.

**Permanent Spells:**

| Spell | Level | Characteristic | Description |
|---|---|---|---|
| TUNNEL | 2 | Karma | Digs a hole that appears exactly where convenient; emerges anywhere he needs. |
| TRICK | 2 | Ingenuity | Sets up a scenario where the enemy defeats themselves. Paint a tunnel on a wall. Hand a lit bomb back. |
