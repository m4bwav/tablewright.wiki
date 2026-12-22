<!-- wikiwright commands: written from the tool's own help. Run the command again instead of editing. -->

Every command of `tt.py` 0.47.0, printed from the tool's own help.

| command | what it does |
|---|---|
| [`encounter`](#encounter) | XP total and threat band of a planned fight (pf2e, sf2e, 5e) |
| [`budget`](#budget) | XP to spend for a threat, with example foe mixes |
| [`tracker`](#tracker) | initiative and HP tracker |
| [`sheet`](#sheet) | character JSON to markdown sheet |
| [`check`](#check) | check a character JSON |
| [`prep`](#prep) | check a session prep card |
| [`combat-log`](#combat-log) | turn times of a real fight from a CSV log |
| [`threads`](#threads) | open and paid story promises |
| [`session-log`](#session-log) | print a session log template that feeds the next prep card |
| [`npcs`](#npcs) | check three-line NPC cards |
| [`world`](#world) | check a setting card's traits |
| [`fiveroom`](#fiveroom) | check an adventure plan against the five-role arc |
| [`table`](#table) | check a random encounter table CSV |
| [`mystery`](#mystery) | check a mystery's clues and suspects |
| [`safety`](#safety) | check a table safety plan |
| [`item`](#item) | check magic items pair each boon with a drawback |
| [`villain`](#villain) | check villain cards |
| [`twist`](#twist) | check a set of planned twists |
| [`campaign`](#campaign) | check a campaign plan |
| [`hooks`](#hooks) | check a city hook deck |
| [`tavern`](#tavern) | check a tavern or inn card |
| [`venues`](#venues) | taverns, restaurants and inns for a population |
| [`party`](#party) | check PC ties, plot ties and plan B for reveals |
| [`strength`](#strength) | average party level and party strength against the target |
| [`loot`](#loot) | split gold and award permanent items |
| [`reaction`](#reaction) | roll an improvised NPC's first reaction |
| [`heat`](#heat) | faction standing and heat ledger |
| [`premise`](#premise) | check an adventure premise card |
| [`approach`](#approach) | worldbuilding build order for a starting point |
| [`pantheon`](#pantheon) | seeded pantheon: relation, theme, involvement, deities, creation prompt |
| [`survey`](#survey) | seeded hex survey: GM truth and a player report that may be wrong |
| [`colony`](#colony) | monthly colony turn by sectors, or the unrest ladder |
| [`uplift`](#uplift) | field teams at separate sites plus a base team |
| [`deckcrawl`](#deckcrawl) | GM-less crawl from location, occupant and treasure decks |
| [`wander`](#wander) | random-encounter clock and resolution steps |
| [`battle`](#battle) | a mass battle as three representative fights |
| [`review`](#review) | merge highlights and weak points from session logs per player |
| [`houserules`](#houserules) | check a house rules list |
| [`challenge`](#challenge) | check a skill challenge or long task card |
| [`travel`](#travel) | days and fatigue for an overland trip |
| [`journey`](#journey) | roll journey leads from your tables, or --check a lead slate |
| [`trade`](#trade) | price of a regional haul over road hexes |
| [`cadence`](#cadence) | do your prep phases fit between sessions (20{'option\_strings': \[\], 'dest': 'cadence', 'nargs': None, 'const': None, 'default': None, 'type': None, 'choices': None, 'required': False, 'help': 'do your prep phases fit between sessions (20% slack)', 'metavar': 'cadence', 'deprecated': False, 'prog': 'tt.py'}lack) |
| [`rival`](#rival) | check a rival party: members, principles, tactics, timeline |
| [`cascade`](#cascade) | check a disaster opening: rows of events, fates, patrons |
| [`talk`](#talk) | check petitions: leverage, fallbacks, bottom line |
| [`islands`](#islands) | check floating prep islands, or move one |
| [`handouts`](#handouts) | check handouts: purpose, in-world sender, a recap after a gap |
| [`calendar`](#calendar) | world-day ledger for split groups |
| [`hirelings`](#hirelings) | hireling loyalty and loyalty checks |
| [`district`](#district) | check city district prep cards |
| [`chase`](#chase) | city pursuit tracker |
| [`attendance`](#attendance) | who came and what to do with absent PCs |
| [`trap`](#trap) | check traps: trigger, detection, disable, effect, severity |
| [`downtime`](#downtime) | check downtime activities: time, cost or sink, outcomes |
| [`oneshot`](#oneshot) | check a one-shot card: bond, plot, finish, pregens |
| [`fightcard`](#fightcard) | check a fight card: tiers that change tactics, escape hatches |
| [`sandbox`](#sandbox) | check a hex sandbox kit (sandbox.json): keys, homes, rumors, clash, factions |
| [`tpk`](#tpk) | what to do after a total party kill, by cause |
| [`alert`](#alert) | dungeon alert track |
| [`backlog`](#backlog) | check a campaign hook backlog |
| [`negotiate`](#negotiate) | multi-step negotiation, one attitude step per exchange at most |
| [`spell`](#spell) | spell cost, or check homebrew spells |
| [`rewards`](#rewards) | check a reward ladder: cadence lengthens, 3+ triggers, gates |
| [`vendors`](#vendors) | vendor tiers and reach against item prices |
| [`mob`](#mob) | a mob as one stat block: big hits drop members |
| [`hack`](#hack) | hacking difficulty from system and modifiers |
| [`riot`](#riot) | a riot as component mobs: calm-down, counter-demo, damage |
| [`spree`](#spree) | a crime spree: root cause, fix or patch, its cost, questions |
| [`settlement`](#settlement) | check a settlement card: band, civic kit, function |
| [`favor`](#favor) | ask an NPC a favor, seeded |
| [`xp`](#xp) | story and foe XP award, split among survivors |
| [`xp-gap`](#xp-gap) | does an adventure's XP award reach the next level (5e) |
| [`morale`](#morale) | 2d10 morale check against a modified rating |
| [`awards`](#awards) | check per-player awards, milestones and coins in session logs |
| [`rooms`](#rooms) | check rooms: timer, threat, treat, stake, wonder, dials |
| [`escort`](#escort) | escort an NPC along a route: flee and rejoin, patience, survival XP |
| [`session-end`](#session-end) | rounds left and the final turns |
| [`resize`](#resize) | resize an encounter for a different party size |
| [`target`](#target) | pick a monster's target |
| [`playtest`](#playtest) | check a blind playtest log |
| [`weather`](#weather) | weather states over hours, effects, encounters to reroll |
| [`unit`](#unit) | a troop type as a unit rating, or a hero at unit scale |
| [`command`](#command) | check divisions' activation cost against leadership |
| [`march`](#march) | army march: miles a day and week, rest debt, forced march |
| [`supply`](#supply) | army weekly supply cost and line, or --forage levy\|loot |
| [`siege`](#siege) | siege capacity, blockade, breaches, days to fall |
| [`upkeep`](#upkeep) | weekly campaign tick: treasury against supply and wages |
| [`forage`](#forage) | forage herbs on a terrain table, or --check the table |
| [`craft`](#craft) | brew: one base, up to three modifiers, DC and save DC |
| [`identify`](#identify) | identify a brew or herb: margin tiers, retry lock |
| [`sell`](#sell) | find a buyer, days to them, and the offer |
| [`variant`](#variant) | check monster variant cards: base, axis, keeps, tell, counter, role |
| [`template`](#template) | 5e CR after a template: ladder steps or a scale, rounded up |
| [`poison`](#poison) | check poison cards: delivery, save, interval, onset, stages, end |
| [`portal`](#portal) | check portal cards: five attributes and a way back |
| [`short`](#short) | one site at several tiers: encounter per tier, cache grows |
| [`vote`](#vote) | council roll call with hidden support; margin adds to a d20 |
| [`hoard`](#hoard) | check hoard parcels: 3-5, a magic item, 3+ types |
| [`groupcheck`](#groupcheck) | group check tier and where each result starts |
| [`threshold`](#threshold) | damage needed in one round to break a set piece (a guide) |
| [`convert`](#convert) | check old-edition foe stand-ins: treat\_as, cr, tweaks, boss |
| [`develop`](#develop) | check a hook developed into tiered adventure variants |
| [`realm`](#realm) | check a kingdom or region card |
| [`doomtrack`](#doomtrack) | check a doom track: spaces with events, scene costs, outcomes per solved paths |
| [`hazard`](#hazard) | check a multi-problem hazard round: counters, caps, deadlines, order |
| [`site`](#site) | check a site prep card: entries, upkeep, doors, drops, rumours, clock |
| [`interrogate`](#interrogate) | check an interrogation ladder: ascending DCs, truth tags, the real story |
| [`carry`](#carry) | carry-over foes per group between fights |
| [`rumors`](#rumors) | check a lead list, or {quests, rumors} with quest and true: yes\|no\|later each |
| [`triggers`](#triggers) | check IF/THEN triggers: bound or unbound, a visible result each |
| [`guild`](#guild) | check guild quest-board cards: where, how far, contact, proof, voucher, rank |
| [`rest`](#rest) | hourly interruption odds for a rest whose target drops each quiet hour |
| [`objective`](#objective) | boss gates over a rooms JSON: flag counts and an any-order kill list |
| [`burst`](#burst) | party round-one expected damage against one target |
| [`rollout`](#rollout) | check a staged rollout of disruptive content over sessions |
| [`recurring`](#recurring) | check a recurring villain: stages, rising threat, escapes, end condition |
| [`casefile`](#casefile) | check an investigation case file: closers, minutes, beats, links |
| [`lore`](#lore) | check a knowledge-check ladder: 3-5 tiers, DCs up by 5, a twist tier |
| [`arc`](#arc) | check an adventure arc: levels per chapter, finale gold share |
| [`treasure-gap`](#treasure-gap) | gold per PC to reach par wealth for the level (our curve) |
| [`ritual`](#ritual) | does a ritual attempt roll for misfortune, and how bad (our ladder) |
| [`boons`](#boons) | check boons: once-per-PC repeats, boon XP that jumps levels |
| [`puzzle`](#puzzle) | check puzzle rooms: warnings, hints, needed items, wrong-try cost |
| [`adventure`](#adventure) | check an adventure's scenes by pillar: combat, social, explore |
| [`mastery`](#mastery) | mastery marks per school: 4 from one trigger kind, the 4th halves the cost |
| [`ties`](#ties) | PC bonds and plot ties used across session logs |
| [`vehicle`](#vehicle) | vehicle damage over three parts; a part at 0 loses its function |
| [`ladder`](#ladder) | 10-step reward ladder from 'ladder:' log lines; step 10 pays big and wraps |
| [`market`](#market) | market stock and price ceiling by settlement size band (our numbers) |
| [`tax`](#tax) | upkeep and tax per lifestyle tier per period (our numbers) |
| [`citychange`](#citychange) | city change clock deck: check, draw, advance per session |
| [`haul`](#haul) | treasure in against a planned rate per session or level |
| [`improvise`](#improvise) | a GM gut call to a DC (our numbers) |
| [`endgame`](#endgame) | check a board or card game endgame JSON |
| [`scout`](#scout) | contested scouting roll that can return a false report |
| [`exposure`](#exposure) | failed saves per PC against staged thresholds |
| [`endings`](#endings) | every combination of world flags has an ending |
| [`legacy`](#legacy) | check a legacy item's tiers: rising, bonus fits level, deeds plannable |
| [`air`](#air) | sealed-space air pool, breathers by effort, fires, vents, smoke layer |
| [`collapse`](#collapse) | cave-in cascade over adjacent cells, or --daily collapse placement |
| [`explore`](#explore) | exploring turns: pace, tasks per PC, watch, lost DC |
| [`stash`](#stash) | where a keeper hides valuables |
| [`shop`](#shop) | check shop entries: quarter, keepers, customers, price line, quirk, hook |
| [`clues`](#clues) | clue tiers per fact: known, cheap, costly, never |
| [`repair`](#repair) | stacked damage: diagnose, then repair worst first |
| [`hire`](#hire) | wage for hired help by skill level (ours) |
| [`act`](#act) | gate quests: is min\_level reachable from the other quests' XP |
| [`pcs`](#pcs) | per-PC files (secrets, devices, owed, writeout); --drift levels |
| [`rulings`](#rulings) | append-only ruling log: add, list, --revisit, --find |
| [`habitation`](#habitation) | expected settlements and strongholds in a blank area |
| [`street`](#street) | who is around you on a city street |
| [`pockets`](#pockets) | what someone carries, by district wealth |
| [`building`](#building) | a building: class by district, storeys, use; --promote to a ledger |
| [`trial`](#trial) | an opposed court roll: days held, verdict, fine, sentence or debt servitude |
| [`blaze`](#blaze) | fire spreading over a building adjacency list |
| [`haggle`](#haggle) | a hidden vendor price floor; --stalls N shops a district |
| [`populate`](#populate) | lairs per hex with pre-play clashes; --migrate for a season |
| [`invest`](#invest) | build a road, bridge, canal, inn, farm or tourism in the realm |
| [`plague`](#plague) | plague spread between settlements; --mode fire or abandon |
| [`odds`](#odds) | yes/no fact oracle with GM-set odds |
| [`cuts`](#cuts) | split-party cut plan: tags, off-stage streaks, cliffhangers, knowledge rule |
| [`contest`](#contest) | indirect contest between two sides; the loser becomes a hook |
| [`war`](#war) | war plan lint: cause, goals, stop; --peace weekly sue-for-peace check |
| [`vp`](#vp) | victory points by duration; tally rolls into a named track (sf2e, ORC) |
| [`influence`](#influence) | influence NPC card; --rolls influence:s,discover:cf (sf2e, ORC) |
| [`research`](#research) | research library: caps, entry check, clock; --rolls Loc:s (sf2e, ORC) |
| [`infiltration`](#infiltration) | awareness track (--round s,f,cf) or heist --prep ledger (sf2e, ORC) |
| [`starship`](#starship) | cinematic starship scene card and scene XP (sf2e, ORC) |
| [`subsystem`](#subsystem) | spotlight: every PC has a listed skill; repeated checks |
| [`defeat`](#defeat) | a losing foe's response by motive and mercy reputation |
| [`foeprep`](#foeprep) | foe card: weaknesses with shields, strengths with uses, reasons |
| [`threats`](#threats) | two independent threat sources and a partial-failure outcome |
| [`worldhop`](#worldhop) | visited world rated against home: time, magic, technology, ecology, quirk |
| [`tactics`](#tactics) | 5e foe tactics card from scores, HP, AC, speeds, skills, flags |
| [`licence`](#licence) | notices for the bundled tables |

## encounter

XP total and threat band of a planned fight (pf2e, sf2e, 5e)

<details><summary>Usage and options</summary>

```text
usage: tt.py encounter [-h] [--system {pf2e,sf2e,5e}] [--party PARTY] [--level LEVEL] [--foe FOE]
                       [--card CARD] [--mission MISSION] [--clock CLOCK] [--healers HEALERS]
                       [--hazard HAZARD] [--hearts HEARTS] [--rounds ROUNDS] [--wave WAVE]
                       [--pool POOL] [--prep PREP] [--morale MORALE] [--smart] [--escape ESCAPE]
                       [--count-foe COUNT_FOE] [--throng THRONG] [--solo] [--tactics TACTICS]
                       [--fallback FALLBACK] [--terrain TERRAIN] [--spike SPIKE] [--pc-hp PC_HP]
                       [--boss-dpr BOSS_DPR] [--exit EXIT] [--protect PROTECT]
                       [--attackers ATTACKERS] [--waves] [--buff-source BUFF_SOURCE]
                       [--scale SCALE] [--trigger {bloodied}] [--hazard-type HAZARD_TYPE]
                       [--immune IMMUNE] [--retreat RETREAT] [--ally-at ALLY_AT]
                       [--ally-if ALLY_IF] [--cascade CASCADE]
                       [--context {wilds,road,city,dungeon}] [--phase PHASE] [--summons SUMMONS]
                       [--seed SEED] [--json]

options:
  -h, --help            show this help message and exit
  --system {pf2e,sf2e,5e}
  --party PARTY
  --level LEVEL
  --foe FOE             creature level (pf2e/sf2e) or CR (5e); repeat per foe
  --card CARD           encounters JSON: type, function, point per encounter (no XP math)
  --mission MISSION     what the party must do: kill, rescue, hold, escape, steal, ritual...
  --clock CLOCK         rounds before the mission fails
  --healers HEALERS     foes that heal or grant temp HP
  --hazard HAZARD       hazard level or CR; identical repeats count barely more than one
  --hearts HEARTS       foe HP, repeat per foe; counted in 10-HP heart blocks
  --rounds ROUNDS       with --hearts: rounds the fight should last
  --wave WAVE           reinforcements ROUND:COUNTxFOE[:removed_by]
  --pool POOL           total defenders the waves can draw from
  --prep PREP           a prep step the party finished; removes waves naming it
  --morale MORALE       when the foes retreat, e.g. half or 3
  --smart               the foes are intelligent
  --escape ESCAPE       the foes' way out
  --count-foe COUNT_FOE
                        DICExLEVEL: a dice-range count of one foe, e.g. 2d4x1
  --throng THRONG       COUNTxFOE: COUNT weak foes fought as one crowd of level or CR FOE
  --solo                one foe against the party; wants --tactics, --fallback, --terrain
  --tactics TACTICS
  --fallback FALLBACK
  --terrain TERRAIN
  --spike SPIKE         one foe's max burst damage in a turn; repeat per foe
  --pc-hp PC_HP         PC full HP, one number or a,b,c (the lowest counts), for --spike and
                        --boss-dpr
  --boss-dpr BOSS_DPR   the boss's damage a round if every attack hits
  --exit EXIT           the party's way out of a fight above the top band
  --protect PROTECT     OBJ:COUNT:HP objects the party must protect
  --attackers ATTACKERS
                        N:DMG for --protect: N attackers, fixed DMG each a round
  --waves               sum the fight and its --wave entries as one no-rest day
  --buff-source BUFF_SOURCE
                        an object granting every foe advantage; prints the band with and without
                        it
  --scale SCALE         SIZE:ADD,... foes of the first --foe added per party size, e.g.
                        3:0,6:1,8:2
  --trigger {bloodied}  each --wave enters on this, not on its round
  --hazard-type HAZARD_TYPE
                        a hazard's damage type, e.g. fire; checked against --immune
  --immune IMMUNE       a damage type the boss is immune to; repeat
  --retreat RETREAT     FOE:SHARE a foe leaves at this HP share; repeat
  --ally-at ALLY_AT     ROUND:NAME an ally joins at this round
  --ally-if ALLY_IF     the flag that earns --ally-at, e.g. rescued-smith
  --cascade CASCADE     cascade JSON {master: {context: [{roll, to}]}, categories: {name:
                        {terrain: [..]|'-'}}}
  --context {wilds,road,city,dungeon}
                        --cascade: master table and check interval
  --phase PHASE         terrain the field becomes on the boss's first action; ends at her death
  --summons SUMMONS     --phase: summons removed when the boss dies, a,b
  --seed SEED
  --json
```

</details>

## budget

XP to spend for a threat, with example foe mixes

<details><summary>Usage and options</summary>

```text
usage: tt.py budget [-h] --system {pf2e,sf2e,5e} [--party PARTY] --level LEVEL [--threat THREAT]
                    [--json]

options:
  -h, --help            show this help message and exit
  --system {pf2e,sf2e,5e}
  --party PARTY
  --level LEVEL
  --threat THREAT
  --json
```

</details>

## tracker

Initiative and HP tracker

<details><summary>Usage and options</summary>

```text
usage: tt.py tracker [-h] [--stack STACK] [--clear-flag CLEAR_FLAG] [--upkeep UPKEEP] [--failed]
                     [--owner OWNER] [--save-each] [--dc DC] [--potency {up,down}]
                     [--damage DAMAGE] [--shelf-life SHELF_LIFE] [--age AGE] [--unit {turn,round}]
                     [--fail] [--timer TIMER] [--file FILE] [--remove] [--public]
                     {init,add,hit,heal,next,late,cond,effect,clock,poison,curse,rest,countdown,show}
                     [args ...]

positional arguments:
  {init,add,hit,heal,next,late,cond,effect,clock,poison,curse,rest,countdown,show}
  args

options:
  -h, --help            show this help message and exit
  --stack STACK         curse: dose steps (default 3, or the number of step labels)
  --clear-flag CLEAR_FLAG
                        curse: the flag that clears it, e.g. blessed
  --upkeep UPKEEP       curse: a save every interval, e.g. 24h; a failure voids that rest
  --failed              rest: the upkeep save failed
  --owner OWNER         countdown: the combatant whose turn turns the die down
  --save-each           poison: a save every round, not only at a stage change
  --dc DC               poison: save DC shown with each save
  --potency {up,down}   poison: a stronger or weaker dose, DC +/-2 and one die step
  --damage DAMAGE       poison: damage dice per stage (NdX); potency steps the die
  --shelf-life SHELF_LIFE
                        poison: days a dose keeps
  --age AGE             poison: days since the dose was made
  --unit {turn,round}   clock: ticks on each next or at the round wrap
  --fail                clock tick: a failure ticks one extra
  --timer TIMER         init: seconds per player turn; 'late' delays whoever runs out
  --file FILE
  --remove
  --public              players' board: damage taken, no HP
```

</details>

## sheet

Character JSON to markdown sheet

<details><summary>Usage and options</summary>

```text
usage: tt.py sheet [-h] [--out OUT] character

positional arguments:
  character

options:
  -h, --help  show this help message and exit
  --out OUT
```

</details>

## check

Check a character JSON

<details><summary>Usage and options</summary>

```text
usage: tt.py check [-h] [--lint] [--uncertain] [--dc DC] [--bonus BONUS] [--seed SEED] [--haste]
                   [--caution] [--time TIME] [--open-choices]
                   [character]

positional arguments:
  character

options:
  -h, --help      show this help message and exit
  --lint          the file is check cards: 2+ stacked mods warn, fail tag needed
  --uncertain     hidden GM roll: full, partial or false result
  --dc DC
  --bonus BONUS
  --seed SEED
  --haste         half the time, DC +4 (ours): odds against normal
  --caution       double the time, DC -4 (ours): odds against normal
  --time TIME     --haste/--caution: normal minutes
  --open-choices  warn on fields left 'decide later' or TBD
```

</details>

## prep

Check a session prep card

<details><summary>Usage and options</summary>

```text
usage: tt.py prep [-h] [--leads LEADS] [--hours HOURS] [--learning] [--first] [--weak WEAK]
                  [--strong STRONG] [--review] [--short] [--party PARTY] [--secret] [--rotation]
                  [--purpose] [--end END] [--climax-min CLIMAX_MIN] [--cues [CUES]]
                  [--players PLAYERS] [--finale] [--pcs PCS]
                  card

positional arguments:
  card

options:
  -h, --help            show this help message and exit
  --leads LEADS
  --hours HOURS         session length; warns on more fights than fit (1 an hour, a 4e-grid
                        number)
  --learning            new players: 0.75 fights an hour
  --first               first session: needs ## Prologue, ## Intros and bond: lines
  --weak WEAK           fields you tend to skip
                        (description,dialog,weather,time,tactics,rules,names)
  --strong STRONG       fields you overwrite; warns past 40 words
  --review              proofreader, director and playtester passes over ## Scenes
  --short               with --review: print the drop order
  --party PARTY         with --review: a character JSON to check for bypass powers
  --secret              card is JSON {pcs [{ac, fort, ref, will, perception, search}], traps}
  --rotation            warn on two fights of one type: in a row and more than 4
  --purpose             every fight needs purpose: (show-villain, warning, ...)
  --end END             HH:MM the session ends; prints when the climax must start
  --climax-min CLIMAX_MIN
                        minutes the final scene needs
  --cues [CUES]         leads with a cue: line needed (default 3)
  --players PLAYERS     players JSON [{name, wants, engagement}]; scenes carry serves: and lead:
  --finale              ## Finale beats: every conflict: tag paid, a duel per PC
  --pcs PCS             --finale: PC names a,b (else ## PCs)
```

</details>

## combat-log

Turn times of a real fight from a CSV log

<details><summary>Usage and options</summary>

```text
usage: tt.py combat-log [-h] [--budget BUDGET] [--gm GM] log

positional arguments:
  log

options:
  -h, --help       show this help message and exit
  --budget BUDGET
  --gm GM
```

</details>

## threads

Open and paid story promises

<details><summary>Usage and options</summary>

```text
usage: tt.py threads [-h] [--finale] [--session SESSION] [--stale STALE] [--spotlight] [--pcs PCS]
                     card

positional arguments:
  card

options:
  -h, --help         show this help message and exit
  --finale
  --session SESSION  the current session number (default: the latest opened)
  --stale STALE      flag open threads older than this many sessions
  --spotlight        every PC owns a thread, none over 40%, conflicts name a foe
  --pcs PCS          --spotlight: PC names a,b (else ## PCs)
```

</details>

## session-log

Print a session log template that feeds the next prep card

<details><summary>Usage and options</summary>

```text
usage: tt.py session-log [-h] [--session SESSION] [--roster ROSTER] [--sheet] [--width WIDTH]

options:
  -h, --help         show this help message and exit
  --session SESSION
  --roster ROSTER    numbered characters, Name:bonus,Name:bonus
  --sheet            marching grid, lights, foes, treasure, unusual events
  --width WIDTH      --sheet: corridor width
```

</details>

## npcs

Check three-line NPC cards

<details><summary>Usage and options</summary>

```text
usage: tt.py npcs [-h] [--whereabouts {morning,day,evening,night}] [--cast] [--roll ROLL]
                  [--seed SEED] [--but] [--agenda] [--recurring] [--pcs PCS] [--roles]
                  [card]

positional arguments:
  card

options:
  -h, --help            show this help message and exit
  --whereabouts {morning,day,evening,night}
                        where a key NPC is at this time of day
  --cast                dungeon cast roles (--roll N mixes); with a card {cast} lint it
  --roll ROLL
  --seed SEED
  --but                 warn on NPCs with no contradiction
  --agenda              warn on NPCs without 2+ goals: and a tell:
  --recurring           recurring NPCs: reacts, danger, questions, survival, unique names
  --pcs PCS             --recurring: a,b PC names each recurring NPC reacts: to
  --roles               role: patron|ally|...|wild card with activates:, hinderer tell
```

</details>

## world

Check a setting card's traits

<details><summary>Usage and options</summary>

```text
usage: tt.py world [-h] [--magic] card

positional arguments:
  card

options:
  -h, --help  show this help message and exit
  --magic     ## Magic: abundance, cost, finite and controller, 1-3 levers
```

</details>

## fiveroom

Check an adventure plan against the five-role arc

<details><summary>Usage and options</summary>

```text
usage: tt.py fiveroom [-h] plan

positional arguments:
  plan

options:
  -h, --help  show this help message and exit
```

</details>

## table

Check a random encounter table CSV

<details><summary>Usage and options</summary>

```text
usage: tt.py table [-h] [--max-fight MAX_FIGHT] [--die DIE] [--seed SEED] [--count COUNT]
                   [--dice DICE] [--filter FILTER] [--band] [--columns]
                   table [tables ...]

positional arguments:
  table                 CSV, or 'combine' then 2 to 4 CSVs
  tables

options:
  -h, --help            show this help message and exit
  --max-fight MAX_FIGHT
  --die DIE             faces of the die the table is rolled on
  --seed SEED
  --count COUNT
  --dice DICE           table check: the dice rolled on it, e.g. 2d10 or d100
  --filter FILTER       combine: keep rows where column key=value (blank or any always match)
  --band                CSV power,severity: mishaps must not get milder as power rises
  --columns             roll: each column on its own roll
```

</details>

## mystery

Check a mystery's clues and suspects

<details><summary>Usage and options</summary>

```text
usage: tt.py mystery [-h] [--every-suspect] [--payload] file

positional arguments:
  file

options:
  -h, --help       show this help message and exit
  --every-suspect  each suspect needs could_have and a clue pointing at them
  --payload        clue payload tags and difficulty; backstory facts need a clue; fake clues need
                   planted_by and why
```

</details>

## safety

Check a table safety plan

<details><summary>Usage and options</summary>

```text
usage: tt.py safety [-h] [--party PARTY] file

positional arguments:
  file

options:
  -h, --help     show this help message and exit
  --party PARTY  party.json; every PC's player must confirm
```

</details>

## item

Check magic items pair each boon with a drawback

<details><summary>Usage and options</summary>

```text
usage: tt.py item [-h] [--look] [--seed SEED] [items]

positional arguments:
  items

options:
  -h, --help   show this help message and exit
  --look       roll an unknown item's look, limit and use hint
  --seed SEED
```

</details>

## villain

Check villain cards

<details><summary>Usage and options</summary>

```text
usage: tt.py villain [-h] [--escapes] [--clues CLUES] [--scheme] [--org] [--interview] [--proxies]
                     [--key]
                     card

positional arguments:
  card

options:
  -h, --help     show this help message and exit
  --escapes      warn when an escape method repeats
  --clues CLUES  clues JSON [{points_to, reveals}]: counts clues pointing at each villain
  --scheme       motive, side_goal, 3+ step: with interrupt:, if_wins:, 2+ stop:
  --org          organisation cards: delivers, resources, structure, edge, change, conformity, 3+
                 audience
  --interview    occupation, success, if_fails, obstacle, trust, leisure, home, twist, excess
  --proxies      proxy: or remote:, target:, diversion:, edge:
  --key          key: the tool that beats the weakness, kept: outside the lair
```

</details>

## twist

Check a set of planned twists

<details><summary>Usage and options</summary>

```text
usage: tt.py twist [-h] [--briefing] [--seed SEED] [--prophecy] [twists]

positional arguments:
  twists

options:
  -h, --help   show this help message and exit
  --briefing   the mission briefing is wrong
  --seed SEED
  --prophecy   the file is prophecies: if/when, goal, symbols
```

</details>

## campaign

Check a campaign plan

<details><summary>Usage and options</summary>

```text
usage: tt.py campaign [-h] [--signs SIGNS] [--pacing] [--epic] plan

positional arguments:
  plan

options:
  -h, --help     show this help message and exit
  --signs SIGNS  foreshadowing signs wanted per climax
  --pacing       sessions: advances, a stake raise, side share, hooks, warnings
  --epic         epic PCs: borrowed identity, observer or controller jobs, goals, judge
```

</details>

## hooks

Check a city hook deck

<details><summary>Usage and options</summary>

```text
usage: tt.py hooks [-h] [--from-loot FROM_LOOT] [--min-value MIN_VALUE] [--seed SEED] [deck]

positional arguments:
  deck

options:
  -h, --help            show this help message and exit
  --from-loot FROM_LOOT
                        hoard JSON: provenance prompts per notable item
  --min-value MIN_VALUE
                        --from-loot: items worth this much are notable
  --seed SEED
```

</details>

## tavern

Check a tavern or inn card

<details><summary>Usage and options</summary>

```text
usage: tt.py tavern [-h] card

positional arguments:
  card

options:
  -h, --help  show this help message and exit
```

</details>

## venues

Taverns, restaurants and inns for a population

<details><summary>Usage and options</summary>

```text
usage: tt.py venues [-h] [--population POPULATION] [--den] [--cap CAP] [--seed SEED]
                    [--taverns TAVERNS] [--restaurants RESTAURANTS] [--inns INNS]
                    [--anomaly ANOMALY]

options:
  -h, --help            show this help message and exit
  --population POPULATION
  --den                 a gambling den night: crowd, payout cap, games, floor
  --cap CAP             --den: most the house pays out a night
  --seed SEED
  --taverns TAVERNS
  --restaurants RESTAURANTS
  --inns INNS
  --anomaly ANOMALY     the story reason for an odd count
```

</details>

## party

Check PC ties, plot ties and plan B for reveals

<details><summary>Usage and options</summary>

```text
usage: tt.py party [-h] [--roles ROLES] [--check-stakes] file

positional arguments:
  file

options:
  -h, --help      show this help message and exit
  --roles ROLES   comma list of roles the party needs (else the file's roles)
  --check-stakes  each PC: goal, stake, blocker and 2+ threads
```

</details>

## strength

Average party level and party strength against the target

<details><summary>Usage and options</summary>

```text
usage: tt.py strength [-h] --target-level TARGET_LEVEL [--target-size TARGET_SIZE]
                      levels [levels ...]

positional arguments:
  levels

options:
  -h, --help            show this help message and exit
  --target-level TARGET_LEVEL
  --target-size TARGET_SIZE
```

</details>

## loot

Split gold and award permanent items

<details><summary>Usage and options</summary>

```text
usage: tt.py loot [-h] [--seed SEED] [--compose COMPOSE] [--magic-first MAGIC_FIRST]
                  [--tolerance TOLERANCE] [--lint] [--fit {lair}]
                  [file]

positional arguments:
  file

options:
  -h, --help            show this help message and exit
  --seed SEED
  --compose COMPOSE     split a GP hoard budget into value-tier bundles
  --magic-first MAGIC_FIRST
                        --compose: magic item prices a,b priced first, coin fills the rest
  --tolerance TOLERANCE
                        --compose: percent band (10, or 20 with magic)
  --lint                hoard FILE: read_aloud, GM value, identify clue, order
  --fit {lair}          hoard FILE: a state or placement per item
```

</details>

## reaction

Roll an improvised NPC's first reaction

<details><summary>Usage and options</summary>

```text
usage: tt.py reaction [-h] [--mod MOD] [--approach {friendly,neutral,hostile}]
                      [--rank-gap RANK_GAP] [--asked ASKED]
                      [--best-case {hostile,wary,neutral,open,helpful}]
                      [--worst-case {hostile,wary,neutral,open,helpful}] [--roll ROLL]
                      [--seed SEED]

options:
  -h, --help            show this help message and exit
  --mod MOD
  --approach {friendly,neutral,hostile}
  --rank-gap RANK_GAP   PC rank minus NPC rank
  --asked ASKED         times the party already asked this NPC for this
  --best-case {hostile,wary,neutral,open,helpful}
                        this NPC never reacts better than this
  --worst-case {hostile,wary,neutral,open,helpful}
                        this NPC never reacts worse than this
  --roll ROLL
  --seed SEED
```

</details>

## heat

Faction standing and heat ledger

<details><summary>Usage and options</summary>

```text
usage: tt.py heat [-h] [--told-by TOLD_BY] [--law-threshold LAW_THRESHOLD] [--file FILE]
                  [--witnesses WITNESSES] [--by BY] [--why WHY]
                  {show,crime,standing,cool,told} [faction]

positional arguments:
  {show,crime,standing,cool,told}
  faction

options:
  -h, --help            show this help message and exit
  --told-by TOLD_BY     who told the law (with crime or told)
  --law-threshold LAW_THRESHOLD
                        warn when heat reaches this and the law was never told (0 off)
  --file FILE
  --witnesses WITNESSES
  --by BY
  --why WHY
```

</details>

## premise

Check an adventure premise card

<details><summary>Usage and options</summary>

```text
usage: tt.py premise [-h] [--clash CLASH] [--seed SEED] [card]

positional arguments:
  card

options:
  -h, --help     show this help message and exit
  --clash CLASH  roll 2 or 3 world hooks from different themes
  --seed SEED
```

</details>

## approach

Worldbuilding build order for a starting point

<details><summary>Usage and options</summary>

```text
usage: tt.py approach [-h] --start {character,history,site,situation,society,world}

options:
  -h, --help            show this help message and exit
  --start {character,history,site,situation,society,world}
```

</details>

## pantheon

Seeded pantheon: relation, theme, involvement, deities, creation prompt

<details><summary>Usage and options</summary>

```text
usage: tt.py pantheon [-h] [--seed SEED] [--deities DEITIES]

options:
  -h, --help         show this help message and exit
  --seed SEED
  --deities DEITIES
```

</details>

## survey

Seeded hex survey: GM truth and a player report that may be wrong

<details><summary>Usage and options</summary>

```text
usage: tt.py survey [-h] --hex HEX [--care {careful,fast,normal}] [--repeat REPEAT] [--seed SEED]

options:
  -h, --help            show this help message and exit
  --hex HEX
  --care {careful,fast,normal}
  --repeat REPEAT       surveys of the hex so far; repeats cut the error
  --seed SEED
```

</details>

## colony

Monthly colony turn by sectors, or the unrest ladder

<details><summary>Usage and options</summary>

```text
usage: tt.py colony [-h] [--turn TURN] [--unrest [UNREST]] [--seed SEED]

options:
  -h, --help         show this help message and exit
  --turn TURN        colony JSON
  --unrest [UNREST]
  --seed SEED
```

</details>

## uplift

Field teams at separate sites plus a base team

<details><summary>Usage and options</summary>

```text
usage: tt.py uplift [-h] --teams TEAMS [--tour] [--seed SEED]

options:
  -h, --help     show this help message and exit
  --teams TEAMS
  --tour
  --seed SEED
```

</details>

## deckcrawl

GM-less crawl from location, occupant and treasure decks

<details><summary>Usage and options</summary>

```text
usage: tt.py deckcrawl [-h] [--seed SEED] [--rooms ROOMS] [--stack STACK]

options:
  -h, --help     show this help message and exit
  --seed SEED
  --rooms ROOMS
  --stack STACK  plan JSON {location, occupant, treasure}: pre-ordered decks
```

</details>

## wander

Random-encounter clock and resolution steps

<details><summary>Usage and options</summary>

```text
usage: tt.py wander [-h] [--every EVERY] [--chance CHANCE] [--hours HOURS] [--budget BUDGET]
                    [--feet FEET] [--surprise SURPRISE] [--placed PLACED]
                    [--from-rooms FROM_ROOMS] [--split SPLIT] [--night-chance NIGHT_CHANCE]
                    [--night-hours NIGHT_HOURS] [--bump BUMP] [--table TABLE]
                    [--risk {low,medium,high,extreme}] [--per-hex]
                    [--status {civilized,border,wild}] [--hexes HEXES] [--city-miles CITY_MILES]
                    [--town-miles TOWN_MILES] [--mixed MIXED] [--build dX+dY] [--run]
                    [--seed SEED]

options:
  -h, --help            show this help message and exit
  --every EVERY         minutes between checks
  --chance CHANCE       1 in N per check
  --hours HOURS
  --budget BUDGET
  --feet FEET           distance is 2d6 times this
  --surprise SURPRISE   each side is surprised on 1 in N
  --placed PLACED       area with a placed population
  --from-rooms FROM_ROOMS
                        rooms JSON: foes with patrol: true become the table, out of their rooms
  --split SPLIT         N/N/N/N faces of one die: nothing, encounter, event, discovery
  --night-chance NIGHT_CHANCE
                        1 in N per check during the night hours
  --night-hours NIGHT_HOURS
                        the last H hours of --hours are night
  --bump BUMP           after an encounter the next check's N drops by this (noise)
  --table TABLE         table JSON [{name, combat, weight}]: warn on a non-combat share under 30%
  --risk {low,medium,high,extreme}
                        distance from authority: adds to each group's count
  --per-hex             one check per hex entered, odds by --status
  --status {civilized,border,wild}
  --hexes HEXES
  --city-miles CITY_MILES
  --town-miles TOWN_MILES
  --mixed MIXED         --per-hex: terrains in a mixed hex, a,b
  --build dX+dY         bell table from two different dice summed
  --run
  --seed SEED
```

</details>

## battle

A mass battle as three representative fights

<details><summary>Usage and options</summary>

```text
usage: tt.py battle [-h] [--results RESULTS] [--resolve] [--strength] [--rounds ROUNDS]
                    [--seed SEED] [--caster] [--absorb ABSORB]
                    plan

positional arguments:
  plan

options:
  -h, --help         show this help message and exit
  --results RESULTS  outcome of each fight in order: won,lost,drawn
  --resolve          plan is two sides of units: resolve without a map
  --strength         plan is two sides of units: compare army strength
  --rounds ROUNDS
  --seed SEED
  --caster           plan has caster {area_spells, per_spell}: is the enemy big enough
  --absorb ABSORB    --caster: times the area output the enemy should hold
```

</details>

## review

Merge highlights and weak points from session logs per player

<details><summary>Usage and options</summary>

```text
usage: tt.py review [-h] logs [logs ...]

positional arguments:
  logs

options:
  -h, --help  show this help message and exit
```

</details>

## houserules

Check a house rules list

<details><summary>Usage and options</summary>

```text
usage: tt.py houserules [-h] file

positional arguments:
  file

options:
  -h, --help  show this help message and exit
```

</details>

## challenge

Check a skill challenge or long task card

<details><summary>Usage and options</summary>

```text
usage: tt.py challenge [-h] card

positional arguments:
  card

options:
  -h, --help  show this help message and exit
```

</details>

## travel

Days and fatigue for an overland trip

<details><summary>Usage and options</summary>

```text
usage: tt.py travel [-h] [--miles MILES] [--watches WATCHES] [--day-odds DAY_ODDS]
                    [--watch-odds WATCH_ODDS] [--no-fire] [--no-fire-odds NO_FIRE_ODDS]
                    [--weather-every WEATHER_EVERY] [--pace PACE] [--terrain TERRAIN]
                    [--hours HOURS] [--known] [--navigate NAVIGATE] [--track-age TRACK_AGE]
                    [--rain] [--group GROUP] [--seed SEED] [--oddity ODDITY]
                    [--navigators NAVIGATORS] [--light {day,moon,dark}]
                    [--obscure {fog,snow,blizzard,dust}] [--push] [--road-segment [FILE]]
                    [--segment-odds SEGMENT_ODDS] [--carry] [--hex-miles HEX_MILES]
                    [--transition FROM-TO] [--left LEFT]

options:
  -h, --help            show this help message and exit
  --miles MILES
  --watches WATCHES     night watches: day roll, per-watch checks, chance of a night event
  --day-odds DAY_ODDS
  --watch-odds WATCH_ODDS
  --no-fire             a cold camp
  --no-fire-odds NO_FIRE_ODDS
                        added per watch with no fire
  --weather-every WEATHER_EVERY
                        hours between weather checks
  --pace PACE           miles per day on open road
  --terrain TERRAIN     road, plains, forest, hills, swamp, mountain, desert
  --hours HOURS         hours marched per day
  --known               the route is known (a guide or a map)
  --navigate NAVIGATE   navigator's bonus; rolls a getting-lost check per day
  --track-age TRACK_AGE
                        days old the trail is; prints the tracking target
  --rain
  --group GROUP         size of the tracked group
  --seed SEED
  --oddity ODDITY       JSON of colour events; draws one per journey, no repeats unless tagged
                        repeat
  --navigators NAVIGATORS
                        --navigate: secret roll per navigator; veer, reverse, disagree
  --light {day,moon,dark}
                        day, moon or dark: speed fraction applied last
  --obscure {fog,snow,blizzard,dust}
                        fog, snow, blizzard or dust: speed fraction
  --push                --light/--obscure: push to double the fraction, obstacle checks
  --road-segment [FILE]
                        per watch: none, mundane or dangerous, then the band's table (FILE:
                        segments [{name, mundane, dangerous}])
  --segment-odds SEGMENT_ODDS
                        --road-segment: d20 floors for mundane/dangerous (ours)
  --carry               day by day hexes, part-hexes carried over
  --hex-miles HEX_MILES
                        --carry: miles across a hex
  --transition FROM-TO  rest-of-day miles when the terrain changes
  --left LEFT           --transition: miles left today on the old terrain
```

</details>

## journey

Roll journey leads from your tables, or --check a lead slate

<details><summary>Usage and options</summary>

```text
usage: tt.py journey [-h] [--kind {simple,complex}] [--leads LEADS] [--seed SEED] [--check] file

positional arguments:
  file

options:
  -h, --help            show this help message and exit
  --kind {simple,complex}
  --leads LEADS
  --seed SEED
  --check               file is a lead slate to check
```

</details>

## trade

Price of a regional haul over road hexes

<details><summary>Usage and options</summary>

```text
usage: tt.py trade [-h] [--price PRICE] [--hexes HEXES] [--week WEEK] [--upkeep UPKEEP]
                   [--step STEP] [--band BAND] [--weights WEIGHTS] [--capacity CAPACITY]
                   [--sold SOLD] [--regional] [--route ROUTE] [--mods MODS] [--seed SEED]

options:
  -h, --help           show this help message and exit
  --price PRICE
  --hexes HEXES
  --week WEEK          weeks to hold the goods: a 2d6 market swing each week (ours)
  --upkeep UPKEEP      --week: storage and living cost a week
  --step STEP
  --band BAND
  --weights WEIGHTS
  --capacity CAPACITY
  --sold SOLD
  --regional           goods found only in the source region
  --route ROUTE        months of shipments: a loss check each month
  --mods MODS          --route: road,war,escort,privateers,fort,stops
  --seed SEED
```

</details>

## cadence

Do your prep phases fit between sessions (20{'option\_strings': \[\], 'dest': 'cadence', 'nargs': None, 'const': None, 'default': None, 'type': None, 'choices': None, 'required': False, 'help': 'do your prep phases fit between sessions (20% slack)', 'metavar': 'cadence', 'deprecated': False, 'prog': 'tt.py'}lack)

<details><summary>Usage and options</summary>

```text
usage: tt.py cadence [-h] --every-days EVERY_DAYS --hours HOURS --phase PHASE [PHASE ...]

options:
  -h, --help            show this help message and exit
  --every-days EVERY_DAYS
  --hours HOURS
  --phase PHASE [PHASE ...]
                        name=hours, e.g. brainstorm=1 select=0.5
```

</details>

## rival

Check a rival party: members, principles, tactics, timeline

<details><summary>Usage and options</summary>

```text
usage: tt.py rival [-h] [--day DAY] file

positional arguments:
  file

options:
  -h, --help  show this help message and exit
  --day DAY   print events and site states up to this day
```

</details>

## cascade

Check a disaster opening: rows of events, fates, patrons

<details><summary>Usage and options</summary>

```text
usage: tt.py cascade [-h] file

positional arguments:
  file

options:
  -h, --help  show this help message and exit
```

</details>

## talk

Check petitions: leverage, fallbacks, bottom line

<details><summary>Usage and options</summary>

```text
usage: tt.py talk [-h] [--list] [--address] [--rapport] [--acts ACTS] [file]

positional arguments:
  file

options:
  -h, --help   show this help message and exit
  --list       print the leverage kinds
  --address    forms of address by rank; too low or too high costs
  --rapport    four-step rapport ladder; maps to negotiate --start
  --acts ACTS  --rapport: acts done in order (coin,favour,promise,secret,risk,cost,stand)
```

</details>

## islands

Check floating prep islands, or move one

<details><summary>Usage and options</summary>

```text
usage: tt.py islands [-h] [--to TO] args [args ...]

positional arguments:
  args        FILE, or move FILE NAME

options:
  -h, --help  show this help message and exit
  --to TO
```

</details>

## handouts

Check handouts: purpose, in-world sender, a recap after a gap

<details><summary>Usage and options</summary>

```text
usage: tt.py handouts [-h] file

positional arguments:
  file

options:
  -h, --help  show this help message and exit
```

</details>

## calendar

World-day ledger for split groups

<details><summary>Usage and options</summary>

```text
usage: tt.py calendar [-h] [--drift DRIFT] [--holidays] [--reckonings] [--months MONTHS]
                      [--seed SEED]
                      [file]

positional arguments:
  file

options:
  -h, --help       show this help message and exit
  --drift DRIFT    warn when groups are this many days apart
  --holidays       roll holidays by kind, about one every two months
  --reckonings     older calendar reckonings with offsets; a dated clue
  --months MONTHS
  --seed SEED
```

</details>

## hirelings

Hireling loyalty and loyalty checks

<details><summary>Usage and options</summary>

```text
usage: tt.py hirelings [-h] [--roll ROLL] [--event EVENT] [--seed SEED] [--die DIE] file

positional arguments:
  file

options:
  -h, --help     show this help message and exit
  --roll ROLL    hireling to check
  --event EVENT
  --seed SEED
  --die DIE      use this d100 result
```

</details>

## district

Check city district prep cards

<details><summary>Usage and options</summary>

```text
usage: tt.py district [-h] [--visit {shopping,mission,exploration}] file

positional arguments:
  file

options:
  -h, --help            show this help message and exit
  --visit {shopping,mission,exploration}
                        prep depth for this kind of visit plus a first-visit capsule check
```

</details>

## chase

City pursuit tracker

<details><summary>Usage and options</summary>

```text
usage: tt.py chase [-h] [--lead LEAD] [--escape ESCAPE] [--rounds ROUNDS] [--table TABLE]
                   [--grid GRID] [--legs LEGS] [--start START] [--party PARTY] [--bonus BONUS]
                   [--stations STATIONS] [--pursuer PURSUER] [--quarry QUARRY]
                   [--collapse COLLAPSE] [--speed SPEED] [--edge-speed EDGE_SPEED] [--accel ACCEL]
                   [--head-start HEAD_START] [--tally TALLY] [--seed SEED]

options:
  -h, --help            show this help message and exit
  --lead LEAD
  --escape ESCAPE
  --rounds ROUNDS
  --table TABLE         file of 'complication;shift' lines
  --grid GRID           progress-track mode: a track this long; each side moves 1-3 a round
  --legs LEGS           JSON legs [{name, rounds, approaches [{skill, dc, fail}], complications}]
  --start START         --legs: the leg where the alarm went off
  --party PARTY
  --bonus BONUS         --legs: each PC's skill bonus
  --stations STATIONS   pursuit mode: hourly opposed track rolls for N stations
  --pursuer PURSUER     --stations: the pursuers' track bonus
  --quarry QUARRY       --stations: the quarry's track bonus
  --collapse COLLAPSE   collapse mode: feet to safety ahead of a shrinking zone
  --speed SPEED         --collapse: party feet a round
  --edge-speed EDGE_SPEED
                        --collapse: edge feet a round
  --accel ACCEL         --collapse: edge speeds up this much each round
  --head-start HEAD_START
                        --collapse: feet between party and edge at the start
  --tally TALLY         tally mode: PC:sfs,... one s or f per fixed round; net +-2 bands
  --seed SEED
```

</details>

## attendance

Who came and what to do with absent PCs

<details><summary>Usage and options</summary>

```text
usage: tt.py attendance [-h] [--present PRESENT] [--leaves] [--combat]
                        [--dynamic {collective,competitive,individualist}] [--roles]
                        [--session SESSION]
                        roster

positional arguments:
  roster

options:
  -h, --help            show this help message and exit
  --present PRESENT
  --leaves              a player leaves mid-session: ranked options
  --combat              --leaves: it happens during a fight
  --dynamic {collective,competitive,individualist}
  --roles               rules marshal plus table jobs, rotating by --session
  --session SESSION
```

</details>

## trap

Check traps: trigger, detection, disable, effect, severity

<details><summary>Usage and options</summary>

```text
usage: tt.py trap [-h] [--full] [--reset] [--complex] [--rooms ROOMS] file

positional arguments:
  file

options:
  -h, --help     show this help message and exit
  --full         also want avoid, reset and alarm
  --reset        a trap with guards: PUZZLE needs reset and retry
  --complex      round clock per trap (complex {per_round, harm_at, ...})
  --rooms ROOMS  rooms in the site: warn when traps pass about 1 in 4
```

</details>

## downtime

Check downtime activities: time, cost or sink, outcomes

<details><summary>Usage and options</summary>

```text
usage: tt.py downtime [-h] [--preset {networking}] [file]

positional arguments:
  file

options:
  -h, --help            show this help message and exit
  --preset {networking}
```

</details>

## oneshot

Check a one-shot card: bond, plot, finish, pregens

<details><summary>Usage and options</summary>

```text
usage: tt.py oneshot [-h] [--newbies] card

positional arguments:
  card

options:
  -h, --help  show this help message and exit
  --newbies   first-session card: each scenario teaches, forgives and debriefs
```

</details>

## fightcard

Check a fight card: tiers that change tactics, escape hatches

<details><summary>Usage and options</summary>

```text
usage: tt.py fightcard [-h] [--template] file

positional arguments:
  file

options:
  -h, --help  show this help message and exit
  --template  focus, entry side, start spots, supports that counter
```

</details>

## sandbox

Check a hex sandbox kit (sandbox.json): keys, homes, rumors, clash, factions

<details><summary>Usage and options</summary>

```text
usage: tt.py sandbox [-h] [--party PARTY] file

positional arguments:
  file

options:
  -h, --help     show this help message and exit
  --party PARTY
```

</details>

## tpk

What to do after a total party kill, by cause

<details><summary>Usage and options</summary>

```text
usage: tt.py tpk [-h] [--cause CAUSE] [--reason {dramatic,reckless,complacent}] [--keep-pcs]
                 [--capture ROOM] [--taken TAKEN] [--reprieve] [--seed SEED]

options:
  -h, --help            show this help message and exit
  --cause CAUSE         gm-error, bad-luck or player-error
  --reason {dramatic,reckless,complacent}
                        one PC died: is the death earned?
  --keep-pcs            the players want their characters back
  --capture ROOM        the party is captured, not killed: where they wake
  --taken TAKEN         with --capture: an item the captors took; repeat
  --reprieve            a cheat-death return paired with its price
  --seed SEED
```

</details>

## alert

Dungeon alert track

<details><summary>Usage and options</summary>

```text
usage: tt.py alert [-h] [--quiet QUIET] [--check CHECK] [--arrive ARRIVE] [--round ROUND]
                   [--since-alarm SINCE_ALARM] [--schedule SCHEDULE] [--system {pf2e,sf2e,5e}]
                   [--level LEVEL] [--pool POOL] [--every EVERY] [--size SIZE] [--tiers TIERS]
                   [--why WHY] [--by BY] [--merge MERGE] [--file FILE]
                   {init,raise,lower,show,noise,waves}

positional arguments:
  {init,raise,lower,show,noise,waves}

options:
  -h, --help            show this help message and exit
  --quiet QUIET         noise: rounds of fighting nobody hears
  --check CHECK         noise: round a checker sets off
  --arrive ARRIVE
  --round ROUND         noise: the round now
  --since-alarm SINCE_ALARM
                        waves: rounds since the alarm
  --schedule SCHEDULE   waves: 'ROUND:what,...'; COUNTxFOE entries count XP with --system and
                        --level
  --system {pf2e,sf2e,5e}
  --level LEVEL
  --pool POOL           waves: total reinforcements; stops when spent
  --every EVERY         waves --pool: rounds between arrivals
  --size SIZE           waves --pool: arrivals each time
  --tiers TIERS
  --why WHY
  --by BY
  --merge MERGE         init: TIER:group+group that join forces at that tier
  --file FILE
```

</details>

## backlog

Check a campaign hook backlog

<details><summary>Usage and options</summary>

```text
usage: tt.py backlog [-h] [--min MIN] [--max MAX] [--retell RETELL] [--levelup] file

positional arguments:
  file

options:
  -h, --help       show this help message and exit
  --min MIN
  --max MAX
  --retell RETELL  warn when a live hook was heard more times than this
  --levelup        print a what-changed prompt per open hook
```

</details>

## negotiate

Multi-step negotiation, one attitude step per exchange at most

<details><summary>Usage and options</summary>

```text
usage: tt.py negotiate [-h] [--start START] [--goal {hostile,wary,neutral,open,helpful}]
                       [--exchange EXCHANGE] [--rolls [ROLLS ...]] [--bribe BRIBE]
                       [--wealth WEALTH] [--honest] [--ask] [--danger DANGER]
                       [--exposure EXPOSURE] [--urgency URGENCY] [--rival RIVAL] [--seed SEED]

options:
  -h, --help            show this help message and exit
  --start START
  --goal {hostile,wary,neutral,open,helpful}
  --exchange EXCHANGE   modifier for one exchange; repeat per exchange
  --rolls [ROLLS ...]   use these 2d6 results in order
  --bribe BRIBE         offer this much; banded by --wealth (ours)
  --wealth WEALTH       --bribe: the NPC's usual monthly take
  --honest              --bribe: any bribe offends
  --ask                 the price they want: --danger, --exposure, --urgency, --rival
  --danger DANGER
  --exposure EXPOSURE
  --urgency URGENCY
  --rival RIVAL         a rival's bid
  --seed SEED
```

</details>

## spell

Spell cost, or check homebrew spells

<details><summary>Usage and options</summary>

```text
usage: tt.py spell [-h] [--draws DRAWS] [--seed SEED] [--tier TIER] [--power POWER] [--mastered]
                   {cost,check,forge} [file]

positional arguments:
  {cost,check,forge}
  file

options:
  -h, --help          show this help message and exit
  --draws DRAWS       forge: prompts to draw (each past the first adds risk)
  --seed SEED
  --tier TIER
  --power POWER
  --mastered
```

</details>

## rewards

Check a reward ladder: cadence lengthens, 3+ triggers, gates

<details><summary>Usage and options</summary>

```text
usage: tt.py rewards [-h] file

positional arguments:
  file

options:
  -h, --help  show this help message and exit
```

</details>

## vendors

Vendor tiers and reach against item prices

<details><summary>Usage and options</summary>

```text
usage: tt.py vendors [-h] [--wage WAGE] vendors prices

positional arguments:
  vendors
  prices

options:
  -h, --help   show this help message and exit
  --wage WAGE
```

</details>

## mob

A mob as one stat block: big hits drop members

<details><summary>Usage and options</summary>

```text
usage: tt.py mob [-h] --count COUNT --hp-each HP_EACH [hits ...]

positional arguments:
  hits

options:
  -h, --help         show this help message and exit
  --count COUNT
  --hp-each HP_EACH
```

</details>

## hack

Hacking difficulty from system and modifiers

<details><summary>Usage and options</summary>

```text
usage: tt.py hack [-h] --system {own,simple,secure} [--mods [MODS ...]]

options:
  -h, --help            show this help message and exit
  --system {own,simple,secure}
  --mods [MODS ...]
```

</details>

## riot

A riot as component mobs: calm-down, counter-demo, damage

<details><summary>Usage and options</summary>

```text
usage: tt.py riot [-h] [--mobs MOBS] [--citywide] [--boiling] [--roll ROLL] [--seed SEED]

options:
  -h, --help   show this help message and exit
  --mobs MOBS
  --citywide
  --boiling    already rioting: calming is hard
  --roll ROLL  calm-down check result
  --seed SEED
```

</details>

## spree

A crime spree: root cause, fix or patch, its cost, questions

<details><summary>Usage and options</summary>

```text
usage: tt.py spree [-h]
                   [--cause {jailed boss,dead leader,new tariff,poverty resentment,leaderless gang}]
                   [--seed SEED]

options:
  -h, --help            show this help message and exit
  --cause {jailed boss,dead leader,new tariff,poverty resentment,leaderless gang}
  --seed SEED
```

</details>

## settlement

Check a settlement card: band, civic kit, function

<details><summary>Usage and options</summary>

```text
usage: tt.py settlement [-h] [--law] [--power POWER] [--code-age CODE_AGE] [--enforce ENFORCE]
                        [--honest HONEST] [--blind BLIND] [--outlawry] [--farmland ACRES]
                        [--per-acre PER_ACRE] [--news] [--temples] [--justice] [--purchase-limit]
                        [--purchase-base PURCHASE_BASE]
                        [card]

positional arguments:
  card

options:
  -h, --help            show this help message and exit
  --law                 justice fairness from five 0-4 axes, carry and spell levels
  --power POWER         --law axis 0-4, higher is fairer
  --code-age CODE_AGE   --law axis 0-4, higher is fairer
  --enforce ENFORCE     --law axis 0-4, higher is fairer
  --honest HONEST       --law axis 0-4, higher is fairer
  --blind BLIND         --law axis 0-4, higher is fairer
  --outlawry            --law: add the writ of outlawry line
  --farmland ACRES      can farmland plus food_imports feed the population
  --per-acre PER_ACRE   --farmland: people fed per acre (ours)
  --news                news channels and law officers by size; a city wants a crier and constable
  --temples             temples [{name, kind, faithful}] tiered by faithful
  --justice             justice [{offence, sentence}]; guards with no sentences warn
  --purchase-limit      monthly cap on what the place buys, doubling per size
  --purchase-base PURCHASE_BASE
                        --purchase-limit: a thorp's cap in gp (ours)
```

</details>

## favor

Ask an NPC a favor, seeded

<details><summary>Usage and options</summary>

```text
usage: tt.py favor [-h] --relation {acquaintance,business,friend} --risk {low,moderate,high}
                   [--seed SEED]

options:
  -h, --help            show this help message and exit
  --relation {acquaintance,business,friend}
  --risk {low,moderate,high}
  --seed SEED
```

</details>

## xp

Story and foe XP award, split among survivors

<details><summary>Usage and options</summary>

```text
usage: tt.py xp [-h] [--award-once] [--per-rescue PER_RESCUE] file

positional arguments:
  file

options:
  -h, --help            show this help message and exit
  --award-once          each encounter's XP once, tagged how: kill, sneak, trick, parley
  --per-rescue PER_RESCUE
                        XP per rescue (the file's rescues count)
```

</details>

## xp-gap

Does an adventure's XP award reach the next level (5e)

<details><summary>Usage and options</summary>

```text
usage: tt.py xp-gap [-h] [--party PARTY] --level LEVEL --award AWARD [--each] [--xp XP]

options:
  -h, --help     show this help message and exit
  --party PARTY
  --level LEVEL
  --award AWARD  total XP the adventure gives
  --each         the award is per PC, not split
  --xp XP        each PC's current XP, comma list (default: the level's floor)
```

</details>

## morale

2d10 morale check against a modified rating

<details><summary>Usage and options</summary>

```text
usage: tt.py morale [-h] [--rating RATING] [--mod MOD] [--break BREAK_UNITS] [--dice {2d10,2d6}]
                    [--bands BANDS] [--leader-cumulative N] [--outnumbered RATIO]
                    [--allies ALLIES] [--foes FOES] [--recover N] [--day DAY] [--seed SEED]
                    [--roll ROLL]

options:
  -h, --help            show this help message and exit
  --rating RATING
  --mod MOD             NAME=V
  --break BREAK_UNITS   starting units: print the army break point
  --dice {2d10,2d6}     2d6: odds of each band for 2d6 + rating + mods
  --bands BANDS         2d6 bands, low to high
  --leader-cumulative N
                        after the leader falls, flee chance +N% a round
  --outnumbered RATIO   break with no roll when foes reach RATIO x allies
  --allies ALLIES
  --foes FOES
  --recover N           a morale penalty of N: one point back a day
  --day DAY             --recover: today's day number
  --seed SEED
  --roll ROLL
```

</details>

## awards

Check per-player awards, milestones and coins in session logs

<details><summary>Usage and options</summary>

```text
usage: tt.py awards [-h] logs [logs ...]

positional arguments:
  logs

options:
  -h, --help  show this help message and exit
```

</details>

## rooms

Check rooms: timer, threat, treat, stake, wonder, dials

<details><summary>Usage and options</summary>

```text
usage: tt.py rooms [-h] [--keys] [--pieces] [--routes] [--schedule] [--muffle] [--teleport]
                   [--hooks] [--showcase] [--surrender] [--readaloud] [--shift] [--skip SKIP]
                   [--rally RALLY] [--force DOOR] [--pick] [--bonus BONUS] [--tries TRIES]
                   [--chance CHANCE] [--eras ERAS] [--seed SEED]
                   file

positional arguments:
  file

options:
  -h, --help       show this help message and exit
  --keys           check locks and keys: orphans, a key behind its own lock
  --pieces         puzzle pieces (piece_of) must lie before the puzzle room
  --routes         entry-to-goal paths with XP; alarm_to foes joining a fight
  --schedule       activity odds per room, surprise, lethal windows
  --muffle         which rooms hear a noise: true room; muffled rooms damp it
  --teleport       teleport tables: every result reaches an exit; a bypass
  --hooks          hooks gated by a check need later: how they resolve
  --showcase       top-threat fights in the best rooms, no climax in a bare room
  --surrender      occupied rooms need schedule: and surrender: or flee:
  --readaloud      lint read_aloud: exact feet, words that tell players what they think
  --shift          day and night occupants per room; rank-gated stairs need a guard
  --skip SKIP      a shortcut door: rooms and awards cut off when it opens first
  --rally RALLY    a foe: fleeing foes join their finale force; min and max
  --force DOOR     force (or --pick) a door: tries, minutes, a wander roll each
  --pick           --force: use the door's lock block, quiet by default
  --bonus BONUS
  --tries TRIES
  --chance CHANCE  --force: wander 1 in N per try, halved when loud
  --eras ERAS      visit order of eras, e.g. present,past,future: loot taken once is gone later
  --seed SEED
```

</details>

## escort

Escort an NPC along a route: flee and rejoin, patience, survival XP

<details><summary>Usage and options</summary>

```text
usage: tt.py escort [-h] --route ROUTE [--patience PATIENCE] file name

positional arguments:
  file
  name

options:
  -h, --help           show this help message and exit
  --route ROUTE
  --patience PATIENCE  linger points before the escort goes on alone (ours)
```

</details>

## session-end

Rounds left and the final turns

<details><summary>Usage and options</summary>

```text
usage: tt.py session-end [-h] [--seed SEED] [--die DIE] [--drop DROP] --players PLAYERS

options:
  -h, --help         show this help message and exit
  --seed SEED
  --die DIE
  --drop DROP
  --players PLAYERS
```

</details>

## resize

Resize an encounter for a different party size

<details><summary>Usage and options</summary>

```text
usage: tt.py resize [-h] [--system {pf2e,sf2e,5e}] --level LEVEL --party PARTY --foe FOE --to TO

options:
  -h, --help            show this help message and exit
  --system {pf2e,sf2e,5e}
  --level LEVEL
  --party PARTY
  --foe FOE             LVL[:role]
  --to TO
```

</details>

## target

Pick a monster's target

<details><summary>Usage and options</summary>

```text
usage: tt.py target [-h] [--seed SEED] [--smart] file

positional arguments:
  file

options:
  -h, --help   show this help message and exit
  --seed SEED
  --smart
```

</details>

## playtest

Check a blind playtest log

<details><summary>Usage and options</summary>

```text
usage: tt.py playtest [-h] file

positional arguments:
  file

options:
  -h, --help  show this help message and exit
```

</details>

## weather

Weather states over hours, effects, encounters to reroll

<details><summary>Usage and options</summary>

```text
usage: tt.py weather [-h] [--hours HOURS] [--every EVERY] [--days DAYS] [--band BAND]
                     [--view {gm,player}] [--start START] [--seed SEED]
                     [file]

positional arguments:
  file

options:
  -h, --help          show this help message and exit
  --hours HOURS
  --every EVERY
  --days DAYS         daily drift for N days inside --band (no file needed)
  --band BAND         --days: the region and season's steps, low to high
  --view {gm,player}  --days: GM forecast or what the players see
  --start START
  --seed SEED
```

</details>

## unit

A troop type as a unit rating, or a hero at unit scale

<details><summary>Usage and options</summary>

```text
usage: tt.py unit [-h] [--hp HP] [--block BLOCK] [--attacks ATTACKS] [--ac AC] [--morale MORALE]
                  [--enemy-hit ENEMY_HIT] [--hero HERO] [--scale SCALE] [--sequences SEQUENCES]

options:
  -h, --help            show this help message and exit
  --hp HP
  --block BLOCK         HP per unit point
  --attacks ATTACKS
  --ac AC
  --morale MORALE
  --enemy-hit ENEMY_HIT
                        the enemy's attack bonus
  --hero HERO           hero damage per hit
  --scale SCALE
  --sequences SEQUENCES
                        hero attack sequences a round
```

</details>

## command

Check divisions' activation cost against leadership

<details><summary>Usage and options</summary>

```text
usage: tt.py command [-h] file

positional arguments:
  file

options:
  -h, --help  show this help message and exit
```

</details>

## march

Army march: miles a day and week, rest debt, forced march

<details><summary>Usage and options</summary>

```text
usage: tt.py march [-h] --speed SPEED [--per-mile PER_MILE] [--terrain-mult TERRAIN_MULT] [--road]
                   [--road-mult ROAD_MULT] [--forced] [--days-marched DAYS_MARCHED]

options:
  -h, --help            show this help message and exit
  --speed SPEED         tactical speed in feet
  --per-mile PER_MILE   feet of speed per daily mile
  --terrain-mult TERRAIN_MULT
  --road
  --road-mult ROAD_MULT
  --forced
  --days-marched DAYS_MARCHED
```

</details>

## supply

Army weekly supply cost and line, or --forage levy\|loot

<details><summary>Usage and options</summary>

```text
usage: tt.py supply [-h] [--forage {levy,loot}] file

positional arguments:
  file

options:
  -h, --help            show this help message and exit
  --forage {levy,loot}
```

</details>

## siege

Siege capacity, blockade, breaches, days to fall

<details><summary>Usage and options</summary>

```text
usage: tt.py siege [-h] [--phases] [--seed SEED] file

positional arguments:
  file

options:
  -h, --help   show this help message and exit
  --phases     assault waves: losses, morale, end
  --seed SEED
```

</details>

## upkeep

Weekly campaign tick: treasury against supply and wages

<details><summary>Usage and options</summary>

```text
usage: tt.py upkeep [-h] [--weeks WEEKS] [--tithe] [--seed SEED] [file]

positional arguments:
  file

options:
  -h, --help     show this help message and exit
  --weeks WEEKS
  --tithe        yearly tithe convoy as an escort job card
  --seed SEED
```

</details>

## forage

Forage herbs on a terrain table, or --check the table

<details><summary>Usage and options</summary>

```text
usage: tt.py forage [-h] [--table TABLE] [--check] [--mod MOD] [--dc DC] [--night] [--rain]
                    [--spoil] [--seed SEED]
                    [terrain]

positional arguments:
  terrain

options:
  -h, --help     show this help message and exit
  --table TABLE
  --check
  --mod MOD
  --dc DC
  --night
  --rain
  --spoil        second roll per find: poisonous, spoiled, filler or good
  --seed SEED
```

</details>

## craft

Brew: one base, up to three modifiers, DC and save DC

<details><summary>Usage and options</summary>

```text
usage: tt.py craft [-h] --recipes RECIPES --base BASE [--mods MODS] [--mod MOD] [--roll ROLL]
                   [--seed SEED]

options:
  -h, --help         show this help message and exit
  --recipes RECIPES
  --base BASE
  --mods MODS
  --mod MOD
  --roll ROLL
  --seed SEED
```

</details>

## identify

Identify a brew or herb: margin tiers, retry lock

<details><summary>Usage and options</summary>

```text
usage: tt.py identify [-h] [--dc DC] [--mod MOD] [--rare] [--roll ROLL] [--seed SEED]

options:
  -h, --help   show this help message and exit
  --dc DC
  --mod MOD
  --rare
  --roll ROLL
  --seed SEED
```

</details>

## sell

Find a buyer, days to them, and the offer

<details><summary>Usage and options</summary>

```text
usage: tt.py sell [-h] --market MARKET [--rarity RARITY] [--ingredients INGREDIENTS] [--mod MOD]
                  [--risky] [--seed SEED]

options:
  -h, --help            show this help message and exit
  --market MARKET
  --rarity RARITY
  --ingredients INGREDIENTS
  --mod MOD
  --risky
  --seed SEED
```

</details>

## variant

Check monster variant cards: base, axis, keeps, tell, counter, role

<details><summary>Usage and options</summary>

```text
usage: tt.py variant [-h] file

positional arguments:
  file

options:
  -h, --help  show this help message and exit
```

</details>

## template

5e CR after a template: ladder steps or a scale, rounded up

<details><summary>Usage and options</summary>

```text
usage: tt.py template [-h] [--cr CR] [--delta DELTA] [--scale SCALE] [--adjust {elite,weak}]
                      [--level LEVEL] [--party-level PARTY_LEVEL] [--template TEMPLATE]

options:
  -h, --help            show this help message and exit
  --cr CR
  --delta DELTA
  --scale SCALE
  --adjust {elite,weak}
                        pf2e/sf2e: elite or weak adjustment
  --level LEVEL         with --adjust: the creature's level
  --party-level PARTY_LEVEL
                        with --adjust: print XP before and after
  --template TEMPLATE   template name; repeat to stack (warns)
```

</details>

## poison

Check poison cards: delivery, save, interval, onset, stages, end

<details><summary>Usage and options</summary>

```text
usage: tt.py poison [-h] file

positional arguments:
  file

options:
  -h, --help  show this help message and exit
```

</details>

## portal

Check portal cards: five attributes and a way back

<details><summary>Usage and options</summary>

```text
usage: tt.py portal [-h] file

positional arguments:
  file

options:
  -h, --help  show this help message and exit
```

</details>

## short

One site at several tiers: encounter per tier, cache grows

<details><summary>Usage and options</summary>

```text
usage: tt.py short [-h] file

positional arguments:
  file

options:
  -h, --help  show this help message and exit
```

</details>

## vote

Council roll call with hidden support; margin adds to a d20

<details><summary>Usage and options</summary>

```text
usage: tt.py vote [-h] [--dc DC] [--odds] [--seed SEED] file

positional arguments:
  file

options:
  -h, --help   show this help message and exit
  --dc DC
  --odds
  --seed SEED
```

</details>

## hoard

Check hoard parcels: 3-5, a magic item, 3+ types

<details><summary>Usage and options</summary>

```text
usage: tt.py hoard [-h] file

positional arguments:
  file

options:
  -h, --help  show this help message and exit
```

</details>

## groupcheck

Group check tier and where each result starts

<details><summary>Usage and options</summary>

```text
usage: tt.py groupcheck [-h] [--party PARTY] [--successes SUCCESSES] [--roll] [--dc DC]
                        [--bonus BONUS] [--seed SEED]

options:
  -h, --help            show this help message and exit
  --party PARTY
  --successes SUCCESSES
  --roll
  --dc DC
  --bonus BONUS         comma list of bonuses, one per PC (repeats if short)
  --seed SEED
```

</details>

## threshold

Damage needed in one round to break a set piece (a guide)

<details><summary>Usage and options</summary>

```text
usage: tt.py threshold [-h] [--party PARTY] --apl APL [--shield SHIELD]

options:
  -h, --help       show this help message and exit
  --party PARTY
  --apl APL
  --shield SHIELD
```

</details>

## convert

Check old-edition foe stand-ins: treat\_as, cr, tweaks, boss

<details><summary>Usage and options</summary>

```text
usage: tt.py convert [-h] [--levels LEVELS] [--system {5e}] file

positional arguments:
  file

options:
  -h, --help       show this help message and exit
  --levels LEVELS
  --system {5e}
```

</details>

## develop

Check a hook developed into tiered adventure variants

<details><summary>Usage and options</summary>

```text
usage: tt.py develop [-h] file

positional arguments:
  file

options:
  -h, --help  show this help message and exit
```

</details>

## realm

Check a kingdom or region card

<details><summary>Usage and options</summary>

```text
usage: tt.py realm [-h] [--strict] [--government] [--grant] [--changing-times] [--check] [--turn]
                   [--food] [--months MONTHS] [--seed SEED]
                   file

positional arguments:
  file

options:
  -h, --help        show this help message and exit
  --strict          warnings fail too
  --government      government type, how power was gained, title ladder
  --grant           land reward cards: owner, yield, service, opt_out
  --changing-times  template lint, tension clock with a sign, jurisdiction
  --check           header fields, minority bands (many, some, few), backers or threats
  --turn            a monthly regime turn from the regime block
  --food            months of food from the food block
  --months MONTHS
  --seed SEED
```

</details>

## doomtrack

Check a doom track: spaces with events, scene costs, outcomes per solved paths

<details><summary>Usage and options</summary>

```text
usage: tt.py doomtrack [-h] [--stages STAGES] [--acts ACTS] [--accelerant ACCELERANT]
                       [--renewal PERIOD] [--streak STREAK] [--hours HOURS] [--rest REST]
                       [--free-rest]
                       [file]

positional arguments:
  file

options:
  -h, --help            show this help message and exit
  --stages STAGES       staged clock NAME:DAYS,...,LAST e.g. birth:7,growth:90,formed
  --acts ACTS           --stages: evil acts done inside it
  --accelerant ACCELERANT
                        --stages: days each act cuts from each timed stage
  --renewal PERIOD      renewal preset: days between recasts
  --streak STREAK       --renewal: unbroken recasts to make it permanent
  --hours HOURS         hours to a hidden deadline: how many long rests fit
  --rest REST           --hours: length of a long rest
  --free-rest           --hours: resting costs nothing (no noise, no wandering)
```

</details>

## hazard

Check a multi-problem hazard round: counters, caps, deadlines, order

<details><summary>Usage and options</summary>

```text
usage: tt.py hazard [-h] [--party PARTY] file

positional arguments:
  file

options:
  -h, --help     show this help message and exit
  --party PARTY  PCs, for start_per_pc and cap_per_pc
```

</details>

## site

Check a site prep card: entries, upkeep, doors, drops, rumours, clock

<details><summary>Usage and options</summary>

```text
usage: tt.py site [-h] [--recorrupt RECORRUPT] [--minus-per-live MINUS_PER_LIVE] [--live LIVE]
                  [--snitch] [--signs] [--food] [--prey-per PREY_PER]
                  [--purpose {defensive,residential,storage,temple}] [--water] [--stronghold]
                  [--access {secret,controlled,fluctuating,public}] [--lint] [--upkeep]
                  [--threats] [--edge] [--ward] [--bluffs BLUFFS] [--guardian GUARDIAN]
                  [--seed SEED]
                  [file]

positional arguments:
  file

options:
  -h, --help            show this help message and exit
  --recorrupt RECORRUPT
                        days until a cleansed node reverts
  --minus-per-live MINUS_PER_LIVE
                        --recorrupt: days sooner per living villain
  --live LIVE           --recorrupt: villains alive at the start
  --snitch              non-hostile residents need if_left
  --signs               factions [{name, rooms, signs [{where, what}]}]: signs outside own rooms
  --food                creatures: predators the prey can feed, guardians' food
  --prey-per PREY_PER   --food: prey each predator needs
  --purpose {defensive,residential,storage,temple}
                        check keyed areas against the site's purpose
  --water               settlements and camps name a water source big enough
  --stronghold          stronghold {purpose, builder, age, condition}
  --access {secret,controlled,fluctuating,public}
                        halls [{name, door, test, access}] against the access type
  --lint                stronghold defence-as-design findings as GM hooks
  --upkeep              stronghold staff roster and upkeep/income bands from value
  --threats             neighbour reactions and why nobody built here before
  --edge                areas: a fall-safety item before the first lethal edge
  --ward                areas: a warded area needs a non-magical route in
  --bluffs BLUFFS       N layered deterrents, mostly fake, one real, then a guardian
  --guardian GUARDIAN   --bluffs: defenders in the guardian layer
  --seed SEED
```

</details>

## interrogate

Check an interrogation ladder: ascending DCs, truth tags, the real story

<details><summary>Usage and options</summary>

```text
usage: tt.py interrogate [-h] file

positional arguments:
  file

options:
  -h, --help  show this help message and exit
```

</details>

## carry

Carry-over foes per group between fights

<details><summary>Usage and options</summary>

```text
usage: tt.py carry [-h] [--start START] [--killed KILLED] [--fled FLED] [--resources]
                   [--hp-lost HP_LOST] [--slots-spent SLOTS_SPENT] [--xp XP] [--file FILE]
                   group

positional arguments:
  group

options:
  -h, --help            show this help message and exit
  --start START         set the group's size
  --killed KILLED
  --fled FLED
  --resources           rematch keeps lost HP and spent slots; XP scales
  --hp-lost HP_LOST     percent of the group's HP lost
  --slots-spent SLOTS_SPENT
  --xp XP               --resources: full XP of the group
  --file FILE
```

</details>

## rumors

Check a lead list, or {quests, rumors} with quest and true: yes\|no\|later each

<details><summary>Usage and options</summary>

```text
usage: tt.py rumors [-h] [--spread BLOCKS] [--edge BLOCKS] [--rate RATE] [--truth]
                    [--max-true MAX_TRUE] [--venue {eatery,inn,tavern}] [--retold RETOLD]
                    [--event EVENT] [--size SIZE] [--hours HOURS] [--seed SEED] [--pacts PACTS]
                    [--calendar FILE]
                    [file]

positional arguments:
  file

options:
  -h, --help            show this help message and exit
  --spread BLOCKS       blocks to the district edge: hours for hot news
  --edge BLOCKS         --spread: blocks to the city edge
  --rate RATE           --spread: blocks an hour (ours)
  --truth               true rumours a small minority, some partial
  --max-true MAX_TRUE   --truth: highest share of true rumours
  --venue {eatery,inn,tavern}
                        rumours heard per hour at this venue
  --retold RETOLD       retellings: the scale grows and each teller adds a bias
  --event EVENT         --retold: what really happened
  --size SIZE
  --hours HOURS
  --seed SEED
  --pacts PACTS         N unconfirmed alliance or pact rumours between factions
  --calendar FILE       news by month: lag, updates, dead ends, cancelled items
```

</details>

## triggers

Check IF/THEN triggers: bound or unbound, a visible result each

<details><summary>Usage and options</summary>

```text
usage: tt.py triggers [-h] file

positional arguments:
  file

options:
  -h, --help  show this help message and exit
```

</details>

## guild

Check guild quest-board cards: where, how far, contact, proof, voucher, rank

<details><summary>Usage and options</summary>

```text
usage: tt.py guild [-h] file

positional arguments:
  file

options:
  -h, --help  show this help message and exit
```

</details>

## rest

Hourly interruption odds for a rest whose target drops each quiet hour

<details><summary>Usage and options</summary>

```text
usage: tt.py rest [-h] [--interrupt INTERRUPT] [--awake AWAKE] [--allowance ALLOWANCE]
                  [--step STEP] [--hours HOURS] [--sleep-log SLEEP_LOG] [--short SHORT]
                  [--full FULL]

options:
  -h, --help            show this help message and exit
  --interrupt INTERRUPT
                        d20 target for an event in hour 1
  --awake AWAKE         hours without sleep: the sleep-deprivation ladder instead
  --allowance ALLOWANCE
                        --awake: hours before saves start
  --step STEP           target drops by this each quiet hour
  --hours HOURS
  --sleep-log SLEEP_LOG
                        hours slept per night, e.g. 8,5,4,8: sleep debt from the second short
                        night
  --short SHORT         --sleep-log: under this is a short night
  --full FULL           --sleep-log: this or more clears the debt
```

</details>

## objective

Boss gates over a rooms JSON: flag counts and an any-order kill list

<details><summary>Usage and options</summary>

```text
usage: tt.py objective [-h] [--gate GATE] [--kill-list KILL_LIST] [--hold-rounds HOLD_ROUNDS]
                       [--wipe-counts] [--fallback]
                       file

positional arguments:
  file

options:
  -h, --help            show this help message and exit
  --gate GATE           FLAG:N, the boss appears after N rooms set FLAG
  --kill-list KILL_LIST
                        a,b,c foes to kill in any order; reveal on the last
  --hold-rounds HOLD_ROUNDS
                        the party must hold for N rounds
  --wipe-counts         --hold-rounds: a fall in the last round still counts
  --fallback            quest JSON {goals, need}: warn on a single goal
```

</details>

## burst

Party round-one expected damage against one target

<details><summary>Usage and options</summary>

```text
usage: tt.py burst [-h] file

positional arguments:
  file

options:
  -h, --help  show this help message and exit
```

</details>

## rollout

Check a staged rollout of disruptive content over sessions

<details><summary>Usage and options</summary>

```text
usage: tt.py rollout [-h] file

positional arguments:
  file

options:
  -h, --help  show this help message and exit
```

</details>

## recurring

Check a recurring villain: stages, rising threat, escapes, end condition

<details><summary>Usage and options</summary>

```text
usage: tt.py recurring [-h] file

positional arguments:
  file

options:
  -h, --help  show this help message and exit
```

</details>

## casefile

Check an investigation case file: closers, minutes, beats, links

<details><summary>Usage and options</summary>

```text
usage: tt.py casefile [-h] file

positional arguments:
  file

options:
  -h, --help  show this help message and exit
```

</details>

## lore

Check a knowledge-check ladder: 3-5 tiers, DCs up by 5, a twist tier

<details><summary>Usage and options</summary>

```text
usage: tt.py lore [-h] [--seeds {saga,myth}] [--seed SEED] [file]

positional arguments:
  file

options:
  -h, --help           show this help message and exit
  --seeds {saga,myth}  a quest seed: heroic saga or divine myth
  --seed SEED
```

</details>

## arc

Check an adventure arc: levels per chapter, finale gold share

<details><summary>Usage and options</summary>

```text
usage: tt.py arc [-h] file

positional arguments:
  file

options:
  -h, --help  show this help message and exit
```

</details>

## treasure-gap

Gold per PC to reach par wealth for the level (our curve)

<details><summary>Usage and options</summary>

```text
usage: tt.py treasure-gap [-h] --level LEVEL [--party PARTY] --party-gold PARTY_GOLD

options:
  -h, --help            show this help message and exit
  --level LEVEL
  --party PARTY
  --party-gold PARTY_GOLD
                        the party's total wealth in gp
```

</details>

## ritual

Does a ritual attempt roll for misfortune, and how bad (our ladder)

<details><summary>Usage and options</summary>

```text
usage: tt.py ritual [-h] --level LEVEL [--untrained] [--interrupted]

options:
  -h, --help     show this help message and exit
  --level LEVEL
  --untrained
  --interrupted
```

</details>

## boons

Check boons: once-per-PC repeats, boon XP that jumps levels

<details><summary>Usage and options</summary>

```text
usage: tt.py boons [-h] [--once-per-pc] file

positional arguments:
  file

options:
  -h, --help     show this help message and exit
  --once-per-pc  treat every boon as once per PC
```

</details>

## puzzle

Check puzzle rooms: warnings, hints, needed items, wrong-try cost

<details><summary>Usage and options</summary>

```text
usage: tt.py puzzle [-h] [--encode ENCODE] [--shift SHIFT] [--have HAVE] [--hp HP]
                    [--stall-after STALL_AFTER]
                    [file]

positional arguments:
  file

options:
  -h, --help            show this help message and exit
  --encode ENCODE       shift-cipher this text for a handout
  --shift SHIFT         --encode: letters to shift
  --have HAVE           a,b items the party can hold before the puzzles
  --hp HP               a PC's max HP for the wrong-try check
  --stall-after STALL_AFTER
                        wrong tries between hints
```

</details>

## adventure

Check an adventure's scenes by pillar: combat, social, explore

<details><summary>Usage and options</summary>

```text
usage: tt.py adventure [-h] [--pillars] [--pacing {pendulum,pit,vise}] [--elements] [--info]
                       [--twists TWISTS] [--epilogue] [--hook] [--day] [--cap CAP]
                       [--matrix {linear,space,time,power}] [--kinds] [--level LEVEL]
                       [--false-patron] [--seed SEED]
                       file

positional arguments:
  file

options:
  -h, --help            show this help message and exit
  --pillars             print the count per pillar
  --pacing {pendulum,pit,vise}
                        check scene difficulty: against a shape
  --elements            nine-element lint: reveal, unique foe, obstacles, clock, lead
  --info                what the party knows, learns, understands
  --twists TWISTS       N typed rival twists: lint them, or roll N types to write
  --epilogue            epilogue {text, twist} follows from the win
  --hook                patron selfish motive, a non-combat route, a pc_slot
  --day                 fight load per day between long rests; three hard in a row
  --cap CAP             --day: load a party can take (ours)
  --matrix {linear,space,time,power}
                        events and scenes against a plot matrix
  --kinds               scenes [{kind}] across twelve encounter kinds
  --level LEVEL         --kinds: party level (11+ wants traps that hinder)
  --false-patron        patron {motive, knows, intermediaries, betrayal_trigger, escape}
  --seed SEED
```

</details>

## mastery

Mastery marks per school: 4 from one trigger kind, the 4th halves the cost

<details><summary>Usage and options</summary>

```text
usage: tt.py mastery [-h] [--school SCHOOL] [--trigger TRIGGER] [--mark MARK] [--cost COST] file

positional arguments:
  file

options:
  -h, --help         show this help message and exit
  --school SCHOOL
  --trigger TRIGGER  kind of deed that earns marks
  --mark MARK        add a mark: what earned it
  --cost COST        cost to halve
```

</details>

## ties

PC bonds and plot ties used across session logs

<details><summary>Usage and options</summary>

```text
usage: tt.py ties [-h] [--stale STALE] party logs [logs ...]

positional arguments:
  party
  logs

options:
  -h, --help     show this help message and exit
  --stale STALE  warn on a bond unused this many sessions
```

</details>

## vehicle

Vehicle damage over three parts; a part at 0 loses its function

<details><summary>Usage and options</summary>

```text
usage: tt.py vehicle [-h] [--damage DAMAGE] [--part PART] [--seed SEED] {check,hit} card

positional arguments:
  {check,hit}
  card

options:
  -h, --help       show this help message and exit
  --damage DAMAGE
  --part PART
  --seed SEED
```

</details>

## ladder

10-step reward ladder from 'ladder:' log lines; step 10 pays big and wraps

<details><summary>Usage and options</summary>

```text
usage: tt.py ladder [-h] [--start START] [--small SMALL] [--big BIG] logs [logs ...]

positional arguments:
  logs

options:
  -h, --help     show this help message and exit
  --start START
  --small SMALL
  --big BIG
```

</details>

## market

Market stock and price ceiling by settlement size band (our numbers)

<details><summary>Usage and options</summary>

```text
usage: tt.py market [-h]
                    [--band {thorp,hamlet,village,small town,large town,small city,large city,metropolis}]
                    [--population POPULATION] [--price PRICE]
                    [--availability {abundant,common,rare}] [--step STEP]

options:
  -h, --help            show this help message and exit
  --band {thorp,hamlet,village,small town,large town,small city,large city,metropolis}
  --population POPULATION
  --price PRICE         item=gp to check against the ceiling
  --availability {abundant,common,rare}
                        abundant and rare move prices by --step
  --step STEP           --availability: price change (0.1 = 10%)
```

</details>

## tax

Upkeep and tax per lifestyle tier per period (our numbers)

<details><summary>Usage and options</summary>

```text
usage: tt.py tax [-h]
                 [--lifestyle {wretched,squalid,poor,modest,comfortable,wealthy,aristocratic}]
                 [--period {day,week,month,season}]
                 [--band {thorp,hamlet,village,small town,large town,small city,large city,metropolis}]
                 [--population POPULATION] [--mult MULT] [--rate RATE] [--collect COLLECT]
                 [--control CONTROL] [--kind {land,trade,head,toll,tithe}] [--people PEOPLE]

options:
  -h, --help            show this help message and exit
  --lifestyle {wretched,squalid,poor,modest,comfortable,wealthy,aristocratic}
  --period {day,week,month,season}
  --band {thorp,hamlet,village,small town,large town,small city,large city,metropolis}
  --population POPULATION
  --mult MULT           price multiplier instead of the band's
  --rate RATE           tax as a share of upkeep instead of the tier's
  --collect COLLECT     tax owed; collected by --control
  --control CONTROL
  --kind {land,trade,head,toll,tithe}
  --people PEOPLE
```

</details>

## citychange

City change clock deck: check, draw, advance per session

<details><summary>Usage and options</summary>

```text
usage: tt.py citychange [-h] [--festival] [--yearly] [--by BY] [--seed SEED]
                        [{check,draw,advance}] [deck]

positional arguments:
  {check,draw,advance}
  deck

options:
  -h, --help            show this help message and exit
  --festival            draw a festival card for the city tick
  --yearly              draw a yearly regional event
  --by BY
  --seed SEED
```

</details>

## haul

Treasure in against a planned rate per session or level

<details><summary>Usage and options</summary>

```text
usage: tt.py haul [-h] --plan PLAN [--per {session,level}] [--xp-for-gold] [--magic-shops] log

positional arguments:
  log

options:
  -h, --help            show this help message and exit
  --plan PLAN           planned gp per session or level
  --per {session,level}
  --xp-for-gold         print XP earned at 1 per gp of treasure
  --magic-shops         the table allows buying magic; no warning
```

</details>

## improvise

A GM gut call to a DC (our numbers)

<details><summary>Usage and options</summary>

```text
usage: tt.py improvise [-h] --gut {no,maybe,sure} [--system {pf2e,sf2e,5e}] [--level LEVEL]

options:
  -h, --help            show this help message and exit
  --gut {no,maybe,sure}
                        no: unlikely, maybe: could go either way, sure: likely
  --system {pf2e,sf2e,5e}
  --level LEVEL
```

</details>

## endgame

Check a board or card game endgame JSON

<details><summary>Usage and options</summary>

```text
usage: tt.py endgame [-h] file

positional arguments:
  file

options:
  -h, --help  show this help message and exit
```

</details>

## scout

Contested scouting roll that can return a false report

<details><summary>Usage and options</summary>

```text
usage: tt.py scout [-h] [--scout-mod SCOUT_MOD] [--hide-mod HIDE_MOD] [--seed SEED]

options:
  -h, --help            show this help message and exit
  --scout-mod SCOUT_MOD
                        additive scout modifier, repeat
  --hide-mod HIDE_MOD   additive hider modifier, repeat
  --seed SEED
```

</details>

## exposure

Failed saves per PC against staged thresholds

<details><summary>Usage and options</summary>

```text
usage: tt.py exposure [-h] --stages STAGES [--fails FAILS] [--cured CURED]

options:
  -h, --help       show this help message and exit
  --stages STAGES  failed-save counts that start each stage, e.g. 1,3,7,11,15
  --fails FAILS    PC=N failed saves; repeat
  --cured CURED    a cured PC: count resets to 0
```

</details>

## endings

Every combination of world flags has an ending

<details><summary>Usage and options</summary>

```text
usage: tt.py endings [-h] file

positional arguments:
  file

options:
  -h, --help  show this help message and exit
```

</details>

## legacy

Check a legacy item's tiers: rising, bonus fits level, deeds plannable

<details><summary>Usage and options</summary>

```text
usage: tt.py legacy [-h] file

positional arguments:
  file

options:
  -h, --help  show this help message and exit
```

</details>

## air

Sealed-space air pool, breathers by effort, fires, vents, smoke layer

<details><summary>Usage and options</summary>

```text
usage: tt.py air [-h] --volume VOLUME [--breathers BREATHERS] [--fires FIRES]
                 [--vent {sealed,poor,fair,good}] [--ceiling CEILING] [--head HEAD]

options:
  -h, --help            show this help message and exit
  --volume VOLUME       cubic feet of the space (10 = one air unit)
  --breathers BREATHERS
                        EFFORT:N,... with rest, work, fight
  --fires FIRES
  --vent {sealed,poor,fair,good}
  --ceiling CEILING
  --head HEAD
```

</details>

## collapse

Cave-in cascade over adjacent cells, or --daily collapse placement

<details><summary>Usage and options</summary>

```text
usage: tt.py collapse [-h] [--start START] [--chance CHANCE] [--step STEP] [--rotten] [--daily]
                      [--odds ODDS] [--seed SEED]
                      [file]

positional arguments:
  file             JSON {cells: {A: [B, C], ...}}

options:
  -h, --help       show this help message and exit
  --start START
  --chance CHANCE  d100 chance a neighbour falls at step 1
  --step STEP      chance lost each step out (not with --rotten)
  --rotten         rotten rock: the chance stays flat
  --daily
  --odds ODDS      --daily: 1 in N
  --seed SEED
```

</details>

## explore

Exploring turns: pace, tasks per PC, watch, lost DC

<details><summary>Usage and options</summary>

```text
usage: tt.py explore [-h] [--tasks] [--lost-dc LOST_DC] [--map-cut MAP_CUT] file

positional arguments:
  file

options:
  -h, --help         show this help message and exit
  --tasks            check the task roster (default)
  --lost-dc LOST_DC
  --map-cut MAP_CUT
```

</details>

## stash

Where a keeper hides valuables

<details><summary>Usage and options</summary>

```text
usage: tt.py stash [-h] [--count COUNT] [--magic MAGIC] [--special SPECIAL] [--seed SEED]

options:
  -h, --help         show this help message and exit
  --count COUNT
  --magic MAGIC      percent warded
  --special SPECIAL  1 in N a special find
  --seed SEED
```

</details>

## shop

Check shop entries: quarter, keepers, customers, price line, quirk, hook

<details><summary>Usage and options</summary>

```text
usage: tt.py shop [-h] [--check] file

positional arguments:
  file

options:
  -h, --help  show this help message and exit
  --check     check (the default)
```

</details>

## clues

Clue tiers per fact: known, cheap, costly, never

<details><summary>Usage and options</summary>

```text
usage: tt.py clues [-h] [--tiers] file

positional arguments:
  file

options:
  -h, --help  show this help message and exit
  --tiers     check tiers (the default)
```

</details>

## repair

Stacked damage: diagnose, then repair worst first

<details><summary>Usage and options</summary>

```text
usage: tt.py repair [-h] --stack STACK [--bonus BONUS] [--tries TRIES] [--seed SEED]

options:
  -h, --help     show this help message and exit
  --stack STACK  minor,major,destroyed
  --bonus BONUS
  --tries TRIES
  --seed SEED
```

</details>

## hire

Wage for hired help by skill level (ours)

<details><summary>Usage and options</summary>

```text
usage: tt.py hire [-h] --rate RATE [--base BASE] [--danger] [--days DAYS]

options:
  -h, --help   show this help message and exit
  --rate RATE  skill level 0 or more
  --base BASE
  --danger
  --days DAYS
```

</details>

## act

Gate quests: is min\_level reachable from the other quests' XP

<details><summary>Usage and options</summary>

```text
usage: tt.py act [-h] [--quests] file

positional arguments:
  file

options:
  -h, --help  show this help message and exit
  --quests    check gates (the default)
```

</details>

## pcs

Per-PC files (secrets, devices, owed, writeout); --drift levels

<details><summary>Usage and options</summary>

```text
usage: tt.py pcs [-h] [--drift] file

positional arguments:
  file

options:
  -h, --help  show this help message and exit
  --drift     levels against the party median
```

</details>

## rulings

Append-only ruling log: add, list, --revisit, --find

<details><summary>Usage and options</summary>

```text
usage: tt.py rulings [-h] [--question QUESTION] [--call CALL] [--source SOURCE] [--date DATE]
                     [--revisit] [--find FIND] [--file FILE]
                     [{add,list}]

positional arguments:
  {add,list}

options:
  -h, --help           show this help message and exit
  --question QUESTION
  --call CALL
  --source SOURCE
  --date DATE
  --revisit            add: flag for review; list: only flagged
  --find FIND          list rulings mentioning this
  --file FILE
```

</details>

## habitation

Expected settlements and strongholds in a blank area

<details><summary>Usage and options</summary>

```text
usage: tt.py habitation [-h] --terrain {fertile,rough,harsh} --area AREA

options:
  -h, --help            show this help message and exit
  --terrain {fertile,rough,harsh}
  --area AREA           square leagues
```

</details>

## street

Who is around you on a city street

<details><summary>Usage and options</summary>

```text
usage: tt.py street [-h] --district {market,docks,slum,temple,residential,noble,warehouse}
                    --time {dawn,day,dusk,night} [--season {spring,summer,autumn,winter}]
                    [--seed SEED]

options:
  -h, --help            show this help message and exit
  --district {market,docks,slum,temple,residential,noble,warehouse}
  --time {dawn,day,dusk,night}
  --season {spring,summer,autumn,winter}
  --seed SEED
```

</details>

## pockets

What someone carries, by district wealth

<details><summary>Usage and options</summary>

```text
usage: tt.py pockets [-h] --who WHO --district {rich,common,rough} [--seed SEED]

options:
  -h, --help            show this help message and exit
  --who WHO             occupation
  --district {rich,common,rough}
  --seed SEED
```

</details>

## building

A building: class by district, storeys, use; --promote to a ledger

<details><summary>Usage and options</summary>

```text
usage: tt.py building [-h] --district {market,docks,slum,noble,temple,residential} [--seed SEED]
                      [--promote PROMOTE] [--ledger LEDGER]

options:
  -h, --help            show this help message and exit
  --district {market,docks,slum,noble,temple,residential}
  --seed SEED
  --promote PROMOTE     why this building matters; numbers it in the ledger
  --ledger LEDGER
```

</details>

## trial

An opposed court roll: days held, verdict, fine, sentence or debt servitude

<details><summary>Usage and options</summary>

```text
usage: tt.py trial [-h] [--crime {minor,serious,grave}] [--advocate ADVOCATE]
                   [--prosecutor PROSECUTOR] [--witnesses WITNESSES] [--against AGAINST]
                   [--evidence {none,weak,strong}] [--rank-gap RANK_GAP] [--rank {0,1,2,3,4,5}]
                   [--purse PURSE] [--wage WAGE] [--seed SEED]

options:
  -h, --help            show this help message and exit
  --crime {minor,serious,grave}
  --advocate ADVOCATE
  --prosecutor PROSECUTOR
  --witnesses WITNESSES
  --against AGAINST
  --evidence {none,weak,strong}
  --rank-gap RANK_GAP   accused rank minus accuser rank
  --rank {0,1,2,3,4,5}  accused rank 0-5
  --purse PURSE
  --wage WAGE
  --seed SEED
```

</details>

## blaze

Fire spreading over a building adjacency list

<details><summary>Usage and options</summary>

```text
usage: tt.py blaze [-h] --start START [--hours HOURS] [--brigade BRIGADE] [--seed SEED] file

positional arguments:
  file

options:
  -h, --help         show this help message and exit
  --start START
  --hours HOURS
  --brigade BRIGADE  bucket crews
  --seed SEED
```

</details>

## haggle

A hidden vendor price floor; --stalls N shops a district

<details><summary>Usage and options</summary>

```text
usage: tt.py haggle [-h] --base BASE [--stalls STALLS] [--foreign] [--wealthy] [--vital]
                    [--unaware] [--offer OFFER] [--seed SEED]

options:
  -h, --help       show this help message and exit
  --base BASE
  --stalls STALLS
  --foreign
  --wealthy
  --vital
  --unaware
  --offer OFFER
  --seed SEED
```

</details>

## populate

Lairs per hex with pre-play clashes; --migrate for a season

<details><summary>Usage and options</summary>

```text
usage: tt.py populate [-h] --hexes HEXES [--migrate] [--season {spring,summer,autumn,winter}]
                      [--cleared CLEARED] [--seed SEED]

options:
  -h, --help            show this help message and exit
  --hexes HEXES
  --migrate
  --season {spring,summer,autumn,winter}
  --cleared CLEARED     cleared hex numbers
  --seed SEED
```

</details>

## invest

Build a road, bridge, canal, inn, farm or tourism in the realm

<details><summary>Usage and options</summary>

```text
usage: tt.py invest [-h] --kind {road,bridge,canal,inn,farm,tourism} --gp GP [--years YEARS]
                    [--no-upkeep]

options:
  -h, --help            show this help message and exit
  --kind {road,bridge,canal,inn,farm,tourism}
  --gp GP
  --years YEARS
  --no-upkeep
```

</details>

## plague

Plague spread between settlements; --mode fire or abandon

<details><summary>Usage and options</summary>

```text
usage: tt.py plague [-h] [--mode {plague,fire,abandon}] [--start START] [--months MONTHS]
                    [--quarantine] [--seed SEED]
                    file

positional arguments:
  file

options:
  -h, --help            show this help message and exit
  --mode {plague,fire,abandon}
  --start START
  --months MONTHS
  --quarantine
  --seed SEED
```

</details>

## odds

Yes/no fact oracle with GM-set odds

<details><summary>Usage and options</summary>

```text
usage: tt.py odds [-h] [--likely | --even | --unlikely] [--shown {safe,risky,deadly}]
                  [--roll ROLL] [--seed SEED]
                  question

positional arguments:
  question

options:
  -h, --help            show this help message and exit
  --likely
  --even
  --unlikely
  --shown {safe,risky,deadly}
                        how the danger is described, apart from the true odds
  --roll ROLL
  --seed SEED
```

</details>

## cuts

Split-party cut plan: tags, off-stage streaks, cliffhangers, knowledge rule

<details><summary>Usage and options</summary>

```text
usage: tt.py cuts [-h] [--max-off MAX_OFF] file

positional arguments:
  file

options:
  -h, --help         show this help message and exit
  --max-off MAX_OFF  cuts a PC may sit out in a row
```

</details>

## contest

Indirect contest between two sides; the loser becomes a hook

<details><summary>Usage and options</summary>

```text
usage: tt.py contest [-h] [--a A] [--b B] [--preset {joust,archery}] [--rounds ROUNDS]
                     [--seed SEED]

options:
  -h, --help            show this help message and exit
  --a A
  --b B
  --preset {joust,archery}
  --rounds ROUNDS
  --seed SEED
```

</details>

## war

War plan lint: cause, goals, stop; --peace weekly sue-for-peace check

<details><summary>Usage and options</summary>

```text
usage: tt.py war [-h] [--peace] [--weeks WEEKS] [--seed SEED] file

positional arguments:
  file

options:
  -h, --help     show this help message and exit
  --peace
  --weeks WEEKS
  --seed SEED
```

</details>

## vp

Victory points by duration; tally rolls into a named track (sf2e, ORC)

<details><summary>Usage and options</summary>

```text
usage: tt.py vp [-h] --duration {quick,long,session,sideline,forefront}
                [--mode {accumulate,diminish}] [--rolls ROLLS] [--end END] [--name NAME]

options:
  -h, --help            show this help message and exit
  --duration {quick,long,session,sideline,forefront}
  --mode {accumulate,diminish}
  --rolls ROLLS         cs,s,f,cf
  --end END
  --name NAME
```

</details>

## influence

Influence NPC card; --rolls influence:s,discover:cf (sf2e, ORC)

<details><summary>Usage and options</summary>

```text
usage: tt.py influence [-h] [--rolls ROLLS] file

positional arguments:
  file

options:
  -h, --help     show this help message and exit
  --rolls ROLLS
```

</details>

## research

Research library: caps, entry check, clock; --rolls Loc:s (sf2e, ORC)

<details><summary>Usage and options</summary>

```text
usage: tt.py research [-h] [--rolls ROLLS] file

positional arguments:
  file

options:
  -h, --help     show this help message and exit
  --rolls ROLLS
```

</details>

## infiltration

Awareness track (--round s,f,cf) or heist --prep ledger (sf2e, ORC)

<details><summary>Usage and options</summary>

```text
usage: tt.py infiltration [-h] [--round ROUND] [--prep] file

positional arguments:
  file

options:
  -h, --help     show this help message and exit
  --round ROUND
  --prep
```

</details>

## starship

Cinematic starship scene card and scene XP (sf2e, ORC)

<details><summary>Usage and options</summary>

```text
usage: tt.py starship [-h] [--party-level PARTY_LEVEL] file

positional arguments:
  file

options:
  -h, --help            show this help message and exit
  --party-level PARTY_LEVEL
```

</details>

## subsystem

Spotlight: every PC has a listed skill; repeated checks

<details><summary>Usage and options</summary>

```text
usage: tt.py subsystem [-h] --party PARTY --skills SKILLS [--checks CHECKS]

options:
  -h, --help       show this help message and exit
  --party PARTY
  --skills SKILLS
  --checks CHECKS
```

</details>

## defeat

A losing foe's response by motive and mercy reputation

<details><summary>Usage and options</summary>

```text
usage: tt.py defeat [-h] --motive {coerced,compelled,home,loot,pride} [--mercy-rep {low,mid,high}]
                    [--seed SEED]

options:
  -h, --help            show this help message and exit
  --motive {coerced,compelled,home,loot,pride}
  --mercy-rep {low,mid,high}
  --seed SEED
```

</details>

## foeprep

Foe card: weaknesses with shields, strengths with uses, reasons

<details><summary>Usage and options</summary>

```text
usage: tt.py foeprep [-h] file

positional arguments:
  file

options:
  -h, --help  show this help message and exit
```

</details>

## threats

Two independent threat sources and a partial-failure outcome

<details><summary>Usage and options</summary>

```text
usage: tt.py threats [-h] file

positional arguments:
  file

options:
  -h, --help  show this help message and exit
```

</details>

## worldhop

Visited world rated against home: time, magic, technology, ecology, quirk

<details><summary>Usage and options</summary>

```text
usage: tt.py worldhop [-h] file

positional arguments:
  file

options:
  -h, --help  show this help message and exit
```

</details>

## tactics

5e foe tactics card from scores, HP, AC, speeds, skills, flags

<details><summary>Usage and options</summary>

```text
usage: tt.py tactics [-h] [--json] file

positional arguments:
  file

options:
  -h, --help  show this help message and exit
  --json
```

</details>

## licence

Notices for the bundled tables

<details><summary>Usage and options</summary>

```text
usage: tt.py licence [-h]

options:
  -h, --help  show this help message and exit
```

</details>
