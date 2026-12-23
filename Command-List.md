<!-- wikiwright commands: written from the tool's own help. Run the command again instead of editing. -->

The options of `tt.py` 0.48.0, printed from the tool's own help.

## Usage

```text
usage: tt.py [-h] COMMAND ...

tablewright CLI: tabletop RPG table work, standard library only.

What a command reads (files, fields, modes): tt.py about NAME [NAME...]. Its flags: tt.py NAME --help.
Exit 2 is a usage or validation error.

positional arguments:
  COMMAND
    about       what a command reads: files, fields, modes; without a name the list by theme
    encounter   XP total and threat band of a planned fight (pf2e, sf2e, 5e)
    budget      XP to spend for a threat, with example foe mixes
    tracker     initiative and HP tracker
    sheet       character JSON to markdown sheet
    check       check a character JSON
    prep        check a session prep card
    combat-log  turn times of a real fight from a CSV log
    threads     open and paid story promises
    session-log
                print a session log template that feeds the next prep card
    npcs        check three-line NPC cards
    world       check a setting card's traits
    fiveroom    check an adventure plan against the five-role arc
    table       check a random encounter table CSV
    mystery     check a mystery's clues and suspects
    safety      check a table safety plan
    item        check magic items pair each boon with a drawback
    villain     check villain cards
    twist       check a set of planned twists
    campaign    check a campaign plan
    hooks       check a city hook deck
    tavern      check a tavern or inn card
    venues      taverns, restaurants and inns for a population
    party       check PC ties, plot ties and plan B for reveals
    strength    average party level and party strength against the target
    loot        split gold and award permanent items
    reaction    roll an improvised NPC's first reaction
    heat        faction standing and heat ledger
    premise     check an adventure premise card
    approach    worldbuilding build order for a starting point
    pantheon    seeded pantheon: relation, theme, involvement, deities, creation prompt
    survey      seeded hex survey: GM truth and a player report that may be wrong
    colony      monthly colony turn by sectors, or the unrest ladder
    uplift      field teams at separate sites plus a base team
    deckcrawl   GM-less crawl from location, occupant and treasure decks
    wander      random-encounter clock and resolution steps
    battle      a mass battle as three representative fights
    review      merge highlights and weak points from session logs per player
    houserules  check a house rules list
    challenge   check a skill challenge or long task card
    travel      days and fatigue for an overland trip
    journey     roll journey leads from your tables, or --check a lead slate
    trade       price of a regional haul over road hexes
    cadence     do your prep phases fit between sessions (20% slack)
    rival       check a rival party: members, principles, tactics, timeline
    cascade     check a disaster opening: rows of events, fates, patrons
    talk        check petitions: leverage, fallbacks, bottom line
    islands     check floating prep islands, or move one
    handouts    check handouts: purpose, in-world sender, a recap after a gap
    calendar    world-day ledger for split groups
    hirelings   hireling loyalty and loyalty checks
    district    check city district prep cards
    chase       city pursuit tracker
    attendance  who came and what to do with absent PCs
    trap        check traps: trigger, detection, disable, effect, severity
    downtime    check downtime activities: time, cost or sink, outcomes
    oneshot     check a one-shot card: bond, plot, finish, pregens
    fightcard   check a fight card: tiers that change tactics, escape hatches
    sandbox     check a hex sandbox kit (sandbox.json): keys, homes, rumors, clash, factions
    tpk         what to do after a total party kill, by cause
    alert       dungeon alert track
    backlog     check a campaign hook backlog
    negotiate   multi-step negotiation, one attitude step per exchange at most
    spell       spell cost, or check homebrew spells
    rewards     check a reward ladder: cadence lengthens, 3+ triggers, gates
    vendors     vendor tiers and reach against item prices
    mob         a mob as one stat block: big hits drop members
    hack        hacking difficulty from system and modifiers
    riot        a riot as component mobs: calm-down, counter-demo, damage
    spree       a crime spree: root cause, fix or patch, its cost, questions
    settlement  check a settlement card: band, civic kit, function
    favor       ask an NPC a favor, seeded
    xp          story and foe XP award, split among survivors
    xp-gap      does an adventure's XP award reach the next level (5e)
    morale      2d10 morale check against a modified rating
    awards      check per-player awards, milestones and coins in session logs
    rooms       check rooms: timer, threat, treat, stake, wonder, dials
    escort      escort an NPC along a route: flee and rejoin, patience, survival XP
    session-end
                rounds left and the final turns
    resize      resize an encounter for a different party size
    target      pick a monster's target
    playtest    check a blind playtest log
    weather     weather states over hours, effects, encounters to reroll
    unit        a troop type as a unit rating, or a hero at unit scale
    command     check divisions' activation cost against leadership
    march       army march: miles a day and week, rest debt, forced march
    supply      army weekly supply cost and line, or --forage levy|loot
    siege       siege capacity, blockade, breaches, days to fall
    upkeep      weekly campaign tick: treasury against supply and wages
    forage      forage herbs on a terrain table, or --check the table
    craft       brew: one base, up to three modifiers, DC and save DC
    identify    identify a brew or herb: margin tiers, retry lock
    sell        find a buyer, days to them, and the offer
    variant     check monster variant cards: base, axis, keeps, tell, counter, role
    template    5e CR after a template: ladder steps or a scale, rounded up
    poison      check poison cards: delivery, save, interval, onset, stages, end
    portal      check portal cards: five attributes and a way back
    short       one site at several tiers: encounter per tier, cache grows
    vote        council roll call with hidden support; margin adds to a d20
    hoard       check hoard parcels: 3-5, a magic item, 3+ types
    groupcheck  group check tier and where each result starts
    threshold   damage needed in one round to break a set piece (a guide)
    convert     check old-edition foe stand-ins: treat_as, cr, tweaks, boss
    develop     check a hook developed into tiered adventure variants
    realm       check a kingdom or region card
    doomtrack   check a doom track: spaces with events, scene costs, outcomes per solved paths
    hazard      check a multi-problem hazard round: counters, caps, deadlines, order
    site        check a site prep card: entries, upkeep, doors, drops, rumours, clock
    interrogate
                check an interrogation ladder: ascending DCs, truth tags, the real story
    carry       carry-over foes per group between fights
    rumors      check a lead list, or {quests, rumors} with quest and true: yes|no|later each
    triggers    check IF/THEN triggers: bound or unbound, a visible result each
    guild       check guild quest-board cards: where, how far, contact, proof, voucher, rank
    rest        hourly interruption odds for a rest whose target drops each quiet hour
    objective   boss gates over a rooms JSON: flag counts and an any-order kill list
    burst       party round-one expected damage against one target
    rollout     check a staged rollout of disruptive content over sessions
    recurring   check a recurring villain: stages, rising threat, escapes, end condition
    casefile    check an investigation case file: closers, minutes, beats, links
    lore        check a knowledge-check ladder: 3-5 tiers, DCs up by 5, a twist tier
    arc         check an adventure arc: levels per chapter, finale gold share
    treasure-gap
                gold per PC to reach par wealth for the level (our curve)
    ritual      does a ritual attempt roll for misfortune, and how bad (our ladder)
    boons       check boons: once-per-PC repeats, boon XP that jumps levels
    puzzle      check puzzle rooms: warnings, hints, needed items, wrong-try cost
    adventure   check an adventure's scenes by pillar: combat, social, explore
    mastery     mastery marks per school: 4 from one trigger kind, the 4th halves the cost
    ties        PC bonds and plot ties used across session logs
    vehicle     vehicle damage over three parts; a part at 0 loses its function
    ladder      10-step reward ladder from 'ladder:' log lines; step 10 pays big and wraps
    market      market stock and price ceiling by settlement size band (our numbers)
    tax         upkeep and tax per lifestyle tier per period (our numbers)
    citychange  city change clock deck: check, draw, advance per session
    haul        treasure in against a planned rate per session or level
    improvise   a GM gut call to a DC (our numbers)
    endgame     check a board or card game endgame JSON
    scout       contested scouting roll that can return a false report
    exposure    failed saves per PC against staged thresholds
    endings     every combination of world flags has an ending
    legacy      check a legacy item's tiers: rising, bonus fits level, deeds plannable
    air         sealed-space air pool, breathers by effort, fires, vents, smoke layer
    collapse    cave-in cascade over adjacent cells, or --daily collapse placement
    explore     exploring turns: pace, tasks per PC, watch, lost DC
    stash       where a keeper hides valuables
    shop        check shop entries: quarter, keepers, customers, price line, quirk, hook
    clues       clue tiers per fact: known, cheap, costly, never
    repair      stacked damage: diagnose, then repair worst first
    hire        wage for hired help by skill level (ours)
    act         gate quests: is min_level reachable from the other quests' XP
    pcs         per-PC files (secrets, devices, owed, writeout); --drift levels
    rulings     append-only ruling log: add, list, --revisit, --find
    habitation  expected settlements and strongholds in a blank area
    street      who is around you on a city street
    pockets     what someone carries, by district wealth
    building    a building: class by district, storeys, use; --promote to a ledger
    trial       an opposed court roll: days held, verdict, fine, sentence or debt servitude
    blaze       fire spreading over a building adjacency list
    haggle      a hidden vendor price floor; --stalls N shops a district
    populate    lairs per hex with pre-play clashes; --migrate for a season
    invest      build a road, bridge, canal, inn, farm or tourism in the realm
    plague      plague spread between settlements; --mode fire or abandon
    odds        yes/no fact oracle with GM-set odds
    cuts        split-party cut plan: tags, off-stage streaks, cliffhangers, knowledge rule
    contest     indirect contest between two sides; the loser becomes a hook
    war         war plan lint: cause, goals, stop; --peace weekly sue-for-peace check
    vp          victory points by duration; tally rolls into a named track (sf2e, ORC)
    influence   influence NPC card; --rolls influence:s,discover:cf (sf2e, ORC)
    research    research library: caps, entry check, clock; --rolls Loc:s (sf2e, ORC)
    infiltration
                awareness track (--round s,f,cf) or heist --prep ledger (sf2e, ORC)
    starship    cinematic starship scene card and scene XP (sf2e, ORC)
    subsystem   spotlight: every PC has a listed skill; repeated checks
    defeat      a losing foe's response by motive and mercy reputation
    foeprep     foe card: weaknesses with shields, strengths with uses, reasons
    threats     two independent threat sources and a partial-failure outcome
    worldhop    visited world rated against home: time, magic, technology, ecology, quirk
    tactics     5e foe tactics card from scores, HP, AC, speeds, skills, flags
    licence     notices for the bundled tables

options:
  -h, --help    show this help message and exit
```
