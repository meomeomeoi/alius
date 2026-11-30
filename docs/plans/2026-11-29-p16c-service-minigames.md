# P16c: Service Mini-games — Implementation Plan

> **For agentic workers:** Follow this plan task-by-task. Do not skip the failing-test step. Steps use checkbox (`- [ ]`) syntax for tracking. Copy approved prototype functions and tables word for word (`docs/prototypes/README.md`, P16c ruling 6) and declare every wiring difference in `fidelity.json`.

**Goal:** bring every approved P16c service, discipline, wager and mental-superiority mini-game into the extension together with its `SYS › STAGE` setup (ruling 1) and one unified word-only digest for the main model (ruling 5):
- Shared foundation: unified digest (`physics:end`, `service_rated` and all new games), `flatulence` content category + bursts in `saturation` & `throne`, `ticklish` level in `COMMANDER FILE` + `provocation.ts`, `intellect` & `selfConfidence` on units, per-game toggles in `SYS › Scene`, and `SYS › STAGE` shared upgrades ("copy slot from another woman", `faceFade` & `stand.fade` in `stage.json`, sprite gaze zone marker, expanded `facesWanted`).
- 11 normative prototype ports (with `fidelity.json` and `SYS › STAGE` setup): `sparring`, `headlock` (+ sparring finishers & one-slot bout+hold fix), `foot_care` (`held_sole`, `held_sole.curled`), `balance` (`posture` + `drill_balance`), `strokes` (+ `her_marks`), `patience` (inner game of `her_activity`), `edge` (`denial` + `explicit_scenes`), `reading_her` (+ pre-game `reading.activity` LLM call), `rps` (P9c `wagerGames` `rps`), `briefing`, `debate` & `debate_throne` (+ `debateTopics.json`, `debate.line`, `debate.classify`, SYS model check, `tally`).

**Architecture:**
- **Engine owns every number and decision; instruments play in real time and report results.**
  - New pure engine modules live under `src/engine/craft/` (digest, `fnv1aMix`, foot care, balance, sparring finishers, strokes/`her_marks`, edge, reading, briefing/debate/tally), `src/engine/combat/sparringCore.ts` (shared interactive + calibration bot core), `src/engine/personal/wagers.ts` (`motive`, `draw`, interactive `sparring`/`rps` settlement without disturbing P9c off-path RNG), `src/engine/practice/` (strokes state, `edge` `denial` wiring), and `src/engine/dynamic/` (unit `intellect`/`selfConfidence` readers, `expectations.tells` reveal).
  - Lower layers take hooks and never import higher layers (`physics/style.ts`, `personal/wagers.ts`, `practice/punish.ts`, `practice/offences.ts`).
- **One generalized non-physics instrument mount beside `PhysicsRun` and `PostureRun`.**
  - `src/ui/scene/instruments/host.ts` keeps `registerInstrument` (for `PhysicsRun`, including the new `breath + saturation` pair matcher for `headlock`) and `registerPostureInstrument`, and adds a clean `registerMiniGameInstrument` / active scene mini-game slot (or `scene.minigame` / domain run pointers) with the exact same `scopedStaging`, `scopedSamples`, `styleClaims` and `beginFinish` cleanup lifecycle, forwarded into `src/ui/stage/preview.ts` so `SYS › STAGE` CHECK runs every game on real `renderSceneScreen`.
- **Word-for-word normative ports (P16c ruling 6).**
  - Every instrument pastes its approved prototype's functions and tables verbatim, changing only wiring (engine state, `bendRow`, `cardVoice`, stage layers, `env.samples`, `env.art`, settings) and declares every hunk in its `fidelity.json`, verified by `tests/ui/instruments/fidelity.test.ts`.
- **LLM calls strictly through `app.generations` (P14).**
  - Three new call types + sites: `reading.activity` (`mechanic`, JSON, validated, local prepared fallback), `debate.classify` (`mechanic`, low temperature, anonymous symmetric `A`/`B` rubric, engine-checked quotes, weak default, 1 free P14 reroll per debate, SYS calibration test), `debate.line` (`main`, her spoken turn to engine order).

**Tech Stack:** TypeScript 5 (strict), vitest (+ jsdom), zod for registries/settings, WebAudio via `SampleSound`. No new dependencies.

**Spec:** `docs/packages/P16c-service-minigames.md` (rulings 1–24 from prototype rounds; rulings 25–39 from the 2026-11-29 planning session win where they settle open questions). Also read:
- `CLAUDE.md` (especially P9c, P10e chunks e–f, P14, P15a, P15, P15b, P16, P16b, P16c, audio rule, and "How often to run the tests");
- `docs/prototypes/README.md` (every normative section of P16c prototypes);
- `docs/drafts/2026-11-28-sparring-finishers.md` and `docs/drafts/2026-11-28-debate.md`;
- `docs/content/lore.md` §0;
- `docs/packages/P3b-memory.md` (**Implemented as**).

**Code map.** Made on 2026-11-29 against `a704fc1` (810 test files, >12,000 tests; `npm run build` and `npm run typecheck` green). If the plan and the code disagree, stop and report instead of improvising.

---

## Global Constraints

- **Off is byte-identical.**
  - Without live holders / opted-in categories (`flatulence` off by default; `denial` + `explicit_scenes` off; `ticklish` absent = `not`; `intellect`/`selfConfidence` absent = default `5`/`'mid'` without mutating state) or when a game's `SYS › Scene` toggle is off:
    - no new keys written on `Commander`, `Unit` or `Relation`;
    - P9c `playWager('sparring')` and `playWager('rps')` with toggles off keep exact P9c `sparringBout` / `playChance` behavior and RNG draws;
    - `tests/{dynamic,practice,blocking,warden,craft}/unaffected.test.ts` against committed goldens (`unaffected-week.json`, `craft-equal-week.json`) and `tests/sim/practiceLongRun.test.ts` stay untouched and green. **Never regenerate an unaffected golden; stop and report if a seeded test shifts.**
- **Zero new campaign RNG draws.**
  - Raw `fnv1a` in `src/engine/hub.ts` stays untouched.
  - All P16c hashes use `craftRoll` / `practiceRoll` / `dynamicRoll` (which already apply Murmur3 `fmix32`) or a new leaf helper `fnv1aMix(key)` (`fnv1a` + `fmix32`) in `src/engine/craft/hash.ts` (zero draws from `state.rng`).
  - `tests/sim/practiceLongRun.test.ts` draw spy guards all new `src/engine/craft/` and `src/engine/combat/sparringCore.ts` code.
- **Read by field and type, never by id.**
  - Styles through `styleOf` / `practiceOf`, axes through `mannerOf`, expectations through `expectationsOf`;
  - Implements by `force` / `mark` / `contentTags`, finishers by `humiliation` / `kind` / `contact` / `contentTags`, debate topics by `category` / `depth` / `lore` / `consequence`, contacts by `headlock` / `foot` / `supported`, categories via `contentAllowed` on entry `contentTags`.
- **Hidden values (every item gets a distinct sentinel in `tests/fixtures/analyze/hidden.ts`):**
  - `foot_care`: her target tempo/pressure numbers, hidden knot zone before touched;
  - `sparring` / `headlock`: pre-selected finisher id before resolution, hidden window/slack schedule;
  - `strokes`: hidden stroke count (`countHidden`), feint plan, raw heat/flinch numbers;
  - `balance`: hidden act schedule;
  - `edge`: her hidden session `intent` (`finish` | `earn` | `deny`), `falseEnded` flag, numeric `roused` value (only descriptor words shown);
  - `reading_her`: pre-generated opportunity's intended action & feint flag before resolution, unrevealed personal tells;
  - `rps`: her habit tuple (`open` / `onWin` / `onLoss`), fake micro-tell flag, cheat flag before reveal;
  - `briefing` / `debate`: ordered move quality, numeric board weights & margin, hidden checkmate/pre-emption trigger flags;
  - `patience`: numeric boredom/doubt levels, hidden return time & remaining "one more hour" extensions;
  - `flatulence`: hidden burst schedule & time before it fires;
  - Live readings go exclusively through `Knowledge` (`Knowledge.craft`, `Knowledge.practice`, `Knowledge.dynamic`, `Knowledge.personal`).
- **Memory check (CLAUDE.md rule; `docs/packages/P3b-memory.md`):**
  - **New `memoryRules` entries + resolvers (`src/engine/memory/resolvers.ts` + `content/core/memoryRules.json`):**
    1. `strokes_public`: physical strokes carried out before subordinates (`audience: 'present'`, `spread: 'slow'`, `importance: 3`, matching `slap_public`).
    2. `debate_resolved`: debate finished (`audience: 'present'` when witnessed else `['her']`, `spread: 'slow'` when witnessed else `'none'`, `importance: 2`, `about: her`; carries `eventDeltas[].journal` phrase and chronicle `audience` when witnessed).
    3. `debate_formula_said`: commander typed her victory formula aloud (`audience: ['her']`, `spread: 'none'`, `importance: 2`, `about: her`; she may quote it later).
    4. `debate_tally_quoted`: her standing mind-duel tally reached a round advantage mark (3 / 5 / 10) and was read aloud (`audience: ['her']`, `spread: 'none'`, `importance: 2`, `about: her`).
    5. `tell_revealed`: a personal tell observed/learned in `reading_her` (`audience: ['commander']`, `spread: 'none'`, `importance: 1`, `about: her`; visible through `Knowledge`, not `hiddenFromCommander`).
    6. `patience_called`: commander called/reminded her during `patience` (`audience: ['her']`, `spread: 'none'`, `importance: 1`, `about: her`).
    7. `patience_caught`: she returned and caught the commander asleep, calling or up (`audience: ['her']`, `spread: 'none'`, `importance: 2`, `about: her`).
  - **Existing memory / witness paths reused (no duplicate rule):**
    - `sparring` & `rps` outcomes: P9c's `wager_resolved` already writes its fact (update resolver text for `draw` outcome).
    - `her_marks` seen by squad: feeds P15 §15.13 `knows` / suspicion path (`+30`).
    - Witnessed humiliation (`finisher_public`, `headlock_submitted_public`, `balance_fall_public`, `debate_lost_public`, `burst_heard_public` only when she says it plain): routes through P15 §8 witness path (`witnessed_dynamic` / `knows`).
    - Faults & defiance (`strokes` pull-away `X`, `edge` `slip`/`early`, `rps` false accusation, `reading_her` repeated faults): remembered only through `noteOffence` / her discipline (`punishment_given`).
  - **Bookkeeping (explicitly no memory rule):** `foot_care` sessions (reaches her via `Relation.craft.footCare`), `balance` spills, individual `sparring` blows, individual `rps` throws/bluffs, `reading_her` ambient beats/glances, `briefing` rounds, `debate` board/individual exchanges, `edge` individual edges, unseen `patience` thoughts/dozes/unrung calls, `flatulence` bursts (story beat in digest only).
  - **Journal / Chronicle / Prompts:** journal gets `debate_resolved` (`eventDeltas[].journal`); chronicle gets `debate_resolved` with explicit `audience` when witnessed; prompts get unified word-only digests (`physics:end` / `craft:digest` / `wager:digest` / `debate:digest`, `expiresAfter: 'next_reply'`) and triggered state-derived directives — never a `group: 'memory'` provider.
