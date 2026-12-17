# Pokémon Psyduck Yellow — development log

A plain-language guide to what has changed, what you can play now, and what is
still being built. Share this page with anyone following the project.

**Last updated: December 17, 2026.**

[Watch LIVE testing with video and audio]()

Tap **Enable sound** in the viewer for game audio. The upper DS screen is on the
left and the touch screen is on the right. The link grants viewing only; game
controls remain private. Video and audio pause between actual playtests.

*Stream link refreshed and remotely checked: October 16, 2026. This temporary link
requires the laptop and streaming processes to remain online.*

**Latest experimental playable patch: prototype0041 — Playable testing DEMO ONLY.** Added a bunch of useful items in the player's PC (also eccessable in their bedroom). Also, added a HUGE list of "surprise" items available in the Vermilion Pokémart. Kanto campaign currently has been safely tested as running from New Game to Vermilion. Enjoy ;)
Patch available [HERE] (https://raw.githack.com/ThatAnarchyDude/corvus-workshop/main/psyduck-yellow/prototype-0041/index.html)

[Create updated prototype0039: Mega Eevee sprites](https://raw.githack.com/ThatAnarchyDude/corvus-workshop/main/psyduck-yellow/prototype-0039/index-art.html)

[Original0039 patcher, preserved](https://raw.githack.com/ThatAnarchyDude/corvus-workshop/main/psyduck-yellow/prototype-0039/index-initial.html)

[Previous gameplay-tested checkpoint: prototype 0036](https://raw.githack.com/ThatAnarchyDude/corvus-workshop/main/psyduck-yellow/prototype-0036/index.html)

The download page contains a modification patch. Select your original,
unmodified USA HeartGold game file to build the playable DS file on your own
device. The original file is not uploaded. Each new checkpoint includes earlier
changes; use the original HeartGold file as input, rather than a previous
prototype. Published checkpoints are kept separately and are not overwritten.

For every newly released test prototype, publish and verify its own browser patching page, post the link in this chat and its dated GitHub update, and update the latest-patch link above. Preserve earlier patch pages. Private work-in-progress builds are not announced as released versions.

## Watch recorded playtests

[Watch the recorded playtests](https://raw.githack.com/ThatAnarchyDude/corvus-workshop/main/psyduck-yellow/playtests/index.html).

This public page will receive additional recordings during active development.
Two new 40-second prototype 0025 recordings show the bridge/sign and Bill’s visible computer, with real game music and stereo audio. Earlier recordings remain available.
The first sample remains a short, silent prototype 0022 controller/recording check,
showing both DS screens and a RAM HUD. It uses a prepared test save containing
a test-only level-50 Pikachu; it does not establish normal campaign difficulty.
Recordings preserve observed behavior, and unknown telemetry is marked clearly.
Please include the prototype number and video timestamp when reporting an issue.

## What we are making

Pokémon Yellow's Kanto adventure, rebuilt using HeartGold's DS graphics and
gameplay systems, with selected modern conveniences and personal touches.
HeartGold's battle mechanics and its support for all 493 Pokémon through
Generation IV are the foundation. Making every species obtainable is still
future work; engine support does not mean every encounter is already placed.

Kanto comes first. Johto is planned as the post-game region. Development is
moving through Kanto one area at a time, with separate patch checkpoints.

## Features carried forward from earlier checkpoints

### A new opening in Pallet Town

- Oak stops you before entering the grass without a Pokémon, walks into view,
  catches a wild Psyduck in an animated field scene, and walks you to his lab.
- The lab's starter table is moved one tile north. Its balls offer **Psyduck on
  the left, Togepi in the center, and Eevee on the right**, with previews, cries
  and confirmation prompts.
- Psyduck is male, Eevee is female, and Togepi uses its normal gender ratio.
- Your lead Pokémon starts following immediately. Changing party slot 1
  changes which Pokémon follows you.
- Blue chooses a starter and challenges you in the lab. Winning or losing lets
  the story continue. Winning gives exactly enough experience to reach level 6.
- Rival naming stays in Oak's opening introduction. Blue's full FireRed
  portrait appears in the touch-screen panel during his introduction and name
  confirmation; the naming keyboard keeps its normal appearance.
- Oak introduces a shiny Eevee instead of Marill, with aligned sparkles and a
  shiny sound. Music and sound commands accompany the opening events.
- The title screen reads **Pokémon Psyduck Yellow**, with an original 3D Psyduck
  paddling through water instead of Ho-Oh flying above clouds. The separate
  opening movie remains HeartGold's original movie.

### Route 1, Viridian and Oak's Parcel

- Route 1 uses Yellow's low-level Pidgey and Rattata encounters, dialogue and
  early item setup. The inherited high-level HeartGold trainers are removed
  from its active events.
- Mom gives the Running Shoes and unlocks running before you leave Pallet.
- A cashier greets you outside on entering Viridian, walks you into the Mart,
  and asks you to deliver Oak's Parcel.
- **Oak gives the National Pokédex only after parcel delivery.** He walks to
  collect the two visible Pokédexes from the back table; they then disappear.
  After Blue leaves, Oak gives five regular Poké Balls and explains catching.
- The remaining starter ball tells you to leave Oak's last starter there.
- Viridian's Pokémon Center entrance works before parcel delivery. Healing,
  Pokémon storage and the player's shared item storage are available.
- The extra escort cashier leaves after the parcel pickup and your departure.
  Only two cashiers remain behind the counter; the upper one runs the shop.
  Ball sales follow HeartGold's shop progression.
- Returning to the upper cashier after delivery awards the Pokégear and Town
  Map. In Kanto, the map opens on Kanto. The reward happens once.
- The old man blocks the northern center path before the required story events.
  Afterward he gives a catching demonstration and walks aside. His granddaughter
  also moves aside and begins wandering. Temporary invisible barriers clear.
- The two specifically requested side-path Cut trees remain until Cut is used,
  following HeartGold's normal tree reset behavior when re-entering the map.
- A western guard warns about strong Pokémon before parcel delivery, then
  leaves. The League reception guards prevent access to unimplemented later
  routes; the eastern guard names Johto and moves the player back to the right.
- Daisy describes Blue as a new trainer, not a gym leader. The Trainer House
  and gym NPCs no longer repeat the same gym-closed message.
- Long custom dialogue scrolls properly instead of appearing cut off.

### Blue, starters and rare Pokémon

- Choosing Eevee gives Blue Psyduck; choosing Psyduck gives him Eevee.
  For new Togepi games, he randomly chooses Psyduck or Eevee and gets the
  opposite gender to your Togepi. His choice is saved, not rerolled each battle.
- The early Route 22 encounter uses Yellow's levels: **Spearow 9 and Blue's
  chosen starter 8**. This team does not scale dynamically with badges.
- Newly generated Pokémon have a base shiny chance of **1 in 4,096**. Carrying
  the Shiny Charm raises it to **1 in 2,048**. One Charm is available in the
  bedroom PC for testing; its current icon is borrowed from Cleanse Tag.
- Player and Blue starters each have an independent **1 in 16,384** bonus
  chance for six perfect IVs. Other rolls use normal random IVs. Being both shiny
  and perfect is possible. The earlier starter-only shiny odds were superseded.
- Starters can receive selected Hidden Abilities already supported by the
  Generation IV engine. This is not a complete later-generation ability system
  or a Hidden Ability update for every species.
- Newly generated members of the 17 existing Yellow/HGSS Legendary encounter
  species receive six perfect IVs: Articuno, Zapdos, Moltres, Mewtwo, Raikou,
  Entei, Suicune, Lugia, Ho-Oh, Latias, Latios, Kyogre, Groudon, Rayquaza,
  Dialga, Palkia and Giratina. This adds no new Legendary encounters and does
  not rewrite Pokémon already stored in saves.
- Several native shiny restrictions are removed, including supported gift,
  trade and special-generation paths. Externally supplied fixed-personality
  event gifts are not rewritten. Deliberately guaranteed shiny scenes remain.

### PC supplies and evolution testing

- The bedroom PC offers the player's PC services, not Pokémon box storage.
  Shared item storage starts with **one Potion and 95 Rare Candies**.
- An upgrade adds 95 each of Thunder, Water, Fire, Dawn, Dusk and Leaf Stones,
  plus NeverMeltIce as the Ice Stone substitute. Stored items persist and the
  supplies are not repeatedly duplicated.
- Extra item evolution options let Eevee become all seven of its Generation IV
  evolutions, and let Togepi become Togetic with a Dawn Stone. NeverMeltIce
  keeps its held-item effect while gaining an evolution use.
- Starting with prototype 0016, Psyduck evolves only with a Moon Stone. The
  earlier level-up and Water Stone methods remain only in older downloads.
- **Golduck is Water/Psychic.** Psyduck stays Water. Golduck's moves have not
  been changed yet.

### Route 2, Viridian Forest and Pewter

- Route 2 and the Forest use Yellow's grass encounters and weighted chances
  throughout the day. Forest trainers have Yellow's teams, levels and dialogue.
  This includes Yellow's rare level-9 Pidgeotto encounter.
- Forest pickups, Route 2's Moon Stone and HP Up, gatehouse conversations and
  signs are adapted to HeartGold's existing locations.
- Inherited Cut trees, Rock Smash rocks and Strength boulders are removed from
  Kanto's active events, except the two specifically requested Viridian trees.
  Yellow's required story gates remain part of the plan. Johto terrain is kept.
- Pewter's outdoor conversations and walking guides are adapted. Brock's gym
  uses Yellow teams: the junior trainer has Diglett and Sandshrew at level 11;
  Brock has Geodude 12 and Onix 14 with Yellow's moves.
- Winning awards the Boulder Badge and a Bide TM34. HeartGold's original
  Shock Wave TM34 remains separately available. In prototype 0015, teaching
  Bide still consumes its TM; reusable TMs are available starting with 0016.
- Pewter's houses, Mart, Center and museum conversions are complete in 0016.
  Route 3 is now converted; Mt. Moon and Route 4 are next.

## Added in published prototype 0016

These changes first appeared in 0016 and carry forward into the latest
download above. Earlier downloads retain their original behavior.

- Yellow conversations for Pewter's houses, Mart and Pokémon Center, while
  keeping HeartGold's healing, shop and PC services.
- Museum admission for 50 Pokédollars, a one-time Old Amber gift, and a new
  second floor for Yellow's upstairs visitors and exhibit conversations, using
  HeartGold's existing displays. Custom exhibit models are deferred after they
  caused a black screen in testing. The revised floor now loads in the DS
  emulator, with working stairs in both directions.
- A correction to Brock's interaction sound command.
- Reusable TMs, including Bide, through the normal teaching system.
- Rare Candy use at level 100 can trigger the next eligible **level-up**
  evolution without raising the level. Friendship, time, location and other
  requirements still apply. B can cancel the normal evolution scene. No eligible
  evolution means no candy consumed.
- Psyduck evolves **only with a Moon Stone**. Its level-33 and Water Stone
  methods are removed. Rare Candies no longer evolve it.
- Stone evolutions remain usable at level 100, including Psyduck's Moon Stone
  and the existing Eevee/Togepi item options.
- Simpler fixes and Pewter event checks take priority before the more complex
  interfaces and campaign systems.
- 0016 did not include bulk Rare Candy selection. Prototype 0018 now includes
  the quantity picker, intermediate moves and one final evolution check.

The 0016 build passed 212 automated checks, including Moon Stone
evolution, removal of Psyduck's earlier methods, and existing stone evolution
at level 100. The revised museum also passed 17 focused Pewter checks; both stair transitions
worked in a DS emulator, and Old Amber was awarded exactly once with repeat
dialogue. The local downloader reproduced the verified ROM with its four-digit
filename.
These checks are not a complete playthrough of the full campaign.

## Release history

New checkpoints use four digits, beginning with **0016**. Earlier labels in the
chart also use four digits; their existing download URLs and files stay valid.

Each row describes what that version added; later versions include earlier
changes and sometimes correct or replace them. The sections above describe the
current rules, so older details should not be mistaken for today's behavior.

Dates and AM/PM times for 0001–0015 come from the recorded release commits,
converted to Eastern Time (America/New_York). They are the best available release
records; the exact GitHub push or hosting activation times were not recorded.
Prototype 0009 uses the intro release, following the withdrawn shop experiment.
Checkpoint 0016 and future checkpoints use the recorded successful publication
push date and time.

| Checkpoint | Made live (Eastern Time) | Main changes |
| --- | --- | --- |
| 0001 | Oct 8, 2026 · 8:41 PM EDT | First Android testing patch and instructions; early starter and Pallet-opening experiments. |
| 0002 | Oct 8, 2026 · 10:56 PM EDT | Pallet opening with protected HeartGold event assets, starter selection and follower tests. |
| 0003 | Oct 9, 2026 · 12:40 AM EDT | Bounded Yellow opening, intro rival naming and low-level Route 1 setup. |
| 0004 | Oct 9, 2026 · 6:50 AM EDT | Visible Oak escort/capture scene, three physical starter balls, immediate follower, Blue opening, starter properties and bedroom item storage. |
| 0005 | Oct 9, 2026 · 12:37 PM EDT | Psyduck swimming title screen and project logo. |
| 0006 | Oct 9, 2026 · 1:11 PM EDT | PC evolution supplies and additional item evolution choices. |
| 0007 | Oct 9, 2026 · 3:18 PM EDT | Mom's Running Shoes, Route 1 travel, cashier escort, Oak's Parcel, delayed National Pokédex and Viridian Center item storage. |
| 0008 | Oct 9, 2026 · 5:40 PM EDT | Center doorway fix, removal of the extra cashier after pickup, upper-cashier shopping and Poké Ball sales. |
| 0009 | Oct 9, 2026 · 7:42 PM EDT | Shiny Eevee introduction and Blue's full portrait on intro/confirmation screens. |
| 0010 | Oct 9, 2026 · 9:45 PM EDT | Old man's catching lesson, Oak collecting visible Pokédexes, corrected leftover starter-ball text. |
| 0011 | Oct 9, 2026 · 11:59 PM EDT | Old man's center-lane placement, Blue portrait moved to the touch-screen panel, aligned Eevee/sparkles. |
| 0012 | Oct 10, 2026 · 1:02 AM EDT | Persistent side Cut trees, granddaughter moving aside, cashier Pokégear/Map reward, western warning guard and temporary barrier removal. |
| 0013 | Oct 10, 2026 · 3:42 AM EDT | League guard fixes, early Route 22 Blue battle, exact level-6 lab reward, automatic Oak Poké Balls, dialogue repairs, fair rival starter rolls, global shiny odds, Shiny Charm and scoped Legendary IV rules. |
| 0014 | Oct 10, 2026 · 4:19 AM EDT | Route 2 and Viridian Forest encounters, trainers, items and conversations; removal of inherited Kanto HM terrain gates. |
| 0015 | Oct 10, 2026 · 5:36 AM EDT | Pewter outdoor events, Brock's gym/Boulder Badge/Bide TM, Water/Psychic Golduck. |
| 0016 | Oct 10, 2026 · 1:14 PM EDT | Pewter interiors, two-floor museum/Old Amber, reusable TMs, eligible level-100 Rare Candy evolution and Moon Stone Psyduck. |
| 0017 | Oct 10, 2026 · 4:29 PM EDT | Route 3: eight Yellow trainer teams, encounters, dialogue and post-Brock access. |
| 0018 | Oct 10, 2026 · 10:27 PM EDT | Mt. Moon: Yellow trainers/encounters, fossils, Jessie/James, rewards and Center services; bulk Rare Candy quantity picker. |
| 0019 | Oct 11, 2026 · 12:01 AM EDT | Route 4: Yellow encounters, optional Lass and reusable Whirlwind; working A-button signs, visible Forest boards, solid item balls and carried-save NPC refresh. |
| 0020 | Oct 11, 2026 · 12:55 AM EDT | Testing travel: two-way Route 4 return crossing and free HM02 Fly at Celadon’s third-floor TM counter; outdoor Fly needs no badge. |
| 0021 | Oct 11, 2026 · 10:30 AM EDT | Cerulean’s initial Yellow visit, Bike Voucher exchange and corrected Pewter guide escort; startup repair. Later save issues are corrected in 0022. |
| 0022 | Oct 11, 2026 · 1:46 PM EDT | Saved quest/reward repair, cleared stale Viridian NPCs, Kanto-first Trainer Card and PC Friendship Charm. |
| 0023 | Oct 11, 2026 · 10:47 PM EDT | Nugget Bridge, Charmander and reusable Thunder Wave; correct Blue bridge approach; Mt. Moon fossil rendering and mandatory guard/exit battles. |
| 0024 | Oct 12, 2026 · 02:18 AM EDT | Yellow’s Route 25, reusable Seismic Toss, hidden Ether/Elixir, Bill’s visible separation scene and automatic S.S. Ticket. |
| 0025 | Oct 12, 2026 · 03:53 AM EDT | Visible bridge trainers, a working Nugget Bridge board, Bill’s visible PC, and Cerulean’s rear-house/Rocket/Dig event. **Latest published patch.** |

[Detailed release notes and verification records](https://github.com/ThatAnarchyDude/corvus-workshop/tree/d40c17fb9e721305bedf0781e00f1a11ce5cfe7c/yellow-heartgold)

## Added in published prototype 0017

- Route 3 has Yellow's eight trainer teams at levels 9–14, explicit Yellow moves,
  and complete battle and post-battle dialogue. Trainers use native HeartGold
  approaches, battles, rewards and defeat flags, at existing route positions.
- Grass encounters are Spearow, Mankey, Sandshrew and Rattata at levels 8–12,
  preserving Yellow's slot probabilities across morning, day and night.
- The sign and resting traveler use Yellow conversations. The PC tip says
  **30 Pokémon per box**, matching HeartGold's capacity.
- Pewter's east exit opens after Brock's Boulder Badge. The pre-Brock escort
  remains. No additional terrain barriers are added.
- Original HeartGold route geometry and warps remain. Its original trainer and
  item events are archived; Yellow has no Route 3 item pickups.
- Existing Blue teams remain unchanged pending the owner's future team plan.

All **218 automated tests passed**. The browser downloader rejected incorrect
input and generated the verified ROM with its four-digit filename. DS emulator
checks loaded a normal save carried from 0016, crossed the post-Brock exit in
both directions, and won the shorts Youngster's battle against Rattata 11 and
Ekans 11. The defeat flag and post-battle dialogue were checked. Private native
commands prepared the battle test save; those grants are absent from the release.
Not all eight battles or the complete campaign have been playtested.

Normal saves are carried forward for focused new-area checks; opening changes
still receive fresh-game tests when needed. Mt. Moon is being converted and Route 4 remains unconverted:
their native exits remain available, but their events are outside this checkpoint.

## Added in published prototype 0018

Published October 10, 2026, 10:27 PM EDT. This cumulative patch includes every earlier checkpoint;
prototype 0017 and all older downloads remain unchanged.

**Bulk Rare Candies:** choose the amount with the quantity picker, apply the
candies, process moves from each intermediate level, then check evolution once
at the end. Normal four-move replacement choices still appear. Cancelling the
picker uses no candies, and only useful candies are consumed. Eligible level-100
level-up evolutions remain supported. Native testing raised Bulbasaur from
level 14 to 17, offered Take Down, then evolved it once into Ivysaur; cancelling
the final evolution also worked.

**Mt. Moon:** Yellow's low-level cave encounters, trainer teams and dialogue,
the Super Nerd's fossil battle, one exclusive Helix or Dome Fossil choice,
and Jessie and James's level-14 Ekans, Meowth and Koffing ambush. The fossil
props look different, Jessie and James have separate overworld sprites and
Yellow's paired battle portrait, and both visibly leave after defeat. Their
Rocket battle music, transition and prize money are preserved. HeartGold's
cave layout is retained without adding HM terrain obstacles.

**Rewards and services:** the nearby Pokémon Center heals Pokémon, supports
shared player PC storage, and sells one level-5 Magikarp for 500 Pokédollars.
Cave rewards include Potions, a Rare Candy, Escape Rope, Moon Stones, Ether,
HP Up and reusable Water Gun/Mega Punch TMs. Existing HeartGold TMs remain.

**Checks:** 263 regression tests passed before the final trainer-name/music
corrections, followed by five passing focused checks on the final code. Native
emulator checks cover both fossil choices, the Rocket battle/departure, rewards,
TM teaching, a deeper-cave encounter, Center services and the exit to Route 4.
Normal saves were carried forward, saved in-game and freshly reloaded. Water Gun
remains learned and its TM retained; the Helix/HP Up run reloads on Route 4 with
the Rocket quest complete. The browser produced exactly the verified DS file
and rejected an incorrect input file.

Not every optional battle or encounter slot has been individually playtested,
and audio playback has not been audited by ear. Route 4 remains unconverted.
Back up your ordinary save before switching versions; emulator save states
must stay with the exact ROM that created them.

[Prototype 0018 download page](https://raw.githack.com/ThatAnarchyDude/corvus-workshop/3a18894189a390ba86279a75a097f6b16252e331/psyduck-yellow/prototype-0018/index.html)

## Added in published prototype 0019

Published October 11, 2026, 12:01 AM EDT. This cumulative patch includes the earlier
checkpoints. Previous downloads remain available separately.

**Signs and items:** press A to read Kanto signs. Walking toward them no longer
opens their text automatically. Route 2 signs match their visible boards, and
Viridian Forest has six visible boards with Yellow’s tips. Ground item balls
block walking until collected; their empty tiles become walkable afterward.

**Route 4:** Yellow’s Spearow, Mankey, Sandshrew and Rattata encounters at levels
8–12, the route sign and Geodude conversation, and a reusable TM04 Whirlwind
pickup. The optional Lass has two Paras and one Parasect at level 31, as she
does in Yellow, and stands off the main eastbound path. HeartGold’s existing
terrain and warps remain; no new HM obstacles were added.

**Save carryover:** testing began with the last ordinary 0018 save, retaining
Golduck, the Helix Fossil choice, HP Up and completed Mt. Moon quest. A one-time
refresh prevents HeartGold’s old Route 4 trainers from returning through saved
NPC records. Whirlwind collection and the updated NPC state survived a normal
in-game save and fresh boot of the final release.

**Checks:** 275 regression tests passed before the last NPC-position correction,
then 12 focused tests passed on the final release. Emulator checks covered
A-button signs, solid/collected items, the route walk and TM pickup, the optional
Lass battle opening, the complete Geodude conversation and normal-save reloads.
The browser rejected incorrect input and produced exactly the verified DS file.
The full optional Lass battle and every encounter slot have not been individually
playtested. Audio has not been audited by ear. Cerulean City remains unconverted.

[Prototype 0019 download page](https://raw.githack.com/ThatAnarchyDude/corvus-workshop/732edbaea0dfbe33dc038db31747b173a21d1f27/psyduck-yellow/prototype-0019/index.html)

## Agreed plans that are not finished features

- Eventually vary Blue’s teams according to the evolution chosen for the
  player’s starter Eevee, including an unevolved Eevee. This waits for the
  owner’s complete team plan; current teams remain in place.

- Continue Yellow's Kanto campaign through Giovanni's eighth badge, then the
  remaining adventure. Route 24 and Route 25 follow Cerulean’s initial visit.
- Give every Generation IV species an obtainable path, and complete later
  gyms, towns, dungeons, Rocket events, gifts and services.
- When later battles require Blue's evolved Eevee: use Jolteon if the player
  originally chose Togepi, or Umbreon if the player chose Psyduck. These later
  battles have not been scripted yet.
- Add Johto as post-game. Preserve its existing maps/terrain and Silver's
  identity, use a default name for Silver, and retain HeartGold's Johto starter
  selection for a later Johto starter gift.
- Scale Johto gym battles by challenge order, starting above the strongest
  League challenger and ending with a full level-100 team, preserving gym types.
- Preserve HeartGold's original Kanto events for later adaptation into Johto;
  their final locations and story timing are undecided.
- Adjust Golduck's moves after Kanto is complete. Do not treat this as already
  implemented.

## How testing and updates work

Published patches are cumulative and kept separately. This page is the living
summary: its public URL stays the same as new progress is recorded. GitHub's
file history shows earlier versions of the log.

Checks include automated game-code/script tests, selected desktop DS emulator
scenes, normal saving/reloading, and verification that the browser builds the
expected playable file. The owner has also tested earlier prototypes. This
does not establish a complete campaign playthrough, coverage of every emulator,
or audible verification of every music/sound change. Specific limits are recorded
in each release's detailed notes.

Back up ordinary saves before moving between prototypes. Emulator save states
are different and should not be transferred between builds. The project is an
unofficial fan modification; the public downloads distribute patches, not full
commercial game ROMs. Work proceeds during active development sessions.

## Added in published prototype 0020

- Walk both ways through the westernmost tile of Route 4’s final ledge, immediately beside the trees, to return toward Mt. Moon from Cerulean. The existing ledge artwork remains.
- Buy HM02 Fly for zero Pokédollars at Celadon Department Store’s third-floor TM counter. Its other TMs stay available. Teach Fly to a compatible Pokémon normally.
- Fly outdoors without a badge during testing; destinations still need to have been visited. Other field moves and story restrictions retain their normal checks.
- Native emulator checks verified the return crossing, free purchase, teaching Fly, flying to Celadon’s Center, and normal save/reload with HM02 retained. Six focused tests and the browser download/hash checks passed.
- Prototype 0021 will resume Cerulean’s Yellow campaign conversion.

[Prototype 0020 download page](https://raw.githack.com/ThatAnarchyDude/corvus-workshop/28b5fd7b8dd7e5311d0c182b5d047f91ffca451b/psyduck-yellow/prototype-0020/index.html)

## Added in published prototype 0021

- Misty uses level-18 Staryu and level-21 Starmie. Her gym trainers match Yellow’s levels. Winning gives the Cascade Badge and reusable TM11 BubbleBeam; Cascade also permits Cut at a suitable tree.
- Blue approaches visibly at the north bridge and uses Spearow, Sandshrew, Rattata and his saved starter choice. He walks away after the battle.
- Melanie gives a level-10 Bulbasaur when your current lead has at least 147 friendship and there is room in your party. A Pikachu is not required.
- The Bike Shop offers Yellow’s unaffordable price and exchanges a Bike Voucher for one Bicycle. Vermilion’s fan club will provide the voucher in a later area checkpoint. Its interior is a separate copy of HeartGold’s bike-shop assets; Johto’s shop is unchanged.
- Cerulean’s Center includes normal healing and Player PC item storage. Its Mart keeps HeartGold’s sales rules.
- Pewter’s guide stands centrally, stops all six exit lanes before Brock and escorts around scenery to the gym. His manual interaction approaches are also corrected.
- An unpublished candidate’s startup problem was repaired. Sixteen focused checks pass, and browser output matches the verified release. Native checks include the guide, voucher/save/reload, Bulbasaur gift, Misty battle and rewards, Blue’s battle and departure, Center healing and Player PC storage menus. Later testing found that the save checks missed an invalid flag-storage boundary. Prototype 0022 corrects it; retained items alone had not proved that the reward flags were safe.
- Private battle test saves used temporary strong Pokémon to check reward events efficiently. Those grants are absent from the released game.

[Prototype 0021 download page](https://raw.githack.com/ThatAnarchyDude/corvus-workshop/876971401fd392cad83d2230842f086e236925bc/psyduck-yellow/prototype-0021/index.html)

The owner’s reports of gatehouse NPCs inside counters and occasional transition sprite glitches remain recorded for investigation. Their exact locations or causes have not been confirmed.

### Next: prototype 0023

Continue the southbound Route 5 campaign. The requested friendship-testing item is available in 0022.

### Future dialogue review

The owner will provide a Current Dialogue → Expected Dialogue list. Broader dialogue revisions are deferred until that list is available.

## Added in published prototype 0022

Published Oct 11, 2026 · 1:46 PM EDT.

- Fixed two save problems: older custom completion markers could be cleared each day, and new Cerulean markers extended past HeartGold’s saved flag storage. Earlier tests missed these cases.
- Recovery restores the parcel/Pokédex and Viridian event states when retained progress supports it. A fresh game keeps the original early quest requirements. Saved NPCs that should be hidden are removed on Continue.
- Brock recognizes retained Bide as already awarded; Misty’s BubbleBeam and the Bicycle receive the same recovery treatment. Existing items are kept.
- Kanto’s leaders and badges appear above Johto’s on the Trainer Card. Actual saved badge identities are unchanged.
- Withdraw the Friendship Charm from the bedroom PC to maximize friendship for every non-Egg party Pokémon. If PC storage is full, withdraw a stack, close it and reopen it. Other evolution requirements still apply.
- 44 focused checks passed. Native emulator checks covered a parcel-complete 0020 save transfer, recovery of reset symptoms, another normal save/reload, Brock giving advice without another Bide, maximum friendship persisting after reload, and the swapped badge display. Browser output matches the verified build. These are focused checks; the owner’s actual save and Android emulator were not part of this run.

Back up the normal save, use Continue, and save again after loading 0022. Recovery cannot reconstruct erased history that has no remaining evidence. All previous patch pages remain available unchanged.

[Prototype 0022 download page](https://raw.githack.com/ThatAnarchyDude/corvus-workshop/0a1887b1ef80c3980576b1ff0793191b736d1859/psyduck-yellow/prototype-0022/index.html)

### Planned save-editor compatibility

PKHeX Core 26.08.26 recognizes prototype 0022's HeartGold save format. Copied
prepared saves retained Pokédex access and parcel progress after exporting and
loading through Continue. Further tests preserved Hidden Abilities for all 12
supported species. Psyduck, Eevee and Togepi retained their Hidden Abilities and
project shiny status in-game; an edited PC item stack also survived Continue.

The experimental plugin now edits party slots directly because PKHeX's normal
Generation IV editor can replace a custom ability with a standard ability.
Apply project abilities after other Pokémon edits, then export. The plugin
shows our shiny status and player PC items, and supports PC stack edits.
It leaves official legality checks and stock item/species displays unchanged.

[Download experimental plugin 0.1.0 and read its instructions](tools/pkhex-plugin/0.1.0-experimental/README.md).
The download contains the DLL, plugin source, build instructions and GPL license;
it includes no ROMs or saves. Use PKHeX 26.08.26 and a backup copy of a save.

The actual PKHeX plugin loader and Windows interface checks passed on
[GitHub Actions](https://github.com/ThatAnarchyDude/corvus-workshop/actions/runs/38168315938).
A complete manual editing session still needs testing. The data tests used
prepared fixtures, not the owner's actual save or every possible game state.
The upstream license permits modification and distribution under GPL terms,
including source availability and preserving notices.

[Compatibility findings and source](https://github.com/ThatAnarchyDude/corvus-workshop/tree/7137a96a526306225def58c26095597f752e22b1/yellow-heartgold/pkhex).
The project now has separate public repositories for the tools:

- [PKHeX plugin source and instructions](https://github.com/ThatAnarchyDude/psyduck-yellow-pkhex-plugin)
- [Standalone experimental plugin release](https://github.com/ThatAnarchyDude/psyduck-yellow-pkhex-plugin/releases/tag/v0.1.0-experimental)
- [PKHeX upstream fork](https://github.com/ThatAnarchyDude/PKHeX-Psyduck-Yellow)

The fork retains the upstream application and now includes a separate Android
save editor. Windows custom editing features live in the plugin. The plugin repository includes GPL source, build instructions
and automated Windows checks. Its fresh Windows build and loader/interface
tests passed before the first standalone experimental release was published.
Follow these repositories for further tool work.
This investigation takes place before campaign work on prototype 0023.


## Android save editor and bedroom-start testing save

Published: October 11, 2026 at 06:10 PM EDT.

The first experimental Android editor is available for Psyduck Yellow and
HeartGold normal saves. Open a `.dsv` or 512 KB `.sav`, edit party levels,
friendship, IVs and supported abilities, then export a separate copy. It uses
Android's file picker and works offline. Keep an original backup. This first
version does not yet include box editing, item editing, Pokemon creation or
all of the desktop application's tools.

[Download Android editor 0.1.0](https://github.com/ThatAnarchyDude/PKHeX-Psyduck-Yellow/releases/download/android-v0.1.0-experimental/Psyduck-Save-Editor-0.1.0.apk).
[ZIP alternative for downloads that stall on the APK](https://github.com/ThatAnarchyDude/PKHeX-Psyduck-Yellow/releases/download/android-v0.1.0-experimental/Psyduck-Save-Editor-0.1.0-Android.zip).
Extract the ZIP using My Files, then tap the APK inside. It contains the same
signed application; no existing release files were replaced.
[Source, license and instructions](https://github.com/ThatAnarchyDude/PKHeX-Psyduck-Yellow/tree/master/Android).

Save-data checks passed 54 assertions. An Android 16 emulator also passed
installation, opening a save, changing a level, exporting and checking the
exported save. The owner's physical phone has not yet been tested.
[Build and Android interface verification](https://github.com/ThatAnarchyDude/PKHeX-Psyduck-Yellow/actions/runs/38178129659).

A separate testing save skips the intro and starts at the first arrival in
the player's bedroom in prototype 0022. The player is a boy named GOLD and
the rival is BLUE. No starter, badges, Pokedex or parcel progress has been
obtained. It was saved through the normal in-game menu and verified by a
fresh boot through Continue. Both file formats also passed the Android
editor's import/export checksum checks.

- [Download bedroom-start .dsv](https://github.com/ThatAnarchyDude/PKHeX-Psyduck-Yellow/releases/download/android-v0.1.0-experimental/prototype-0022-bedroom-start.dsv)
- [Download equivalent .sav](https://github.com/ThatAnarchyDude/PKHeX-Psyduck-Yellow/releases/download/android-v0.1.0-experimental/prototype-0022-bedroom-start.sav)
- [Download ZIP with both formats and instructions](https://github.com/ThatAnarchyDude/PKHeX-Psyduck-Yellow/releases/download/android-v0.1.0-experimental/prototype-0022-bedroom-start.zip)

Back up the emulator's existing save before importing one of these files;
then select Continue. No ROM is included. These save downloads are release
attachments, not files in Git history, and do not replace any earlier patch.
Compatibility of this specific testing save with other prototypes is unverified.


### Android editor 0.1.1 compatibility update

Published: October 11, 2026 at 06:36 PM EDT.

The owner successfully downloaded 0.1.0 using the ZIP alternative, but the
app closed immediately on their Samsung Android 16 phone. The exact crash
cause is still unconfirmed because a device crash log is not available.

[Download the new 0.1.1 ZIP](https://github.com/ThatAnarchyDude/PKHeX-Psyduck-Yellow/releases/download/android-v0.1.1-experimental/Psyduck-Save-Editor-0.1.1-Android.zip).
Extract it, then tap the APK to update the existing app. The original release
files remain available. This update uses a more conservative runtime setup
and includes a Share startup diagnostics button. Reports contain device and
runtime information, not game saves; sharing is controlled by the user.

The build, APK signature, update certificate and 16 KB packaging checks
passed. [Android 16 automated checks also passed](https://github.com/ThatAnarchyDude/PKHeX-Psyduck-Yellow/actions/runs/38180556331), including five cold launches,
diagnostic sharing, opening a save, editing a level and validating the exported
copy. These emulator results do not establish a fix for the owner's phone;
physical-device confirmation is still needed.


### Android editor 0.1.2: party management and held items

Published: October 11, 2026 at 07:43 PM EDT.

The owner confirmed that 0.1.1 works on their Samsung phone. Version 0.1.2
keeps that startup configuration and adds customized Pokemon creation, proper
party size updates, party removal, held-item editing and four-move editing.
Choose among all 493 Generation IV species, then customize level, gender,
nature, shiny status, IVs, friendship, ability, moves and held item.

[Download Android editor 0.1.2 ZIP](https://github.com/ThatAnarchyDude/PKHeX-Psyduck-Yellow/releases/download/android-v0.1.2-experimental/Psyduck-Save-Editor-0.1.2-Android.zip).
Extract the ZIP and tap the APK to update the existing app. Export an edited
copy and keep the original save backed up. Earlier releases remain available.

Party size follows the actual members, up to six; removal closes the gap and
cannot remove the last member. Removing a Pokemon does not move it to a PC
box. Held items are searchable by name or ID; None clears an item. Key items,
HMs and mail cannot be newly assigned as held items. Created Pokemon and
chosen moves are for customized play/testing, with no promise of official
encounter legality. Party changes preserve quests and Pokedex progress.

The save model passed 94 assertions. A zero-party bedroom save also exported
correctly with six members without changing quest or Pokedex state. A DS
emulator loaded a separate edited save through Continue and displayed all
three members, including the new female shiny Eevee holding Leftovers.
[Android 16 interface tests passed](https://github.com/ThatAnarchyDude/PKHeX-Psyduck-Yellow/actions/runs/38184727927): five cold launches, party addition/removal,
held-item assignment, move editing and validated save export. Signature,
update certificate and 16 KB packaging checks passed too. The new interface
still needs the owner's phone test.

### Prototype 0023: Nugget Bridge and Mt. Moon corrections

Published: October 11, 2026 at 10:47 PM EDT.

The bridge’s five contest trainers, optional grass trainer and Rocket recruiter
use Yellow’s teams, levels, moves and dialogue. Beat all five for one Nugget,
then the recruitment battle. Losing permits a retry without another Nugget.
Damian gives one level-10 Charmander; make room in your party first. The solid
item ball gives reusable TM45 Thunder Wave. Grass uses Yellow’s species and
levels during morning, day and night. Blue’s approach covers the bridge lanes
at the correct height and keeps his saved starter.

The extra figure near the fossils came from incorrect fossil rendering
settings. Both fossils now display as items. The guard automatically stops
you for his battle before fossil selection; an early exit attempt starts his
battle before any fossil reminder. Jessie and James wait to the left of the
southern opening, walk up for their ambush after a fossil is chosen, and walk
to the exit after defeat. Side approaches along the bottom wall are covered
too. The map terrain and warps remain unchanged.

Normal saves preserve the rewards, party and National Pokédex through Continue.
The automated checks passed 37 tests, and the browser patcher reproduced the
expected DS file. Native checks used private prepared saves, including staged
contest wins and a test Pikachu for TM teaching; these are focused checks, not
a complete campaign difficulty test. Private test grants and transports are
excluded from the prototype. Android game testing remains deferred.

A new [30-second recording with game audio](https://raw.githack.com/ThatAnarchyDude/corvus-workshop/main/psyduck-yellow/playtests/index.html) shows the fossil
rendering and automatic guard scene. Earlier recordings and patches remain.
[Route 24 details](https://github.com/ThatAnarchyDude/corvus-workshop/blob/main/yellow-heartgold/ROUTE24.md),
[Mt. Moon corrections](https://github.com/ThatAnarchyDude/corvus-workshop/blob/main/yellow-heartgold/MTMOON-CORRECTIONS.md),
and [verification](https://github.com/ThatAnarchyDude/corvus-workshop/blob/main/yellow-heartgold/validation-prototype-0023.json)
are available for reviewers.

### Prototype 0024: Route 25 and Bill

Published: October 12, 2026 at 02:18 AM EDT.

Route 25 keeps HeartGold’s terrain and gains Yellow’s nine trainer teams, levels,
moves and conversations. Grass uses Yellow’s species and levels throughout the
day. A solid item ball above the Camper gives reusable TM19 Seismic Toss;
Thunder Wave remains TM45. Yellow’s hidden Ether and Elixir use the normal
A-button pickups and Dowsing behavior. The Sea Cottage sign requires A.

Bill begins combined with a Pokémon and walks into the left chamber after
asking for help. Use the PC on the left wall to start the separation machine,
with game sounds and a brief flash. He walks out of the right chamber and
automatically offers the S.S. Ticket. A full Key Item pocket permits a later
retry; receiving the ticket cannot be repeated. His PC later shows his favorite
Eevee family with portraits and cries. Bill’s completion opens the existing
Cerulean police gate; the Rocket/Dig follow-up is the next checkpoint.

Normal Save/Continue retained Bill’s completion, one S.S. Ticket, the party,
parcel progress and National Pokédex. All 29 focused/regression tests passed,
and the browser download reproduced the expected DS file. These checks used
private prepared saves and do not constitute a complete nine-trainer difficulty
playthrough. No private test transports or Pokémon grants are in the release.
Johto terrain and earlier releases remain unchanged. Later-generation Seismic
Toss compatibility uses HeartGold’s Brick Break eligibility; Generation I
compatibility follows Yellow.

[Watch the new 40-second recording with sound](https://raw.githack.com/ThatAnarchyDude/corvus-workshop/main/psyduck-yellow/playtests/index.html),
[read Route 25/Bill details](https://github.com/ThatAnarchyDude/corvus-workshop/blob/main/yellow-heartgold/ROUTE25-BILL.md),
or [review the checks](https://github.com/ThatAnarchyDude/corvus-workshop/blob/main/yellow-heartgold/validation-prototype-0024.json).

The owner reported a freeze in Android melonDS while crossing northern Route 2
and Cerulean in 0023. Their PC DeSmuME comparison did not freeze, and they asked
to park the report and continue. The cause remains unconfirmed; transferring
a save has not been established as the cause.


### Next: trainer visibility, then the returning Cerulean quest

The owner’s new screenshots show Nugget Bridge trainers appearing and
disappearing when the player is nearby. Similar behavior affects other added
trainers. Investigating and fixing that is the first priority for 0025, before
continuing the robbed-house/Rocket/Dig event. The released 0024 patch remains
unchanged; the visibility issue has not yet been fixed.

### Prototype 0025: visible bridge trainers and the stolen Dig TM

Published: October 12, 2026 at 03:53 AM EDT.

The first three Nugget Bridge trainers now appear before you cross from
Cerulean into Route 24. HeartGold’s neighboring-map actor system keeps them
visible during an approach and retreat, including after loading an older
normal save. Their ordinary trainer battles remain intact. This fixes the
confirmed boundary issue; focused checks of another added Route 25 trainer
also showed normal visibility and sight-based interaction. Other rendering
reports can still be investigated if they recur.

The board west of the southern bridge entrance now reads ROUTE 24, NUGGET
BRIDGE, and “Five trainers await your challenge!” with the A button. Bill’s
PC now has a visible HeartGold computer terminal at its existing interaction
spot. It still operates the separation machine and his later collection menu.

After helping Bill, enter Cerulean’s robbed house and use its new rear-wall
passage. The Rocket stops adjacent approaches and battles with Yellow’s
level-17 Machop and Drowzee. Winning returns one reusable TM28 Dig. He walks
away afterward; a full TM pocket permits a reward retry without another
battle. Losing does not finish the event. Its completion and reward survive
normal Save/Continue, and the rear entrance cannot skip Bill’s earlier gate.

All 31 focused/regression checks passed. Native DeSmuME checks confirmed
older-save loading, bridge approaches and boundary transitions, A-button sign
text, Bill’s visible PC and separation, the Rocket battle/reward/departure,
both rear-house transitions and saved completion. The browser patcher
reconstructed the expected playable file and rejected an earlier prototype
as its input. Prepared private saves were used; these checks do not establish
normal campaign difficulty or exhaustive emulator compatibility.

The two new recordings play with sound. Small recorder audio-clock drift is
aligned without changing pitch, and that adjustment is recorded in the clip
log. Original soundtracks, earlier patches and earlier recordings are retained.
Johto terrain and archived HeartGold events remain unchanged. Private ROMs,
saves, raw RAM and test transports are excluded from this publication.

[Watch the recordings with sound](https://raw.githack.com/ThatAnarchyDude/corvus-workshop/main/psyduck-yellow/playtests/index.html),
[read the checkpoint details](https://github.com/ThatAnarchyDude/corvus-workshop/blob/main/yellow-heartgold/CERULEAN-DIG-VISIBILITY.md),
or [review the checks](https://github.com/ThatAnarchyDude/corvus-workshop/blob/main/yellow-heartgold/validation-prototype-0025.json).

Route 5 is next. The owner’s broader dialogue list and Blue teams reacting to
the player’s Eevee evolution remain future work. Android editor development
is paused, and the earlier melonDS movement-freeze report remains parked
without a confirmed cause.


## PC development resumed — October 12, 2026

Prototype **0025 remains the latest published playable patch**. A new local 0026
build is in development; it is not yet a finished or downloadable checkpoint.

The target is now explicit: rebuild Yellow’s Kanto layout and adventure using
HeartGold’s DS graphics and systems, then open Johto after the first Elite Four
victory and Hall of Fame. Earlier areas will be checked where their maps still
follow HeartGold. Johto’s existing maps and gameplay will be preserved. The approved
starter choices, shiny odds, bedroom PC supplies, Water/Psychic Golduck and custom
evolution methods remain intentional. The complete Oak introduction and player/rival
naming screens are locked to the owner’s supplied 0025 version.

Blue remains the Kanto rival, without a Leader title, before the first Hall of Fame.
Giovanni remains Team Rocket’s leader and Viridian Gym’s leader during that campaign;
Blue’s gym takeover follows afterward. These later events are planned, not implemented.
Suitable color Jessie/James overworld and battle sprites are being researched.

Route 5’s first development build now has Yellow’s encounters throughout the day,
its Underground Path sign and no inherited outdoor NPC. The Kanto Day Care is being
connected to HeartGold’s native services. The owner has approved sharing its deposited
Pokémon and interactions with Johto’s existing Day Care, while leaving that facility
unchanged. A private test reached the Kanto house, selected a Pokémon and deposited it;
withdrawal, saving/reloading and egg handling still need checks. Yellow’s route layout,
correct Day Care placement and the Saffron guard’s drink roadblock are still unfinished.
Six focused automated checks pass; this is not a full campaign playthrough.

The local build tools and DS emulator are working. A copy of the owner’s latest save
loaded through Continue; the original was left untouched. A private live viewing link
now carries both DS screens and game audio. A slow video conversion was corrected,
and the owner reported much smoother playback. The private link is temporary and
requires the PC and streaming processes to stay online; it is not a public viewing page.

Each completed prototype update will include a labeled gameplay test recording
here, alongside its playable patch link. Prepared saves or test-only setup will be
identified, and earlier checkpoints and recordings will remain available. No new
0026 completion recording or playable patch is being claimed in this progress update.


## Prototype 0026 — local playable checkpoint, October 12, 2026

Prototype 0026 has been delivered to the owner’s RetroArch downloads, with a separate copy of the latest normal 0025 save. Originals remain untouched. This is an incremental Route 5 encounters and Day Care checkpoint; 0025 remains the latest public patch page until the new artifacts are published.

Route 5 now has Yellow’s weighted grass encounters throughout the day, its Underground Path sign and no inherited outdoor NPC. Its existing HeartGold house provides native Day Care interactions using the same deposited Pokémon as Johto. Separate native checks observed deposit, withdrawal with the 100-Pokédollar fee and a normal save/Continue reload preserving the entire Day Care save block. Egg handling is still untested. Johto resources, the supplied Oak introduction and naming screens, and approved customizations are preserved.

Six focused Route 5 checks pass. The cumulative patch was applied to a pristine USA HeartGold ROM and reconstructed the exact tested 0026 file. A new 40-second recording with real game music and stereo audio shows Continue into the Kanto Day Care and attendant dialogue. It uses a copied prepared save; it is not campaign difficulty evidence or a recording of the entire deposit/withdrawal cycle. The playable file and recording are linked in the owner’s desktop chat; public artifact publication remains pending.

Yellow’s Route 5 terrain and Day Care placement remain unfinished. Saffron’s drink roadblock is excluded from this checkpoint: a saved-variable collision with bedroom PC item slots was found during development. The gate source now uses a shared flag without that saved variable; native tests are still needed. Area-name banners on every transition and Blue’s phase-aware rival title also remain pending. Work continues toward the full Yellow campaign.

The live dashboard now places the upper DS screen on the left and the touch screen on the right. Video and audio pause while editing. The owner-posted viewing URL is unchanged; a proposed separation of public viewing from private controls awaits specific approval.


## Prototype 0026 — phone patching page published

[Create prototype 0026 on your phone or PC](https://raw.githack.com/ThatAnarchyDude/corvus-workshop/main/psyduck-yellow/prototype-0026/index.html) by selecting your original, unmodified USA HeartGold ROM. The page applies the cumulative modification patch locally and verifies the finished file; your ROM is never uploaded. Use the original HeartGold file, rather than 0025, as patch input. Earlier patch pages remain unchanged. The owner’s Windows file link timed out on the phone, so this restores the browser-based download workflow.

[Watch the new 40-second test recording with real game audio](https://raw.githack.com/ThatAnarchyDude/corvus-workshop/main/psyduck-yellow/playtests/prototype-0026.html). It shows normal Continue into the Kanto Day Care and attendant dialogue using a copied prepared save; it does not show a full deposit/withdrawal cycle or establish campaign difficulty. Separate native deposit, withdrawal/100 fee and normal-save preservation checks are recorded in the checkpoint notes. Egg handling is untested. Yellow’s Route 5 geometry, precise Day Care placement and Saffron drink gates remain excluded or unfinished in 0026.

The owner specifically approved public viewing with private controls. The existing live URL is unchanged and now grants viewing/audio only; a new private control credential stays local. Ten bridge checks pass, and remote checks confirm that viewing/audio work while public and anonymous game controls are rejected. Video/audio remain paused while editing. No ROMs, saves or private control credential were published.

## October 12 — connected Route 5 scenery in progress (private 0027)

Route 5 now has a private test build with seamless outdoor connections, HeartGold tree graphics at all 49 Yellow tree positions, and visible, joined cliff ledges. Yellow's spacing was shortened with the owner's approval while preserving its grass, ledges, doors and gate-required progression. The Underground Path sign opens correctly. Native gameplay checks show grass walking, southward ledge hopping and refusal to climb back north; actual testing was also shown on the existing live audiovisual feed.

All 52 focused Route 5 checks pass. The new scenery changes rendered terrain only: collision, events, executable code and other resources remain unchanged compared with the connected baseline. Johto and the supplied Oak introduction/naming screens remain preserved. A labeled 24-second native gameplay recording with real stereo game audio is saved locally for this private checkpoint.

0026 remains the latest released prototype. 0027 still needs fence/scenery finishing, gate interior and door-animation work, broader old-save and travel checks, and release patch verification. The next step is to finish those items before posting a new patching page and its recording. The live server and viewing tunnel remain connected; picture and sound pause between actual tests. No ROMs, saves or private controls are published by this update.

## October 13 — live viewing page repaired

The stream server was sending video and audio, but a JavaScript initialization error left the viewing page blank before it could draw the game screens. That error is fixed. Both screens now visibly render in the browser, sound initializes, and all 11 stream/dashboard checks pass, including a new test that executes the actual page script. Refresh the stream page to load the repair. The existing viewing URL is unchanged; public viewing and private controls remain separated.

This repair does not change the ROM. The server and viewing tunnel remain connected, with ordinary video/audio pauses between tests. The owner's requested five-minute viewing window was restarted after the browser repair.

## October 13 — natural Cerulean-to-Day Care access verified (private 0027)

The northern entrance needed alignment: HeartGold's stairs reach the side roads, while Yellow's central approach sits between them. Two small gaps in the first-row tree/fence boundary now connect those stairs to the central path. All 48 grass tiles, 40 ledges, doors, buildings and the southern gate roadblock remain intact; Cerulean's original map and Johto remain unchanged.

Continuous native tests now walk from either existing Cerulean entrance through Route 5 into Day Care without intermediate test transports. The actual live walk also completed that route. All 55 focused Route 5 checks pass. A labeled 49-second native recording with real stereo audio verifies Cerulean, Route 5 and Day Care; it stays local with this private checkpoint until release packaging.

0026 remains the latest released prototype. Remaining work includes fences, the northern visual seam, gate interior and door animation, broader save/travel checks, and the cumulative release patch/recording. The viewing server and tunnel remain connected, with the feed paused between actual playtests.


## October 13 — prototype 0026 bedroom report checked

A tester reported unreliable movement and a recurring black screen using standalone DeSmuME 0.9.13-4 under Linux Xvfb. The cause is still unconfirmed.

A clean run of the exact released 0026 ROM with our DeSmuME libretro core completed the supplied Oak/player/rival introduction, walked normally in the bedroom, used the stairs, and made a normal first-floor save. A fresh Continue boot loaded that save, and a separate direct-input test moved the player another tile. This does not rule out the tester's reported failure in their environment.

A local Linux test kit and separate fresh first-floor .dsv were prepared for comparison. The kit needs no Xvfb, contains no ROM, preserves its input save, and captures screenshots and actual stereo game audio. Its official core downloader verifies the same core used by development. Saves and private test artifacts remain local. Two opening-metrics checks and all eleven stream/bridge checks pass. Prototype 0026 remains the latest release.


## October 13 — complete offline Linux tester bundle

The requested local bundle now includes the Python runner, exact DeSmuME libretro core, explicit configuration, portable Python, pinned Pillow packages, offline setup and the separate fresh first-floor save. It contains no ROM or owner campaign save. Base Linux runtime libraries are checked at startup.

An extracted-copy test using the bundled Python and packages passed Continue and one-tile movement, captured both screens and real stereo audio, and preserved the supplied save. No Xvfb, pip or network download was required for setup. The bundle remains local for transfer to the tester. Prototype 0026 remains the release, and the standalone DeSmuME/Xvfb black-screen report remains open pending comparison.


## Prototype 0029 — Route 6 and Underground Path, October 13, 2026

[Create prototype 0029 on your phone or PC](https://raw.githack.com/ThatAnarchyDude/corvus-workshop/main/psyduck-yellow/prototype-0029/index.html). Select your original, unmodified USA HeartGold ROM; the cumulative patch is applied locally and your original is never uploaded. Back up normal saves and keep emulator save states with their exact ROM version. Earlier patch pages remain available.

Route 6 now connects to the native cities and has Yellow's six trainer teams, grass encounters and rod encounters. Native Underground rooms and hidden Full Restore/X Special rewards are retained. The northern entrance offers Cubone for RICKY, with the native trade followed by evolution into Machamp. Earlier Route 5 work and native interiors carry forward. Saffron's missing pavement textures are repaired.

The Soul Badge permits Surf in both Kanto and Johto, with Fog Badge retained as an alternative. Native full-screen location previews remember visits within each time period and return after a period change; repeated entries keep the small name banners. The supplied Oak introduction/naming screens, approved customizations and native interiors are preserved. Johto assets remain preserved; future changes are limited to necessary traversal/HM compatibility with Kanto-earned unlocks. The full Kanto campaign remains unfinished.

[Watch the 50-second recording with real game audio](https://raw.githack.com/ThatAnarchyDude/corvus-workshop/main/psyduck-yellow/playtests/prototype-0029.html). It shows repeated Vermilion/Route 6 crossings following a normal Continue on the final candidate. Both screens are side by side. Testing used a copied prepared traversal save and its existing party, without RAM writes or emulator state restoration; it does not establish campaign difficulty. Native audio-clock drift was aligned while preserving pitch.

Separate continuous gameplay checks walked through both Underground entrances and the corridor, encountered a wild Pokémon, defeated both southern trainers and reached Vermilion. Native Save followed by fresh pure-candidate Continue retained the position and both actual defeat flags. Trade/evolution, hidden pickups, all three rods, Surf, preview history and preservation checks have separate evidence; this is not a complete campaign playthrough or gameplay coverage of every preview destination.

The actual patch-page JavaScript decoder reconstructed the exact candidate and rejected incorrect size/checksum inputs. The cumulative xdelta and ROM archive also passed checks. Published patch and recording pages matched the tested local artifacts. No ROM, save or private control credential was published.


## October 13 — Vermilion Bike Voucher reward verified in development

The Fan Club chairman now gives Yellow's one-time Bike Voucher in the private 0030 candidate, keeping HeartGold's room intact. An actual native reward, normal save and fresh pure-candidate Continue retained the completed reward. A copy of that earned-Voucher save then completed the native Cerulean Voucher-for-Bicycle exchange. Tests used initial private transport only, without item grants or emulator save states; original saves remain untouched.

Three focused checks cover the exchange/repeat logic, refusal/full-bag retries and native-resource preservation. Gameplay checks ran on the connected live video/audio feed, with picture and sound paused afterward. Other Vermilion events, Old Rod gift, ship and gym progression remain unfinished. The exchange's own Save/Continue and native refusal/full-bag cases still need checks. Prototype 0029 remains the latest published release.


## October 13 — Old Rod gift in development

Vermilion's fishing guru now offers Yellow's Old Rod in the private 0030 candidate, retaining HeartGold's room. Actual live testing confirmed refusal and reoffering, acceptance and the named receipt, then the completed-gift greeting. Six focused Rod/Voucher checks pass, including existing ownership, refusal/full-bag retries and native-resource preservation. Johto's native fishing-guru flag and scripts remain unchanged.

Native Rod Save/Continue, fishing with the earned item and the full-bag case still need checks. Other Vermilion campaign work remains unfinished; prototype 0029 is the latest published release. Original saves are untouched, and the viewing connection remains available with picture and sound paused between tests.


## October 13 — reported invisible gatehouse repaired in private0030
The northbound gatehouse was missing from Vermilion's loaded building models even though its doorway remained active. The private next-prototype candidate now includes the compatible gate model. Live testing with a copied save showed its exterior, entry into the original HeartGold interior and normal exit with the exterior still visible. Complete city-to-gate traversal remains on the final release checklist.
Preservation checks passed: the fix changes only Vermilion's graphics reference, leaving interiors, events, doors, terrain and Johto unchanged.0029 remains the latest release. The existing stream connection stays available with picture and audio paused between tests; its URL has not changed.


## October 13 — Vermilion letter and house advice tested
Yellow's letter to PIPPI is now visible on the existing house table and readable through all three paragraphs. Live tests also verified the youngster and Pidgey dialogue, the southern house's HM advice and normal dialogue closure. The original HeartGold rooms, furniture, collision and doors are preserved; only a small letter object was added.
Preservation checks pass. The viewing link remains connected and remotely verified, with controls private and picture/sound paused between tests.0030 is still in development;0029 remains the latest release.


## October 13 — Vermilion Mart conversations in development
Added Yellow's two Mart customer conversations to the private candidate, preserving the native shop interior and clerks. The Rocket conversation and normal dialogue closure were exercised on the live feed. Preservation checks pass; the second customer's gameplay check and Yellow's exact shop inventory still need completion. Pokémon Center services and dialogue remain in progress.0029 remains the latest release.


## October 13 — shared Kanto shop progression foundation checked
The owner approved a common cumulative stock system for regular Kanto Marts, including Lavender: start with Yellow's Viridian stock and add missing items after each newly earned Kanto badge, following the standard badge-city order. Northern vendors sell balls and southern vendors sell general supplies. Johto shops, Celadon's Department Store and Pokémon League shops keep their HeartGold inventories and prices. Master Balls and Cherish Balls are excluded from new shop stock.
Prepared shared inventory data and a Kanto-only badge counter. Five checks pass, including every possible badge combination. Native integration and the fourth badge's Celadon-derived stock selection remain pending. The earlier fixed Vermilion catalog passed actual copied-save buy/sell checks; the new shared system is not yet playable.0029 remains the latest release.


## October 13 — Lavender supplies the fourth shop expansion
Confirmed Lavender's Yellow stock for the fourth-badge expansion: Great Balls, Revives and Super Repels. All cumulative stock stages are now defined and five checks pass, including every badge combination and the two-vendor split. Celadon Department Store, League-area shops and Johto shops remain unchanged. Native integration is still pending; this is not yet a playable shared shop system.0029 remains the latest release.

## October 13 — Vermilion Center interactions checked
Yellow's training advice and stationary Chansey are implemented in the private candidate. Live checks verified their dialogue and return to normal field control, plus the native nurse's completed healing sequence. Preservation checks pass; the original room, nurse and link-service scripts remain intact. A conflicting poison-dialogue detail and other Vermilion campaign work remain pending.


## October 13 — Jenny reward event staged
The private candidate now contains Jenny's Thunder Badge check and level-10 Squirtle event. Three compiled-script checks pass; live testing verified that the existing two-badge save cannot receive the gift yet. The event is not release-ready: Yellow's Box delivery when the party is full, final Jenny artwork and accepted-gift save checks remain unfinished. Originals are untouched;0029 stays the latest release.


## October 13 — approved Jenny gift behavior verified
Jenny now uses the requested full-party warning and keeps Squirtle available until the player has a free party slot. This approved customization replaces automatic Box delivery. Four script checks pass. Live testing verified full-party refusal/retry, successful level-10 Squirtle delivery, repeat dialogue and persistence through normal Save/Continue on the pure candidate.
Tests used isolated copied saves; eligibility and capacity fixtures were clearly labeled, and originals remain untouched. Jenny's final artwork and other Vermilion campaign work still need completion.0029 remains the latest release. The viewing connection remains available with picture and sound paused between tests.

## October 13 — restored prototype 0028 patch link

The missing [prototype 0028 browser patch page](https://raw.githack.com/ThatAnarchyDude/corvus-workshop/main/psyduck-yellow/prototype-0028/index.html) is now published. It restores native gatehouse interiors. Its browser decoder reproduces the preserved released ROM exactly and rejects incorrect original files. Use an unmodified USA HeartGold file; the page contains only a patch and performs patching locally. Prototype 0029 remains the newer published checkpoint.

Project pages and plain-language notes belong under `psyduck-yellow`. The existing `yellow-heartgold` folder holds development tools and ignored private build outputs. A local copy of the 0028 ZIP is now also available under `psyduck-yellow/downloads/prototype-0028`; that download folder is ignored and its ROM archive is not published. Existing release and tool paths remain preserved.


## October 13 — shared Vermilion Mart stock checked in-game

Both Vermilion vendors now use the new cumulative Kanto stock system in the private prototype 0030 candidate: the northern vendor sells balls and the southern vendor sells supplies. Native buying, selling and cancellation work. Tests on a copied two-badge save showed the expected early stock. A separate controlled fixture with four out-of-order Kanto badges and all eight Johto badges selected fourth-stage stock correctly, including Great Balls, Revive and Super Repel; later items remained locked. A normal save and fresh Continue on the pure candidate retained that stock. These fixture badges are test setup, not campaign victories.

Compiled-script checks cover every badge combination for both vendors. Preservation checks confirm the existing shared shop scripts and excluded shops remain unchanged. Other ordinary Kanto Marts still need connecting as their areas progress. Vermilion's remaining city, ship and gym work and release checks are unfinished; prototype 0029 remains the latest published release. Original saves and released builds remain untouched.


## October 13 — isolated ship rooms and captain reward checked

Separate copies of HeartGold's ship hall and captain cabin now render and support ordinary doorway travel in both directions. Existing S.S. Aqua and Johto maps, events and assets remain unchanged. These test rooms are disconnected from the campaign and still have temporary native ship labels.

The captain's Yellow dialogue and one-time HM01 Cut reward were checked in the native game on a copied save. A repeat conversation used the completed-reward greeting, and that behavior survived a normal Save and fresh Continue on the pure experimental candidate. Script checks also cover full-bag retry and unrelated quest flags; the full-bag case still needs an in-game check. The rubbing animation, final location names, boarding, rival, trainers and departure remain unfinished. Prototype 0029 remains the latest public release; this is private development progress, not a new playable release.


## October 14 — viewing stream reconnected

The viewing stream was restored after the desktop and Ubuntu recovery. [Open the refreshed live video/audio viewer](https://enrolled-ira-opening-five.trycloudflare.com/). Remote checks confirm authenticated viewing works and the viewing credential cannot use game controls. The access-bearing link is shared with the owner in chat; this public log stores only the viewer address. Picture and sound pause between actual playtests; the server and tunnel remain connected when possible. Prototype 0029 remains the latest published game release.


## October 14, 2026 — full PKHeX with built-in prototype 0029 support

[Download the full Windows PKHeX release](https://github.com/ThatAnarchyDude/PKHeX-Psyduck-Yellow/releases/tag/pkhex-py0029-v1). This keeps PKHeX's normal editors and adds an optional Psyduck Yellow 0029 profile. Open a copied battery save (.sav/.dsv or supported .srm), then enable Tools → Psyduck Yellow prototype 0029. The .nds game file and emulator save states are not editor inputs.

Custom starter legality, supported Hidden Abilities, evolution changes, project shiny classification, item names and Golduck's Water/Psychic typing are built in. Saves remain Generation IV/HeartGold-compatible. Windows editor regressions and an exported-save native Continue check passed; an independent public build also passed. The full altered wild/campaign encounter catalog remains incomplete, so other custom encounters may still produce retail warnings. ROMs and player saves are not included. The game release remains prototype 0029.


## October 14, 2026 — player PC items tab in PKHeX v2

[Download PKHeX with the new PC inventory tab](https://github.com/ThatAnarchyDude/PKHeX-Psyduck-Yellow/releases/tag/pkhex-py0029-v2). With the Psyduck Yellow profile enabled, SAV → Items now includes the player's PC item storage separately from the Bag. All ten physical slots in prototype 0029 are editable regardless of badges. Tests verify correct saved item/quantity mapping, preservation of Bag and story data, and no extra tab in ordinary HeartGold saves. The independent Windows release build passed; v1 remains available.

The approved next game prototype will start at 20 usable PC slots and unlock five for each distinct Kanto badge, up to 60. This restriction belongs in the game only; PKHeX will expose all physical slots supported by that new save layout. The expanded game layout is still pending and is not written into existing 0029 saves by this editor. The game release remains prototype 0029.


## October 14, 2026 — PKHeX v3 resizable window

[Download PKHeX v3](https://github.com/ThatAnarchyDude/PKHeX-Psyduck-Yellow/releases/tag/pkhex-py0029-v3). The main window now supports dragging its edges and the standard Windows maximize button. Editor panes expand to fit, the menu stays at its normal height, and maximizing uses the desktop working area so the visible taskbar remains accessible. Restore returns to the prior normal size. Native Windows resize/maximize/restore checks and the existing PC-item/starter editor regressions passed locally and in the independent public release build. Earlier editor releases remain available. Game prototype 0029 is unchanged.


## October 14, 2026 — PKHeX v4 proportional interface scaling

[Download PKHeX v4](https://github.com/ThatAnarchyDude/PKHeX-Psyduck-Yellow/releases/tag/pkhex-py0029-v4). Both manual resizing and maximizing now enlarge the live interface together: text, controls, spacing, menu icons and Pokemon images scale from their original dimensions. At 150% of the default client size, the display uses a 150% scale. A uniform factor fits differing window shapes without clipping or distortion; the taskbar remains available. Returning to the original size restores the original interface.

Local and independent Windows checks passed manual scaling, the exact 150% example, maximize/restore, loading a save while enlarged, editing supported starter families and the PC inventory tab. The game/save format remains unchanged and earlier editor releases are preserved.


## October 15 — viewing stream restored

[Open the current live video/audio viewer](https://louisville-voted-worship-examining.trycloudflare.com/). The previous temporary tunnel stopped; its replacement is remotely verified. Authenticated viewing works and the viewing credential cannot operate game controls. The access-bearing viewing link is shared only with the owner in chat. Picture and sound pause between actual playtests. Prototype 0030 remains private and unfinished; prototype 0029 remains the latest published game release.


## October 15 — replacement viewing connection

The earlier temporary tunnel returned Cloudflare error 1033. [The replacement live video/audio viewer](https://certificates-fully-literature-biographies.trycloudflare.com/) is remotely verified and controls remain private. The owner received the access-bearing link in chat. This public address contains no viewing credential. Prototype 0030 is still in development; prototype 0029 remains the latest released game.


## October 15 — colored battle artwork and ship navigation in development

The owner's colored Jessie and James battle artwork is now integrated into the private prototype 0030 candidate and was observed in the running game's trainer introduction with stereo audio. Comparison with the preserved 0029 release confirms the supplied artwork changes only the intended battle graphics. The test used a copied save and a clearly identified forced-battle fixture; it does not establish a complete Mt. Moon story replay.

Ship navigation work now accounts for all 17 passenger cabins. Live checks exercised all six first-floor cabins, both floor connections in both directions, and the farthest second-floor cabin. A doorway arrival-direction mismatch found during testing was corrected. A continuous native walk then reached the captain through the copied passage and ladder, with no intermediate test transport. Original HeartGold ship resources remain preserved. Boarding, remaining ship story events, Gym progression, expanded PC storage and final release checks are still unfinished. Prototype 0029 remains the latest published game; 0030 has not been released.


## October 15 — saved-game ship travel checked

A normal save in the captain's cabin loaded successfully through fresh Continue on the pure private candidate, with no test transport or battle fixture active. Ordinary movement then returned through the ladder and passage to the first-floor hall. This adds saved-game travel coverage to the earlier cabin and doorway checks. Originals remain preserved. Prototype 0030 is still unfinished and has not been released.


## October 15 — S.S. Anne boarding checked
The private 0030 candidate now connects Vermilion to the S.S. Anne through copied native port rooms. Native playtests confirmed refusal without a ticket, admission with a ticket, and a continuous return walk from the ship to Vermilion. The admission test used one explicitly granted test ticket on a copied save; this does not claim the full Bill-to-ship story is complete.
Separate controlled tests verified that the pre-Hall-of-Fame route reaches the Anne port, while the post-Hall-of-Fame route restores the unchanged native HeartGold port and allows a normal return to the city. All 23 ship regression tests passed. Existing Johto content, original saves and the supplied colored battle artwork were preserved.
Prototype 0030 remains private and unfinished. Ship story events and missing areas, remaining Vermilion/Gym work, and expanded PC item storage still need completion. Prototype 0029 remains the latest published patch.


## October 15, 2026 — prototype 0030 published as-is at the owner's request
[Patch your original USA HeartGold file for prototype 0030](https://raw.githack.com/ThatAnarchyDude/corvus-workshop/main/psyduck-yellow/prototype-0030/index.html). This cumulative browser patch includes the colored Jessie/James battle artwork, Vermilion changes, shared ordinary-Kanto-Mart stock, connected S.S. Anne rooms, ticket boarding and the captain's Cut reward. The original ROM is processed locally and is never uploaded.
The exact tested build was packaged without fixture ticket grants, forced transports or artificial Hall-of-Fame flags. Patch round-trip verification and execution of the actual page decoder passed; wrong-size and wrong-checksum originals were rejected. The public page rendered successfully in the browser. Keep a backup of your normal save.
At the owner's direction, the unfinished ship story/Blue/trainers/departure and missing areas, remaining Vermilion/Gym/fishing checks, and 20-to-60-slot PC item storage with legacy-save/editor support move to prototype 0031. Prototype 0030 still has ten PC item stacks. This is a test checkpoint, not a completed Kanto campaign. Earlier patch pages remain available.


## October 15 — prototype0031 departure-state checkpoint
A private0031 candidate now detects the return from the ship after Cut, runs a departure cue and automatic dock exit, and remembers that boarding is closed. Native testing verified the exit and refusal even with a ticket. A normal save, fresh Continue on the pure candidate, repeated refusal and ordinary return to Vermilion passed. These checks used a copied save with an explicitly artificial Cut flag and test ticket, not a completed Bill/captain campaign replay. All29 ship regression tests passed.
The moving-ship visual and camera scene are still unfinished; this checkpoint does not claim the full sailing animation. Prototype0030 remains the latest published patch. Original saves, released builds and native Johto content were preserved.
The viewing tunnel was restored at https://certificates-fully-literature-biographies.trycloudflare.com/ . The authenticated owner link is shared only in chat; viewing controls remain private. Picture and sound are paused between playtests.


## October 15 — native ship departure animation checked in0031
The private0031 candidate now uses HeartGold's native animated ship transition and returns to the copied Kanto port. Timed video frames captured the ship moving away, with stereo audio enabled. The animation was followed by a normal save and fresh Continue on the pure candidate; boarding stayed closed and the player could return normally to Vermilion.
The playtest used a copied save with an explicitly artificial Cut reward flag and test ticket. This checks the scene and persistence, not a completed ship campaign replay. Published0030 and original saves remain unchanged. Blue's ship encounter and the remaining0031 work are still being tested; no new patch is released at this checkpoint.


## October 15 — private 0031 rival and ship sequence checked
Native playtesting confirmed Blue’s Rival title and artwork, his four-Pokemon ship battle, victory dialogue and exit, and a normal save followed by fresh Continue without repeating the encounter. The pure candidate then allowed the captain interaction, ordinary return through the ship, and animated departure with stereo audio. All 34 ship tests and eight starter-property/title tests passed. These checks used copied saves and an existing high-level party, with initial transport where labeled; they do not establish campaign balance or complete Bill-to-ticket progression. Prototype 0030 remains the latest published patch; 0031 remains private work in progress.


## October 15 — optional Blue rival battles and saved progression
The owner approved continuing after losing any Blue rival battle before facing him as Kanto's first Champion. After a loss, the entire party is healed and Blue finishes his dialogue and leaves. Defeating Champion Blue remains required.
The private 0031 ship playtest verified the loss, full healing of all three party members, captain access, and a normal save followed by fresh Continue on the pure candidate without repeating the encounter. Route 22 and Cerulean are updated in the same candidate; compiled checks cover both outcomes, every starter choice and every approach lane. Their native tests are still in progress. Original saves and published builds remain unchanged; prototype 0030 is still the latest released patch.


## October 15 — optional Blue encounters checked in the game
Native copied-save tests now confirm that losing to Blue on Route 22 and in Cerulean heals the entire party, completes his dialogue and exit, and leaves the route open without repeating the encounter. Route 22's winning outcome also passed. The ship's optional-loss state additionally survived a normal save and fresh Continue on the pure candidate. Tests used explicitly labeled scene resets and low-HP copies; original saves and released builds remain unchanged. Prototype 0031 is still private, with the remaining campaign and PC-storage work pending.


## October 16, 2026 — prototype 0031 published: campaign progression first
[Create prototype 0031 from your original USA HeartGold file](https://raw.githack.com/ThatAnarchyDude/corvus-workshop/main/psyduck-yellow/prototype-0031/index.html).

Completed: Blue's S.S. Anne encounter, departure after obtaining Cut, and continuing after losses to pre-Champion Blue in the implemented rival scenes. The entire party heals after a loss, Blue finishes his dialogue and leaves, and the scene does not repeat. First Champion Blue victory remains required. All prototype 0030 changes are retained.

Verified: native copied-save checks of rival outcomes, full-party healing, captain access and departure; normal save/Continue persistence for the ship sequence; cumulative patch round-trip and the actual browser decoder, including wrong-input rejection. The public patch page renders successfully. These tests do not establish a full new-game campaign run or natural party balance.

Please test: Continue using a backed-up normal save; unfinished Route 22/Cerulean rival scenes; ticket boarding, ship Blue, captain Cut, departure and subsequent Save/Continue. Previously completed scenes should stay completed.

Still unfinished: later required Kanto progression and Vermilion Gym verification, optional ship content and presentation. PC storage remains ten stacks. Its expansion, optional gift refinements and other nonessential improvements are deferred, not canceled; existing completed content remains preserved. Next campaign task: Cut access to Lt. Surge, Thunder Badge and onward travel.

The governing workflow is now progression bugs first, required campaign second, polish third and deferred optional Yellow content fourth. New playable checkpoints are due after each map becomes progression-ready and at least once per active 24-hour development period. If a newer safe build cannot be produced, report the attempts and obstacle, provide the stable build and await owner instructions on the blocked task; an unchanged build is not progress. No ROMs or saves are published.


## October 16 — viewing connection restored; 0032 Gym checks resumed
The viewing connection has been restored at https://certificates-fully-literature-biographies.trycloudflare.com/ . The authenticated owner link is shared only in chat; controls remain private. Remote status returned successfully. Prototype 0031 remains the latest published patch.
The private 0032 candidate now uses Yellow’s Vermilion Gym teams and Thunderbolt reward while retaining the native switch puzzle. Four focused checks passed. Native testing reached the Gym from the ship/port and completed the three-Voltorb trainer encounter; full puzzle, Lt. Surge, reward and Save/Continue checks remain unfinished. A usage interruption stopped the previous session; it did not complete those pending checks. Resumed tests use a labeled initial-transport-only fixture and a copied save, with no Pokémon/item/badge grants.


## October 16, 2026 — prototype 0032 published: Vermilion Gym
[Create prototype 0032 from your original USA HeartGold file](https://raw.githack.com/ThatAnarchyDude/corvus-workshop/main/psyduck-yellow/prototype-0032/index.html).

Completed: Yellow’s Vermilion Gym teams, including Lt. Surge’s level-28 Raichu with Thunderbolt, Mega Punch, Mega Kick and Growl; victory awards the Thunder Badge and TM24 Thunderbolt. HeartGold’s native interior and two-switch puzzle remain. All0031 changes are included.

Verified: four focused party/script/preservation checks; native trainer battles, both switches and opened gates, Raichu victory, third-badge display and TM24 receipt; normal saving, fresh Continue in the pure candidate, post-victory advice without another battle/reward, and return to Vermilion. A cumulative patch round-trip and the actual page decoder produced the expected ROM and rejected unsupported inputs. The published page was fetched and matched the tested page byte for byte; the browser UI inspection tool was unavailable this session.

Please test: Gym switches and trainers, Lt. Surge, Thunderbolt receipt and repeat dialogue, normal Save/Continue and leaving the Gym. Back up your normal save first. Use the original unmodified USA HeartGold ROM as patch input.

Limits: native tests used an existing high-level copied party and a clearly labeled initial-transport-only fixture before the Gym sequence, followed by pure-build Continue. This is not campaign balance or a complete new-game playthrough. A fresh-save check of the exterior Cut dependency remains pending. Junior trainer names/class artwork and cosmetic dialogue are deferred. PC storage still has ten stacks. Later Kanto progression remains unfinished. No new recording is bundled. Next work targets the required onward route and unresolved progression dependencies, rather than Gym decoration.


## October 16, 2026 — prototype 0033 published: restored Cut access
[Create prototype 0033 from your original USA HeartGold file](https://raw.githack.com/ThatAnarchyDude/corvus-workshop/main/psyduck-yellow/prototype-0033/index.html).

Fixed: an early development pass had removed Vermilion Gym’s Cut-tree actor. The original tree is restored. Direct tree interactions now accept the Cascade Badge, matching the existing party-menu Cut permission; HeartGold’s Hive Badge remains an alternative. A party member must know Cut. No HM, move or badge is automatically granted. All0032 Gym teams/rewards and earlier changes are preserved.

Native checks passed on the pure candidate: blocked movement and refusal before a party member learned Cut; teaching the legitimately earned HM to the existing Umbreon; native offer, animation and passage using Cascade; tree regrowth after a normal building visit; normal Save, fresh Continue and successful Cut use again. Four focused checks cover all badge combinations, original tree data, script call/branch preservation and unchanged unrelated map/event/encounter resources. Johto map/event/encounter files were not changed. The shared permission retains native Hive behavior.

Please test: Cut at the Gym entrance, Gym entry/exit and normal Save/Continue. If an old save loads directly in Vermilion without the restored tree, enter a building and return so the city objects refresh. Back up your normal save first.

The cumulative patch and actual browser decoder reconstructed the exact tested ROM and rejected wrong inputs; the public page matched the local tested page byte for byte. Browser UI inspection was unavailable this session. Native tests used a copied high-level party, not a new-game balance run. Later Kanto, optional content and presentation remain unfinished; PC storage is still ten stacks. No new recording is bundled. Work continues with the next required routes rather than optional polish.


## October 16, 2026 — prototype 0034 published: Route 9
[Create prototype 0034 from your original USA HeartGold file](https://raw.githack.com/ThatAnarchyDude/corvus-workshop/main/psyduck-yellow/prototype-0034/index.html).

Completed: Yellow's nine Route 9 trainer teams, explicit moves and dialogue, grass encounters across all times of day, and required western Cut access. HeartGold's terrain remains traversable; all0033 changes are preserved.

Verified: seven focused Route9/Route6 regression checks; native Cut, Sandshrew24 and Meowth23 trainer battles, Sandshrew repeat dialogue without another battle, continuous walking across Route9 into Route10, Center entry/exit and RockTunnel entry. A normal save loaded through fresh Continue on the pure build, followed by ordinary tunnel exit. Tests used a copied high-level party and initial transport to the western approach, with no item/Pokemon/badge grants; this is not a full new-game or balance run.

Please test: Cerulean-to-Route9 Cut access, trainer approaches/battles, eastern stairs and passage to Route10, Center/tunnel entry and Save/Continue. Back up your save. A save already on Route9 may need leaving/re-entering to refresh actors.

Still unfinished: Route10/RockTunnel Yellow events, trainers and encounters, onward Kanto and the full campaign run. Exact Yellow terrain alignment, optional pickups and presentation are deferred, not canceled. PC storage remains ten stacks. No new recording is bundled. The cumulative patch roundtrip, ZIP and actual browser decoder passed, including wrong-input rejection. The public page matches the tested content; browser UI inspection was unavailable. Work continues on the next required route.


## October 16, 2026 — prototype 0035 published: Route 10
[Create prototype 0035 from your original USA HeartGold file](https://raw.githack.com/ThatAnarchyDude/corvus-workshop/main/psyduck-yellow/prototype-0035/index.html).

Completed: Yellow's six Route10 trainer teams, explicit moves and dialogue across its north, south and Power Plant approaches, and grass encounters across all times. All0034 changes, native terrain, interiors and transitions remain.

Verified: four focused checks cover every team, move, actor dispatch, encounter table and unrelated-resource preservation. Native tests defeated the northern Jigglypuff20/Clefairy20 trainer and southern Geodude21/Onix21 and Onix19/Graveler19 trainers. A continuous ordinary-controller walk crossed the inherited Rock Tunnel through four floor changes and continued through southern Route10 into Lavender. Normal Save and fresh Continue on the pure build retained the Lavender arrival.

Please test: Route10 trainers, approaches, grass encounters, Center access and the southern path into Lavender. Back up your save; leave/re-enter an area if an older save restores old actors. The Power Plant-side trainer and remaining trainer outcomes still need native checks.

Limits: the copied test save has an existing high-level party and stocked items; one existing Max Repel was used, with no new Pokemon/item/badge grants. These checks do not establish natural party balance or full new-game progression. Rock Tunnel still needs Yellow's trainers, encounters and the Flash reward dependency. Native traversal of the inherited dark cave does not mean its conversion is complete. Later Kanto, optional details and presentation remain unfinished; PC capacity is ten stacks. No new recording is bundled.

The cumulative patch roundtrip, ZIP verification and actual browser decoder passed, including wrong-input rejection. The public page matches the tested content; browser UI inspection remained unavailable. Work continues with Rock Tunnel and its required dependencies.


## October 16, 2026 — prototype 0036 published: Flash access
[Create prototype 0036 from your original USA HeartGold file](https://raw.githack.com/ThatAnarchyDude/corvus-workshop/main/psyduck-yellow/prototype-0036/index.html).

Completed: Oak's aide in Route2's southeastern gatehouse now awards Flash after ten caught species, following Yellow's requirement. HeartGold's reusable TM70 provides Flash through normal teaching and field menus. The reward is one-time, with a full-TM-pocket retry. All0035 changes and the native gate interior/other NPC remain.

Verified: four focused checks cover caught thresholds, full-pocket retry, one-time behavior, exact native caught-count opcode and unrelated-resource preservation. Native testing confirmed refusal on a four-owned copied save, then receipt on a clearly labeled ten-owned Dex-only fixture. Flash quantity increased95to96, normal teaching to the existing Umbreon kept the reusable TM, and a normal save/fresh Continue retained the reward and repeat-only aide dialogue. Using the normally learned Flash in Rock Tunnel expanded visibility.

Please test: fewer-than-ten refusal, ten-caught reward, repeat dialogue, teaching Flash, saving/Continue and native cave use. Back up your save. Caught species count; merely seeing Pokemon does not qualify.

Limits: eligibility testing changed only copied Dex caught/seen flags and native checksums; initial transport fixtures were used for gate/cave checks. It does not establish naturally catching ten species or campaign balance. Original saves were preserved. Rock Tunnel's Yellow trainers/encounters and onward Kanto remain unfinished. Optional details and PC expansion are deferred, not canceled; current PC capacity is ten stacks. No new recording is bundled. Patch roundtrip, ZIP and actual browser decoder passed, including wrong-input rejection; the public page matches tested content. Browser UI inspection remained unavailable.


## October 19, 2026 — prototype 0037 Expanded Engine: experimental integration

[Create the separate experimental expanded-engine build from original USA HeartGold](https://raw.githack.com/ThatAnarchyDude/corvus-workshop/main/psyduck-yellow/prototype-0037-expanded/index.html).

This is a duplicate of the unfinished 0037 work with the supplied BluRosie hg-engine expansion compiled in. Original 0037 and earlier releases are preserved. It is an integration checkpoint, **not a completed Kanto campaign or a gameplay-tested release**.

The engine includes Mega Evolution/Primal support, Fairy type, expanded species, moves and items, hidden abilities and 30 Pokémon boxes. Its 1,535 personal-data records include forms and placeholders; this is not a claim that 1,535 distinct species are fully implemented. Mega Evolution retains the engine's unlock flag and stone requirements; this build adds no campaign unlock event.

Existing campaign scripts/events/maps, 843 trainer records, starter choices, approved item evolution rules, Golduck's Water/Psychic typing, Togepi's custom moves, custom TM compatibility and colored Jessie/James artwork were carried into the expanded formats. Seven custom NPC models were relocated to preserve the new follower graphics. These preservation checks concern files and code, not observed gameplay.

Compilation, structural checks, cumulative patch reconstruction, ZIP integrity and the actual browser patch worker passed. Wrong input size/checksum are rejected; correct input reconstructs ROM SHA256 `3dd95a51f8a444d3ede11d3851d67f2c85bc65d09ef9c841b4c718c53dacff66`. The public patch page was downloaded and matched the tested page byte for byte.

**No boot, battles, Mega Evolution, new-species, Save/Continue, save migration, PKHeX/ALM or full campaign playtest was performed.** This engine changes the save layout. Existing saves and the current custom PKHeX/ALM builds are not verified compatible. Keep this experimental ROM and its saves in a separate folder, preserving originals. The inherited Rock Tunnel and later Kanto work remain unfinished; the optional PC-item expansion remains deferred. No new recording or live playtest accompanies this package.

[Read the release notes](https://github.com/ThatAnarchyDude/corvus-workshop/blob/main/psyduck-yellow/prototype-0037-expanded/READ-ME-FIRST.txt) and [hg-engine credits](https://github.com/ThatAnarchyDude/corvus-workshop/blob/main/psyduck-yellow/prototype-0037-expanded/HG-ENGINE-CREDITS.md). Public artifacts contain a patch and documentation; ROMs and saves stay local.


## October 19, 2026 — expanded 0037 patcher button/loading fix

The browser patcher now opens as a small page and downloads the modification patch only after Create is clicked, with visible download progress. Previously its button handler appeared after roughly 42 MB of embedded patch data, allowing the visible button to remain disabled while that data loaded. The previous decoder-only verification did not cover the browser's file-selection/button/download flow.

A complete Chrome browser check now confirms file selection enables Create, the patch builds successfully, and the Download link yields the same NDS SHA256 `3dd95a51f8a444d3ede11d3851d67f2c85bc65d09ef9c841b4c718c53dacff66`. The ROM and original 0037 are unchanged. This patcher repair adds no gameplay or save-compatibility test claim. Refresh the [expanded 0037 patcher](https://raw.githack.com/ThatAnarchyDude/corvus-workshop/main/psyduck-yellow/prototype-0037-expanded/index.html?patcher=2) if an older page is cached.


## October 20, 2026 — expanded 0037 startup failure reproduced; 0038 work begun

The owner reported that an old save did not load and a new game black-screened after Oak’s introduction and naming. A separate clean-new-game test of the unchanged released ROM reproduced the persistent black screen after normal player and rival naming, without any imported save. This establishes a startup problem independent of old-save compatibility. A boot fix is not yet verified and no 0038 release is available.

The expanded engine changes the save structures and has no verified legacy migration. This does not establish that the owner’s original save is corrupt. Original saves and both 0037 baselines are preserved. Diagnosis is proceeding with isolated copies. Audio callback data were nonzero in the reproduction; audio silence has not been independently established.

The [view-only testing address](https://certificates-fully-literature-biographies.trycloudflare.com/) has been restored; access credentials remain private and picture/sound pause between actual tests. The experimental patcher now displays the known startup issue. The ROM has not been silently replaced.


## October 20, 2026 — prototype 0038: startup repair and bedroom Mega test controls

[Create playable experimental prototype 0038 from original USA HeartGold](https://raw.githack.com/ThatAnarchyDude/corvus-workshop/main/psyduck-yellow/prototype-0038/index.html).

Fixed: a mixed three/four-digit archive filename error shifted field-script bank indices during expanded-engine assembly. The restored campaign script archive now allows a clean new game to finish the supplied Oak introduction, player/rival naming and enter the bedroom. Expanded engine code and Pokémon/battle data remain; both original0037 baselines are preserved.

Verified in the native DS emulator: clean intro/naming-to-bedroom, movement and staircase transition, normal Save followed by a fresh Continue into the house, then ordinary stairs back to the bedroom. The visible item ball gives one Charizardite X, and the red standing flag panel acts as an A-button Mega test switch with ON/OFF dialogue. RAM checks confirmed held-item ID660 was added once and Mega unlock flag2518 became set; the OFF interaction also displayed correctly. This is a focused startup/interaction check, not a full campaign playthrough or a battle Mega Evolution test.

For testing: collect the bedroom item ball, interact with the red flag panel to turn Mega testing ON, give Charizardite X to a compatible Charizard and look for the Mega button in battle. No Pokémon is gifted. The original PC and interior remain. The switch is optional and does not rewrite campaign completion or other gimmick flags.

**Pre-expansion saves still need migration work.** Use a separate folder and a new game for this early test; preserve all original saves. PKHeX/ALM compatibility, full battle integration, expanded species and end-to-end progression remain unverified. Do not transfer emulator save states between different ROMs. The Kanto campaign and inherited Rock Tunnel work are unfinished; PC item storage remains ten stacks, with expansion deferred.

The cumulative patch roundtrip and ZIP integrity passed. A full Chrome file-selection/Create/Download check reconstructed exact ROM SHA256 `e86da7667b8347043b61fb11a63a60ecca54c840ab0120d58689457e025c80d3`. The browser check caught unsupported secondary patch compression before publication; the released patch uses the decoder-supported format. Public artifacts contain patches/documentation only; ROMs and saves remain local.


## October 20, 2026 — viewing connection refreshed; Mega-related transition diagnosis

The [viewing connection](https://format-bios-millions-signed.trycloudflare.com/) has been restored and remotely checked. Access credentials are shared only with the owner; controls remain private. Picture and sound pause between actual playtests.

The owner reported black video with audio continuing after Lt. Surge, particularly Fly to Cerulean and Pokemon Center entry, and observed that disabling the Mega test switch seemed to avoid it. Matched prepared saves are being used to separate the flag setting from battle and transition behavior. A prepared post-Surge-state save entered Cerulean's Center with the flag ON and displayed normally; this does not yet reproduce or fix the reported problem. Battle-dependent behavior and Fly remain under investigation. No new ROM revision is released by this update.


## October 21, 2026 — prototype 0039: starter Eevee experiment and loading fix

[Create experimental prototype 0039 from original USA HeartGold](https://raw.githack.com/ThatAnarchyDude/corvus-workshop/main/psyduck-yellow/prototype-0039/index.html).

Adds dedicated starter Eevee/Mega Eevee records and Eonite, with inherited Eevee battle data and placeholder artwork. The starter uses existing Eevee follower graphics; a missing early alias had produced an invalid graphics entry and crashed Continue. A prepared copied native expanded-save fixture with the new starter holding Eonite now loads visible Vermilion and remains running through a bounded4500-frame check. Existing script banks, ordinary Eevee and prior records are preserved. This is not a new-game or full campaign playthrough.

Mega transformation/reversion, native starter acquisition, complete follower movement, new-ID inventory/editor support and save compatibility remain unverified. Eonite has no normal pickup yet; the existing bedroom ball remains Charizardite X and its switch toggles Mega testing. This first scoped Eonite row covers the new starter only; ordinary Eevee-family support is unfinished. No separate Mega Pokedex entry or other new custom species is added. The old post-Surge/Fly/Center issue is not claimed fixed.

Test normal Eevee starter selection, field loading and normal Save/Continue; report exact steps. Preserve saves and use a separate folder. Pre-expansion save conversion is unsupported, and current0038 PKHeX is not verified for these new IDs. Never reuse emulator save states between builds. Kanto and optional content remain unfinished. Earlier releases are preserved. Public artifacts are patches/documentation only. Development pauses after delivery awaiting owner instructions.


## October21,2026 — prototype0039 updated: Mega Eevee battle sprites

[Create the0039 sprite update](https://raw.githack.com/ThatAnarchyDude/corvus-workshop/main/psyduck-yellow/prototype-0039/index-art.html). The standard0039 patching page now creates this same updated revision; the [original0039 page](https://raw.githack.com/ThatAnarchyDude/corvus-workshop/main/psyduck-yellow/prototype-0039/index-initial.html) and its patch remain available.

New front/back Mega Eevee battle sprites adapt the owner's guide design. Only the Mega's sprite/palette records changed; base Eevee and all other Pokemon art remain unchanged. The converted sprites use DS palettes and two identical frames, with shiny colors derived from Eevee's existing palette shifts. Native-format pixel roundtrip and preservation checks passed. This is an artwork revision, with no additional gameplay changes or campaign progress.

Actual battle appearance, animation, Mega transformation/reversion and starter acquisition remain unverified. The existing prepared-save Continue result is inherited, not a fresh playthrough. Eonite still has no normal pickup; the bedroom item/switch are unchanged. All earlier0039 experimental save/editor and campaign limits remain; preserve saves and do not reuse cross-ROM save states. Public artifacts contain patches/docs only. Development pauses after delivery pending owner instructions.


## October 22, 2026 — prototype 0041 (experimental)

[Create prototype 0041](https://raw.githack.com/ThatAnarchyDude/corvus-workshop/main/psyduck-yellow/prototype-0041/index.html). It builds from your original USA HeartGold file in your browser; nothing is uploaded.

A large Kanto update: Pokémon Tower, the Celadon Gym, the Rocket Hideout, Routes 8 and 11–18, the Fuchsia, Saffron, Seafoam and Viridian gyms, the Indigo Plateau League, a starter Psyduck with Mega Psyduck and Psyduckite using supplied art, and every Mega Stone for ₣0 in the Vermilion Mart.

Played so far: New Game through Vermilion, including Mega Psyduck/Mega Eevee activation and reversion. Not played: everything from Nugget Bridge onward. Silph Co., the Safari Zone and the Cinnabar Mansion are not built. Known issue: a one-time black top screen after Viridian Forest, fixed by saving and reloading. Start a New Game; old saves are unsupported. Public artifacts are patches and documentation only.


## October 22, 2026 — prototype 0042 (BETA pre-release)

**BETA PRE-RELEASE, FOR TESTING ONLY. Not a complete game. Only the Kanto campaign, up to the first Hall of Fame, has been developed. Johto is NOT ready — do not go there.**

[Create prototype 0042](https://raw.githack.com/ThatAnarchyDude/Psyduck-Yellow-Releases/main/prototype-0042/index.html). It builds from your original USA HeartGold file in your browser; nothing is uploaded.

What changed since 0041:
- **Silph Co.**: HeartGold has only one small Silph building, so it was cloned into four floors holding Yellow's trainers (2F–11F), Yellow's rival fight, Giovanni, the Lapras gift and the Master Ball. Card Key doors and item balls are not included.
- **Victory Road**: Yellow's 11 trainers were added; they stand only in the parts of the cave reachable on foot (the rest of HeartGold's cave needs HMs).
- **Route 22 gate**: the League reception gate used to block every corridor, which made Victory Road and the League unreachable. It now lets you through to Victory Road once you hold all eight Kanto badges.
- **Route 22 rival**: Blue's second battle (Yellow's higher-level team) now happens there once all eight badges are in hand; it is optional and a loss heals your party.
- **After the Hall of Fame**: the southern arm of the Route 22 gate opens toward Johto. Johto is not ready; do not go there.
- Internally: a 28-flag "safe pool" for future extra trainers was researched (trainer IDs are nearly used up); nothing from it is in this build.

Checked: small emulator tests of the Silph Co. entrance and a trainer battle, a Victory Road trainer sight-battle, the Route 22 gate in both directions, the second rival scene (with prepared flags and badges), and a normal start to the bedroom. **Not checked:** winning the new battles, the full League, the Hall of Fame, or anything in Johto. The developer has played New Game only through Vermilion.


## October 22, 2026 — prototype 0050 (BETA pre-release)

**BETA PRE-RELEASE, FOR TESTING ONLY. Not a complete game. Only the Kanto campaign, up to the first Hall of Fame, has been developed. Johto is NOT ready — do not go there.**

[Create prototype 0050](https://raw.githack.com/ThatAnarchyDude/Psyduck-Yellow-Releases/main/prototype-0050/index.html). It builds from your original USA HeartGold file in your browser; nothing is uploaded. The finished game is named "Psyduck Yellow Prototype 0050.nds".

What changed since 0042 (internal builds 0043–0050):
- Your **starter Eevee** can now evolve into all eight Eeveelutions, and into the new **Novareon** by using a **Sandwich** on it. Each of them is a starter-line Pokémon with **its own Mega Evolution** (Eonite; Novareonite for Novareon). Ordinary Eevee is unchanged.
- **Novareon** is a brand-new Pokémon with its own artwork. It is the first **Stellar**-type Pokémon: Stellar takes normal damage from everything, and a Stellar Pokémon gets the same-type bonus (STAB) on every move. Novareon's stats, moves and ability are placeholders copied from Umbreon for now.
- The **Sandwich** and **Novareonite** are free in the Vermilion Mart, like the other Mega Stones.
- New images: a rainbow **STELLAR** type tag on the summary screen, a **Sandwich** item icon and a **Novareon** party icon (gray, because the game's shared icon colours contain no blue).
- Fixes for the starter Pokémon: the evolution screen is no longer slow or misplaced, their summary-screen sprite placement and animations and the ball entrance use their originals' data, and a shiny Mega no longer draws as a solid black shape.
- Under the hood: the starter species had been missing from three per-species display tables (sprite animation and placement, follower flags) and had compressed shiny palettes, which caused the evolution-screen, summary-screen and black-Mega problems; each starter species now copies its original's entries.
- Not changed: the Kanto campaign itself, the save layout, and Johto.

Checked: small emulator tests only (Water Stone and Sandwich evolutions, Mega Evolution, Novareon fighting, the Stellar damage bonus, the new icons and tag, the starter evolution screen against ordinary Eevee's, and the other types' tags unchanged). Not checked by eye: the starters' summary-screen animations and the ball entrance, the other Eeveelution evolutions one by one, and the Pokédex entries.


## October 23, 2026 — prototype 0056 (BETA pre-release)

**BETA PRE-RELEASE, FOR TESTING ONLY. Not a complete game. Only the Kanto campaign, up to the first Hall of Fame, has been developed. Johto is NOT ready — do not go there.**

[Create prototype 0056](https://raw.githack.com/ThatAnarchyDude/Psyduck-Yellow-Releases/main/prototype-0056/index.html). It builds from your original USA HeartGold file in your browser; nothing is uploaded. The finished game is named "Psyduck Yellow Prototype 0056.nds".

What changed since 0050 (internal builds 0051–0056):
- **Pokédex:** the starter Eevee line and the starter Psyduck now register as their ordinary species and show their real National Pokédex numbers (no more 1511/1513).
- The **Pokédex opens on the Kanto list** (Pokémon 1–151) with a "KANTO POKéDEX" title and a KANTO switch label. Johto and every other Pokémon appear only in National mode.
- **TM34 is now Moonblast and TM58 is Dazzling Gleam** (Fairy moves, so Eevee can evolve into Sylveon). Moonblast hits at 30% for its Sp. Atk drop; Charge Beam (TM57) is also learnable by Thundurus, Tapu Koko, Regieleki and Miraidon.
- Several Fairy-type moves now match the owner's specifications.
- Under the hood: the starter species ids (1076 and up) are mapped back to their base species through the engine's own alias table in the Pokédex number routine and in the seen/caught registration; the regional Pokédex list was replaced by Kanto 1–151.
- Not changed: the Kanto campaign itself, the save layout, and Johto.

Checked: the Pokédex screens and a Summary Dex number on a prepared test save. Not checked: TMs in battle, every Kanto list slot, the Pokédex search page and Oak's evaluation text.


## October 24, 2026 — prototype 0081 (BETA pre-release)

**BETA PRE-RELEASE, FOR TESTING ONLY. Not a complete game. Only the Kanto campaign, up to the first Hall of Fame, has been developed. Johto is NOT ready — do not go there.**

[Create prototype 0081](https://raw.githack.com/ThatAnarchyDude/Psyduck-Yellow-Releases/main/prototype-0081/index.html). It builds from your original USA HeartGold file in your browser; nothing is uploaded. The finished game is named "Psyduck Yellow Prototype 0081.nds".

What changed since 0056 (internal builds 0057–0081):
- **Bug fixes:** 17 trainer records were read with the wrong party size, so some Celadon, Saffron and Viridian Gym trainers had garbage second Pokémon (a Celadon Gym trainer's second Pokémon was a Lv77 Rapidash); the Celadon Game Corner's own NPCs read garbage text; leaving the first Silph Co. floor by its door dropped the player into a black "Mystery Zone".
- **Champion Blue:** the League's Champion room now shows Blue (rival class and name, rival sprite, Yellow's lines) instead of HeartGold's Lance. The whole League was played end to end on a test warp: Champion fight, Hall of Fame, save prompt.
- **Item balls** from Yellow in Silph Co. (12), the Pokémon Tower (7), the Rocket Hideout (8) and Victory Road (5), and **Moltres** (Lv50) on Victory Road 2F. Yellow's TM balls that have no TM in this game are left out.
- **Novareon:** its own Pokédex entry (National No. 1026, "Star Chart Pokémon", entry text from the design document), its own follower, a blue party icon, and Mega Novareon with new battle sprites (a rainbow disk tail behind the body). Novareonite and Eonite have their own descriptions.
- **New icons:** Psyduckite and Novareonite in the engine's Mega Stone style, a new Sandwich icon (a low sub).
- **Pokédex and Summary:** the Pokédex opens on the Kanto list and Oak's evaluation says Kanto; the Summary's Type row shows the STELLAR chip in correct (violet and pink) colors; each Eeveelution Mega has its own color accent.
- Under the hood: Novareon's Pokédex identity is the unused species id 500 (the SIZE page breaks above id 1075); the Summary's type-chip drawing code uses a spare chip for Stellar; trainer type bytes now match their parties; static audits (tools/audit_*.py) and an emulator smoke test of the new maps are in the source.
- Not changed: the save layout and Johto.

Checked: small emulator tests on prepared saves (see the read-me). Not checked: a real-save League win.


## October 24, 2026 — prototype 0086 (BETA pre-release)

**BETA PRE-RELEASE, FOR TESTING ONLY. Not a complete game. Only the Kanto campaign, up to the first Hall of Fame, has been developed. Johto is NOT ready — do not go there.**

[Create prototype 0086](https://raw.githack.com/ThatAnarchyDude/Psyduck-Yellow-Releases/main/prototype-0086/index.html). It builds from your original USA HeartGold file in your browser; nothing is uploaded. The finished game is named "Psyduck Yellow Prototype 0086.nds".

What changed since 0081 (internal builds 0082–0086):
- **Route 25:** the mid-route Camper (in the alcove) now spots you one tile later, so he no longer walks out early and stops you in a gap between the trees.
- **Pokémon Tower:** all seven floors use a recolored copy of the Bell Tower interior textures (dark violet stone instead of brown wood). Layouts are still the Bell Tower's; pillars and lamps keep their old colors.
- **Hall of Fame:** the speech is Yellow's Oak ("Er-hem! Congratulations...") instead of HeartGold's Lance (the Johto postgame shares this room text for now).
- **Trainer sprites:** nine Bug Catchers, a Youngster, a Hiker and a Super Nerd now use the sprite that matches their class.
- **Sandwich:** its bag description is now its own ("A hearty sandwich that makes certain Eevee evolve.") instead of another text's line.
- Not changed: the save layout and Johto.

Reported, not fixed: a freeze when arriving in Cerulean after Route 25 (not reproduced). Checked: small emulator tests on prepared saves (see the read-me).


## October 26, 2026 — prototype 0105 (BETA pre-release)

**BETA PRE-RELEASE, FOR TESTING ONLY. Not a complete game. Only the Kanto campaign, up to the first Hall of Fame, has been developed. Johto is NOT ready — do not go there.**

[Create prototype 0105](https://raw.githack.com/ThatAnarchyDude/Psyduck-Yellow-Releases/main/prototype-0105/index.html). It builds from your original USA HeartGold file in your browser; nothing is uploaded. The finished game is named "Psyduck Yellow Prototype 0105.nds".

What changed since 0086 (internal builds 0087–0105):
- **Pokémon Tower** is rebuilt to Yellow's floor plans (seven floors, trainers, the purified zone, Mr. Fuji's rescue scenes).
- **Mt. Moon, Rock Tunnel, Rocket Hideout and Silph Co.** are rebuilt from Yellow's maps: cave floors roll wild encounters, the Hideout has its spin-tile mazes and Lift Key, Silph Co. has 11 floors with Card Key doors.
- **Pokémon Mansion** (four floors, statue switches and gates, holes, diaries) and its Secret Key, which opens the Cinnabar Gym door.
- **Viridian Gym** has Yellow's layout, spin tiles and all eight trainers. **Victory Road** has Yellow's three floors with boulder switches.
- **Safari Zone** (four areas, wild Pokémon, items), the Gold Teeth, the Fishing Guru's Surf and the Warden's Strength swap in Fuchsia.
- **Fix:** Vermilion's Pokémon Center and two houses no longer show a black screen (an invalid character sprite).
- **Pokédex:** all 1,026 entries were checked; registering a Pokémon from No. 650 onward no longer wipes the "seen" marks of other entries.
- Not changed: the save layout and Johto.

Reported, not fixed: a freeze when arriving in Cerulean after Route 25 (not reproduced). Checked: small emulator tests on prepared saves and a sweep of all 587 maps (see the read-me).


## October 28, 2026 — prototype 0110 (BETA pre-release)

**BETA PRE-RELEASE, FOR TESTING ONLY. Not a complete game. Only the Kanto campaign, up to the first Hall of Fame, has been developed. Johto is NOT ready — do not go there.**

[Create prototype 0110](https://raw.githack.com/ThatAnarchyDude/Psyduck-Yellow-Releases/main/prototype-0110/index.html). It builds from your original USA HeartGold file in your browser; nothing is uploaded. The finished game is named "Psyduck Yellow Prototype 0110.nds".

What changed since 0105 (internal builds 0106–0110):
- **VS banners** now show the real trainer: the Elite Four (Lorelei, Bruno, Agatha, Lance) and Champion Blue each have their own name (Champion Blue used to read GIOVANNI).
- **Novareon** now counts in the Pokédex number on the Trainer Card.
- **Strength** works with Kanto badges: the Rainbow Badge (or the Plain Badge) is enough, both in the party menu and on boulders. Before, a player with only Kanto badges could never use it.
- **Victory Road:** the puzzle boulders are real Strength boulders (they were Rock Smash rocks), the switches and the 3F hole are drawn, and the barriers sit where Yellow's do. With Strength (HM04 from the Warden in Fuchsia) and the Rainbow Badge, push a boulder onto the first switch on 2F to open the way, as in Yellow. The boulder that blocks the main route on 2F cannot be pushed.
- Not changed: the save layout and Johto.

Reported, not fixed: a freeze when arriving in Cerulean after Route 25 (not reproduced). Checked: small emulator tests on prepared saves, the puzzles of the Vermilion, Saffron and Fuchsia gyms, and Victory Road's 1F and 2F puzzles (see the read-me).


## November 3, 2026 — BETA 0.1.57 (prototype 0157, BETA)

**BETA, FOR TESTING ONLY. Not a complete game. The Kanto campaign is built; the first parts of the Johto postgame are built but Johto is unfinished and has not been played through.**

[Create BETA 0.1.57](https://raw.githack.com/Doctor-Pokemon/Psyduck-Yellow-Releases/main/prototype-0157/index.html). It builds from your original USA HeartGold file in your browser; nothing is uploaded. The finished game is named "Pokemon Psyduck Yellow BETA 0.1.57.nds".

What changed since 0110 (internal builds 0111–0157):
- **Johto postgame, first parts (unfinished):** after the first Hall of Fame the credits lead back to your room in Pallet Town; Mom hands over the Pokégear if you lack it and Oak gives an S.S. Aqua ticket. The ferry from Vermilion is the only way to Johto (the Route 22 gate, the Magnet Train and Fly stay closed until you arrive). On arrival Elm phones, Fly to New Bark Town unlocks, Elm gives a Johto starter and the Mega Ring, Mr. Pokémon gives the matching Mega Stone, and Oak upgrades the Pokédex to National. All of this has only been checked on prepared saves.
- **Johto scales with your Johto badges:** Gym Leaders, Silver and scripted Johto battles use level 60 + 5 per Johto badge; ordinary Johto trainers and wild Pokémon climb from their original level to 100 at eight badges. The Johto League needs all 16 badges and has six level-100 Pokémon per member; Red on Mt. Silver is level 100 with a small stat boost.
- **Town Map:** shows only Kanto (opens on Pallet Town, the cursor cannot leave Kanto) until you reach Johto; Johto and the New Bark Town Fly point appear after Elm's call.
- **Starter line redesigned:** the starter Psyduck evolves with a Moon Stone into the Water/Psychic Golduck; Eevee gets nine new Eeveelutions (Brawleon, Venomeon, Duneon, Zephyreon, Chryseon, Strateon, Wraitheon, Wyrmeon, Ferreon) through stones, Sun/Moon, the Dusk Stone and held items, and the Stellar-type **Stellareon** (the old Novareon, renamed) through the Stellar Sandwich. Every starter-line Pokémon has its own Mega, new battle sprites and icons, and a Pokédex entry (501–509).
- **Mega Typhlosion** (with Typhlosionite) for the Johto starter, and the Mega Stones are no longer sold in the Marts.
- **Kanto Marts:** one shared badge-based stock in every Kanto Mart; the Viridian Mart now sells Poké Balls (its second vendor used to be attached to a hidden NPC).
- **Bedroom:** no item ball any more; the bedroom PC starts with 999 Max Repel, 999 Rare Candy and 999 of each evolution item.
- **Rare Candy fix:** using several candies at once now offers the moves learned on the way (the starters never did, for about 50 versions).
- **Caves and facilities:** Mt. Moon, Rock Tunnel and Victory Road have ladder art and proper single-block warps, the cave exits glow, Mt. Moon has its blockade, and every rebuilt floor has art on its warps.
- **3DS fixes:** a crash in Cerulean (a missing sprite animation) is guarded, Pewter's entry script and the Viridian Forest gatehouse NPCs were fixed; the Cerulean fix was confirmed on a real 3DS, the others are untested on hardware.
- **Banner:** the title reads "Psyduck Yellow (BETA)" with a Psyduck icon.
- Not changed: the save layout.

Reported, not fixed: the top screen sometimes turns black in the overworld (a save and reload fixes it); a freeze when arriving in Cerulean after Route 25 (not reproduced); the Union Room. Checked: small emulator tests on prepared saves (see the read-me). Source to rebuild this version: [https://github.com/Doctor-Pokemon/corvus-workshop/tree/publish-0157/psyduck-yellow/source](https://github.com/Doctor-Pokemon/corvus-workshop/tree/publish-0157/psyduck-yellow/source), proposed to ThatAnarchyDude/corvus-workshop (psyduck-yellow/source) by pull request.


## November 3, 2026 — BETA 0.1.58 (prototype 0158, BETA)

**BETA, FOR TESTING ONLY. Not a complete game. The Kanto campaign is built; the first parts of the Johto postgame are built but Johto is unfinished and has not been played through.**

[Create BETA 0.1.58](https://raw.githack.com/Doctor-Pokemon/Psyduck-Yellow-Releases/main/prototype-0158/index.html). It builds from your original USA HeartGold file in your browser; nothing is uploaded. The finished game is named "Pokemon Psyduck Yellow BETA 0.1.58.nds".

What changed since 0110 (internal builds 0111–0157):
- **Replaces BETA 0.1.57, which crashed in battle (use 0.1.58 instead):** the Town Map change in 0.1.57 accidentally overwrote the first instruction of a battle routine, so the first move you used (for example Quick Attack in the first battle in Oak's lab) froze or crashed the game. Fixed and checked in an emulator battle.
- **Johto postgame, first parts (unfinished):** after the first Hall of Fame the credits lead back to your room in Pallet Town; Mom hands over the Pokégear if you lack it and Oak gives an S.S. Aqua ticket. The ferry from Vermilion is the only way to Johto (the Route 22 gate, the Magnet Train and Fly stay closed until you arrive). On arrival Elm phones, Fly to New Bark Town unlocks, Elm gives a Johto starter and the Mega Ring, Mr. Pokémon gives the matching Mega Stone, and Oak upgrades the Pokédex to National. All of this has only been checked on prepared saves.
- **Johto scales with your Johto badges:** Gym Leaders, Silver and scripted Johto battles use level 60 + 5 per Johto badge; ordinary Johto trainers and wild Pokémon climb from their original level to 100 at eight badges. The Johto League needs all 16 badges and has six level-100 Pokémon per member; Red on Mt. Silver is level 100 with a small stat boost.
- **Town Map:** shows only Kanto (opens on Pallet Town, the cursor cannot leave Kanto) until you reach Johto; Johto and the New Bark Town Fly point appear after Elm's call.
- **Starter line redesigned:** the starter Psyduck evolves with a Moon Stone into the Water/Psychic Golduck; Eevee gets nine new Eeveelutions (Brawleon, Venomeon, Duneon, Zephyreon, Chryseon, Strateon, Wraitheon, Wyrmeon, Ferreon) through stones, Sun/Moon, the Dusk Stone and held items, and the Stellar-type **Stellareon** (the old Novareon, renamed) through the Stellar Sandwich. Every starter-line Pokémon has its own Mega, new battle sprites and icons, and a Pokédex entry (501–509).
- **Mega Typhlosion** (with Typhlosionite) for the Johto starter, and the Mega Stones are no longer sold in the Marts.
- **Kanto Marts:** one shared badge-based stock in every Kanto Mart; the Viridian Mart now sells Poké Balls (its second vendor used to be attached to a hidden NPC).
- **Bedroom:** no item ball any more; the bedroom PC starts with 999 Max Repel, 999 Rare Candy and 999 of each evolution item.
- **Rare Candy fix:** using several candies at once now offers the moves learned on the way (the starters never did, for about 50 versions).
- **Caves and facilities:** Mt. Moon, Rock Tunnel and Victory Road have ladder art and proper single-block warps, the cave exits glow, Mt. Moon has its blockade, and every rebuilt floor has art on its warps.
- **3DS fixes:** a crash in Cerulean (a missing sprite animation) is guarded, Pewter's entry script and the Viridian Forest gatehouse NPCs were fixed; the Cerulean fix was confirmed on a real 3DS, the others are untested on hardware.
- **Banner:** the title reads "Psyduck Yellow (BETA)" with a Psyduck icon.
- Not changed: the save layout.

Reported, not fixed: the top screen sometimes turns black in the overworld (a save and reload fixes it); a freeze when arriving in Cerulean after Route 25 (not reproduced); the Union Room. Checked: small emulator tests on prepared saves (see the read-me). Source to rebuild this version: [https://github.com/Doctor-Pokemon/corvus-workshop/tree/publish-0158/psyduck-yellow/source](https://github.com/Doctor-Pokemon/corvus-workshop/tree/publish-0158/psyduck-yellow/source), proposed to ThatAnarchyDude/corvus-workshop (psyduck-yellow/source) by pull request.


## November 3, 2026 — BETA 0.1.60 (prototype 0160, BETA)

**BETA, FOR TESTING ONLY. Not a complete game. The Kanto campaign is built; the first parts of the Johto postgame are built but Johto is unfinished and has not been played through.**

[Create BETA 0.1.60](https://raw.githack.com/Doctor-Pokemon/Psyduck-Yellow-Releases/main/prototype-0160/index.html). It builds from your original USA HeartGold file in your browser; nothing is uploaded. The finished game is named "Pokemon Psyduck Yellow BETA 0.1.60.nds".

What changed since 0110 (internal builds 0111–0157):
- **Replaces BETA 0.1.58 and 0.1.57.** 0.1.57 crashed in battle (the first move you used); 0.1.58 fixed that but its Town Map could still be scrolled into Johto right after getting the Pokégear. Use 0.1.60.
- **Town Map fix:** the Town Map and the Fly map now stay Kanto-only until Elm calls you in Johto, even if your game already set New Bark Town's Fly point. Before, walking into Pallet Town set that Fly point at the start of the game, and the lock took it as "Johto unlocked".
- **Fly points:** walking into Pallet Town no longer unlocks New Bark Town's Fly point, and Pallet Town itself can now be a Fly destination.
- **Johto postgame, first parts (unfinished):** after the first Hall of Fame the credits lead back to your room in Pallet Town; Mom hands over the Pokégear if you lack it and Oak gives an S.S. Aqua ticket. The ferry from Vermilion is the only way to Johto (the Route 22 gate, the Magnet Train and Fly stay closed until you arrive). On arrival Elm phones, Fly to New Bark Town unlocks, Elm gives a Johto starter and the Mega Ring, Mr. Pokémon gives the matching Mega Stone, and Oak upgrades the Pokédex to National. All of this has only been checked on prepared saves.
- **Johto scales with your Johto badges:** Gym Leaders, Silver and scripted Johto battles use level 60 + 5 per Johto badge; ordinary Johto trainers and wild Pokémon climb from their original level to 100 at eight badges. The Johto League needs all 16 badges and has six level-100 Pokémon per member; Red on Mt. Silver is level 100 with a small stat boost.
- **Town Map:** shows only Kanto (opens on Pallet Town, the cursor cannot leave Kanto) until you reach Johto; Johto and the New Bark Town Fly point appear after Elm's call.
- **Starter line redesigned:** the starter Psyduck evolves with a Moon Stone into the Water/Psychic Golduck; Eevee gets nine new Eeveelutions (Brawleon, Venomeon, Duneon, Zephyreon, Chryseon, Strateon, Wraitheon, Wyrmeon, Ferreon) through stones, Sun/Moon, the Dusk Stone and held items, and the Stellar-type **Stellareon** (the old Novareon, renamed) through the Stellar Sandwich. Every starter-line Pokémon has its own Mega, new battle sprites and icons, and a Pokédex entry (501–509).
- **Mega Typhlosion** (with Typhlosionite) for the Johto starter, and the Mega Stones are no longer sold in the Marts.
- **Kanto Marts:** one shared badge-based stock in every Kanto Mart; the Viridian Mart now sells Poké Balls (its second vendor used to be attached to a hidden NPC).
- **Bedroom:** no item ball any more; the bedroom PC starts with 999 Max Repel, 999 Rare Candy and 999 of each evolution item.
- **Rare Candy fix:** using several candies at once now offers the moves learned on the way (the starters never did, for about 50 versions).
- **Caves and facilities:** Mt. Moon, Rock Tunnel and Victory Road have ladder art and proper single-block warps, the cave exits glow, Mt. Moon has its blockade, and every rebuilt floor has art on its warps.
- **3DS fixes:** a crash in Cerulean (a missing sprite animation) is guarded, Pewter's entry script and the Viridian Forest gatehouse NPCs were fixed; the Cerulean fix was confirmed on a real 3DS, the others are untested on hardware.
- **Banner:** the title reads "Psyduck Yellow (BETA)" with a Psyduck icon.
- Not changed: the save layout.

Reported, not fixed: the top screen sometimes turns black in the overworld (a save and reload fixes it); a freeze when arriving in Cerulean after Route 25 (not reproduced); the Union Room. Checked: small emulator tests on prepared saves (see the read-me). Source to rebuild this version: [https://github.com/Doctor-Pokemon/corvus-workshop/tree/publish-0160/psyduck-yellow/source](https://github.com/Doctor-Pokemon/corvus-workshop/tree/publish-0160/psyduck-yellow/source), proposed to ThatAnarchyDude/corvus-workshop (psyduck-yellow/source) by pull request.


## November 3, 2026 — BETA 0.1.61 (prototype 0161, BETA)

**BETA, FOR TESTING ONLY. Not a complete game. The Kanto campaign is built; the first parts of the Johto postgame are built but Johto is unfinished and has not been played through.**

[Create BETA 0.1.61](https://raw.githack.com/Doctor-Pokemon/Psyduck-Yellow-Releases/main/prototype-0161/index.html). It builds from your original USA HeartGold file in your browser; nothing is uploaded. The finished game is named "Pokemon Psyduck Yellow BETA 0.1.61.nds".

What changed since 0110 (internal builds 0111–0157):
- **Replaces BETA 0.1.60, 0.1.58 and 0.1.57.** 0.1.57 crashed in battle (the first move you used); 0.1.58 fixed that but its Town Map could still be scrolled into Johto early; 0.1.60 fixed that. 0.1.61 adds the Pokédex change below. Use 0.1.61.
- **Pokédex:** a New Game now starts with the Kanto Pokédex (the 151 Kanto Pokémon, no National switch) instead of the National Pokédex. Oak upgrades it to the National Pokédex later, at Mr. Pokémon's house in the Johto postgame, as planned.
- **Town Map fix:** the Town Map and the Fly map now stay Kanto-only until Elm calls you in Johto, even if your game already set New Bark Town's Fly point. Before, walking into Pallet Town set that Fly point at the start of the game, and the lock took it as "Johto unlocked".
- **Fly points:** walking into Pallet Town no longer unlocks New Bark Town's Fly point, and Pallet Town itself can now be a Fly destination.
- **Johto postgame, first parts (unfinished):** after the first Hall of Fame the credits lead back to your room in Pallet Town; Mom hands over the Pokégear if you lack it and Oak gives an S.S. Aqua ticket. The ferry from Vermilion is the only way to Johto (the Route 22 gate, the Magnet Train and Fly stay closed until you arrive). On arrival Elm phones, Fly to New Bark Town unlocks, Elm gives a Johto starter and the Mega Ring, Mr. Pokémon gives the matching Mega Stone, and Oak upgrades the Pokédex to National. All of this has only been checked on prepared saves.
- **Johto scales with your Johto badges:** Gym Leaders, Silver and scripted Johto battles use level 60 + 5 per Johto badge; ordinary Johto trainers and wild Pokémon climb from their original level to 100 at eight badges. The Johto League needs all 16 badges and has six level-100 Pokémon per member; Red on Mt. Silver is level 100 with a small stat boost.
- **Town Map:** shows only Kanto (opens on Pallet Town, the cursor cannot leave Kanto) until you reach Johto; Johto and the New Bark Town Fly point appear after Elm's call.
- **Starter line redesigned:** the starter Psyduck evolves with a Moon Stone into the Water/Psychic Golduck; Eevee gets nine new Eeveelutions (Brawleon, Venomeon, Duneon, Zephyreon, Chryseon, Strateon, Wraitheon, Wyrmeon, Ferreon) through stones, Sun/Moon, the Dusk Stone and held items, and the Stellar-type **Stellareon** (the old Novareon, renamed) through the Stellar Sandwich. Every starter-line Pokémon has its own Mega, new battle sprites and icons, and a Pokédex entry (501–509).
- **Mega Typhlosion** (with Typhlosionite) for the Johto starter, and the Mega Stones are no longer sold in the Marts.
- **Kanto Marts:** one shared badge-based stock in every Kanto Mart; the Viridian Mart now sells Poké Balls (its second vendor used to be attached to a hidden NPC).
- **Bedroom:** no item ball any more; the bedroom PC starts with 999 Max Repel, 999 Rare Candy and 999 of each evolution item.
- **Rare Candy fix:** using several candies at once now offers the moves learned on the way (the starters never did, for about 50 versions).
- **Caves and facilities:** Mt. Moon, Rock Tunnel and Victory Road have ladder art and proper single-block warps, the cave exits glow, Mt. Moon has its blockade, and every rebuilt floor has art on its warps.
- **3DS fixes:** a crash in Cerulean (a missing sprite animation) is guarded, Pewter's entry script and the Viridian Forest gatehouse NPCs were fixed; the Cerulean fix was confirmed on a real 3DS, the others are untested on hardware.
- **Banner:** the title reads "Psyduck Yellow (BETA)" with a Psyduck icon.
- Not changed: the save layout.

Reported, not fixed: the top screen sometimes turns black in the overworld (a save and reload fixes it); a freeze when arriving in Cerulean after Route 25 (not reproduced); the Union Room. Checked: small emulator tests on prepared saves (see the read-me). Source to rebuild this version: [https://github.com/Doctor-Pokemon/corvus-workshop/tree/publish-0161/psyduck-yellow/source](https://github.com/Doctor-Pokemon/corvus-workshop/tree/publish-0161/psyduck-yellow/source), proposed to ThatAnarchyDude/corvus-workshop (psyduck-yellow/source) by pull request.


## November 3, 2026 — BETA 0.1.6.8 (prototype 0168, BETA)

**BETA, FOR TESTING ONLY. Not a complete game. The Kanto campaign is built; the first parts of the Johto postgame are built but Johto is unfinished and has not been played through.**

[Create BETA 0.1.6.8](https://raw.githack.com/Doctor-Pokemon/Psyduck-Yellow-Releases/main/prototype-0168d/index.html). It builds from your original USA HeartGold file in your browser; nothing is uploaded. The finished game is named "Pokemon Psyduck Yellow 0-1-6-8.nds".

What changed since 0.1.61 (internal builds 0162–0173):
- **Replaces BETA 0.1.61.** Use 0.1.6.8: it also opens the way from Lavender Town to Celadon, and from Celadon's streets into the Game Corner and the Rocket Hideout, which 0.1.61 left closed.
- **Saffron Fighting Dojo (new):** the man in the Dojo now says the Karate King is away, "...but I can still teach you a lesson.", and battles you as a Black Belt with Yellow's Karate Master team (Hitmonlee and Hitmonchan, level 37). After you win, two Poké Balls behind him unlock: pick Hitmonlee or Hitmonchan (level 30, holding a Black Belt); the other ball disappears.
- **Rocket Hideout (new):** the spinner (arrow) tiles on B2F and B3F now show a red pad with a white arrow pointing the way each one pushes you, so the mazes can be read.
- **Celadon City (new):** the Game Corner (with the Rocket guard and the poster to the Rocket Hideout) now has a door from the street: the blue arched door. Mr. Game's room moved behind the red door next to it, and a door in the middle of his north wall leads to the Prize Redemption room, whose south door leads back.
- **Route 7 / Route 8 tunnel (new):** the sealed Underground Path doors on Route 8 (east of the Saffron gatehouse) and Route 7 now lead to each other, so you can get from Lavender Town to Celadon City before Saffron opens. This is a plain door-to-door shortcut with no tunnel interior yet. The old notice on Route 7 still says the path is sealed.
- **Lavender Town:** the Radio Tower door leads straight to Pokémon Tower 1F and its sign reads like Yellow's Pokémon Tower sign; both go back to the Radio Tower after your first Hall of Fame.
- **Pewter City:** Brock's escort walks at double speed on the straights and normal speed around corners; you cannot move until he has left the screen, and he stays at his post until you hold the Boulder Badge.
- **Kanto Marts:** both clerks sell in every Kanto Mart: the lower clerk the supplies and the upper clerk the Poké Balls.
- **Bag:** the custom reusable TMs (Bide, Water Gun, Mega Punch, Whirlwind, Bubble Beam, Thunder Wave, Seismic Toss) show as TM with their number instead of "HM 00".
- **Vermilion Gym:** the sign now reads "The Lightning Unovan".
- Not changed: the save layout.

Reported, not fixed: pressing A on a Celadon Game Corner slot machine hangs the game (the games are not built; do not use them); the top screen sometimes turns black in the overworld (a save and reload fixes it); cut-off move descriptions on the summary Moves page; the Lavender building's outside picture; a freeze when arriving in Cerulean after Route 25 (not reproduced); the Union Room. Checked: small emulator tests on prepared saves (see the read-me). Source to rebuild this version: [{SOURCE_URL}]({SOURCE_URL}).


## November 4, 2026 — BETA 0.1.6.9 (prototype 0169, BETA)

**BETA, FOR TESTING ONLY. Not a complete game. The Kanto campaign is built; the first parts of the Johto postgame are built but Johto is unfinished and has not been played through.**

[Create BETA 0.1.6.9](https://raw.githack.com/Doctor-Pokemon/Psyduck-Yellow-Releases/main/prototype-0169/index.html). It builds from your original USA HeartGold file in your browser; nothing is uploaded. The finished game is named "Pokemon Psyduck Yellow 0-1-6-9.nds".

What changed since 0.1.6.8 (internal builds 0174–0185):
- **Replaces BETA 0.1.6.8.** Use 0.1.6.9: it has everything 0.1.6.8 had and finishes the road to Fuchsia: Strength and Surf can now be obtained in the game.
- **Strength and Surf (new):** Sabrina gives you HM04 Strength after the Marsh Badge, and Janine (Fuchsia Gym) gives you HM03 Surf after your first win there, each once and with a new line from the leader. Strength now works with the Plain Badge or the Marsh Badge (it used to accept the Rainbow Badge). The Safari Zone is no longer on the route (HeartGold already has one in Johto).
- **Fuchsia City (new):** Officer Jenny now stands in the Route 15 and Route 18 gatehouses and turns you back, with a rockslide line, until you hold the Marsh Badge (the Route 19 gatehouse was already closed). The Warden's granddaughter gives you his GOLD TEETH; the Warden thanks you with a NUGGET and a pun, then gives a NUGGET once a day, and after that he is only at home in the day and evening. Fixed: a full bag at his first NUGGET no longer leaves him mumbling forever.
- **Route 12 Snorlax (new):** a sleeping Snorlax now sits on the Route 12 side pier from the start of the game (HeartGold hid it until the postgame). Talk to it with the Poke Flute from Mr. Fuji: you play the flute (jingle and message), it wakes and you battle it. The Poke Flute is now a real key item: it sits in the Key Items pocket, cannot be thrown away, and has the Yellow Flute's icon.
- **Celadon Game Corner:** pressing A on a slot machine now shows "This machine is out of order." instead of hanging the game.
- **Bag icons:** the Running Shoes and the Silph Scope have real icons instead of the "?" placeholder.
- Not changed: the save layout.

Reported, not fixed: the top screen sometimes turns black in the overworld (a save and reload fixes it); cut-off move descriptions on the summary Moves page; the Lavender building's outside picture; a freeze when arriving in Cerulean after Route 25 (not reproduced); the Union Room; no USE button for the Poke Flute in the bag; the Gen 5-9 items still show a "?" icon. Checked: small emulator tests on prepared saves (see the read-me), nothing confirmed on a real 3DS yet. Source to rebuild this version: [{SOURCE_URL}]({SOURCE_URL}).


## November 11, 2026 — BETA 0.2.0.0 (prototype 0200, BETA)

**All features may not be in final version. BETA, FOR TESTING ONLY. Not a complete game. The Kanto campaign is built; more of the Johto postgame is built but Johto is unfinished and has not been played through.**

[Create BETA 0.2.0.0](https://raw.githack.com/Doctor-Pokemon/Psyduck-Yellow-Releases/main/prototype-0200/index.html). It builds from your original USA HeartGold file in your browser; nothing is uploaded. The finished game is named "Pokemon Psyduck Yellow 0-2-0-0.nds".

What changed since 0.1.6.9 (internal builds 0186-0230):
- **Replaces BETA 0.1.6.9.** Everything from 0.1.6.9 is still here. **All features may not be in final version.**
- **Johto postgame, further along:** the first Johto scenes (Elm's lab, the New Bark Town and Route 29 gate scenes) were repaired; a Johto Gym Leader is always in the gym until you have beaten him, and the postgame weekday schedule applies afterwards; Johto Gym Leaders' teams scale with your Johto badges; the S.S. Aqua ferry and its lost-granddaughter quest follow HeartGold's own flow.
- **HMs from the Kanto gyms:** Brock gives Rock Smash, Misty Waterfall, Surge Fly, Blaine Rock Climb and Giovanni Whirlpool; the S.S. Anne captain gives Cut; Sabrina still gives Strength and Janine Surf. Each leader says what the HM does in the field and which Badge unlocks it.
- **Silph Co. Field Kit:** after the Master Ball the Silph Co. President also gives you a Field Kit. With the right Badge it lets you clear Cut trees, Rock Smash rocks and Strength boulders without a Pokémon that knows the move.
- **Bag descriptions:** items show real descriptions again (HeartGold's own text for the original items, new text for 52 of the added items).
- **National Dex after your first Hall of Fame:** Kanto and Johto then use a second set of wild Pokémon tables. Hundreds of species the game never handed out now turn up in the rarer slots of grass, caves and water (legendary-class Pokémon are held back for later events). Before the first Hall of Fame nothing changes.
- **Evolutions:** the Linking Cord now evolves every Pokémon that evolves by trade. Spritzee needs a held Sachet and Swirlix a held Whipped Dream, as in the games, and Kubfu can use its Scrolls.
- **Pokémon League shop:** after your first Hall of Fame the clerk in the Pokémon League lobby also sells the evolution items nothing else gives out (the stones, Linking Cord, Whipped Dream, Sachet, Apples, Pots, Galarica items, Black Augurite, Peat Block, Scrolls, Armors and Metal Alloy).
- **Form Trader:** a new NPC in the Johto Safari Zone Gate swaps a Pokémon for its Alolan or Galarian form (34 forms). Its stats, ability and moves follow the new form. The swap is one way.
- **3DS:** a red-screen crash right before Morty's battle was worked around (confirmed on a real 3DS).
- Not changed: the save layout.

Known issues: The top screen can turn black in the overworld (a save and reload fixes it). Some move descriptions on the summary screen's Moves page are cut off at the right edge. Two red-screen crashes were each reported once on a real 3DS and could not be reproduced: falling off the path on the way out of the Ecruteak Gym, and opening the Pokémon menu. The new wild Pokémon, the League shop, the evolution changes and the Form Trader have only had small emulator tests on prepared saves; most of the 34 forms were never tried. Wild Pokémon levels in Johto are not scaled by badges yet. Many of the added Gen 5-9 items still show a "?" icon in the bag. The Lavender Town building with the Pokémon Tower door still looks like the Radio Tower from outside. Johto is unfinished.


## November 11, 2026 — BETA 0.2.1.0 (prototype 0210, BETA)

**All features may not be in final version. BETA, FOR TESTING ONLY. Not a complete game. The Kanto campaign is built; more of the Johto postgame is built but Johto is unfinished and has not been played through.**

[Create BETA 0.2.1.0](https://raw.githack.com/Doctor-Pokemon/Psyduck-Yellow-Releases/main/prototype-0210/index.html). It builds from your original USA HeartGold file in your browser; nothing is uploaded. The finished game is named "Pokemon Psyduck Yellow 0-2-1-0.nds".

What changed since 0.2.0.0:
- Added Hisuian Forms to Form Trader NPC.
- Not changed: the save layout.

Known issues: The top screen can turn black in the overworld (a save and reload fixes it). Some move descriptions on the summary screen's Moves page are cut off at the right edge. Two red-screen crashes were each reported once on a real 3DS and could not be reproduced: falling off the path on the way out of the Ecruteak Gym, and opening the Pokémon menu. The new wild Pokémon, the League shop, the evolution changes and the Form Trader have only had small emulator tests on prepared saves; most of the forms the Form Trader offers were never tried. Wild Pokémon levels in Johto are not scaled by badges yet. Many of the added Gen 5-9 items still show a "?" icon in the bag. The Lavender Town building with the Pokémon Tower door still looks like the Radio Tower from outside. Johto is unfinished.


## November 12, 2026 — ALPHA 0.1 (pre-release)

**All features may not be in final version. PRE-RELEASE: still in the late stages of testing, but so far it seems to be complete. Johto is unfinished and has not been played through.**

[Create ALPHA 0.1](https://raw.githack.com/Doctor-Pokemon/Psyduck-Yellow-Releases/main/prototype-alpha01d/index.html). It builds from your original USA HeartGold file in your browser; nothing is uploaded. The finished game is named "Pokemon Psyduck Yellow ALPHA 0-1.nds". If you run into any problem, please let us know by submitting an official Issue in the Issues section of this repository: https://github.com/Doctor-Pokemon/Psyduck-Yellow-Releases/issues

What changed since 0.2.1.0:
- Legendary Pokémon can now be obtained. After your first Hall of Fame, Celebi waits at the Ilex Forest shrine, Regirock in Union Cave, Regice on the deepest floor of the Ice Path, Registeel in Mt. Mortar, Uxie outside the Ruins of Alph, Mesprit at the Lake of Rage and Azelf in Union Cave, each once you own enough Johto badges and only while that species is not yet registered as caught.
- Mr. Pokémon now gives both the Blue Orb and the Red Orb. With the Red Orb in your bag, the orb in the Embedded Tower (the chamber behind the lower door on Route 47) summons one legendary Pokémon per day (a new one each weekday): it appears as its own follower sprite, walks up to you, and the battle starts when it touches you. Mew and Arceus can only appear once nearly all other Pokémon are registered as caught.
- Added a Card Album key item with Gym Leader and Elite Four cards (Kanto and Johto) in three rarities. The card texts are placeholders.
- Lorelei and Agatha have their own battle and overworld sprites, and the Kanto Elite Four speak their Pokémon Yellow lines.
- Fixed a freeze: the battle against Lorelei (and the one against Agatha) in the Kanto Elite Four never started on emulators and crashed on a 3DS.
- Fixed the abilities of the new Eeveelutions and of Novareon: they showed impossible ability numbers and the wrong second and hidden abilities; they now have their intended abilities.
- The Jade Orb can be obtained again: after you have caught both Kyogre and Groudon in the Embedded Tower, Professor Oak gives it to you, and it now opens the way to Rayquaza. The orb in the Embedded Tower now works in all three chambers.
- The player's PC Item Storage now starts empty on a New Game (no starting items, evolution items or charms), and Fly can no longer be used until you have the Thunder Badge (the Fly HM still comes from Lt. Surge).
- Trainers' Pokémon no longer come out of Cherish Balls, and the Johto Gym Leaders no longer mention badges unlocking HM field moves (the HMs now come from the Kanto leaders).
- Not changed: the save layout.

Known issues: Rayquaza and the Embedded Tower after the Jade Orb have only been checked in pieces on prepared test saves, not played through. Catching the new legendary Pokémon, the weekly rollover of the daily encounter and the real Mew and Arceus conditions (nearly the whole National Pokédex registered) have not been tested end to end. The battle music of the daily Embedded Tower encounter was set up through the game engine but has not been confirmed by ear. Several Johto characters (not the Gym Leaders) still hand out HMs that you already own from Kanto. The top screen can turn black in the overworld (a save and reload fixes it). Some move descriptions on the summary screen's Moves page are cut off at the right edge. Two red-screen crashes were each reported once on a real 3DS and could not be reproduced: falling off the path on the way out of the Ecruteak Gym, and opening the Pokémon menu. Many of the added Gen 5-9 items still show a "?" icon in the bag. The Lavender Town building with the Pokémon Tower door still looks like the Radio Tower from outside. Johto is unfinished.


## November 13, 2026 — ALPHA 0.2.2 (pre-release)

**All features may not be in final version. PRE-RELEASE: still in the late stages of testing, but so far it seems to be complete. Johto is unfinished and has not been played through.**

[Create ALPHA 0.2.2](https://raw.githack.com/Doctor-Pokemon/Psyduck-Yellow-Releases/main/prototype-alpha022b/index.html). It builds from your original USA HeartGold file in your browser; nothing is uploaded. The finished game is named "Pokemon Psyduck Yellow ALPHA 0-2-2.nds". If you run into any problem, please let us know by submitting an official Issue in the Issues section of this repository: https://github.com/Doctor-Pokemon/Psyduck-Yellow-Releases/issues

What changed since ALPHA 0.1:
- The Silph Co. Field Kit now covers more: with the Kit in your bag and the right Badge, Surf, Rock Climb, Waterfall and Whirlpool work without a Pokémon that knows the move (Cut, Rock Smash and Strength already did). Its lines no longer name your Pokémon ("Field Kit used Strength!").
- Added a Taxi Pager key item: Lt. Surge gives it to you, once, with the Thunder Badge. Using it from the bag opens the Fly map and your lead Pokémon flies you there (a Corviknight shows in the Fly animation). Its texts are placeholders.
- The Magnet Train Pass can be earned: winning the Kanto League now switches the Power Plant on, then the Copycat in Saffron City (her Clefairy doll, found through the woman in the Vermilion Pokémon Fan Club) gives you the Pass.
- Steven Stone is back in the Pewter Museum and in Pewter City. The Hiker at the Embedded Tower entrance on Route 47 gives you an Enigma Stone; with it, the museum plays Steven's Enigma Stone scene, and afterwards Steven and Latios wait outside the museum in Pewter City. Latios can be battled (level 60 plus 5 for every Johto Badge) and caught. This chain has not been played through in order.
- The Vs. Recorder is back as a normal item, and the Card Album has its own key item.
- Fixed a softlock at the Olivine S.S. Aqua gate (a Professor Oak scene walked you out of the room) and one on the return ferry (talking to the sailor in the Vermilion port hall froze the game). Repaired eight NPC, sign and trigger scripts in six Kanto maps that ran another character's script.
- Not changed: the save layout.

Known issues: The Pewter City scenes with Steven and Latios, the Magnet Train ride after a real Hall of Fame and Rayquaza after the Jade Orb have only been checked in pieces on prepared test saves, not played through. Catching the new legendary Pokémon, the weekly rollover of the daily encounter and the real Mew and Arceus conditions (nearly the whole National Pokédex registered) have not been tested end to end. Several Johto characters (not the Gym Leaders) still hand out HMs that you already own from Kanto. The top screen can turn black in the overworld (a save and reload fixes it). Some move descriptions on the summary screen's Moves page are cut off at the right edge. Two red-screen crashes were each reported once on a real 3DS and could not be reproduced: falling off the path on the way out of the Ecruteak Gym, and opening the Pokémon menu. Many of the added Gen 5-9 items still show a "?" icon in the bag. The Lavender Town building with the Pokémon Tower door still looks like the Radio Tower from outside. Johto is unfinished.


## November 16, 2026 — ALPHA 1.0 (pre-release)

**All features may not be in final version. PRE-RELEASE: still in the late stages of testing, and complete apart from visual polish.**

[Create ALPHA 1.0](https://raw.githack.com/Doctor-Pokemon/Psyduck-Yellow-Releases/main/prototype-alpha10b/index.html). It builds from your original USA HeartGold file in your browser; nothing is uploaded. The finished game is named "Pokemon Psyduck Yellow ALPHA 1-0.nds". If you run into any problem, please let us know by submitting an official Issue in the Issues section of this repository: https://github.com/Doctor-Pokemon/Psyduck-Yellow-Releases/issues

What changed since ALPHA 0.2.2:
- Jesse and James of Team Rocket are real two-trainer double battles: at Mt. Moon after the fossil ambush, in the Celadon Rocket Hideout, in the Pokémon Tower, in a new scene on Silph Co.'s 11th floor, and in the Viridian Gym (where they stand in for Giovanni, with TM46 Thief as the reward). Their sprites, names and teams follow Yellow.
- A farewell scene with Jesse, James and Meowth now plays at the Indigo Plateau after you hold all sixteen Badges and before the second Hall of Fame. Afterwards the Meowth in the Goldenrod Radio Tower studio hosts Pokémon Talk, with its own intros, segments and a few special guests.
- Cinnabar Island is HeartGold's ruined island for the whole game, and after your first Hall of Fame Giovanni waits there. Blaine's Gym is back inside the Seafoam Islands cave.
- The Pewter Museum scientists revive fossils again: HeartGold's own scientist handles the Kanto fossils, and a second scientist revives Cover, Plume, Jaw and Sail Fossils and the Fossilized Bird, Fish, Drake and Dino pairs.
- More legendary and mythical Pokémon can be found in the Embedded Tower, Cresselia and Shaymin have their own spots, and the Pokédex Area page now shows where the added wild Pokémon live.
- The Johto Gym Leaders and Elite Four have new, tougher teams.
- The Celadon Department Store sells TM Trick Room, and HMs are no longer sold in shops.
- Fixed a red-screen crash at the Johto Hall of Fame on a real 3DS, and a field-menu bug that appeared after the Rocket farewell scene.
- Fixed the earlier known issues: the top screen turning black in the overworld, move descriptions cut off on the summary screen, the red-screen crashes in the Ecruteak Gym path and the Pokémon menu, and the Lavender Town building looking like the Radio Tower.
- Not changed: the save layout.

Known issues: Several Johto characters (not the Gym Leaders) still hand out HMs that you already own from Kanto. Many of the added Gen 5-9 items still show a "?" icon in the bag. Catching the new legendary Pokémon, the weekly rollover of the daily encounter and the real Mew and Arceus conditions (nearly the whole National Pokédex registered) have not been tested end to end. The Pewter City scenes with Steven and Latios, the Magnet Train ride after a real Hall of Fame and Rayquaza after the Jade Orb have only been checked in pieces on prepared test saves, not played through.


## November 18, 2026 — ALPHA 1.1 (pre-release)

**All features may not be in final version. PRE-RELEASE: still in the late stages of testing, and complete apart from visual polish.**

[Create ALPHA 1.1](https://raw.githack.com/Doctor-Pokemon/Psyduck-Yellow-Releases/main/prototype-alpha11/index.html). It builds from your original USA HeartGold file in your browser; nothing is uploaded. The finished game is named "Pokemon Psyduck Yellow ALPHA 1-1.nds". If you run into any problem, please let us know by submitting an official Issue in the Issues section of this repository: https://github.com/Doctor-Pokemon/Psyduck-Yellow-Releases/issues

What changed since ALPHA 1.0:
- The Kanto Gym Leaders now give out the ingredients for the Stellar Sandwich, one each with their badge: Brock and Surge give Canari Bread, Misty Salty Herba Mystica, Erika Sweet Herba Mystica, Janine Sour Herba Mystica, Sabrina the Stellar Tera Shard, Blaine Spicy Herba Mystica, and Jesse and James in the Viridian Gym the Bitter Herba Mystica.
- The Player's PC in every Pokémon Center now has the same Item Storage as the PC in your bedroom.
- More later-game items now have proper bag icons, including the Herba Mystica, the Stellar Tera Shard, Canari Bread, the Tera Shards, the Hyper berries and the Mochi. Item pictures come from the Serebii.net Item Dex and from PKHeX's item artwork (PKHeX is GPLv3; the credits are in the source).
- Fixed a freeze when you answered No to "Would you like to use another Repel?" (it showed up in the Pal Park, but happened anywhere).
- Fixed Technical Machines that could not be picked up while you already held the same one: you can now pick up a second copy.
- Not changed: the save layout.

Known issues: Several Johto characters (not the Gym Leaders) still hand out HMs that you already own from Kanto. Many of the added Gen 5-9 items still show a "?" icon in the bag. Catching the new legendary Pokémon, the weekly rollover of the daily encounter and the real Mew and Arceus conditions (nearly the whole National Pokédex registered) have not been tested end to end. The Pewter City scenes with Steven and Latios, the Magnet Train ride after a real Hall of Fame and Rayquaza after the Jade Orb have only been checked in pieces on prepared test saves, not played through. The new Stellar Sandwich ingredient gifts have only had small emulator checks (Erika, Janine, Sabrina, Brock and the Viridian Gym) and their messages are placeholders; Misty, Surge and Blaine have not been checked by hand.


## November 22, 2026 — ALPHA 1.2 (pre-release)

**All features may not be in final version. PRE-RELEASE: still in the late stages of testing, and complete apart from visual polish.**

[Create ALPHA 1.2](https://raw.githack.com/Doctor-Pokemon/Psyduck-Yellow-Releases/main/prototype-alpha12/index.html). It builds from your original USA HeartGold file in your browser; nothing is uploaded. The finished game is named "Pokemon Psyduck Yellow ALPHA 1-2.nds". If you run into any problem, please let us know by submitting an official Issue in the Issues section of this repository: https://github.com/Doctor-Pokemon/Psyduck-Yellow-Releases/issues

What changed since ALPHA 1.1:
- Fixed a crash on a real 3DS when you step from Cinnabar Island onto Route 20 (the same kind of entry script in a few other maps, mostly Gym and city maps, was changed the same way).
- Pokémon you receive as gifts now go to a PC box when your party is full, with a message after the usual "received" line. Gifts and revived fossils also ask whether you want to give the new Pokémon a nickname.
- The second Pewter Museum scientist now lets you choose which fossil to revive, with a menu of what you can actually revive, like the first scientist.
- Four new fossil Pokémon replace the Galar fossil revivals: the Fossilized Bird revives Raptozolt, the Fossilized Drake Dracosaur, the Fossilized Fish Dunklevish and the Fossilized Dino Arctosaur (new Pokédex pages 1036-1039, new art and icons). Their art was drawn by @MACKSFAKEMON, with thanks.
- Rayquaza can no longer learn Dragon Ascent by levelling up or from a Move Reminder: Grandma Wilma in Blackthorn City now teaches it, to any Rayquaza in your party that does not know it. The Rayquaza in the Embedded Tower already knows Dragon Ascent.
- Not changed: the save layout.

Known issues: Several Johto characters (not the Gym Leaders) still hand out HMs that you already own from Kanto. Many of the added Gen 5-9 items still show a "?" icon in the bag. The four new fossil Pokémon and the custom Eeveelutions do not follow you in the overworld yet (their follower art is not made), and their stats, moves, Pokédex heights and weights are first drafts. Catching the new legendary Pokémon, the weekly rollover of the daily encounter and the real Mew and Arceus conditions (nearly the whole National Pokédex registered) have not been tested end to end. The Pewter City scenes with Steven and Latios, the Magnet Train ride after a real Hall of Fame and Rayquaza after the Jade Orb have only been checked in pieces on prepared test saves, not played through. The new Stellar Sandwich ingredient gifts have only had small emulator checks (Erika, Janine, Sabrina, Brock and the Viridian Gym) and their messages are placeholders; Misty, Surge and Blaine have not been checked by hand.


## November 22, 2026 — ALPHA 1.3 (pre-release)

**All features may not be in final version. PRE-RELEASE: still in the late stages of testing, and complete apart from visual polish.**

[Create ALPHA 1.3](https://raw.githack.com/Doctor-Pokemon/Psyduck-Yellow-Releases/main/prototype-alpha13/index.html). It builds from your original USA HeartGold file in your browser; nothing is uploaded. The finished game is named "Pokemon Psyduck Yellow ALPHA 1-3.nds". If you run into any problem, please let us know by submitting an official Issue in the Issues section of this repository: https://github.com/Doctor-Pokemon/Psyduck-Yellow-Releases/issues

What changed since ALPHA 1.2:
- Fixed a crash on a real 3DS in some battles with a legendary Pokémon's special in-battle form change: the small emblem next to the battle menu is no longer shown for it (the form change itself still works).
- New key item: the **Pokémon Box Link**. Use it from the Bag, anywhere, to open your PC Boxes. The Oak's Lab aide gives it to you together with the Card Album.
- The Gracidea and the Prison Bottle no longer open the Taxi Pager's flight page when you use them from the Bag. The Gracidea works on Shaymin again; the Prison Bottle opens the party menu for now, and its Hoopa form change follows in a later version.
- Not changed: the save layout.

Known issues: The Prison Bottle, N-Solarizer, N-Lunarizer and Reins of Unity do not change any Pokémon yet (they are being added one version at a time). Several Johto characters (not the Gym Leaders) still hand out HMs that you already own from Kanto. Many of the added Gen 5-9 items still show a "?" icon in the bag. The four new fossil Pokémon and the custom Eeveelutions do not follow you in the overworld yet (their follower art is not made), and their stats, moves, Pokédex heights and weights are first drafts. Catching the new legendary Pokémon, the weekly rollover of the daily encounter and the real Mew and Arceus conditions (nearly the whole National Pokédex registered) have not been tested end to end. The Pewter City scenes with Steven and Latios, the Magnet Train ride after a real Hall of Fame and Rayquaza after the Jade Orb have only been checked in pieces on prepared test saves, not played through. The new Stellar Sandwich ingredient gifts have only had small emulator checks (Erika, Janine, Sabrina, Brock and the Viridian Gym) and their messages are placeholders; Misty, Surge and Blaine have not been checked by hand.


## November 22, 2026 — ALPHA 1.4 (pre-release)

**All features may not be in final version. PRE-RELEASE: still in the late stages of testing, and complete apart from visual polish.**

[Create ALPHA 1.4](https://raw.githack.com/Doctor-Pokemon/Psyduck-Yellow-Releases/main/prototype-alpha14/index.html). It builds from your original USA HeartGold file in your browser; nothing is uploaded. The finished game is named "Pokemon Psyduck Yellow ALPHA 1-4.nds". If you run into any problem, please let us know by submitting an official Issue in the Issues section of this repository: https://github.com/Doctor-Pokemon/Psyduck-Yellow-Releases/issues

What changed since ALPHA 1.3:
- The **Prison Bottle** now works: use it from the Bag on a Hoopa and pick it in the party menu to switch it between its Confined and Unbound forms, as the Reveal Glass does for the Forces of Nature.
- The form-change key items can now be found in the game. Talk to the Oak's Lab aide after you have caught the Pokémon an item belongs to and the aide hands it over once, if it is not in your Bag yet: Gracidea (Shaymin), Reveal Glass (Tornadus, Thundurus or Landorus), DNA Splicers (Kyurem) and Prison Bottle (Hoopa).
- Not changed: the save layout.

Known issues: The N-Solarizer, N-Lunarizer and Reins of Unity do not change any Pokémon yet and cannot be found yet (they are being added one version at a time). The lines the Oak's Lab aide says when handing over the key items are first drafts. Several Johto characters (not the Gym Leaders) still hand out HMs that you already own from Kanto. Many of the added Gen 5-9 items still show a "?" icon in the bag. The four new fossil Pokémon and the custom Eeveelutions do not follow you in the overworld yet (their follower art is not made), and their stats, moves, Pokédex heights and weights are first drafts. Catching the new legendary Pokémon, the weekly rollover of the daily encounter and the real Mew and Arceus conditions (nearly the whole National Pokédex registered) have not been tested end to end. The Pewter City scenes with Steven and Latios, the Magnet Train ride after a real Hall of Fame and Rayquaza after the Jade Orb have only been checked in pieces on prepared test saves, not played through. The new Stellar Sandwich ingredient gifts have only had small emulator checks (Erika, Janine, Sabrina, Brock and the Viridian Gym) and their messages are placeholders; Misty, Surge and Blaine have not been checked by hand.


## November 22, 2026 — ALPHA 1.5 (pre-release)

**All features may not be in final version. PRE-RELEASE: still in the late stages of testing, and complete apart from visual polish.**

[Create ALPHA 1.5](https://raw.githack.com/Doctor-Pokemon/Psyduck-Yellow-Releases/main/prototype-alpha15/index.html). It builds from your original USA HeartGold file in your browser; nothing is uploaded. The finished game is named "Pokemon Psyduck Yellow ALPHA 1-5.nds". If you run into any problem, please let us know by submitting an official Issue in the Issues section of this repository: https://github.com/Doctor-Pokemon/Psyduck-Yellow-Releases/issues

What changed since ALPHA 1.4:
- The **N-Solarizer**, **N-Lunarizer** and **Reins of Unity** now work, like the DNA Splicers do for Kyurem. From the Bag, use the N-Solarizer on a Necrozma while a Solgaleo is in your party, the N-Lunarizer on a Necrozma with a Lunala, or the Reins of Unity on a Calyrex with a Glastrier or Spectrier: the two fuse into one Pokémon and the partner is kept safe in your save. Use the same item on the fused Pokémon (with a free party slot) to split them again and get the partner back.
- The Oak's Lab aide now also hands out the N-Solarizer (Necrozma and Solgaleo caught), the N-Lunarizer (Necrozma and Lunala caught) and the Reins of Unity (Calyrex and Glastrier or Spectrier caught), once each, like the other form-change items.
- The DNA Splicers, Reveal Glass, Prison Bottle, N-Solarizer, N-Lunarizer and Reins of Unity now have a description in the Bag (first drafts).
- Not changed: the save layout.

Known issues: While two Pokémon are fused, the partner is stored in the save and shows nowhere else: do not release, trade away or deposit the fused Pokémon before splitting it. The fused forms also do not learn their signature moves on fusion yet. The lines the Oak's Lab aide says when handing over the key items are first drafts. Several Johto characters (not the Gym Leaders) still hand out HMs that you already own from Kanto. Many of the added Gen 5-9 items still show a "?" icon in the bag. The four new fossil Pokémon and the custom Eeveelutions do not follow you in the overworld yet (their follower art is not made), and their stats, moves, Pokédex heights and weights are first drafts. Catching the new legendary Pokémon, the weekly rollover of the daily encounter and the real Mew and Arceus conditions (nearly the whole National Pokédex registered) have not been tested end to end. The Pewter City scenes with Steven and Latios, the Magnet Train ride after a real Hall of Fame and Rayquaza after the Jade Orb have only been checked in pieces on prepared test saves, not played through. The new Stellar Sandwich ingredient gifts have only had small emulator checks (Erika, Janine, Sabrina, Brock and the Viridian Gym) and their messages are placeholders; Misty, Surge and Blaine have not been checked by hand.


## November 22, 2026 — ALPHA 1.6 (pre-release)

**All features may not be in final version. PRE-RELEASE: still in the late stages of testing, and complete apart from visual polish.**

[Create ALPHA 1.6](https://raw.githack.com/Doctor-Pokemon/Psyduck-Yellow-Releases/main/prototype-alpha16/index.html). It builds from your original USA HeartGold file in your browser; nothing is uploaded. The finished game is named "Pokemon Psyduck Yellow ALPHA 1-6.nds". If you run into any problem, please let us know by submitting an official Issue in the Issues section of this repository: https://github.com/Doctor-Pokemon/Psyduck-Yellow-Releases/issues

What changed since ALPHA 1.5:
- The game's second copies of the N-Solarizer, N-Lunarizer and Reins of Unity (the ones listed as "separate" items, which a save that was edited by hand can hold) now work exactly like the first ones: fuse and split, with the same description.
- Not changed: the save layout.

Known issues: While two Pokémon are fused, the partner is stored in the save and shows nowhere else: do not release, trade away or deposit the fused Pokémon before splitting it. The fused forms also do not learn their signature moves on fusion yet. The lines the Oak's Lab aide says when handing over the key items are first drafts. Several Johto characters (not the Gym Leaders) still hand out HMs that you already own from Kanto. Many of the added Gen 5-9 items still show a "?" icon in the bag. The four new fossil Pokémon and the custom Eeveelutions do not follow you in the overworld yet (their follower art is not made), and their stats, moves, Pokédex heights and weights are first drafts. Catching the new legendary Pokémon, the weekly rollover of the daily encounter and the real Mew and Arceus conditions (nearly the whole National Pokédex registered) have not been tested end to end. The Pewter City scenes with Steven and Latios, the Magnet Train ride after a real Hall of Fame and Rayquaza after the Jade Orb have only been checked in pieces on prepared test saves, not played through. The new Stellar Sandwich ingredient gifts have only had small emulator checks (Erika, Janine, Sabrina, Brock and the Viridian Gym) and their messages are placeholders; Misty, Surge and Blaine have not been checked by hand.


## November 22, 2026 — ALPHA 1.7 (pre-release)

**All features may not be in final version. PRE-RELEASE: still in the late stages of testing, and complete apart from visual polish.**

[Create ALPHA 1.7](https://raw.githack.com/Doctor-Pokemon/Psyduck-Yellow-Releases/main/prototype-alpha17/index.html). It builds from your original USA HeartGold file in your browser; nothing is uploaded. The finished game is named "Pokemon Psyduck Yellow ALPHA 1-7.nds". If you run into any problem, please let us know by submitting an official Issue in the Issues section of this repository: https://github.com/Doctor-Pokemon/Psyduck-Yellow-Releases/issues

What changed since ALPHA 1.6:
- The Pokémon Box Link now opens a menu: Deposit, Withdraw, Move Pokémon, Move Items, and it returns to the menu after each box screen (before, it only opened the deposit screen).
- The Gracidea now also turns a Sky Forme Shaymin back into its Land Forme (before, it only worked one way).
- The four new fossil Pokémon (Raptozolt, Dracosaur, Dunklevish, Arctosaur) no longer evolve (they could be evolved into Eevee's family by mistake).
- Fusing with the N-Solarizer, N-Lunarizer or Reins of Unity now teaches the fused form its signature move (Sunsteel Strike, Moongeist Beam, Glacial Lance, Astral Barrage); splitting takes it away again (Necrozma gets Photon Geyser back).
- Not changed: the save layout.

Known issues: While two Pokémon are fused, the partner is stored in the save and shows nowhere else: do not release, trade away or deposit the fused Pokémon before splitting it. Splitting Calyrex removes the signature move and leaves an empty move slot; if all four moves were full when fusing, the last move is replaced. The lines the Oak's Lab aide says when handing over the key items are first drafts. Several Johto characters (not the Gym Leaders) still hand out HMs that you already own from Kanto. Many of the added Gen 5-9 items still show a "?" icon in the bag. The four new fossil Pokémon and the custom Eeveelutions do not follow you in the overworld yet (their follower art is not made), and their stats, moves, Pokédex heights and weights are first drafts. Catching the new legendary Pokémon, the weekly rollover of the daily encounter and the real Mew and Arceus conditions (nearly the whole National Pokédex registered) have not been tested end to end. The Pewter City scenes with Steven and Latios, the Magnet Train ride after a real Hall of Fame and Rayquaza after the Jade Orb have only been checked in pieces on prepared test saves, not played through. The new Stellar Sandwich ingredient gifts have only had small emulator checks (Erika, Janine, Sabrina, Brock and the Viridian Gym) and their messages are placeholders; Misty, Surge and Blaine have not been checked by hand.


## November 23, 2026 — ALPHA 1.8 (pre-release)

**All features may not be in final version. PRE-RELEASE: still in the late stages of testing, and complete apart from visual polish.**

[Create ALPHA 1.8](https://raw.githack.com/Doctor-Pokemon/Psyduck-Yellow-Releases/main/prototype-alpha18/index.html). It builds from your original USA HeartGold file in your browser; nothing is uploaded. The finished game is named "Pokemon Psyduck Yellow ALPHA 1-8.nds". If you run into any problem, please let us know by submitting an official Issue in the Issues section of this repository: https://github.com/Doctor-Pokemon/Psyduck-Yellow-Releases/issues

What changed since ALPHA 1.7:
- The four new fossil Pokémon (Raptozolt, Dracosaur, Dunklevish, Arctosaur) now use the artist's own pictures: front and back battle pictures, party and box icons, and an overworld follower that walks beside you and faces the right way when it turns left or right. Their shiny colours follow the style of the Galar fossils. The art was drawn by @MACKSFAKEMON, with thanks.
- The four fossil Pokémon have their own Pokédex entries, categories, heights and weights.
- Fixed a crash on a real 3DS when one of the four fossil Pokémon was first in your party (the game looked up a follower picture that did not exist).
- The Pokémon Box Link menu has a GET PARTNER button that returns a fused partner at any time, so a fused partner can no longer be lost.
- The Pokémon Box Link is now given by Bill in Johto, together with the Eevee, instead of by the aide in Professor Oak's Lab.
- Not changed: the save layout.

Known issues: While two Pokémon are fused, the partner is stored in the save and shows nowhere else: do not release, trade away or deposit the fused Pokémon before splitting it (the Box Link's GET PARTNER button returns a partner). Splitting Calyrex removes the signature move and leaves an empty move slot; if all four moves were full when fusing, the last move is replaced. The lines the Oak's Lab aide says when handing over the key items are first drafts. Several Johto characters (not the Gym Leaders) still hand out HMs that you already own from Kanto. Many of the added Gen 5-9 items still show a "?" icon in the bag. The custom Eeveelutions do not follow you in the overworld yet (their follower art is not made). Their stats and moves, and the stats, moves, Pokédex heights and weights of the four fossil Pokémon, are first drafts. The Pokédex size-comparison screen draws Arctosaur smaller than it should be, and the fossil Pokémon's cries have not been checked. Catching the new legendary Pokémon, the weekly rollover of the daily encounter and the real Mew and Arceus conditions (nearly the whole National Pokédex registered) have not been tested end to end. The Pewter City scenes with Steven and Latios, the Magnet Train ride after a real Hall of Fame and Rayquaza after the Jade Orb have only been checked in pieces on prepared test saves, not played through. The new Stellar Sandwich ingredient gifts have only had small emulator checks (Erika, Janine, Sabrina, Brock and the Viridian Gym) and their messages are placeholders; Misty, Surge and Blaine have not been checked by hand.


## November 26, 2026 — ALPHA 0.4.6.0

**All features may not be in final version. Still in the late stages of testing, and complete apart from visual polish.**

[Create ALPHA 0.4.6.0](https://raw.githack.com/Doctor-Pokemon/Psyduck-Yellow-Releases/main/prototype-alpha0460/index.html). It builds from your original USA HeartGold file in your browser; nothing is uploaded. The finished game is named "Pokemon Psyduck Yellow ALPHA 0-4-6-0.nds". If you run into any problem, please let us know by submitting an official Issue in the Issues section of this repository: https://github.com/Doctor-Pokemon/Psyduck-Yellow-Releases/issues

What changed since ALPHA 1.8:
- NEW: CRAFTING. Wild Pokémon sometimes drop crafting materials after a battle (Feather, Bark, Spark, Fossil Fragment, Canine Fur and about fifty more); they go into your Bag. Every Pokémon family has its own material.
- Kirk, in the house on Route 2, gives you the Ball Craft Kit and explains crafting. You can build Poké Balls from materials at the new Apricorn Workbench, which stands in every Pokémon Center of a town with a Gym (Kanto and Johto), in Cinnabar's Pokémon Center and in Kirk's house.
- The new TM Machine (in the same Pokémon Centers) crafts TMs from stored materials. TMs are single-use again, like in the original Yellow, so you can craft a replacement when you need one. Some recipes use materials that only appear after the first Hall of Fame.
- A MATERIALS menu (at the TM Machine, the Apricorn Workbench and in the Pokémon Box Link) moves materials between your Bag and the material storage, showing how many you have of each.
- Headbutting a tree can shake Bark loose. The Black Belt at the Saffron Fighting Dojo now sells Gems.
- Before your first Hall of Fame, wild Pokémon in Kanto are only the original 151, in the places FireRed and LeafGreen use. A rare Vileplume lives on Routes 14 and 15.
- Experience now depends on the level of the Pokémon you defeat, not on the level of your own Pokémon.
- NEW: BILL'S GARDEN. After Bill gives you the Eevee in Johto, visit his Sea Cottage on Route 25 again. Bill leads you through a Secret Tunnel to his hidden garden, where Grass Pokémon from every region live in the tall grass.
- Bill in Johto now really hands over the Pokémon Box Link (before, his scene ended early and the item was never given).
- Fixed several crashes on a real 3DS: one while walking during some scenes (for example the Pewter City guide), Bill's PC list and the Cerulean badge guide list, and a missing-picture crash. An Egg's summary page no longer shows the wrong picture.
- Not changed: the save layout.

Known issues: Some of the newest lines (Kirk, the TM Machine, the Apricorn Workbench and the people in Bill's Garden) are first drafts. Some TM and Poké Ball recipes need materials that no Pokémon in Kanto drops before the first Hall of Fame; they become craftable later. While two Pokémon are fused, the partner is stored in the save and shows nowhere else: do not release, trade away or deposit the fused Pokémon before splitting it (the Box Link's GET PARTNER button returns a partner). Several Johto characters (not the Gym Leaders) still hand out HMs that you already own from Kanto. Many of the added Gen 5-9 items still show a "?" icon in the bag. The custom Eeveelutions do not follow you in the overworld yet (their follower art is not made). Their stats and moves, and those of the four fossil Pokémon, are first drafts. Catching the new legendary Pokémon, the weekly rollover of the daily encounter and the real Mew and Arceus conditions have not been tested end to end.


## November 29, 2026 — ALPHA 0.9.0.0

**All features may not be in final version. Still in the late stages of testing, and complete apart from visual polish.**

[Create ALPHA 0.9.0.0](https://raw.githack.com/Doctor-Pokemon/Psyduck-Yellow-Releases/main/prototype-alpha0900/index.html). It builds from your original USA HeartGold file in your browser; nothing is uploaded. The finished game is named "Pokemon Psyduck Yellow ALPHA 0-9-0-0.nds". If you run into any problem, please let us know by submitting an official Issue in the Issues section of this repository: https://github.com/Doctor-Pokemon/Psyduck-Yellow-Releases/issues

What changed since ALPHA 0.4.6.0:
- Crash fix: moving items between the Bag and the PC item storage no longer crashes.
- Story flow: the Magnet Train stays closed for safety checks until your first trip to Olivine City; call Steven after becoming Champion and he meets you in Olivine's port building; in Johto you stay with your Aunt in New Bark Town; winning the Kanto League takes you straight into the Hall of Fame with Professor Oak.
- You play as Red in Kanto, in the overworld (walking, running, cycling, surfing, fishing, saving, healing, climbing ladders) and in battle, until your Aunt hands you a Champion's outfit in Johto.
- Jesse and James now introduce themselves back to back, with Meowth standing in front of them.
- The Viridian Gym is HeartGold's own gym again, with its own floor puzzle; Jesse and James still wait at the end.
- Text fixes: prize and item messages name the item again (for example "Received 3 Oran Berries!" at the Battle Frontier scratch-off stall), and "#DEX" now reads POKéDEX.
- HMs can be stored in the PC item storage, and the Route 40 Surf guard no longer stops players who already have Surf from Kanto.
- Gold's fishing pose is fixed (it showed the wrong picture).
- Not changed: the save layout.

Known issues: Some of the newest lines (Steven's meeting call, your Aunt's welcome, the Magnet Train safety notice) are first drafts. The Red costume does not cover a few special poses (watering with the Squirt Bottle, the Pokéathlon, shaking Apricorn trees); those still show Gold. Some TM and Poké Ball recipes need materials that no Pokémon in Kanto drops before the first Hall of Fame; they become craftable later. While two Pokémon are fused, the partner is stored in the save and shows nowhere else: do not release, trade away or deposit the fused Pokémon before splitting it (the Box Link's GET PARTNER button returns a partner). Several Johto characters (not the Gym Leaders) still hand out HMs that you already own from Kanto. Many of the added Gen 5-9 items still show a "?" icon in the bag. The custom Eeveelutions do not follow you in the overworld yet (their follower art is not made). Their stats and moves, and those of the four fossil Pokémon, are first drafts. Catching the new legendary Pokémon, the weekly rollover of the daily encounter and the real Mew and Arceus conditions have not been tested end to end.


## December 1, 2026 — ALPHA 0.10.0.0

**All features may not be in final version. Still in the late stages of testing, and complete apart from visual polish.**

[Create ALPHA 0.10.0.0](https://raw.githack.com/Doctor-Pokemon/Psyduck-Yellow-Releases/main/prototype-alpha1000/index.html). It builds from your original USA HeartGold file in your browser; nothing is uploaded. The finished game is named "Pokemon Psyduck Yellow ALPHA 0-10-0-0.nds". If you run into any problem, please let us know by submitting an official Issue in the Issues section of this repository: https://github.com/Doctor-Pokemon/Psyduck-Yellow-Releases/issues

What changed since ALPHA 0.9.0.0:
- Silph Co. is rebuilt from Yellow's maps at HeartGold's own scale: tall windowed walls, Yellow's furniture drawn from HeartGold's models, floor-label signs, stairs in the lobby next to the counter, and an elevator that runs between the lobby and the Rotom Room. Yellow's office workers and their takeover lines are there too, and the nurse on the ninth floor heals your party like in Yellow. Every Silph Co. trainer you beat now stays gone (this fixes a soft lock on the tenth floor).
- The Pokémon Tower is rebuilt in the style of Lavender Town's House of Memories, with drawn graves, stairs and walls. Without the Silph Scope every wild Pokémon in the Tower is an unidentified GHOST that cannot be caught: it dodges every Ball, hits hard with Shadow Ball and only leaves when you run. With the Scope, the real Gastly, Haunter and Cubone appear. The Marowak on the sixth floor needs the Scope too: without it the GHOST there flees and keeps blocking the stairs; with it you fight the real Alolan Marowak, which can never be caught.
- Mt. Moon and Victory Road are rebuilt in a proper cave look with HeartGold's own cave ladders; Victory Road's Strength puzzle works exactly as before.
- Kanto's Safari Zone is now a copy of HeartGold's Safari Zone with Yellow's Safari Game (entry fee, Safari Balls and Yellow's wild Pokémon), including Yellow's fishing in its ponds.
- Lt. Surge now gives you the Ride Pager (it opens the Fly map from the Bag, with a Dragonite carrying you). After you become Champion, Steven upgrades it to the Warp Key, which teleports you to a Pokémon Center you have visited. Warp panels stand in the Pokémon Centers of those towns.
- Pal Park's Catching Show stocks six regional forms each day, and Houndour is back on Route 7 at night after your first Hall of Fame.
- The Oval Charm now raises the chance of an Egg at the Day Care, the Exp. Charm doubles the experience you earn from the Bag, and 23 Bag items have proper descriptions. A Rotom Catalog can be found in the Rotom Room.
- Crash fix: using the Fly map from the Bag at the Battle Frontier no longer crashes on a real 3DS.
- The Pokémon Tower exit no longer loops you back inside.
- Not changed: the save layout.

Known issues: Some of the newest lines (Steven's meeting call, your Aunt's welcome, the Magnet Train safety notice, Steven's Warp Key speech) are first drafts. The Red costume does not cover a few special poses (watering with the Squirt Bottle, the Pokéathlon, shaking Apricorn trees); those still show Gold. A few corridors in the Pokémon Tower and Silph Co. look walkable but are closed by invisible tiles under wall faces. They never block progress. The GHOSTs' battle text is HeartGold's own, not Yellow's. Some TM and Poké Ball recipes need materials that no Pokémon in Kanto drops before the first Hall of Fame; they become craftable later. While two Pokémon are fused, the partner is stored in the save and shows nowhere else: do not release, trade away or deposit the fused Pokémon before splitting it (the Box Link's GET PARTNER button returns a partner). Several Johto characters (not the Gym Leaders) still hand out HMs that you already own from Kanto. Many of the added Gen 5-9 items still show a "?" icon in the bag. The Catching Charm, the Glimmering Charm and one of the two Shiny Charm items do nothing yet. The custom Eeveelutions do not follow you in the overworld yet (their follower art is not made). Their stats and moves, and those of the four fossil Pokémon, are first drafts. Catching the new legendary Pokémon, the weekly rollover of the daily encounter and the real Mew and Arceus conditions have not been tested end to end.


## December 8, 2026 — ALPHA 0.11.0.0

**All features may not be in final version. Still in the late stages of testing, and complete apart from visual polish.**

[Create ALPHA 0.11.0.0](https://raw.githack.com/Doctor-Pokemon/Psyduck-Yellow-Releases/main/prototype-alpha1100/index.html). It builds from your original USA HeartGold file in your browser; nothing is uploaded. The finished game is named "Pokemon Psyduck Yellow ALPHA 0-11-0-0.nds". If you run into any problem, please let us know by submitting an official Issue in the Issues section of this repository: https://github.com/Doctor-Pokemon/Psyduck-Yellow-Releases/issues

What changed since ALPHA 0.10.0.0:
- Fixed: a Rare Candy used on a level 100 Pokémon no longer uses up the whole stack.
- Crash fix: Continue no longer crashes when your lead Pokémon is in a regional forme.
- Crash fixes: the end of every Jesse and James double battle, and the Route 34 Day Care scene and doors in Johto.
- A regional forme no longer carries over to an evolution that does not have that forme.
- You now start with Psyduck or Eevee. Togepi is no longer a starter choice.
- Until Professor Oak upgrades your Pokédex in Johto, Pokémon only evolve into the original 151.
- Champion Blue's team now has Golduck in place of Jolteon when Psyduck was his starter.
- Kanto's Trainers use only the original 151 Pokémon, and Trainers who had no name now have one.
- Blue leads the Viridian Gym after your first Hall of Fame. The Gym sign no longer gives the leader away before that.
- Lines that spoke of Red as someone else now use your own name.
- Johto's opening is tidied up: Oak meets you at Mr. Pokémon's House, the Cherrygrove Guide Gent gives a Soothe Bell, and you visit your Aunt before leaving New Bark Town. A girl no longer gets the outfit talk.
- New opening scene: Psyduck and the Pink Duck at the pond.
- New ways to evolve: Primeape (knowing Rage Fist), Stantler (knowing Psyshield Bash), Gimmighoul (999 Gimmighoul Coins in the Bag) and Bisharp (win three wild battles against Bisharp holding a Leader's Crest while yours holds one, then level it up).
- After the Johto Hall of Fame, Gimmighoul can be found once a day in hiding places around Kanto and Johto, and Bisharp appear in Victory Road.
- The Pal Park Catching Show now unlocks regional formes in three steps with your Hall of Fame entries. It replaces the Form Trader.
- Fixed: Headbutting trees drops Bark again, direction signs work again, Gym Leader TM recipes unlock with the Badge, and the man blocking the Route 5 Underground Path leaves once you have the Cascade Badge and S.S. Ticket.
- Fixed: a dialogue loop with Janine, the Fuchsia Warden's appearance, the Surf sprite of the Red costume, and where Jesse, James and Meowth stand.
- The Beast Ball has its own throw graphics, and the Moon Ball now works at 4x on Psyduck.

Known issues: Celebi cannot be obtained in this version. If you change PC Boxes with a save editor, the game may report a corrupted save and load the previous one. Back up your save before editing it. Some of the newest lines are first drafts. The Red costume does not cover a few special poses (watering with the Squirt Bottle, the Pokéathlon, shaking Apricorn trees); those still show Gold. A few corridors in the Pokémon Tower and Silph Co. look walkable but are closed by invisible tiles under wall faces. They never block progress. The GHOSTs' battle text is HeartGold's own, not Yellow's. Some TM and Poké Ball recipes need materials that no Pokémon in Kanto drops before the first Hall of Fame; they become craftable later. While two Pokémon are fused, the partner is stored in the save and shows nowhere else: do not release, trade away or deposit the fused Pokémon before splitting it (the Box Link's GET PARTNER button returns a partner). Several Johto characters (not the Gym Leaders) still hand out HMs that you already own from Kanto. Many of the added Gen 5-9 items still show a "?" icon in the bag. The Catching Charm, the Glimmering Charm and one of the two Shiny Charm items do nothing yet. The custom Eeveelutions do not follow you in the overworld yet (their follower art is not made). Their stats and moves, and those of the four fossil Pokémon, are first drafts. Catching the new legendary Pokémon, the weekly rollover of the daily encounter and the real Mew and Arceus conditions have not been tested end to end.


## December 10, 2026 — ALPHA 0.11.1.0

**All features may not be in final version. Still in the late stages of testing, and complete apart from visual polish.**

[Create ALPHA 0.11.1.0](https://raw.githack.com/Doctor-Pokemon/Psyduck-Yellow-Releases/main/prototype-alpha1110/index.html). It builds from your original USA HeartGold file in your browser; nothing is uploaded. The finished game is named "Pokemon Psyduck Yellow ALPHA 0-11-1-0.nds". If you run into any problem, please let us know by submitting an official Issue in the Issues section of this repository: https://github.com/Doctor-Pokemon/Psyduck-Yellow-Releases/issues

What changed since ALPHA 0.11.0.0:
- Johto has now been thoroughly tested from start to finish.
- Your own Zacian and Zamazenta now change forme when a battle starts if they hold the Rusted Sword or Rusted Shield, with Behemoth Blade or Behemoth Bash in place of Iron Head, and change back when it ends.
- Your own Xerneas now takes its Active Mode forme in battle.
- New Key Items: the Adamant Crystal, the Lustrous Globe and the Griseous Core. Use them on Dialga, Palkia and Giratina to change their formes, and use them again to change back. None of them is used up.
- Giratina now changes forme only with the Griseous Core, like Dialga and Palkia with their items. The Griseous Orb no longer changes the forme; it keeps its own held boost.
- Fixed: in Mt. Moon, climbing the ladder up from B2F now puts you where you can walk east out to Route 4. Before, every step toward the exit took you back down the ladder.

Known issues: Celebi cannot be obtained in this version. If you change PC Boxes with a save editor, the game may report a corrupted save and load the previous one. Back up your save before editing it. Some of the newest lines are first drafts. The Red costume does not cover a few special poses (watering with the Squirt Bottle, the Pokéathlon, shaking Apricorn trees); those still show Gold. A few corridors in the Pokémon Tower and Silph Co. look walkable but are closed by invisible tiles under wall faces. They never block progress. The GHOSTs' battle text is HeartGold's own, not Yellow's. Some TM and Poké Ball recipes need materials that no Pokémon in Kanto drops before the first Hall of Fame; they become craftable later. While two Pokémon are fused, the partner is stored in the save and shows nowhere else: do not release, trade away or deposit the fused Pokémon before splitting it (the Box Link's GET PARTNER button returns a partner). Several Johto characters (not the Gym Leaders) still hand out HMs that you already own from Kanto. Many of the added Gen 5-9 items still show a "?" icon in the bag. The Catching Charm, the Glimmering Charm and one of the two Shiny Charm items do nothing yet. The custom Eeveelutions do not follow you in the overworld yet (their follower art is not made). Their stats and moves, and those of the four fossil Pokémon, are first drafts. The Griseous Orb's held damage boost has not been measured in battle yet; only that its data is unchanged. Catching the new legendary Pokémon, the weekly rollover of the daily encounter and the real Mew and Arceus conditions have not been tested end to end.


## December 11, 2026 — ALPHA 0.11.2.0

**All features may not be in final version. Still in the late stages of testing, and complete apart from visual polish.**

[Create ALPHA 0.11.2.0](https://raw.githack.com/Doctor-Pokemon/Psyduck-Yellow-Releases/main/prototype-alpha1120/index.html). It builds from your original USA HeartGold file in your browser; nothing is uploaded. The finished game is named "Pokemon Psyduck Yellow ALPHA 0-11-2-0.nds". If you run into any problem, please let us know by submitting an official Issue in the Issues section of this repository: https://github.com/Doctor-Pokemon/Psyduck-Yellow-Releases/issues

What changed since ALPHA 0.11.1.0:
- A new title screen on the bottom screen: Psyduck floats on a swim ring at sunset while clouds drift by and the sea streams past, and it opens its mouth now and then.

Known issues: The game's own blinking TOUCH TO START text can cover part of the swim ring on the title screen. Celebi cannot be obtained in this version. If you change PC Boxes with a save editor, the game may report a corrupted save and load the previous one. Back up your save before editing it. Some of the newest lines are first drafts. The Red costume does not cover a few special poses (watering with the Squirt Bottle, the Pokéathlon, shaking Apricorn trees); those still show Gold. A few corridors in the Pokémon Tower and Silph Co. look walkable but are closed by invisible tiles under wall faces. They never block progress. The GHOSTs' battle text is HeartGold's own, not Yellow's. Some TM and Poké Ball recipes need materials that no Pokémon in Kanto drops before the first Hall of Fame; they become craftable later. While two Pokémon are fused, the partner is stored in the save and shows nowhere else: do not release, trade away or deposit the fused Pokémon before splitting it (the Box Link's GET PARTNER button returns a partner). Several Johto characters (not the Gym Leaders) still hand out HMs that you already own from Kanto. Many of the added Gen 5-9 items still show a "?" icon in the bag. The Catching Charm, the Glimmering Charm and one of the two Shiny Charm items do nothing yet. The custom Eeveelutions do not follow you in the overworld yet (their follower art is not made). Their stats and moves, and those of the four fossil Pokémon, are first drafts. The Griseous Orb's held damage boost has not been measured in battle yet; only that its data is unchanged. Catching the new legendary Pokémon, the weekly rollover of the daily encounter and the real Mew and Arceus conditions have not been tested end to end.


## December 13, 2026 — ALPHA 0.11.3.0

**All features may not be in final version. Still in the late stages of testing, and complete apart from visual polish.**

[Create ALPHA 0.11.3.0](https://raw.githack.com/Doctor-Pokemon/Psyduck-Yellow-Releases/main/prototype-alpha1130/index.html). It builds from your original USA HeartGold file in your browser; nothing is uploaded. The finished game is named "Pokemon Psyduck Yellow ALPHA 0-11-3-0.nds". If you run into any problem, please let us know by submitting an official Issue in the Issues section of this repository: https://github.com/Doctor-Pokemon/Psyduck-Yellow-Releases/issues

What changed since ALPHA 0.11.2.0:
- Reworked Pokémon Tower's MAROWAK Ghost scene with special post-battle content, including an optional Special Gift CUBONE which ONLY evolves into an Alolan Marowak at level 28 only at night.
- The Rocket Hideout, the Pokémon Tower and the Silph Co. takeover are now finished in that order, with Team Rocket Grunts keeping the way.
- The roadblocks of HeartGold are back on the maps in use: Cut trees, Rock Smash rocks and Strength boulders.
- Route 6 has its western forest border, and the gatehouse south of Saffron City stays in view.
- Every floor of the multi-floor buildings and ship decks has a floor label.
- Shops sell up to 999 of an item at a time.
- A shared Day Care on Route 5, and changes to the Celadon Game Corner, its coin prizes and dialogue.
- Kirk, on Route 2, gives away his spare Apricorn Box.

Known issues: Save editors do not recognise the new Cubone and its Marowak yet; do not edit them there. The new Cubone and Marowak have no Pokédex page. The game's own blinking TOUCH TO START text can cover part of the swim ring on the title screen. Celebi cannot be obtained in this version. If you change PC Boxes with a save editor, the game may report a corrupted save and load the previous one. Back up your save before editing it. Some of the newest lines are first drafts. The Red costume does not cover a few special poses (watering with the Squirt Bottle, the Pokéathlon, shaking Apricorn trees); those still show Gold. A few corridors in the Pokémon Tower and Silph Co. look walkable but are closed by invisible tiles under wall faces. They never block progress. The GHOSTs' battle text is HeartGold's own, not Yellow's. Some TM and Poké Ball recipes need materials that no Pokémon in Kanto drops before the first Hall of Fame; they become craftable later. While two Pokémon are fused, the partner is stored in the save and shows nowhere else: do not release, trade away or deposit the fused Pokémon before splitting it (the Box Link's GET PARTNER button returns a partner). Several Johto characters (not the Gym Leaders) still hand out HMs that you already own from Kanto. Many of the added Gen 5-9 items still show a "?" icon in the bag. The Catching Charm, the Glimmering Charm and one of the two Shiny Charm items do nothing yet. The custom Eeveelutions do not follow you in the overworld yet (their follower art is not made). Their stats and moves, and those of the four fossil Pokémon, are first drafts. The Griseous Orb's held damage boost has not been measured in battle yet; only that its data is unchanged. Catching the new legendary Pokémon, the weekly rollover of the daily encounter and the real Mew and Arceus conditions have not been tested end to end.


## December 15, 2026 — ALPHA 0.12.0.0

**All features may not be in final version. Still in the late stages of testing, and complete apart from visual polish.**

[Create ALPHA 0.12.0.0](https://raw.githack.com/Doctor-Pokemon/Psyduck-Yellow-Releases/main/prototype-alpha1200/index.html). It builds from your original USA HeartGold file in your browser; nothing is uploaded. The finished game is named "Pokemon Psyduck Yellow ALPHA 0-12-0-0.nds". If you run into any problem, please let us know by submitting an official Issue in the Issues section of this repository: https://github.com/Doctor-Pokemon/Psyduck-Yellow-Releases/issues

What changed since ALPHA 0.11.3.0:
- Autosave. The game now saves for you after a Pokémon Center heal, after each Badge and after the story fights in Mt. Moon, the Pokémon Tower, the Rocket Hideout and Silph Co. It starts switched on.
- Author Zander waits just north of the Route 1 gatehouse in Viridian City once you carry Oak's Pokédex, and gives you the Trainer Journal Key Item. Open it and use the touch screen to switch autosave on or off. You can find him again at home in Viridian City's nickname house.
- James, with his Arcanine and Houndour, now works in Professor Elm's lab after the Johto Hall of Fame, and has a thank-you gift for the Champion.
- The Rocket Hideout has real stairs. Day Care eggs follow HeartGold's rules for baby Pokémon, with Tauros and Miltank pairing too. Johto's town Marts sell the Lax Incense, and the Pewter Museum's fossil gift waits until it should.
- Scene touch-ups: BLUE bursts out of the Captain's Quarters on the S.S. Anne and walks up to you in Silph Co.; Jessie and James face you before they speak in the Pokémon Tower; the Rocket trio ambush from the front in Mt. Moon; Steven runs up the moment you leave the Saffron Gym with the Marsh Badge; Silph Co.'s chairman is a Gentleman now and the door to Giovanni fits its walls.
- Diglett's Cave: rocks and a Strength boulder seal the Route 11 exit from the inside, so the sleeping Snorlax cannot be walked around.
- Rock Tunnel has a new look: HeartGold's own cave walls, real ladders (an up ladder climbs when you press up from its foot) and a grey floor.
- Saffron City's south gatehouse brings you out into Saffron with its buildings drawn, and Damian (the Charmander gift) stands at the top of Nugget Bridge.
- Fixed two crashes seen on a real 3DS: walking from Route 2 into Viridian City, and using the Ride Pager or Warp Key from the Bag.
- The Hall of Fame no longer shows a wrong little sprite in the corner for each team member.
- The game's banner (the title shown by launchers and the 3DS Home Menu) shows the version. For a 3DS with TWiLight Menu there are optional extras: box art and a Home Menu shortcut (CIA), with instructions below.

Known issues: Save editors do not recognise the new Cubone and its Marowak yet; do not edit them there. The new Cubone and Marowak have no Pokédex page. The game's own blinking TOUCH TO START text can cover part of the swim ring on the title screen. Celebi cannot be obtained in this version. If you change PC Boxes with a save editor, the game may report a corrupted save and load the previous one. Back up your save before editing it. Some of the newest lines are first drafts. Autosave after the story fights, the new Rock Tunnel look and hatching an egg have been checked in emulator tests only, not yet played on a real 3DS. The Red costume does not cover a few special poses (watering with the Squirt Bottle, the Pokéathlon, shaking Apricorn trees); those still show Gold. A few corridors in the Pokémon Tower and Silph Co. look walkable but are closed by invisible tiles under wall faces. They never block progress. The GHOSTs' battle text is HeartGold's own, not Yellow's. Some TM and Poké Ball recipes need materials that no Pokémon in Kanto drops before the first Hall of Fame; they become craftable later. While two Pokémon are fused, the partner is stored in the save and shows nowhere else: do not release, trade away or deposit the fused Pokémon before splitting it (the Box Link's GET PARTNER button returns a partner). Several Johto characters (not the Gym Leaders) still hand out HMs that you already own from Kanto. Many of the added Gen 5-9 items still show a "?" icon in the bag. The Catching Charm, the Glimmering Charm and one of the two Shiny Charm items do nothing yet. The custom Eeveelutions do not follow you in the overworld yet (their follower art is not made). Their stats and moves, and those of the four fossil Pokémon, are first drafts. The Griseous Orb's held damage boost has not been measured in battle yet; only that its data is unchanged. Catching the new legendary Pokémon, the weekly rollover of the daily encounter and the real Mew and Arceus conditions have not been tested end to end.


## December 17, 2026 — ALPHA 0.12.1.0

**All features may not be in final version. Still in the late stages of testing, and complete apart from visual polish.**

[Create ALPHA 0.12.1.0](https://raw.githack.com/ThatAnarchyDude/Psyduck-Yellow-Releases/main/prototype-alpha1210/index.html). It builds from your original USA HeartGold file in your browser; nothing is uploaded. The finished game is named "Pokemon Psyduck Yellow ALPHA 0-12-1-0.nds". If you run into any problem, please let us know by submitting an official Issue in the Issues section of this repository: https://github.com/ThatAnarchyDude/Psyduck-Yellow-Releases/issues

What changed since ALPHA 0.12.0.0:
- The gift Cubone (Lisa) and the Pokémon Tower Marowak (Cathy) now arrive with their own Original Trainer names and IDs, Poké Ball, Ability and Nature. Both are female with perfect IVs, and neither is ever shiny.
- Lisa and Cathy now show and register Pokédex numbers: Lisa as Cubone (No. 104) and Cathy as a form of Marowak (No. 105).
- The new Eeveelutions now follow Pecharunt in the Pokédex, ordered by type, with Stellareon last.
- When a Pokémon evolves into a species you have not caught before, the game now says it was registered to the Pokédex.

Known issues: Save editors do not recognise the new Cubone and its Marowak yet; do not edit them there. The new Cubone and Marowak share the ordinary Cubone and Marowak Pokédex numbers and have no pages of their own. The game's own blinking TOUCH TO START text can cover part of the swim ring on the title screen. Celebi cannot be obtained in this version. If you change PC Boxes with a save editor, the game may report a corrupted save and load the previous one. Back up your save before editing it. Some of the newest lines are first drafts. Autosave after the story fights, the new Rock Tunnel look and hatching an egg have been checked in emulator tests only, not yet played on a real 3DS. The Red costume does not cover a few special poses (watering with the Squirt Bottle, the Pokéathlon, shaking Apricorn trees); those still show Gold. A few corridors in the Pokémon Tower and Silph Co. look walkable but are closed by invisible tiles under wall faces. They never block progress. The GHOSTs' battle text is HeartGold's own, not Yellow's. Some TM and Poké Ball recipes need materials that no Pokémon in Kanto drops before the first Hall of Fame; they become craftable later. While two Pokémon are fused, the partner is stored in the save and shows nowhere else: do not release, trade away or deposit the fused Pokémon before splitting it (the Box Link's GET PARTNER button returns a partner). Several Johto characters (not the Gym Leaders) still hand out HMs that you already own from Kanto. Many of the added Gen 5-9 items still show a "?" icon in the bag. The Catching Charm, the Glimmering Charm and one of the two Shiny Charm items do nothing yet. The custom Eeveelutions do not follow you in the overworld yet (their follower art is not made). Their stats and moves, and those of the four fossil Pokémon, are first drafts. The Griseous Orb's held damage boost has not been measured in battle yet; only that its data is unchanged. Catching the new legendary Pokémon, the weekly rollover of the daily encounter and the real Mew and Arceus conditions have not been tested end to end.
