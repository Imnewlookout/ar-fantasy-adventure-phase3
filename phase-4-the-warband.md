# AR Fantasy Adventure — Phase 4 — The Warband

**Goal:** Multiple enemies on screen at once, so combat becomes tactics instead of a duel — and the gesture ultimates earn their full depth.

## Pack combat

- Encounters can spawn 2–4 foes: a warband. Composition seeded like everything else (a Brute flanked by two Scrappers; a Shaman hiding behind Skirmishers; a Wight raising two Rattlebones).
- Each foe keeps its own position, HP bar, telegraph timer, and behaviors — they attack on staggered rhythms, never all at once (readable, fair, still scary).
- Target selection is positional: you hit the one you touch. The pack spreads across the camera view; gyro parallax keeps them loosely anchored as you look around.
- Support behavior emerges from what already exists: the Shaman heals *packmates* now, not just itself. Kill order becomes a decision.
- Warband markers on the Adventure Map show a clustered icon and skull total. Deeper biomes seed bigger packs.

## Ultimates become tactical

- **Whirlwind** strikes every foe in the ring — the Warrior's answer to being surrounded.
- **Call of the Skies** becomes true AoE — chain lightning arcs between packed enemies.
- **Skewering Lunge** stays single-target but massive — the Rogue chooses who dies.
- **The Rite** mends through a crowd's worth of incoming damage — or sanctifies every undead on screen at once.
- Basic attacks stay single-target. The choice of when to spend the gesture *is* the tactics layer.

## The Chieftain (capstone)

- Rare seeded encounter: a named Goblin Chieftain with a 2-goblin retinue. Kills the retinue's fear of you — he enrages when his last guard falls.
- First "boss" structure: guaranteed Superior-or-better loot, big XP, a name generator worthy of him.

## Kept honest

- Performance budget: 4 animated SVGs + fx on mid-range Android. Test on real hardware before adding a fifth.
- Still no server. Warbands are client-side and deterministic — the shared-world-by-math principle holds.
- Safety unchanged: packs come to you inside the aggro ring; public ground; eyes up.

**Design rule:** One enemy is a fight. Three enemies is a question: *who first?*

**Finished when:** A player facing a warband makes a targeting decision on purpose, spends their ultimate at a moment they chose, and wins a fight they would have lost by tapping mindlessly.