- **Directives:** keep `craft:`, `practice:`, `dynamic:`, `personal:`, `physics:` prefixes clean and never collide with reserved prefixes (`world:`, `stance:`, `friction:`, `power:`, `prologue:`, `head_start:`, `development:`, `life:`, `special:`, `warden:`).
- **Lore §0 & Audio rule:**
  - **No pronoun (`he/him/his/himself`) and no feeling** attributed to the commander in any player- or model-facing text (`tests/content/pronouns.test.ts` updated to scan every new `src/` & `content/` file).
  - **No `desire` expression sprite** in any mini-game (ruling 4).
  - **`breath-in-out.mp3` is commander-only**; never play sighs or vocal audio for a soldier (2026-11-29 audio rule). Note for `foot_care.html` port: replace `foot_care.html`'s soldier sigh/hiss/giggle audio calls with silent/non-vocal cloth/sheet cues and declare the removal hunk in `footCare/fidelity.json` with reason `"2026-11-29 audio rule: no soldier vocal/sigh audio; breath-in-out.mp3 is commander-only"`.
- **P7a Analysis tool:** every new stat (`intellect`, `selfConfidence`, `ticklish`, `her_marks`, `tally`, updated `rps`/`sparring` wager descriptions), chip, option, card and `SYS › Scene`/`STAGE` control carries `data-analyze`, with glossary entries in `content/core/glossary.json` + `CORE_GLOSSARY_IDS` and `setting_<key>` entries.
- **Test cadence & Execution (author, 2026-11-29):**
  - **Normative ports:** every prototype is ported word for word (copy and paste, wiring-only diffs in `fidelity.json`) so no mini-game ever needs post-port rework.
  - **Subagents:** executors (`p16c-executor`) and reviewers (`p16c-reviewer`) run on `pro`.
  - Inside each task: targeted `npx vitest run <files>` + `tests/ui/instruments/fidelity.test.ts` (for ports) + `npm run build` before committing (`dist/index.js` and `style.css` committed).
  - At the end of each chunk: chunk-scoped `vitest` + `tests/craft/unaffected.test.ts` + `tests/ui/instruments/fidelity.test.ts` + `tests/analysis/hidden.test.ts` + `tests/content/` + `npm run typecheck` + `npm run test:layout` (where CSS/stage changed).
  - **Independent reviewer (`pro`):** runs **twice** — once after the first 4 chunks (**c1–c4**, before starting c5) and once after the second 4 chunks (**c5–c8**), with any fix wave verified before proceeding.
  - **Full `npm test`** (all 810+ files / >12k tests, run in two shards `--shard=1/2` and `--shard=2/2` on 2-core VMs) runs **at the end of the package**.

---

## Chunk c1: Shared Foundation — Digest, `flatulence`, `ticklish`, Unit Mind Stats & `SYS › STAGE` Shared

### Task 1: Leaf hash `fnv1aMix`, `P16c` event types, per-game toggles & `flatulence` content category

**Files:**
- Create:
  - `src/engine/craft/hash.ts` (leaf: `fmix32`, `fnv1aMix`, `hash01`, `hpick`, `hrand` — zero RNG draws, never modifies `src/engine/hub.ts`'s `fnv1a`)
  - `tests/engine/craft/hash.test.ts`
- Modify:
  - `content/core/contentCategories.json`: add `flatulence` (off by default, `order: 23`, clean non-pronoun description)
  - `src/engine/moments/settings.ts`: extend `INTERACTION_TOGGLES` with `'foot_care'`, `'sparring'`, `'headlock'`, `'strokes'`, `'strokesCount'`, `'balance'`, `'edge'`, `'reading_her'`, `'rps'`, `'patience'`, `'briefing'`, `'debate'` (all defaulting to `true` when absent so old saves are unaffected)
  - `src/settings.ts` & `src/ui/shell/sceneSection.ts` (or wherever `INTERACTION_TOGGLES` renders in `SYS › Scene`): expose the new toggles with `data-analyze="glossary:setting_..."`
  - `content/core/glossary.json` & `src/content/glossaryIds.ts` (`CORE_GLOSSARY_IDS`): add `setting_*` glossary entries for new toggles
  - `src/engine/craft/state.ts` & `src/content/schemas.ts`: register new P16c `CRAFT_EVENT_TYPES` (`strokes_public`, `debate_resolved`, `debate_formula_said`, `debate_tally_quoted`, `tell_revealed`, `patience_called`, `patience_caught`, `her_mark_applied`, `edge_resolved`, `foot_care_done`, `balance_done`, `reading_done`, `briefing_done`)
  - `tests/sim/practiceLongRun.test.ts`: ensure draw spy covers `src/engine/craft/` and `src/engine/combat/sparringCore.ts`

**Interfaces:**
- Produces: `fnv1aMix(s: string): number`, `hash01(key: string): number`, `hpick<T>(key: string, arr: readonly T[]): T`, `hrand(key: string, a: number, b: number): number`; `contentAllowed(..., { contentTags: ['flatulence'] })` false by default; `interactionEnabled(state, settings, key)`.
- [ ] **Step 1: Write failing tests** (`tests/engine/craft/hash.test.ts`, content/settings tests):
  - `hash01` produces well-distributed `[0, 1)` values even when keys differ only in the last character;
  - `flatulence` exists in `contentCategories` and is OFF by default in a fresh campaign (`contentAllowed` false);
  - all 12 new `INTERACTION_TOGGLES` default to enabled when absent from old saves and round-trip cleanly;
  - `tests/craft/unaffected.test.ts` and `tests/content/` stay green.
- [ ] **Step 2: Run** `npx vitest run tests/engine/craft/hash.test.ts tests/craft/unaffected.test.ts tests/content` → FAIL.
- [ ] **Step 3: Implement.**
- [ ] **Step 4: Run** targeted tests + `npm run build` → PASS.
- [ ] **Step 5: Commit** `feat(P16c): fnv1aMix helper, flatulence category and per-game SYS Scene toggles`

### Task 2: Unified Word-Only Game Digest (P16c ruling 5 & ruling 14)

**Files:**
- Create:
  - `src/engine/craft/digest.ts` (pure engine digest builder + game norms table `DIGEST_NORMS` + style cheat weights `CHEAT_WEIGHT` + aim-by-style/manner evaluator + hashed ≤2 weighted notable selector via `hash01(runId + ...)`, zero numbers/hidden values/commander pronouns/commander feelings)
  - `tests/engine/craft/digest.test.ts`
- Modify:
  - `src/blocking/physicsDirectives.ts`: migrate `physicsDirective` (`physics:end`) off raw count `tallySentence` onto `buildGameDigest(...)` (and support lost-bout finisher framing per ruling 14: cheating = still resists, failed = gave in, held = neutral)
  - `src/practice/directives.ts` (or wherever `service_rated` reaches the model): move bare `service_rated` wording onto `buildGameDigest(...)`
  - `src/engine/tuning.ts`: add `TUNING.craft.digest` (norms per minute for caught cheats/slips/misses per game, weight thresholds 0.4 / 0.5 / 0.7, style multipliers 1.5 / 0.5)

**Interfaces:**
- Produces: `GameDigestInput` (`runId`, `game`, `holderId`, `style`, `manner`, `frame`, `durationSec`, `expectation` (`better` | `as_expected` | `worse` | `failure`), `aimMet` (`yes` | `partial` | `no` | `too_far`), `notables: Array<{ kind, text, baseWeight, isCheat?, count?, normPerMin? }>`, `bodyState: string`, `situation?: 'finisher' | 'punishment' | 'wager' | 'service' | 'duel'`, `finisherStance?: 'resisted' | 'gave_in' | 'neutral' | 'submitted' | 'fought' | 'tapped'`, `fictionClock?: string`), `buildGameDigest(input): string`.
- [ ] **Step 1: Write failing tests** (`tests/engine/craft/digest.test.ts`, `tests/blocking/physicsDirectives.test.ts`):
  - output contains zero raw digits/counts and zero hidden values;
  - zero commander pronouns (`he/him/his/himself`) and zero commander feelings;
  - cruel holder on "barely held" reads satisfied ("as she meant"), affectionate reads "went too far";
  - at most 2 notable perceived things included; uncaught cheats never appear; heaviest ≥ 0.5 guaranteed; second hashed deterministically by `runId` (zero RNG draw); wording scales (`< 0.4` in passing, `> 0.7` point of it);
  - norm-per-minute scaling dampens routine cheats/slips (`×0.3` at/under norm, up to `×1.3` well above);
  - finisher situation framing (ruling 14) distinguishes resisting / gave in / neutral.
- [ ] **Step 2: Run** targeted tests → FAIL.
- [ ] **Step 3: Implement.**
- [ ] **Step 4: Run** targeted tests + `tests/content/pronouns.test.ts` + `npm run build` → PASS.
- [ ] **Step 5: Commit** `feat(P16c): unified word-only game digest (ruling 5)`

### Task 3: `ticklish` Commander Detail & `provocation.ts` Update (ruling 17)

**Files:**
- Modify:
  - `src/engine/state/types.ts` & `src/engine/commander/profile.ts`: optional `CommanderProfile.ticklish?: 'not' | 'a_little' | 'very' | 'unbearably'` (omitted when `'not'` so old saves are byte-identical)
  - `src/engine/actions/commander.ts`: allow editing `ticklish` in COMMANDER FILE
  - `src/ui/commander/` (COMMANDER FILE UI): 4-step selector with `data-analyze="glossary:commander_ticklish"`
  - `content/core/glossary.json` & `src/content/glossaryIds.ts` & `src/analysis/providers/commander.ts`: glossary + provider for `commander_ticklish`
  - `content/core/cardVoice.json` & `docs/content/card-voice.md`: add `provocation.ticklish` lines (`PROV_TICKLISH` from `docs/prototypes/her_activity.html`)
  - `src/ui/scene/instruments/activity/provocation.ts` & `src/ui/scene/instruments/activity/fidelity.json`: replace checkbox stub with `PROV.ticklish` (`{ not: 1, a_little: 1.25, very: 1.45, unbearably: 1.8 }`) reading commander's `ticklish` level + fire `PROV_TICKLISH` once per run (`P.toldTicklish`) on first tickle breakthrough for `very` / `unbearably`
- Test: `tests/engine/commander/ticklish.test.ts`, `tests/ui/instruments/provocation*.test.ts`, `tests/ui/instruments/fidelity.test.ts`

**Prototype Copy List (`docs/prototypes/her_activity.html`):**
- Copy `PROV.ticklish`, `PROV_TICKLISH` (into `cardVoice`), and `provReact`'s `P.toldTicklish` branch verbatim; declare wiring hunk in `activity/fidelity.json`.
- [ ] **Step 1: Write failing tests** (absent `ticklish` = `1.0` multiplier & byte-identical; 4 multipliers match `1 / 1.25 / 1.45 / 1.8`; `PROV_TICKLISH` fires once on first tickle breakthrough for `very`/`unbearably`, never for `not`/`a_little`; fidelity passes).
- [ ] **Step 2: Run** targeted tests → FAIL.
- [ ] **Step 3: Implement.**
- [ ] **Step 4: Run** targeted tests + `tests/ui/instruments/fidelity.test.ts` + `npm run build` → PASS.
- [ ] **Step 5: Commit** `feat(P16c): commander ticklish level and provocation wiring (ruling 17)`

### Task 4: `flatulence` Bursts in `saturation` (`scent/scent.ts`) and `throne` (`activity/throne.ts`) (rulings 12–13, 18, 25)

**Files:**
- Modify:
  - `content/core/cardVoice.json` & `docs/content/card-voice.md`: add `scent.flat_*` (`FLAT_LINES`, `FLAT_W`) and `throne.flat_*` (`TFLAT_LINES`) plus the 6 styles (`cold`, `possessive`, `obsessive`, `drill`, `regal`, `vindictive`) added to `saturation.html`
  - `src/ui/scene/instruments/scent/scent.ts`, `words.ts`, `fidelity.json`: port `THE BURST` and `P16c BURST` hooks (`FLAT`, `flatPlan`, `flatOn`, `flatStart`, `SFX.flat`, `flatBreath`, `flatCough`, `flatMouth`, `flatUpdate`, `FLAT.thanks` in `tint.send`) word-for-word from `docs/prototypes/saturation.html`, gated on `contentAllowed(state, reg, { contentTags: ['flatulence'] }, holderId)` and `face_to_bottom` contact; pass burst outcome into digest
  - `src/ui/scene/instruments/activity/throne.ts`, `frame.ts`, `fidelity.json`: port `THE BURST ON THE THRONE` and `P16c BURST` hooks (`TFLAT`, `burstSound`, `burstFlinchDone`, `burstThanks`, visitor aware/unaware/deflect, `planPeaks` hook) word-for-word from `docs/prototypes/throne.html`, gated on `contentAllowed(..., ['flatulence'], holderId)` and `human_chair`; witness path only when she says it plain
  - `tests/fixtures/analyze/hidden.ts`: add hidden burst schedule sentinel
- Test: `tests/ui/instruments/scentBurst.test.ts`, `tests/ui/instruments/throneBurst.test.ts`, `tests/ui/instruments/fidelity.test.ts`

**Prototype Copy List:**
- `docs/prototypes/saturation.html`: `FLAT`, `flatPlan`, `flatOn`, `flatStart`, `SFX.flat`, `flatBreath`, `flatCough`, `flatMouth`, `flatUpdate`, 6 missing styles in `STYLES`.
- `docs/prototypes/throne.html`: `TFLAT`, `burstSound`, `burstFlinchDone`, `burstThanks`, `P16c BURST` hooks.
- [ ] **Step 1: Write failing tests** (off when `flatulence` disabled or blocked by unit's `ownLimits`; at most once per session by `FLAT.share`/`TFLAT.share` hash with zero RNG draw; `regal` thanks prompt; throne flinch & visitor aware/unaware; fidelity passes).
- [ ] **Step 2: Run** targeted tests → FAIL.
- [ ] **Step 3: Implement.**
- [ ] **Step 4: Run** targeted tests + `tests/ui/instruments/fidelity.test.ts` + `tests/analysis/hidden.test.ts` + `npm run build` → PASS.
- [ ] **Step 5: Commit** `feat(P16c): flatulence burst in scent and throne instruments (ruling 18)`

### Task 5: Unit `intellect` (1–10) & `selfConfidence` (`low`/`mid`/`high`) (rulings 20, 32)

**Files:**
- Create:
  - `src/engine/dynamic/mind.ts` (leaf/small reader: `intellectOf(unit)` defaulting to `5`, `selfConfidenceOf(unit)` defaulting to `'mid'`, `commanderWits(state)` = `insight + cunning`, `mindGap(state, unit)`)
  - `tests/engine/dynamic/mind.test.ts`
- Modify:
  - `src/engine/state/types.ts`: `Unit.intellect?: number` (int 1–10, omitted when `5`), `Unit.selfConfidence?: 'low' | 'mid' | 'high'` (omitted when `'mid'`), plus lock keys (`mindLocks?: { intellect?: boolean; selfConfidence?: boolean }`)
  - `src/engine/setup.ts`: `UnitSetup`, `validateUnitProfile` (clamp `intellect` 1–10, omit default 5 / `'mid'`)
  - `src/llm/calls/profileImport.ts` & `src/setup/profile.ts`: add `mind` import section (or extend `ALL_SECTIONS` + `RESYNC_SECTIONS` in `src/engine/actions/squad.ts`) proposing `intellect` and `selfConfidence` from her card
  - `src/engine/actions/dynamic.ts`: `profile/set_mind` & `profile/lock_mind` actions
  - `src/ui/squad/squadTab.ts`: editable `intellect` (1–10) and `selfConfidence` controls with lock toggle and `data-analyze="glossary:unit_intellect"` / `glossary:unit_self_confidence`
  - `content/core/glossary.json`, `src/content/glossaryIds.ts`, `src/analysis/providers/dynamic.ts`: glossary entries and analysis providers
- Test: `tests/engine/dynamic/mind.test.ts`, `tests/setup/profileImport.test.ts`, `tests/analysis/`

- [ ] **Step 1: Write failing tests** (defaults `5` / `'mid'` without writing to old saves; `profile_import` parses & clamps `intellect` 1–10; `squad/resync` respects locks; live edit actions work; `data-analyze` & glossary covered).
- [ ] **Step 2: Run** targeted tests → FAIL.
- [ ] **Step 3: Implement.**
- [ ] **Step 4: Run** targeted tests + `tests/craft/unaffected.test.ts` + `npm run build` → PASS.
- [ ] **Step 5: Commit** `feat(P16c): unit intellect and selfConfidence stats with profile import and locks (ruling 32)`

### Task 6: `SYS › STAGE` Shared Upgrades — "Copy Slot from Another Woman", `faceFade`, `stand.fade`, Sprite Gaze Zones & `facesWanted` (rulings 1, 4, 8)

**Files:**
- Modify:
  - `src/ui/stage/load.ts`: extend `stageSetupSchema` with optional `faceFade?: { enabled?: boolean; ms?: number }` (default enabled, 300 ms), `stand.fade?: number` (0 = none, 0..0.5), and `zones?: ZoneSet` (`face`, `hands`, optional `hands2` ellipses on her scene sprite)
  - `src/ui/stage/look.ts`: expose `faceFadeOf(unitId)`, `standFadeOf(unitId)`, `spriteZonesOf(unitId)` (cleared on chat switch)
  - `src/ui/stage/lookEditor.ts` & `src/ui/stage/sheet.ts`:
    - add `faceFade` toggle + duration slider and `stand.fade` slider in look editor (`data-analyze`);
    - add sprite gaze zone marker (`face`, `hands`, `hands2` ellipses using `markZones` from `zones.ts`) on her scene sprite in `sheet.ts`/`lookEditor.ts`;
    - update `facesWanted` to include all SillyTavern expression labels used across P16c games (`neutral`, `approval`, `relief`, `annoyance`, `disapproval`, `amusement`, `surprise`, `disgust`, `joy`, `disappointment`, `anger`, `caring`, `pride`, `curiosity`, `sadness` — **never `desire`**, ruling 4)
  - `src/ui/stage/slotEditor.ts`: add **"Take from another woman"** selector + button on each slot row: lists other women in `stageUnits(state)` who have a picture for that `SlotKey`, fetches donor blob via `ctx.st.fetchAsset`, deep-clones donor's sidecar (fit + zones), and writes `<slotKey>.<ext>` + `<slotKey>.fit.json` to recipient's `characters/<folder>/alius/` via `saveSlot` (donor untouched, recipient stays editable)
  - `src/ui/scene/instruments/host.ts` & `types.ts`: add generalized `registerMiniGameInstrument` + `syncInstruments` support for active P16c mini-game runs (sharing exact `scopedStaging`, `scopedSamples`, `styleClaims`, `beginFinish`, `resetInstruments` cleanup), plus shared crossfade-expression helper respecting `faceFadeOf` & `standFadeOf` (never `desire`)
  - `src/ui/stage/preview.ts`: forward any new `SceneScreenCtx` staging callbacks so CHECK runs on real `renderSceneScreen`
  - `css/75-stage-setup.css`
- Test: `tests/ui/stage/copySlot.test.ts`, `tests/ui/stage/lookFadeZones.test.ts`, `tests/ui/stage/sheet.test.ts`, `tests/ui/instruments/host.test.ts`

- [ ] **Step 1: Write failing tests** (copy slot fetches donor blob + clones sidecar into recipient's folder without touching donor; `faceFade` & `stand.fade` & sprite `zones` validate & round-trip in `stage.json`; `facesWanted` excludes `desire`; `registerMiniGameInstrument` mounts & cleans up cleanly).
- [ ] **Step 2: Run** targeted tests → FAIL.
- [ ] **Step 3: Implement.**
- [ ] **Step 4: Run** targeted tests + `npm run build` → PASS.
- [ ] **Step 5: Commit** `feat(P16c): SYS STAGE copy-slot, face crossfade, sprite fade, gaze zones and mini-game host`
- [ ] **Chunk c1 end gate:** Run full `npm test`, `npm run typecheck`, and `npm run test:layout` → PASS.

---

## Chunk c2: Sparring, Finishers, Headlock & One-Slot Fix (`sparring`, `headlock`)

### Task 7: Bout and Hold in One Slot (ruling 9) & Sparring Motive / Draw Rules (rulings 26–27)

**Files:**
- Modify:
  - `src/engine/personal/state.ts` & `src/engine/state/types.ts`: add optional `motive?: 'put_in_place' | 'punishment' | 'play' | 'grievance' | 'freedom'` on `Wager`; support `'draw'` winner value on `Wager.winner` / `wager_resolved`
  - `src/engine/personal/wagers.ts`:
    - when a sparring bout ends in `draw`: void the stake (nobody pays), emit `wager_resolved { winner: 'draw' }`, skip `afterBoutHooks`, apply slight respect/Regard shift by style;
    - when `afterBoutHooks` schedules a follow-up yard scene (`headlock_offered` or a game finisher), defer spending the bout's slot until that scene ends/aborts/cancels/expires (`Relation.craft.pendingFinisherSlot`); without craft/finisher, spend slot immediately as before (byte-identical);
    - `challenge` accepts optional `motive`; `rollChallenges` derives `motive` automatically from her reading/open offence/style/punishment;
    - add `resolveInteractiveWager(draft, ctx, wagerId, outcome)` for live `sparring` / `rps` resolution without touching off-path `playWager` RNG
  - `src/engine/craft/headlock.ts`: check yard open & witnesses in the **current** bout slot (not `NEXT_SLOT`) when `pendingFinisherSlot` is active; spend slot on scene end/abort/day-end sweep
  - `src/ui/personal/wagerCard.ts`: add explicit `motive` picker (`play` / `put_in_place` / `freedom`) when the commander challenges to sparring (`data-analyze`)
  - `src/engine/memory/resolvers.ts` & `content/core/memoryRules.json`: handle `winner === 'draw'` in `wager_resolved` resolver cleanly
- Test: `tests/engine/personal/sparringSlotAndDraw.test.ts`, `tests/engine/craft/headlock.test.ts`, `tests/ui/personal/wagerCard.test.ts`

- [ ] **Step 1: Write failing tests** (bout + hold consumes 1 slot total and keeps current-slot witnesses; bout without hold still spends 1 slot; campaign without craft is byte-identical; draw voids stake & skips finishers; commander challenge form passes explicit `motive`).
- [ ] **Step 2: Run** targeted tests → FAIL.
- [ ] **Step 3: Implement.**
- [ ] **Step 4: Run** targeted tests + `tests/personal/` + `tests/craft/unaffected.test.ts` + `npm run build` → PASS.
- [ ] **Step 5: Commit** `feat(P16c): single-slot bout+hold, sparring draw void and wager motive picker (rulings 9, 26, 27)`

### Task 8: Sparring Finishers Registry & Selection Engine (rulings 11, 25)

**Files:**
- Create:
  - `content/core/sparringFinishers.json` (all 29 rows from `docs/drafts/2026-11-28-sparring-finishers.md` across humiliation `0–5`, with `id`, `humiliation`, `label`, `description`, `contact?`, `kind?`, `contentTags?`, `digestLine`)
  - `src/engine/craft/finishers.ts` (`pickFinisher(state, reg, unitId, { cleanHits, witnesses, runId })` implementing exact cap (`0`/`1` outside dynamic; frame cap `play:2`, `role:4`, `rule:5`), style offsets (`affectionate:-2`, `playful/drill/ritual/clinical/cold:-1`, `cruel/vindictive/possessive/regal:0`, `regal` harshest on clean hits), manner `intensity` ±1, `contentAllowed` + her `ownLimits`, `expectations` (`enjoys`/`craves`) & witness `display` weighting, `fnv1aMix` hash pick — zero RNG draws; stages contact finishers in the yard or writes story finisher to digest)
  - `tests/engine/craft/finishers.test.ts`
- Modify:
  - `src/content/schemas.ts`, `src/content/types.ts`, `src/content/load.ts`, `src/content/refs.ts`, `src/engine/bonds/content.ts` (`CONTENT_GATED_REGISTRIES`): register `sparringFinishers` and validate `contact` & `contentTags` refs
  - `src/engine/craft/headlock.ts` & `src/engine/craft/hooks.ts`: wire `pickFinisher` into `registerAfterBout` so won bouts select a finisher by scale (routing `smothered_armpit` / `face_to_bottom` to `headlock`, other contact finishers to their approved instruments, story finishers to digest)
  - `tests/fixtures/analyze/hidden.ts`: add hidden finisher pick sentinel

- [ ] **Step 1: Write failing tests** (all 29 rows validate; cap by dynamic/affinity/frame; style offsets & `regal` clean-hit escalation; `flatulence` hum=5 excluded when category off; witness `display` boost requires `public_humiliation`; zero RNG draw; contact finishers stage in yard).
- [ ] **Step 2: Run** targeted tests → FAIL.
- [ ] **Step 3: Implement.**
- [ ] **Step 4: Run** targeted tests + `tests/content/` + `tests/craft/unaffected.test.ts` + `npm run build` → PASS.
- [ ] **Step 5: Commit** `feat(P16c): sparring finishers registry and hashed selection engine (ruling 11)`

### Task 9: `sparring` Engine Core, Calibration Bot Test & Normative Port + `SYS › STAGE` (rulings 1, 6, 10, 26)

**Files:**
- Create:
  - `src/engine/combat/sparringCore.ts` (maps soldier combatant stats `spawnMutineer` + `wagerGames` handicaps to `power`/`toughness`/`quickness` where P9c level-1 = "average"; exports pure `resolveBlow`, `strike`, `tickBout`, `BOT`, `botBout` shared by play and calibration tests)
  - `src/ui/scene/instruments/sparring/sparring.ts` & `fidelity.json` & `css/87-sparring.css`
  - `tests/engine/combat/sparringCalibration.test.ts` (bot calibration gate pinning author bands: average 3/3/2 never wins & draws from top 10–15 %; fit 4/4/3 draws only; hardened 5/5/4 wins from top 5 % & draws from top 20–25 %)
  - `tests/ui/instruments/sparring.test.ts`
- Modify:
  - `src/ui/scene/instruments/index.ts`: register `sparring` instrument
  - `src/ui/stage/demo.ts` & `preview.ts`: add `demoSparring` builder for `SYS › STAGE` CHECK
  - `content/core/cardVoice.json` & `docs/content/card-voice.md`: `sparring.*` lines (`start`, `landed`, `dodged`, `bit`, `hurt`, `parried`, `low`, `win`, `lose`, `draw`)
  - `src/analysis/providers/personal.ts`: update `HOW.sparring` description for live timing duel + draw rule
  - `src/engine/actions/personal.ts` & `src/ui/personal/wagerCard.ts`: when `sparring` toggle is on, open yard scene with `sparring` instrument instead of instant `sparringBout`; when off, run existing `sparringBout` byte-identically

**Prototype Copy List (`docs/prototypes/sparring.html`):**
- Copy verbatim: `STYLES`, `FACE`, `FACE_BY_STYLE`, `FACE_HOLD`, `planBlow`, `defend`, `resolveBlow`, `strike`, `tickBout`, `render`, `stepFight`, `react`, `baseFace`, `SFX`, `BOT`, `botBout`, `digest` (wired to unified P16c ruling 5 digest).
- Wiring differences (declared in `sparring/fidelity.json`): combatant stats from `sparringCore.ts`, style row bent by `bendRow`, lines from `cardVoice`, `hash01` replacing `Math.random()` in play, crossfade faces via stage helper (never `desire`), sound via `env.samples`.
- [ ] **Step 1: Write failing tests** (calibration bands test, draw/win/loss resolution, flick dodge & Space block, counter on non-opening click, reduced motion, fidelity test, `demoSparring` CHECK preview).
- [ ] **Step 2: Run** targeted tests → FAIL.
- [ ] **Step 3: Implement & port word-for-word.**
- [ ] **Step 4: Run** targeted tests + `tests/ui/instruments/fidelity.test.ts` + `npm run build` → PASS.
- [ ] **Step 5: Commit** `feat(P16c): sparring timing duel instrument, calibration test and stage setup (ruling 10)`

### Task 10: `headlock` Pair Instrument (`breath + saturation`) & Stances + `SYS › STAGE` (rulings 1, 6, 14–15)

**Files:**
- Create:
  - `src/ui/scene/instruments/headlock/headlock.ts` & `fidelity.json` (matches physics runs with `breath` primary + `saturation` secondary — `smothered_armpit` and `face_to_bottom` — before `breath`/`scent` matchers in `index.ts`)
  - `tests/ui/instruments/headlock.test.ts`
- Modify:
  - `src/engine/craft/headlock.ts` & `src/engine/actions/craft.ts`: accept end-of-hold stance (`fought` | `let_it_happen` | `submitted` | `tapped` | `blackout`) + bout `motive`, apply Regard, offence (punishment fought = offence; submission = lighter offence; sparring itself never an offence), and watcher regard deltas by motive + stance; feed ruling 5 + 14 digest; witness path on submission before watchers
  - `src/ui/scene/instruments/index.ts`: register `headlock` before `breath` and `scent`
  - `src/ui/stage/demo.ts` & `preview.ts`: add `demoHeadlock` builder for CHECK
  - `content/core/cardVoice.json` & `docs/content/card-voice.md`: `headlock.*` lines (`entry` by motive/style, `watchers`, `clamp`, `escaped`, `regrab`, `submitted`, `tapLetGo`, `tapIgnored`, `end` by stance, `blackout`)
  - `tests/fixtures/analyze/hidden.ts`: add hidden hold schedule sentinel

**Prototype Copy List (`docs/prototypes/headlock.html`):**
- Copy verbatim the `THE HOLD` block and `HOLD:` hooks layered over `scent/scent.ts`'s normative saturation core: `HOLD`, `AIR_DRAIN`, `SEAL_DRAIN`, `AIR_NOSE`, `AIR_MOUTH`, `openK`, `holdUpdate`, `holdRender`, `holdRest`, `strainStart`, `strainEnd`, `breakFree`, `clampDown`, `holdBreathEnd`, `holdSaid`, `yieldAct`, `YIELD_WORDS`, `tapOut`, `stanceOf`, `MOTIVES`.
- Wiring differences (declared in `headlock/fidelity.json`): grip from combatant, strength from commander profile, hashed windows/slacks via `hash01`, `bendRow` on style row, `cardVoice` lines, `env.samples` (`breath-in-out.mp3` commander-only).
- [ ] **Step 1: Write failing tests** (matches `smothered_armpit` & `face_to_bottom` pair; air opening & seal drain; strain/break-free/regrab; limp + deep breath or muffled words submit; tap rules `signal`/`limit`/`late`; stance + motive engine outcomes & digest; fidelity test; `demoHeadlock`).
- [ ] **Step 2: Run** targeted tests → FAIL.
- [ ] **Step 3: Implement & port word-for-word.**
- [ ] **Step 4: Run** targeted tests + `tests/ui/instruments/fidelity.test.ts` + `npm run build` → PASS.
- [ ] **Step 5: Commit** `feat(P16c): headlock breath+saturation instrument, three stances and stage setup (ruling 15)`
- [ ] **Chunk c2 end gate:** Run full `npm test`, `npm run typecheck`, and `npm run test:layout` → PASS.

---

## Chunk c3: Foot Care (`foot_care`) and Balance (`balance`)

### Task 11: `foot_care` Engine Wiring, `held_sole` Art Slots & Normative Port + `SYS › STAGE` (rulings 1–4, 6–7)

**Files:**
- Create:
  - `src/engine/craft/footCare.ts` (engine plan from `feetOfDay`, style + manner via `bendRow`, `Relation.craft.rhythm` band widening; resolution action `craft/foot_care_end` updating `Relation.craft.footCare`, awarding `rhythm` XP via `addCraftXp` & pair `rhythm` XP via `addPairXp`, emitting `foot_care_done` and ruling 5 digest)
  - `src/ui/scene/instruments/footCare/footCare.ts` & `fidelity.json` & `css/88-foot-care.css`
  - `src/ui/stage/fit/footCare.ts` (fit panel `{ height, x, y, fade, toes }` + `shown: 'left' | 'right'` + ellipse zone marker `toes/ball/arch/heel/edge`, declared in `src/ui/stage/fidelity.json`)
  - `tests/engine/craft/footCare.test.ts`
  - `tests/ui/instruments/footCare.test.ts`
- Modify:
  - `src/ui/scene/art.ts` & `src/ui/stage/slots.ts` & `src/ui/stage/fit/index.ts` & `src/ui/stage/zones.ts`: add `held_sole` (`zones: true`, `feet`/`shown`) and optional `held_sole.curled` to `ART_SLOT_IDS`, `SLOT_KEYS`, `SLOT_INFO`
  - `src/ui/stage/demo.ts` & `preview.ts`: add `demoFootCare` builder for CHECK
  - `src/ui/stage/fidelity.json`: declare `fit/footCare.ts` controls from `foot_care.html`
  - `src/engine/actions/craft.ts`: register `craft/foot_care_start` & `craft/foot_care_end`, stop hook in `registerStopHook`
  - `src/ui/scene/instruments/index.ts`: register `footCare`
  - `content/core/cardVoice.json` & `docs/content/card-voice.md`: `footCare.*` lines
  - `tests/fixtures/analyze/hidden.ts`: add hidden tempo/pressure & knot sentinels

**Prototype Copy List (`docs/prototypes/foot_care.html`):**
- Copy verbatim: `STYLES`, `DAYS`, `FACE`, `DEFAULT_ZONES`, `TOL_T`, `TOL_P`, `COLD_BELOW`, `TELL_NAMES`, `HINTS`, `footRect`, `mirrored`, `toPic`, `zoneRadii`, `inEllipse`, `zoneAtPic`, `onSole`, `makeMask`, `brush`, `readMotion`, `drawThumbs`, `herCps`, `herGlide`, `herPress`, `knownK`, `massageUpdate`, `tell`, `hint`, `pullAway`, `eyesUpdate`, `creamUpdate`, `creamStroke`, `inspect`, `verdict`, `render`, `rubTick`.
- Wiring differences (declared in `footCare/fidelity.json`): `feetOfDay` & `bendRow`, `env.art` for `held_sole` / `held_sole.curled`, stage crossfade faces (`faceFadeOf`, `standFadeOf`, never `desire`), `hash01` for knot/picks, `cardVoice` lines, **audio rule (2026-11-29)**: drop soldier sigh/hiss/giggle audio calls (keep non-vocal rub/cloth/sheet/cream/key foley only, declared explicitly in `fidelity.json`).
- [ ] **Step 1: Write failing tests** (massage band & pressure level; knot warm-up & release; 3 pulls end foot; cold cream warming ring & flinch; inspection verdict; `held_sole` + `held_sole.curled` upload/fit/zone mark/CHECK; zero soldier vocal audio; `rhythm` XP + `footCare` set; fidelity passes).
- [ ] **Step 2: Run** targeted tests → FAIL.
- [ ] **Step 3: Implement & port word-for-word.**
- [ ] **Step 4: Run** targeted tests + `tests/ui/instruments/fidelity.test.ts` + `tests/ui/stage/` + `npm run build` → PASS.
- [ ] **Step 5: Commit** `feat(P16c): foot care instrument, held_sole slots and SYS STAGE fit panel (rulings 2-4, 7)`

### Task 12: `balance` Tray Instrument, `drill_balance` & Visitors Script + `SYS › STAGE` (rulings 1, 6, 19, 28)

**Files:**
- Create:
  - `src/engine/craft/balance.ts` (engine session config, start triggers for `kneel_holding` / service task / `holding_audience` / `drill_balance`, resolution action `craft/balance_end` awarding **`posture`** XP via `addCraftXp`, service verdict, P15 §8 witness path on fall before visitors, and ruling 5 digest)
  - `src/ui/scene/instruments/balance/balance.ts` & `fidelity.json` & `css/89-balance.css`
  - `tests/engine/craft/balance.test.ts`
  - `tests/ui/instruments/balance.test.ts`
- Modify:
  - `content/core/activities.json` (or `train` foci data) & `content/core/craftLessons.json`: add `drill_balance` focus (`drill: { key: 'posture' }`) and balance slip lesson row
  - `src/llm/calls/activityScript.ts` (or visitors script builder): support balance-tray visitors' talk lines (engine owns real acts/timing, model only words visitor exchange)
  - `src/engine/actions/craft.ts`: register `craft/balance_start` & `craft/balance_end`, stop hook
  - `src/ui/scene/instruments/index.ts`, `src/ui/stage/demo.ts`, `preview.ts`: register `balance` and add `demoBalance`
  - `content/core/cardVoice.json` & `docs/content/card-voice.md`: `balance.*` lines (`CALL_WORD`, spill, hot, fall, end)
  - `tests/fixtures/analyze/hidden.ts`: add hidden balance act-plan sentinel

**Prototype Copy List (`docs/prototypes/balance.html`):**
- Copy verbatim: `ITEMS`, `CTL_K`, `CTL_D`, `CTL_SPAN`, `TILT_K`, `TILT_D`, `TOL`, `SLOSH_K`, `SLOSH_D`, `SLOSH_DRIVE`, `SLOSH_TILT`, `MARGIN`, `SPILL_PART`, `SPILL_CD`, `SLIDE_AT`, `SLIDE_RATE`, `GRACE`, `FAT_BASE`, `FAT_LOAD`, `FAT_OFF`, `TREMOR`, `SAG`, `STYLES`, `GRAIN`, `FACE`, `trayGeom`, `P`, `drawTray`, `drawItem`, `surfOff`, `glint`, `massOf`, `sub`, `planAct`, `startAct`, `landAct`, `freeSpot`, `kick`, `spill`, `fall`, `end`, `frame`, `SFX`.
- Wiring differences (declared in `balance/fidelity.json`): `posture` craft level & commander `endurance`, `bendRow` on style row, `hash01` via `fnv1aMix`, visitor lines from `activity_script` / `cardVoice`, stage crossfade faces, `env.samples` (`breath-in-out.mp3` commander-only).
- [ ] **Step 1: Write failing tests** (1.6 s grace; level tray does not tire arms; out-of-level fatigue scales with load & endurance; `freeSpot` never overlaps items; hot coffee spill & slide/fall; fall before visitors triggers P15 §8 witness path; XP goes to `posture`; `drill_balance` works; fidelity test; `demoBalance`).
- [ ] **Step 2: Run** targeted tests → FAIL.
- [ ] **Step 3: Implement & port word-for-word.**
- [ ] **Step 4: Run** targeted tests + `tests/ui/instruments/fidelity.test.ts` + `npm run build` → PASS.
- [ ] **Step 5: Commit** `feat(P16c): walnut tray balance instrument, drill_balance and stage setup (rulings 19, 28)`
- [ ] **Chunk c3 end gate:** Run full `npm test`, `npm run typecheck`, and `npm run test:layout` → PASS.

---

## Chunk c4: Interactive Strokes (`strokes`) and `her_marks`

### Task 13: Strokes Engine State, Conduct Rules, `her_marks` & Physical Discipline Wiring (rulings 16, 29–31)

**Files:**
- Create:
  - `src/engine/practice/strokes.ts` (implement picker from `content/core/implements.json` by style/severity/`contentTags` (`physical_discipline_shown`, `pain_rough` at severity ≥ 4), target & posture picker respecting room affordances (`bent_over` needs desk/bunk; `over_her_knee` stages contact), conduct rules reader `strokesRulesOf(state, reg, holderId)` deriving `noFlinch`/`thankEach`/`eyesOnHer` from style + active P16 `protocol` + optional profile overrides, `startStrokes`, `resolveStrokes`: awards `pain` XP via `addCraftXp` (`craftCapacity('pain')`), records `noteOffence` once if pulled (`X`) (ruling 30), applies `her_marks` from `implement.mark` (`{ kind, slots, untilDay, implementId, holderId }`), emits `strokes_public` when subordinates witness, fires ruling 5 digest)
  - `tests/engine/practice/strokes.test.ts`
- Modify:
  - `src/engine/state/types.ts` & `src/engine/practice/state.ts` & `src/engine/dynamic/types.ts`: `PracticeState.strokesRun?`, `Commander.marks?: HerMark[]` (or `PracticeState.marks`), optional `PracticeProfile.strokesRules?: { noFlinch?: boolean; thankEach?: boolean; eyesOnHer?: boolean }`
  - `src/engine/practice/punish.ts`: in `runPunishmentEffect` for `physical` (and ceremony execution step), when in a scene with her and `strokes` toggle is on, open `strokesRun` instead of immediate narration; when toggle off or no scene, stay byte-identical
  - `src/engine/dynamic/witness.ts` (or squad knowledge / suspicion hook): active `her_marks` seen by squad adds `+30` to `knows` (P15 §15.13, ruling 31)
  - `src/engine/actions/practice.ts`: register `practice/strokes_end`, stop hook (`registerStopHook`), day-end slot decay for `her_marks`
  - `src/engine/memory/resolvers.ts` & `content/core/memoryRules.json`: add `strokes_public` rule + resolver (`audience: 'present'`, `spread: 'slow'`, `importance: 3`)
  - `src/ui/dynamic/profileBlocks.ts` & `src/ui/commander/` & `src/analysis/providers/practice.ts` & `content/core/glossary.json` & `CORE_GLOSSARY_IDS`: optional conduct-rule overrides in `PRACTICE`/`EXPECTATIONS` block, `her_marks` display & analysis provider (`data-analyze`), hidden count/feint sentinels in `tests/fixtures/analyze/hidden.ts`

- [ ] **Step 1: Write failing tests** (implement/target/posture selection respects content gates & room affordances; conduct rules derive from style+protocol & respect overrides; `X` pull-away fires `noteOffence` once per session; `her_marks` uses `implements.json` `mark.slots` and adds `+30` to squad `knows`; `strokes_public` memory rule writes `fr` fact; `pain` XP paid; toggle-off stays byte-identical).
- [ ] **Step 2: Run** targeted tests → FAIL.
- [ ] **Step 3: Implement.**
- [ ] **Step 4: Run** targeted tests + `tests/engine/memory` + `tests/practice/unaffected.test.ts` + `npm run build` → PASS.
- [ ] **Step 5: Commit** `feat(P16c): strokes engine state, conduct rules and her_marks (rulings 16, 29-31)`

### Task 14: `strokes` Normative Port + `SYS › STAGE` (rulings 1, 6, 16, 38)

**Files:**
- Create:
  - `src/ui/scene/instruments/strokes/strokes.ts` & `fidelity.json` & `css/90-strokes.css`
  - `tests/ui/instruments/strokes.test.ts`
- Modify:
  - `src/ui/scene/instruments/index.ts`, `src/ui/stage/demo.ts`, `preview.ts`: register `strokes` instrument, add `demoStrokes` for CHECK
  - `content/core/cardVoice.json` & `docs/content/card-voice.md`: `strokes.*` lines (`start`, `startHidden`, `ask`, `asked`, `taken`, `braced`, `moved`, `flinch`, `pulled`, `feint`, `miscount`, `late`, `nothanks`, `restart`, `added`, `tease`, `fix`, `swap`, `end`, `thanked`, `after`)

**Prototype Copy List (`docs/prototypes/strokes.html`):**
- Copy verbatim (do NOT retell or merge with `slap.ts`/`posture.ts`): `IMPL`, `POSTURES`, `TARGET_WORD`, `POINTS`, `KEY_OF`, `FLINCH_TO`, `HIT`, `FLINCH_PER_FORCE`, `PAIN_OFF`, `BRACED_K`, `PULLED_K`, `HEAT_GAIN`, `SLIP_AT`, `SEEN_AT`, `CORRECT_STEP`, `LOUD_EXP`, `FEINT`, `TAP_MS`, `TENSION`, `STYLES`, `COUNT_MS`, `COUNT_DEFAULT`, `EXPR`, `NUM_WORDS`, `FEEL`, `SWISH`, `VIEWS`, `gapOf`, `leadOf`, `talkOf`, `countMsOf`, `startStroke`, `press`, `tensionAt`, `pullAway`, `land`, `step`, `activePoints`, `blendedBody`, `correct`, `slip`, `afterStroke`, `openInput`, `parseCount`, `sendLine`, `settle`, `begin`, `end`, `frame`, `say`, `sayNum`, `flash`, `scatter`, `SFX`.
- Wiring differences (declared in `strokes/fidelity.json`): engine `strokesRun` count/implement/target/posture/rules, `craftCapacity('pain')`, `bendRow` / manner axes, `timing`/`posture`/`strokesCount` toggles from `SYS › Scene`, `cardVoice` lines, `mannequinSvg` dial kit, stage crossfade faces (never `desire`), `env.samples` (`breath-in-out.mp3` commander-only).
- [ ] **Step 1: Write failing tests** (4-beat flow hear→brace→damp→name; Space brace 0.55 & feint burn; `X` pull-away 0.45 + defiance report; flinch dial damping & `SEEN_AT` / `SLIP_AT`; count parsing digits/words + thanks rule + style miss/fault; out-of-sight shadow views; `timing`/`posture`/`strokesCount` toggles; reduced motion; fidelity test; `demoStrokes`).
- [ ] **Step 2: Run** targeted tests → FAIL.
- [ ] **Step 3: Implement & port word-for-word.**
- [ ] **Step 4: Run** targeted tests + `tests/ui/instruments/fidelity.test.ts` + `npm run build` → PASS.
- [ ] **Step 5: Commit** `feat(P16c): interactive strokes instrument and stage setup (ruling 16)`
- [ ] **Chunk c4 end gate:** Run full `npm test`, `npm run typecheck`, and `npm run test:layout` → PASS.

---

## Chunk c5: Patience (`patience`) and The Edge (`edge`)

### Task 15: `patience` Inner Game inside `activity/frame.ts` + `SYS › STAGE` (rulings 1, 6, 21)

**Files:**
- Create:
  - `src/engine/craft/patience.ts` (gate `patienceOpen`, return time planner hashed via `fnv1aMix` + `bendRow`, "one more hour" P16 R.10 hook, `patienceReport` updating `stillness` + `composure` XP, `fictionSeconds` & longest-wait-without-call record, emitting `patience_called` / `patience_caught` & ruling 5 digest)
  - `src/ui/scene/instruments/activity/patience.ts`
  - `tests/engine/craft/patience.test.ts`
  - `tests/ui/instruments/patience.test.ts`
- Modify:
  - `src/ui/scene/instruments/activity/frame.ts` & `fidelity.json`: add `S.inner === 'patience'` branch and exact `P16c patience` hooks (`moveAttention` pull, thought anchor in `anchors`, itch calm in `updateUrges`, `lastRelief` in `bodyNoise`, `planPeaks`, skip script in `beginPhase`, `updateLoop` doze & doorway hold, `endPhase` return, `resolveSkip`, `showDigest`, keys/clicks, `begin`, `render`)
  - `src/engine/actions/physics.ts` & `src/engine/actions/craft.ts`: wire `her_absence` / `time` "wait", P16 hold with no end, and punishment wait to `patience`; register `patience/report`
  - `src/engine/memory/resolvers.ts` & `content/core/memoryRules.json`: add `patience_called` (`importance: 1`) and `patience_caught` (`importance: 2`) rules + resolvers (`audience: ['her']`, `spread: 'none'`)
  - `src/ui/stage/demo.ts` & `preview.ts`: add `demoPatience` builder for CHECK
  - `content/core/cardVoice.json` & `docs/content/card-voice.md`: `patience.*` lines (`PAT_LINES`, `PAT_LINES_EQUAL`, `PAT_THOUGHTS` pool)
  - `tests/fixtures/analyze/hidden.ts`: add hidden boredom/doubt & return-time sentinels

**Prototype Copy List (`docs/prototypes/her_activity.html` — `THE PATIENCE` block):**
- Copy verbatim: `PAT`, `PAT_STYLE`, `PAT_EQUAL`, `PAT_CHEAT_K`, `PAT_ORDER_FRAME`, `PAT_FACE`, `PAT_FACE_STYLE`, `PAT_FACE_EQUAL`, `patBegin`, `patEntry`, `patUpdate`, `patThoughtsTick`, `patSpawn`, `patTake`, `patTurn`, `patPull`, `patFlare`, `patDoze`, `patWake`, `patPeaks`, `patFalse`, `patBeat`, `patClock`, `patRender`, `patCall`, `patConnected`, `patAfterCall`, `patRemind`, `patSit`, `patFresh`, `patSnap`, `patExtendTo`, `patSteps`, `patReturn`, `patSees`, `patMore`, `patSkipLabels`, `patResolveSkip`, `patThought`, `patLine`, `patDeal`, `patFace`, `patDigest`.
- Wiring differences (declared in `activity/fidelity.json`): engine return time & frame/style/manner, `cardVoice` lines, `fnv1aMix` hashes, stage crossfade faces (never `desire`), unified ruling 5 digest.
- [ ] **Step 1: Write failing tests** (away vs forgotten waits; thought catch, hold calm & 3.5 s turn-to-doubt; boredom doze & doubt auto-call; sitting back & doorway detection; "one more hour" at most twice & never at `equal`; deck non-repeat lines; `patience_called` & `patience_caught` memory rules; `stillness` + `composure` XP & records; fidelity test; `demoPatience`).
- [ ] **Step 2: Run** targeted tests → FAIL.
- [ ] **Step 3: Implement & port word-for-word.**
- [ ] **Step 4: Run** targeted tests + `tests/ui/instruments/fidelity.test.ts` + `tests/engine/memory` + `npm run build` → PASS.
- [ ] **Step 5: Commit** `feat(P16c): patience inner game in her_activity and stage setup (ruling 21)`

### Task 16: `edge` Engine State, `denial` + `explicit_scenes` Gate & Normative Port + `SYS › STAGE` (rulings 1, 6, 22, 37)

**Files:**
- Create:
  - `src/engine/practice/edge.ts` (`edgeAllowed(state, reg, holderId)` requiring **both** `denial` and `explicit_scenes` + `edge` toggle + `practiceLive`, `startEdge`, `resolveEdge`: persists `roused` (`0..0.8`) and `since` (days since release) across days in `Commander.craft` or `PracticeState.edgeBody`, increments `since` on day step, calls `denialBroken` + `noteOffence('denial_broken')` on `slip`/`early`, grants release on `released`, awards `composure` XP, emits `edge_resolved` & ruling 5 digest)
  - `src/ui/scene/instruments/edge/edge.ts` & `fidelity.json` & `css/91-edge.css`
  - `tests/engine/practice/edge.test.ts`
  - `tests/ui/instruments/edge.test.ts`
- Modify:
  - `src/engine/practice/denial.ts` & `src/engine/actions/practice.ts`: wire `practice/ask_permission` (when in scene with her and `edgeAllowed` is true) and her `denial` initiative/moment to start `edgeRun`; register `practice/edge_start`, `practice/edge_end`, stop hook, day-step `since` increment
  - `src/ui/scene/instruments/index.ts`, `src/ui/stage/demo.ts`, `preview.ts`: register `edge` instrument, add `demoEdge` (using sprite `face`/`hands`/`hands2` zones from `stage.json` built in Task 6)
  - `content/core/cardVoice.json` & `docs/content/card-voice.md`: `edge.*` lines
  - `src/analysis/providers/practice.ts`, `content/core/glossary.json`, `CORE_GLOSSARY_IDS`: `Knowledge.practice` word-only descriptor for wear (never raw `roused`, `intent` or `falseEnded`), sentinels in `tests/fixtures/analyze/hidden.ts`

**Prototype Copy List (`docs/prototypes/edge.html`):**
- Copy verbatim: all timing & tuning tables (`STYLES`, `INTENT`, `DASH`, `WEAR`, `CHEAT_K`, `FACE`), `intentOf`, `planBuild`, `herStep`, `step`, `ask`, `startCount`, `herEnd`, `over`, `bodyAfter`, `finish`, `frame`, gaze/attention zone math (`face`/`hand`/`hand2`), audio cues (`SFX`, `breath-in-out.mp3` commander-only), `digest`.
- Wiring differences (declared in `edge/fidelity.json`): engine `edgeRun` + persisted `roused`/`since`, `bendRow` on style row, sprite gaze zones from `spriteZonesOf(holderId)` (`stage.json`), `cardVoice` lines, stage crossfade faces (never `desire`), unified ruling 5 digest.
- [ ] **Step 1: Write failing tests** (requires **both** `denial` and `explicit_scenes` — either off disables it; triggers on `ask_permission` in scene and her initiative; `slip`/`early` calls `denialBroken` + `noteOffence('denial_broken')`; `roused`/`since` persist & decay/grow across days; hidden `intent`/`falseEnded`/`roused` never leak in `hidden.test.ts`; fidelity test; `demoEdge`).
- [ ] **Step 2: Run** targeted tests → FAIL.
- [ ] **Step 3: Implement & port word-for-word.**
- [ ] **Step 4: Run** targeted tests + `tests/ui/instruments/fidelity.test.ts` + `tests/analysis/hidden.test.ts` + `npm run build` → PASS.
- [ ] **Step 5: Commit** `feat(P16c): edge denial instrument, persisted wear and stage setup (rulings 22, 37)`
- [ ] **Chunk c5 end gate:** Run full `npm test`, `npm run typecheck`, and `npm run test:layout` → PASS.

---

## Chunk c6: Reading Her (`reading_her`) and Rock, Paper, Scissors (`rps`)

### Task 17: `reading.activity` Pre-Game LLM Site, Validation & Local Prepared Fallback (rulings 23, 36)

**Files:**
- Create:
  - `src/llm/calls/readingActivity.ts` (`id: 'reading_activity'`, **`profile: 'mechanic'`**, `json: true`, loose Zod raw schema; prompt wraps card voice, style, `expectations.tells`, current activity, room objects, frame and permitted content in data tags; forbids commander pronouns/feelings)
  - `src/engine/craft/reading.ts` (`validateReadingActivity` ensuring every opportunity is solvable from observable distinctions, intended action exists, every offered action has an outcome, intended action stays private until resolution; local prepared fallback activities — `reports`, `unwind`, `gear`, `ready` — when model unavailable/invalid; `startReading`, `resolveReading`: reveals observed personal tells via `tell_revealed`, awards `composure` + `memory` XP, feeds discipline/Regard on repeated faults, emits `reading_done` & ruling 5 digest)
  - `tests/engine/craft/reading.test.ts`
  - `tests/llm/readingActivity.test.ts`
- Modify:
  - `src/llm/callTypes.ts`, `src/llm/calls/all.ts`, `src/llm/sites.ts`, `src/settings.ts`: register call type `reading_activity`, default budget, site `reading.activity` (`surface: 'scene'`, `reroll: 'free'`, `record: 'quiet'`)
  - `src/engine/memory/resolvers.ts` & `content/core/memoryRules.json`: add `tell_revealed` rule + resolver (`audience: ['commander']`, `spread: 'none'`, `importance: 1`)
  - `src/engine/actions/craft.ts`: register `craft/reading_start` & `craft/reading_end`, stop hook
  - `tests/fixtures/analyze/hidden.ts`: add hidden intended-action, feint & unrevealed-tell sentinels

- [ ] **Step 1: Write failing tests** (`reading.activity` registered on `mechanic` via `app.generations`; validator rejects unsolvable opportunities or commander pronouns and falls back cleanly to local prepared activities; private intended actions never leak in `hidden.test.ts`; observed tells emit `tell_revealed` memory fact; `composure` + `memory` XP awarded).
- [ ] **Step 2: Run** targeted tests → FAIL.
- [ ] **Step 3: Implement.**
- [ ] **Step 4: Run** targeted tests + `tests/llm/` + `tests/engine/memory` + `npm run build` → PASS.
- [ ] **Step 5: Commit** `feat(P16c): reading.activity LLM site, validation and reading_her engine state (rulings 23, 36)`

### Task 18: `reading_her` Normative Port + `SYS › STAGE` (rulings 1, 6, 23)

**Files:**
- Create:
  - `src/ui/scene/instruments/readingHer/readingHer.ts` & `fidelity.json` & `css/92-reading-her.css`
  - `tests/ui/instruments/readingHer.test.ts`
- Modify:
  - `src/ui/scene/instruments/index.ts`, `src/ui/stage/demo.ts`, `preview.ts`: register `readingHer`, add `demoReadingHer` using shared sprite gaze zones (`face`/`hands`/`hands2` in `stage.json`)
  - `src/craft/controller.ts`: bind `reading.activity` site handler on `app.generations` before mounting `readingHer`
  - `content/core/cardVoice.json` & `docs/content/card-voice.md`: `readingHer.*` lines

**Prototype Copy List (`docs/prototypes/reading_her.html`):**
- Copy verbatim: `STYLES`, `FICTION_PER_SEC`, `FACE`, `FACE_STYLE`, `AIM`, `BREAKERS`, `TELL_POOLS` (as fallback taxonomy), `zoneRadii`, `inEllipse`, `zonesNow`, `zoneOfAttention`, `effectiveGazeRule`, `startGlance`, `stepGlance`, `tempoK`, `winSec`, `gapSec`, `planBeat`, `stepBeat`, `closeBeat`, `actOn`, `askHer`, `flankX`, `idealY`, `activeSenseBoxes`, `placeSense`, `sense`, `say`, `frame`, `step`, `fictionMin`, `fictionClock`, `digest`, `SFX` (**non-vocal CC0 foley only, zero `breath-in-out.mp3`**).
- Wiring differences (declared in `readingHer/fidelity.json`): pre-generated activity from `reading.activity` (or local fallback), `expectations.tells` & `Relation.craft.memory`, sprite gaze zones from `spriteZonesOf(holderId)`, `bendRow` on style row, stage crossfade faces (`faceFadeOf`, `standFadeOf`, never `desire`), unified ruling 5 digest with `fictionClock`.
- [ ] **Step 1: Write failing tests** (gaze spring over `face`/`hands`/`hands2`/`away`; `stageZone` preserved when clicking action bar; real needs, concentration pauses, feints, unprompted interrupts; style-governed ask & `equal` always `plain`; collision-free `placeSense` never overlaps 6 simultaneous cues; fiction clock in digest; zero vocal/sigh audio; fidelity test; `demoReadingHer`).
- [ ] **Step 2: Run** targeted tests → FAIL.
- [ ] **Step 3: Implement & port word-for-word.**
- [ ] **Step 4: Run** targeted tests + `tests/ui/instruments/fidelity.test.ts` + `npm run build` → PASS.
- [ ] **Step 5: Commit** `feat(P16c): reading_her instrument and stage setup (ruling 23)`

### Task 19: `rps` Wager Integration & Normative Port + `SYS › STAGE` (rulings 1, 6, 24)

**Files:**
- Create:
  - `src/ui/scene/instruments/rps/rps.ts` & `fidelity.json` & `css/93-rps.css`
  - `tests/ui/instruments/rps.test.ts`
  - `tests/engine/personal/rpsWager.test.ts`
- Modify:
  - `src/engine/personal/wagers.ts` & `src/engine/actions/personal.ts` & `src/ui/personal/wagerCard.ts`: when `rps` toggle is on, playing an accepted `rps` wager opens the `rps` instrument with her `intellectOf`, style, manner, `wagers.log` + `Relation.craft.memory`, and real `wagerStakes` entry; passes `{ winner, score, cheatsCaught, cheatsMissed, falseCalls, digest }` into `resolveInteractiveWager` → `settle`, awards `composure`/`memory` XP via `addCraftXp`, feeds caught cheat / false accusation to discipline/Regard; toggle-off path stays byte-identical to P9c `playChance('rps')`
  - `src/ui/scene/instruments/index.ts`, `src/ui/stage/demo.ts`, `preview.ts`: register `rps`, add `demoRps`
  - `src/analysis/providers/personal.ts`: update `HOW.rps` description for live habit-reading duel
  - `content/core/cardVoice.json` & `docs/content/card-voice.md`: `rps.*` bluff/reaction lines
  - `tests/fixtures/analyze/hidden.ts`: add hidden habit-tuple & cheat sentinels

**Prototype Copy List (`docs/prototypes/rps.html`):**
- Copy verbatim: `HANDS`, `BEATS`, `BEATEN_BY`, `NEXT_CYCLE`, `outcome`, `ON_WIN`, `ON_LOSS`, `HABIT_WORDS`, `MICRO_TELLS`, `STYLES`, `FACE`, `FACE_STYLE`, `AIM`, `habitsOf`, `beatMs`, `habitPick`, `predictCommander`, `planHerHand`, `maybePlanBluff`, `maybePlanMicroTell`, `begin`, `startRound`, `pickHand`, `revealRound`, `callCheat`, `afterReveal`, `finish`, `drawHandPose`, `frame`, `digest`, `SFX` (**non-vocal CC0 foley only, zero `breath-in-out.mp3`**).
- Wiring differences (declared in `rps/fidelity.json`): real `wagerStakes` from engine, `intellectOf(unit)`, `fnv1aMix` keyed by campaign seed + `unitId` + style, `wagers.log` + `Relation.craft.memory`, `cardVoice` lines, stage crossfade faces (never `desire`), unified ruling 5 digest.
- [ ] **Step 1: Write failing tests** (toggle-off P9c `playChance` byte-identical; toggle-on settles real stake via `settle`; `ON_WIN`/`ON_LOSS` strictly 3 distinct hands; low `intellect` habit-readable vs high `intellect` `predictCommander` + level-2/3 masking + poker face; late-hand 190 ms cheat & `C` Call cheat + false call; `.pips.p-cmd`/`.p-her` layout; zero vocal audio; fidelity test; `demoRps`).
- [ ] **Step 2: Run** targeted tests → FAIL.
- [ ] **Step 3: Implement & port word-for-word.**
- [ ] **Step 4: Run** targeted tests + `tests/ui/instruments/fidelity.test.ts` + `tests/personal/` + `npm run build` → PASS.
- [ ] **Step 5: Commit** `feat(P16c): psychological rps wager instrument and stage setup (ruling 24)`
- [ ] **Chunk c6 end gate:** Run full `npm test`, `npm run typecheck`, and `npm run test:layout` → PASS.

---

## Chunk c7: Mental Superiority — `briefing`, `debate` & `debate_throne`

### Task 20: `debateTopics.json` Registry (~120–150 Topics), Direct-Duel `tally` & "You Said It" Hook (rulings 20, 33, 35)

**Files:**
- Create:
  - `content/core/debateTopics.json` (~120–150 topics evenly covering all 12 categories — supply, command, medicine, engineering, corporate, ethics, history, mathematics, art, base, psychology, philosophy — keeping the 50 topics from `docs/drafts/2026-11-28-debate.md` verbatim as #1–50, plus the 16 framings, `depth`, optional `lore` refs validated against lorebook entries, optional `consequence`, zero commander pronouns)
  - `src/engine/craft/debateState.ts` (leaf: types for `DebateRun`, `DebatePoint`, `MindTally { hers, mine, recentTopics: string[], recentFramings: string[], quotedAt: number[] }`, `CommanderOpinionNote`)
  - `src/engine/craft/tally.ts` (`recordMindDuel(draft, reg, holderId, kind: 'debate' | 'debate_refused' | 'briefing', winner)` — **direct mind duels only**, ruling 35; detects round advantage marks **3, 5, 10**, emits `debate_tally_quoted`, unlocks dynamic milestone offer where eligible)
  - `tests/engine/craft/debateTopicsAndTally.test.ts`
- Modify:
  - `src/content/schemas.ts`, `src/content/types.ts`, `src/content/load.ts`, `src/content/refs.ts`: register `debateTopics` + `debateFramings` (validated for unique ids, valid `depth`, valid `lore` refs, no commander pronouns)
  - `src/engine/state/types.ts`: `RelationCraft.mindTally?`, `RelationCraft.commanderOpinions?` (short paraphrases from `intent_extract` for "You said it")
  - `src/llm/calls/intentExtract.ts` & `src/engine/relations/apply.ts`: optional short opinion paraphrase capture for `"You said it"` start (works without dynamic, never stores raw player text)
  - `src/engine/memory/resolvers.ts` & `content/core/memoryRules.json`: add `debate_resolved` (`audience: 'present'` when witnessed else `['her']`, `spread: 'slow'` when witnessed else `'none'`, `importance: 2`, `eventDeltas[].journal`), `debate_formula_said` (`audience: ['her']`, `importance: 2`), `debate_tally_quoted` (`audience: ['her']`, `importance: 2`)
  - `src/analysis/providers/craft.ts`, `content/core/glossary.json`, `CORE_GLOSSARY_IDS`: `mind_tally` & `debate` glossary/provider (`data-analyze`)

- [ ] **Step 1: Write failing tests** (120+ topics & 16 framings validate across all 12 categories with zero commander pronouns; 30-topic & 5-framing non-repeat history; `tally` counts ONLY `debate`, `debate_refused` and `briefing` — never `ASK HER` or `P9e her call`; emits `debate_tally_quoted` at 3/5/10; all 3 memory rules pass `refs.ts` resolver check).
- [ ] **Step 2: Run** targeted tests → FAIL.
- [ ] **Step 3: Implement.**
- [ ] **Step 4: Run** targeted tests + `tests/content/` + `tests/engine/memory` + `npm run build` → PASS.
- [ ] **Step 5: Commit** `feat(P16c): debateTopics registry, direct-duel tally and memory rules (rulings 20, 33, 35)`

### Task 21: `debate.line` (`main`) & `debate.classify` (`mechanic`) LLM Sites + SYS Classifier Check (rulings 20, 34, 36)

**Files:**
- Create:
  - `src/llm/calls/debateLine.ts` (`id: 'debate_line'`, **`profile: 'main'`**, `json: true`, words her move to the engine's ordered kind, quality, point keywords, motion lore and `voice` word cap; forbids commander pronouns/feelings)
  - `src/llm/calls/debateClassify.ts` (`id: 'debate_classify'`, **`profile: 'mechanic'`**, `json: true`, low temperature: **anonymous & symmetric** `A`/`B` ordering hashed per turn, checks structural features, lore accuracy, and quote-proven rebuttals)
  - `src/engine/craft/debateEngine.ts` (quote verification against actual text & engine-set keywords, weak reading by default on doubt/error/low confidence, `effGap` with `DEPTH_PULL` & own-ground +1 bonus, point board `standing`/`dented`/`struck`/`cracked`, witness lean by P1 value axes + commander `authority`, `speech` XP small aids only — extra time & weak-point hint — never raising wits, 1 free P14 reroll budget per debate on `read as:`, relation deltas + P14c opinion accumulator push + P9b witness regard + dynamic hold/Regard/finisher/formula)
  - `src/llm/debateCalibration.ts` (fixed test set of lines — strong, weak, off-topic, personal attack, empty flattery, circular "I'm right because I'm right" — runnable from `SYS › Generations` against the user's configured mechanic model)
  - `tests/engine/craft/debateEngine.test.ts`
  - `tests/llm/debateCalls.test.ts`
- Modify:
  - `src/llm/callTypes.ts`, `src/llm/calls/all.ts`, `src/llm/sites.ts`, `src/settings.ts`: register `debate_line` (`debate.line`, `surface: 'scene'`, `reroll: 'none'`, `record: 'full'`) and `debate_classify` (`debate.classify`, `surface: 'scene'`, `reroll: 'free'`, `record: 'quiet'`)
  - `src/ui/shell/generationsSection.ts`: add **"TEST DEBATE CLASSIFIER"** button running `debateCalibration.ts` with `data-analyze`
  - `tests/fixtures/analyze/hidden.ts`: add hidden move-quality, board-weight & checkmate sentinels

- [ ] **Step 1: Write failing tests** (`debate.line` defaults to `main`, `debate.classify` to `mechanic`; anonymous `A`/`B` swap hides which side is the commander; quote verifier rejects fabricated quotes & falls back to weak reading; 1 free reroll allowed per debate, 2nd rejected; `speech` XP aids time/hints without moving wits; P14c opinion push without dynamic; dynamic finishers & formula on loss; hidden values never leak).
- [ ] **Step 2: Run** targeted tests → FAIL.
- [ ] **Step 3: Implement.**
- [ ] **Step 4: Run** targeted tests + `tests/llm/` + `tests/analysis/hidden.test.ts` + `npm run build` → PASS.
- [ ] **Step 5: Commit** `feat(P16c): debate engine, anonymous classifier, debate.line site and SYS check (rulings 20, 34, 36)`

### Task 22: `briefing` Normative Port + `SYS › STAGE` (rulings 1, 6, 20)

**Files:**
- Create:
  - `src/engine/craft/briefing.ts` (composes campaign-grounded code phrases, call signs, and duty rosters from squad names, base posts & regions; starts & resolves briefing, updates `mindTally`, awards `memory` XP, emits `briefing_done` & ruling 5 digest)
  - `src/ui/scene/instruments/briefing/briefing.ts` & `fidelity.json` & `css/94-briefing.css`
  - `tests/ui/instruments/briefing.test.ts`
- Modify:
  - `src/engine/actions/craft.ts`: register `craft/briefing_start` & `craft/briefing_end`, stop hook
  - `src/ui/scene/instruments/index.ts`, `src/ui/stage/demo.ts`, `preview.ts`: register `briefing`, add `demoBriefing`
  - `content/core/cardVoice.json` & `docs/content/card-voice.md`: `briefing.*` lines (`reach`, chatter, recital, end)

**Prototype Copy List (`docs/prototypes/briefing.html`):**
- Copy verbatim: `KIND_LOAD`, `MAX_LEN`, `SPAN`, `MISS_PER`, `BACK_SPAN`, `SHOW_MS`, `GAP_MS`, `TIME_MS`, `DECOYS`, `STYLE`, `FACE`, `itemOf`, `decoyOf`, `begin`, `round`, `assemble`, `showTruth`, `drawRounds`, `showReach`, `finish`, `digestOf`.
- Wiring differences (declared in `briefing/fidelity.json`): campaign word lists from `briefing.ts`, `intellectOf(unit)` & commander `insight`/`cunning`, `fnv1aMix` hashes, `cardVoice` lines, stage crossfade faces (never `desire`), unified ruling 5 digest.
- [ ] **Step 1: Write failing tests** (code phrase default; commander answers first; confusable decoys `8 - cunning`; backwards rounds from round 3 on `regal`/`cruel`/`playful`; her span `intellect + 1` & reach strip; `mindTally` updated; fidelity test; `demoBriefing`).
- [ ] **Step 2: Run** targeted tests → FAIL.
- [ ] **Step 3: Implement & port word-for-word.**
- [ ] **Step 4: Run** targeted tests + `tests/ui/instruments/fidelity.test.ts` + `npm run build` → PASS.
- [ ] **Step 5: Commit** `feat(P16c): briefing memory duel instrument and stage setup (ruling 20)`

### Task 23: `debate` & `debate_throne` Normative Ports + `SYS › STAGE` (rulings 1, 6, 20, 34)

**Files:**
- Create:
  - `src/ui/scene/instruments/debate/debate.ts` & `fidelity.json` & `css/95-debate.css`
  - `src/ui/scene/instruments/activity/debateThrone.ts` (wires `debate` layer inside `activity/throne.ts` per `docs/prototypes/debate_throne.html`, declared in `activity/fidelity.json`)
  - `tests/ui/instruments/debate.test.ts`
  - `tests/ui/instruments/debateThrone.test.ts`
- Modify:
  - `src/ui/scene/instruments/activity/throne.ts`, `frame.ts`, `activity/fidelity.json`: add `P16c DEBATE` hooks (lowered throne: no mug/signing/rising/visitors, automatic bearing while typing, shifts wait while typing, 0.15 drain in her turn, lost level weakens commander's point, commander lines routed to debate, resumes throne after formula)
  - `src/craft/controller.ts`: bind `debate.line` & `debate.classify` site handlers on `app.generations`; wire challenge card (with refusal counting for `tally`), `"You said it"`, `"commander challenges on her terms"`, and `"Then you'll be my chair"` immediate throne booking
  - `src/ui/scene/instruments/index.ts`, `src/ui/stage/demo.ts`, `preview.ts`: register `debate`, add `demoDebate` & `demoDebateThrone`
  - `content/core/cardVoice.json` & `docs/content/card-voice.md`: `debate.*` & `debateThrone.*` lines

**Prototype Copy List:**
- `docs/prototypes/debate.html`: `WEIGHT`, `DEPTH_PULL`, `CH_MS`, `drawBoard`, `addHer`, `addMine`, `weightOf`, `rebut`, `wits`, `herLevel`, `effGap`, `quality`, `herTurn`, `exchangesOf`, `yourTurn`, `drawWits`, `witReact`, `verdict`, `begin`, `formula`, `formulaAnswer`, `endTally`, `say`, `pagesOf`, `sayMs`, `digestText`, `showDigest` (with `read as:` + 1 free P14 reroll button).
- `docs/prototypes/debate_throne.html`: `THE DEBATE ON THE THRONE` block and `P16c DEBATE` hooks (with timer-list guard).
- Wiring differences (declared in `debate/fidelity.json` and `activity/fidelity.json`): replace prototype `TOPICS`/`classify`/`MOVE_LINES` stand-ins with `debateTopics` registry, `debate.classify`, `debate.line` and `debateEngine.ts`; real scene witnesses & P1 values; `cardVoice` lines; stage crossfade faces (never `desire`); unified ruling 5 digest.
- [ ] **Step 1: Write failing tests** (board point states & rebuttal strength; abilities at gap +2/+3/+4; 1 free `read as:` reroll button; commander's terms kneeling + "with respect"; formula typed within 20 s & refusal = defiance; `debate_throne` auto-bearing while typing & wobble weakening point; fidelity tests for both; `demoDebate` & `demoDebateThrone`).
- [ ] **Step 2: Run** targeted tests → FAIL.
- [ ] **Step 3: Implement & port word-for-word.**
- [ ] **Step 4: Run** targeted tests + `tests/ui/instruments/fidelity.test.ts` + `npm run build` → PASS.
- [ ] **Step 5: Commit** `feat(P16c): debate and debate_throne instruments with stage setup (ruling 20)`
- [ ] **Chunk c7 end gate:** Run full `npm test`, `npm run typecheck`, and `npm run test:layout` → PASS.

---

## Chunk c8: Closing, Docs & Whole-Package Review

### Task 24: Documentation, `Implemented as`, `00-overview.md` & Whole-Package Review

**Files:**
- Modify:
  - `docs/packages/P16c-service-minigames.md`: status → **Implemented**, add full **Implemented as** (where everything lives, rulings as built, memory check as built, deviations, non-obvious things, open items, interfaces provided)
  - `docs/00-overview.md`: update §9 status table (P16c → implemented) and §5.4 interfaces list
  - Dependent specs (`P17` / `P17b` / `P17d` / `P17g` as applicable): add **Interfaces already provided by P16c** note
  - `CLAUDE.md`: update P16c line from "in design" to **implemented** with key invariants
  - `tests/content/pronouns.test.ts`: ensure every new P16c file is scanned
  - `docs/MANUAL_TEST_P16c.md`: manual verification checklist (every game + `SYS › STAGE` CHECK + `SYS › Scene` toggles + classifier test)

- [ ] **Step 1:** Update all docs and pronoun scan list.
- [ ] **Step 2:** Run full `npm test`, `npm run typecheck`, and `npm run test:layout` → PASS.
- [ ] **Step 3:** Commit `docs(P16c): implemented as and manual test guide`.
- [ ] **Step 4:** Run independent whole-package reviewer (checking every `fidelity.json` side-by-side against its prototype, all hidden sentinels, memory rules, unaffected goldens, zero commander pronouns, zero `desire` faces, zero soldier vocal audio), execute any fix wave (test-first), and re-verify full suite before final push.
