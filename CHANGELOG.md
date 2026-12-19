# Pride & Glory - Changelog

All notable playtest updates for Pride & Glory (formerly Directional Combat) are tracked here.

## v0.3.18
- **Castle Siege Audio Cleanup:** Removed fake swing-recovery block clangs, forced light-swing grunts, and the legacy synthesized death-hiss fallback; toned ambient Siege voices to a clean, natural cadence.
- **Siege Server Performance (75% Lower AI CPU):** Throttled headless dedicated-server 64-bot AI stepping from `120 Hz` to `30 Hz` (matching `1.5×` the `20 Hz` network snapshot rate) to eliminate server CPU saturation and lag spikes, and lowered the melee anti-flood floor so fast combos never drop.

## v0.3.17
- **Online Castle Siege 3D Combat & Voice Audio:** Restored full 3D battlefield audio on multiplayer Castle Siege clients — sword swings, heavy grunts, steel block/parry clangs, flesh/heavy hits, death impacts/groans, and throttled ambient war cries/taunts now play spatially around the battle.
- **Siege Bot Movement & Leg Animation Speed Fix:** Matched Siege AI walking speed to players and Arena AI (applying `WalkGroundDistanceScale` and `0.90x` AI speed scaling) and aligned sprint animation thresholds to eliminate fast-moving bots and sped-up leg animations.
- **Siege Melee Hit Registration Polish:** Fixed false-positive `siege_melee_rate` drops on legitimate fast swings and combos when the server's authoritative fighter has already started a new swing release.

## v0.3.16
- **Online Castle Siege Pause & Match-Over Menu Cleanup:** Streamlined the `[Esc]` Pause Menu for online Castle Siege players to show only **Resume Siege**, **Settings & Keybinds**, and **Disconnect** (removing offline/admin Restart, Explore Mode, Team Damage, and Return to Main Arena buttons), and removed Play Again/Restart buttons from the online Match-Over screen.
- **Empty Siege Server Reset to War Council Queue:** Fixed dedicated Castle Siege servers so that when the last player disconnects, the active match/map is cleanly destroyed and the server automatically re-arms the **War Council Queue** for the next players to join, pick Attackers or Defenders, and Ready Up.

## v0.3.15
- **Castle Siege Join Menu & Esc Key Fix:** Fixed an additive scene-load race that caused the left main menu to pop back open when joining Castle Siege, and resolved an `[Esc]` conflict between the main menu and the Siege Pause Menu so `[Esc]` cleanly dismisses whichever menu is open.
- **Dual Official Server Browser Listings:** Updated server browser entries for **Official Arena #1** (`24 + 1` admin) and **Official Castle Siege #1** (`8 + 1` admin).

## v0.3.14
- **Character Voice Actor Selector & Full Jeer Voice Lines:** Added a **Character Voice** selector in **Settings -> AUDIO** (`RANDOM`, `GEORGE`, `LORD ALISTAIR`, `GRAVEL`, `HARRY`, `JACK`, `CALLUM`) with live voice previews and multiplayer sync; generated dedicated Jeer voice lines for all 6 voice actors so every emote, jeer, and `[C]` taunt stays locked to your chosen voice.
- **Heavy Axe & Locomotion Polish:** Fixed Heavy Axe Thrust elbow flip, eliminated Heavy Axe walking/standing animation stutter and false road/teammate wall-tuck snaps, smoothed walking foot-lock and ground-seat updates, and frame-locked 3P camera horizontal tracking.
- **Castle Siege & Arena Visual Upgrades:** Upgraded Castle Siege gates, side sally arches, and courtyard stair masonry; mapped Commander helmet, cape, and tabard visuals to the Arena; synced walking footsteps and refined AI combat spacing & 1:1 Commander/Companion hitboxes.
- **Tutorial, Camera & Server Browser Fixes:** Fixed Restart Tutorial failing to spawn Sir Roland every other time, restored the tutorial dummy's helmet, set default 3rd-person camera zoom to `3.0m`, and ensured Direct Connect IP/port fields always start blank.

## v0.3.13
- **Castle Siege FPS Overhaul:** Dramatically reduced scene triangle and shadow overhead via dynamic Great Hall interior culling, cobble floor LOD remapping, point-light shadow elimination, and 64-bot frustum/distance procedural IK & animator LOD.
- **Siege AI Pathing & Tactics:** Fixed Phase 2/3 courtyard Main Gate funneling, added wide Defender breach crescents (eliminating doorway stacking), lively flag patrols/emotes/forward skirmish screens, coordinated Attacker/Defender gate squads, crowd-safe wall avoidance, and eliminated passive block-staring deadlocks.
- **UI & Server Polish:** Time-sliced UI skinning, first-join server prewarming, dedicated-server player stats persistence fix, and live Arena + Castle Siege listings in the server browser.

## v0.3.12
- **Siege Lighting & Performance:** Disabled shadows on chandelier point lights and micro-props/foliage, staggered sally-gate scans, and fixed off-screen helmet plume resets.
- **Arena Menu Stutter & UI Polish:** Time-sliced medieval UI skinning to eliminate menu open hitches.

## v0.3.11
- **Held-Swing Sprint Ramp:** Sprinting while holding a swing now ramps smoothly over `1.35s` up to a capped swing max sprint speed (`1.12x`, slower than full neutral sprinting).
- **Defender Sally-Port Doors & Ragdoll Tuning:** Upgraded defender sally-port doors to slimmed double-leaf medieval doors with damped swing motion and real body/ragdoll collisions; slowed death ragdoll physics by `20%`.
- **Castle Siege Multiplayer Lifecycle & 8+1 Cap:** Fixed join loop and stuck lobby menu, added clean empty-server Siege teardown, dynamic Bot Commander fill/replacement with balanced alternating 1-per-side joins (up to `4v4` = 8 real players), and a 9th Ghost Admin spectator slot with free-fly God Camera.

## v0.3.10
- **Castle Siege Mode & Out-of-Combat Regen:** Added 32v32 Castle Siege mode with medieval kingdom environment upgrades, out-of-combat health regeneration (`1%/sec` after `8s` out of combat for Commanders & Companions), Streamer Mode name anonymization, and livelier AI combat emotes & footwork.

## v0.3.9
- **Self-Service Team Fight & Co-op Horde Queues (`[T]`):** Players can now queue directly into **Team Fight** or **Co-op Horde** from `[T]` without needing an Admin online, with automatic match countdowns and clean return to the Open Duel Arena after each match.
- **Swing Charge, Damage & Defense Tuning:** Set minimum swing charge to `40%` (`60%` base damage ramping up to `120%` at `100%` full charge), stagger & Perfect Block / Chamber fast-charge window to `70%`, and multi-target cleave to `90%` across all weapons, with matching HUD charge-bar notches and a streamlined `[K]` Combat Guide.
- **RMB Feint Option & Block Transitions:** Added an optional **RMB Feint** toggle in **Settings -> COMBAT** and tuned block transition speeds across all weapons for deliberate defensive reads.
- **Distinct Player vs. Enemy Combat Callouts & Jump Polish:** Added distinct player vs. enemy block/parry/chamber callouts with smoother fade-outs, added a `0.90s` jump cooldown to prevent jump-spam vertical snapping, and upgraded `PAGLauncher.exe` with 1-click log zipping (`EXPORT LOGS`).

## v0.3.8
- **Pride & Glory Windows App Icon:** Added custom obsidian-and-gold medieval shield emblem for the Windows taskbar, title bar, and Alt-Tab.
- **Combat HUD & Team Fight Polish:** Cleaner hit callout and initiative badge fade timings plus composite K/D + damage auto-balance refinements.

## v0.3.7
- **+15% Swing Charge Speed:** Increased flat all-around swing charge speed by `15%` across all weapons from initial windup through stagger (`80%`) and full power (`100%`), including Perfect Block and Chamber fast-charge follow-ups.
- **24-Player & 24-Bot Server Capacity:** Expanded server capacity to `24` players or bots across Dedicated Server, Host Game Setup, Team Fights (any split up to `24` combatants such as `12v12` or `3 Players vs 21 Bots`), Co-op Horde Wave 1 starting enemies, scrollable scoreboards, spawn corner grids, and Spectator Balcony slots.
- **Launcher Metadata & Staging Hardening:** Embedded full Windows PE version metadata and an `asInvoker` application manifest into `PAGLauncher.exe` with local folder update staging to reduce antivirus heuristic false positives.

## v0.3.6
- **Responsive Feinting & Feint-Chain Gate:** Restored snappy, immediate feints out of swing windup with short input buffering and a `0.28s` cooldown between chained feints to prevent spam while keeping mix-ups crisp.
- **Team Fight Spectator & Spawn Room Fix:** Fixed an issue where defeated Team Fight players who moved to the Spectator Stands (`[T]`) could get stuck above the spawn room on the next round or rematch; eliminated teammates now return cleanly to their corner cages with full vitals and loadout on round staging, rematches, and match end.
- **Launcher Update View:** Streamlined the launcher update prompt with a direct clickable **View Changelog** link instead of inline text clutter.

## v0.3.5
- **Perfect Block, Chamber & Feint Rebalance:** Perfect Block and Chamber now fast-charge swings quickly to `80%` stagger range while the final `20%` (`80% -> 100%`) charges at normal speed. Perfect Block grants `1.5s` Super Armor (`80%` damage reduction + stun immunity) and Chamber grants `1.0s` full damage & stun immunity — both persist cleanly through feints within their total duration. Slowed feint transitions by ~18% across all weapons, prevented mid-arc re-feint spam, and eliminated online feint direction snaps.
- **Kick, Jab & Jump Polish:** Set Kick duration to `1.20s` for clearer counterplay, planted Jab movement (`65%` speed) with centered hip posture so punches never visually lunge or rubber-band online, fixed Katana left-hand wrist orientation during jumps, and damped jump/land head bobble.
- **New `[K]` Combat Guide & Tutorial Updates:** Added a tabular **Combat Mechanics & Tip Table** (`[K]`, listed in top-right menu options for all players with live custom keybinds) and updated Guided Tutorial tips for Perfect Block, Chamber, and Kick.
- **Follow-Cam, Duel & Performance Upgrades:** Fixed Online Team Fight & Horde Follow-Cam teammate matching, blocked 1v1 Duel hover requests through walls/closed gates, enabled crowd frustum culling & offscreen cape throttling, and added a 1-click **Export Bug Logs (.zip)** button under `[P]` Settings.

## v0.3.4
- **Combat, Respawn & Camera Fixes:** Fixed multi-target cleave, tuned kick guard-break (1.0s no-swing/no-block, 75% move slow for 1.2s, zero knockback), added emote keybinds & crouch cooldown, added a 5s respawn timer with floor corpse when moving to spectator stands, and fixed 3rd-person camera character collision.

## v0.3.3
- **Flourish-to-Duel (1v1 Consent System):** Open Waiting Room now uses consensual 1v1 duels — hover another player and **Flourish** to send a duel request, flourish back to **accept** (resetting both fighters to 100% HP & Stamina with full protection from outside interference), or press `[C]` / **Jeer** to decline. Completed duels feed directly into Glicko-2 1v1 ratings, with a 3-second anti-spam cooldown on duel requests and emotes.
- **Eliminated Teammate Follow-Cam:** Dead teammates in Team Fight and Co-op Horde can press `[F]` to toggle between watching/jeering from the Spectator Stands and a close over-the-shoulder Follow-Cam on surviving teammates (`[LMB]`/`[RMB]` or `[Q]`/`[E]` to switch teammates).
- **Combat & Weapon Tuning:** Capped forward movement speed damage bonus at `1.25x` (down from `1.85x`), tuned Kick duration (`0.83s`) with a shared Kick/Jab cooldown (`2.5s`, reduced to `1.0s` on hit) and removed guard-break kick knockback so victims stay in punish range.
- **Stance, Katana Carry & Arming Sword Grip Polish:** Widened the standing idle leg stance for grounded balance, anchored the Odachi Katana snugly onto the right shoulder across idle/walk/sprint, and locked 1H Arming Sword Right swings to palm-up and Left swings to palm-down throughout the entire swing arc.

## v0.3.2
- **Armor & Character Polish:** Upgraded hero knight Gothic helmet crest, visor louvers, tapered neck, slimmed pauldrons, and forged bandit brigandine armor and kettle helm details.
- **Combat Timing & Audio:** Tuned Kick and Jab readability and cooldowns, synced footsteps to animated foot-bone ground plants, and added in-game music with an Audio Settings toggle, live Music Volume slider, and auto-pause when tabbed out.
- **HUD & Menus:** Added Reticle Attack and Defensive Direction toggles (OFF by default), moved Tutorial Guide to top-left with larger text, switched combat callouts to boxless Cinzel-Bold, replaced Esc Resume with Return to Main Menu, and fixed dead-body cape jitter.

## v0.3.1
- **Kick & Punch Online Fix:** Eliminated online animation hitches, sped up Kick and Jab, added Jab input buffering and windup cancel, and improved online hit consistency.
- **Footsteps & Audio:** Matched online footstep cadence to actual strides, lowered footstep volume, matched Bardiche stab audio to its heavy swing swoosh, and added dedicated Combat, Voicelines, and Music audio sliders.
- **Team Fights & Duels:** Enforced strict 1-weapon-per-round lock after countdown and gave friendly teammates green overhead health bars.
- **UI Polish:** Restored the PRIDE & GLORY title on the main menu and removed the flashing COMBO badge on hit.

## v0.3.0
- **New Medieval UI:** Left-aligned floating menus over the live 3D arena, centered double-etched antique-gold framed sub-menus, hover gold highlights & audio, and streamlined menu layouts across Main Menu, Settings, Keybinds, Emotes, Team Fight, Horde, and Arena menus.
- **Per-Server Fighter Creation:** Choose your fighter name when joining or hosting a server instead of on the Main Menu.
- **Arena Visual & Atmosphere Overhaul:** High-resolution PBR stone, plaster, wood, and linen arena materials, smoothed beveled arena geometry, upgraded multi-layer brazier flames, ACES lighting & color grading, grounded footstep dust/scuff effects, flowing capes, and new medieval main menu music.
- **9-Step Guided Combat Tutorial:** Interactive Arming Sword training covering directional swings, full-charge stagger, feinting, blocking & perfect blocking, kick guard-break punishes, chambering, and a live sparring match (with `[Esc]` tutorial menu).
- **Combat & Emotes:** Kick-cancel directly out of held block or held swing windup, cleaner damage-number hit callouts (hilt hit label only), new **Dance** emote (5 variants) in `[G]`, and tuned Jeer emote pacing.
- **Mode & Spawning Fixes:** Auto-hide menu on mode selection, Team Fight player/bot cage staging until Fight starts, and improved arena spawning consistency.

## v0.2.9
- **Team Fight Leaderboard Bot & Player-vs-Bot Tracking:** Fixed Best-of-3 Team Fight scoreboard so Player-vs-Bot, Bot-vs-Player, and Bot-vs-Bot damage, kills, and deaths all record accurately on `[Tab]` and post-match screens.
- **Last-Alive Bot Kill Round-End Fix:** Fixed an issue where being killed by a Team Bot as the last person alive on your team could leave the round stuck in progress and block respawning.

## v0.2.8
- **High-Ping Defensive Fairness:** Improved online hit confirmation and block/dodge responsiveness for higher-latency players so defensive actions that land on screen register reliably.
- **Responsive Action Input Buffering:** Added deterministic input buffering for Attack, Block, Kick, and Dodge across recovery and hitstun so queued actions execute cleanly on the first legal moment.
- **Competitive Ping Parity Mode:** Added a server-synced Ping Parity option in `[O]` Admin Tools (`Game Mode & Broadcast -> PING PARITY`) to equalize combat readability across low- and high-ping players, plus a `[F3]` network telemetry readout.
- **Glicko-2 1v1 Rating:** Upgraded persistent server stats to full Glicko-2 skill ratings.

## v0.2.7
- **Watertight 3D Hero Knight Overhaul & Full Heraldic Tabard:** Rebuilt the Hero Knight model with solid, gap-free 3D armor geometry and a full heraldic tabard.

## v0.2.6
- **2H Katana & Greatsword Swing & Thrust Rework:** Rebuilt horizontal Left/Right swings into clean shallow-diagonal wide arcs with natural wrist alignment, raised/tucked elbow clearance, and a direct straight-line thrust with dedicated audio.
- **1H Arming Sword Stance, Angled Block & Calm Off-Hand:** Relaxed hanging neutral ready pose, angled blade-edge blocking across all 4 directions, and subtle off-hand block motion.
- **4-Way Blocking & Smooth Weight-Scaled Guard Transitions:** Switched back to 4-way blocking with smooth mass-scaled block raise, switch, and lower animations requiring full guard placement to block.
- **Separate Horizontal & Vertical Blocking Controls:** Split Blocking Deadzone and Blocking Sensitivity into independent Horizontal and Vertical sliders under Settings -> Combat & Controls.
- **Medieval UI Overhaul & HUD Cleanup:** Forged iron/gold UI panels and medieval UI audio, centered main menu buttons, decluttered server browser & blank Direct Connect fields, removed bottom-left keybind clutter, and clean weapon names.
- **Camera Defaults:** Players now spawn in Third-Person by default (`[V]` switches to First-Person) with default 3P zoom of 4.0m and default 1P FOV of 105 deg.
- **Death Sound Cooldown:** Added a 3-second global cooldown on death vocals, bypassed automatically for the final death on a team.
- **Hero Knight Visuals:** Updated Hero Knight model and materials.

## v0.2.5
- **Zero-Stutter Online Weapon Swaps:** Eliminated visual hitches during online weapon swaps, pre-warmed weapon models on spawn, and smoothly blended off-hand grip transitions.

## v0.2.4
- **Combat & Server Tuning:** Added a 2.0s post-stagger immunity window, improved online initiative sync, refined strike-arc micro-hitstop and knockback feel, and upgraded dedicated server performance.

## v0.2.3
- **Unified Tabular UI:** Rebuilt all menus (Main Menu/Server Browser, Settings, Keybinds, Practice Bots, Co-op Horde, Team Fight, Emotes & Stands, Server/Admin Tools) with responsive multi-aspect-ratio framing.
- **Officer & Admin Roles:** Separated Server Tools (Officers + Admins) from Admin Tools (Admins Only) with persistent Officer roles and rolling activity logs.
- **1H Arming Sword Polish:** Redesigned 1H Arming Sword grip/audio with smoother blocking and swing pacing.
- **Medieval Coliseum Arena:** Recessed center octagon, spectator balconies, AI crowd spectators, and Jeer emote cues.
- **Team Fight Bots:** Added Team Fight bot support in both Offline and Online modes.

## v0.2.2
- **New Right-Leg Kick Mechanic:** Added a custom right-leg front push kick animation and exertion/guard-break impact audio across Offline Practice, Multiplayer PvP, and Co-op Horde. Slows kicker movement during the kick and **only triggers when hitting a blocking opponent**, staggering them and granting the kicker an immediate full-charged punish swing.
- **Dedicated Admin Control Panel (`[O]`) & Streamlined Main Menu:** Consolidated Team Fight, Co-op Horde, Respawn, server broadcasts, and game mode controls into a dedicated Admin-Only menu on `[O]` (automatic admin on hosted servers and Offline Practice), slimmed the Main Menu, added **Offline Practice Horde Mode**, and added a top-right menu keybinds HUD card.
- **Best-of-3 Team Fight Arena Staging & Leaderboard:** Integrated the expanded arena for Best-of-3 Team Fights with South/North corner staging barriers, `[R]` Ready Check, 3-2-1 start countdown, and a live dual-team Kill & Damage Leaderboard.
- **Cleaner Swing Charge Bar:** Updated the charge bar progression to stay White until stagger range (`80%`), turn Orange at stagger range, and turn solid Red at `100%` full charge (removed `MAX POWER` text and pulsing gold blade glow).

## v0.2.1
- **1:1 Visible Blade Reach:** Synced all 4 weapon hit sweeps directly to their visible blade geometry, eliminating phantom range across PvP and Co-op Horde.
- **More Forgiving Hilt / Haft & Regular Blade Hits:** Tightened hilt/haft boundaries to match physical guards and shafts, softened hilt damage penalties, strengthened inner-blade hits, and widened sweet-spot zones.
- **Calibrated AI Spacing & Box-In Circling:** Scaled Horde & Offline AI dueling distances to each weapon's sweet spot, slightly lowered AI movement speed relative to players, and added tactical circling & multi-bot flank encirclement while preserving the 2-engager limit and friendly-fire avoidance.
- **Sleek Crescent Block Indicator & Decluttered UI:** Replaced the block indicator with a 360-degree hairline compass ring, tapered crescent guard blade, and faceted diamond-kite shield crest, removing verbose block text prompts and menu clutter.

## v0.2.0
- **New 2H Greatsword (Slot `[4]`) & Sculpted 4-Weapon Overhaul:** Added the medieval European 2H Greatsword (heavier and harder-hitting than the Katana) with dedicated animations and audio, rebuilt all 4 weapons with ergonomic grips, flattened the Greatsword Left swing to a shallow horizontal sweep, and fixed Katana & Bardiche blade-edge alignment and off-hand grip welds.
- **WASD Double-Tap Directional Dodge:** Double-tap `W/A/S/D` to execute a directional burst dodge (20% stamina cost, `1.5s` cooldown, disabled while blocking) with directional shoulder lean and armored dodge SFX.
- **Realistic Hero Knight Player Model & Gravity/Collision Cape:** Players now spawn as the sculpted steel-armored Hero Knight with visored helmet, upright combat posture, slimmed vambraces, and a cloth-simulated cape with gravity and body collision.
- **New Medieval Enemy — Bandit Footman + Smarter AI & Friendly Fire:** Added the 1:1-scale Bandit Footman with brigand voice lines, AI-vs-AI friendly fire, widened AI combat spacing & decisive backpedaling, crowd target-switching, and expressive torso motion.
- **20% Expanded 2-Step Sunken Horde Arena & Gated Spawn Rooms:** Expanded the octagonal arena pit with taller containment walls, removed dummy statues, added a two-step sunken floor, South **Players' Corner**, and North **Gated Enemy Spawn Room** with an animated Iron Portcullis and exact round scaling (`players in corner`, `+1` enemy per round).
- **Combat Polish, Smooth Swing Curve & Wrist/Finger Fixes:** Replaced the swing release curve with a continuous smooth curve (eliminating mid-swing hitches), smoothed block transitions, fixed finger curling during emotes/jumps, fixed extreme camera-pitch wrist folding, straightened Thrust windups, widened 2H Katana Left swing, sped up feints, and locked head tracking during `[Alt]`/`[C]` Free-Look.
- **3D Audio Overhaul:** Upgraded swings, Greatsword & 1H Arming Sword broad-steel audio, flesh impacts, leather boot footsteps, combat grunts, death vocals, Bandit voices, portcullis chains, and Horde war horn / wave-clear fanfares with Mono 3D spatialization.

---

## v0.1.36
- **Character Turn-Speed Caps:** Added phase- and weapon-weight-scaled turn-speed limits enforced server-side — preserves controlled spin-feints while eliminating helicopter-spinning.
- **Multiplayer Feint-Timing Fix:** Fixed a multiplayer timing bug that made feint transitions run too fast; feint chains now run at consistent weight-scaled speeds across all players.
- **Anatomical Forearm-Aligned Handle Grips & 2H Behind-Tsuba Offset:** Rebuilt handle grip rotation so wrists turn naturally across all swing directions (right hand on top for 2H weapons, zero backward wrist folding) and shifted the 2H Katana grip cleanly behind the tsuba.
- **Grounded Foot Orientation Fix:** Fixed an animation bug that flipped toes upward during steps while keeping subtle hip bounce damping for grounded combat footwork.
- **Natural WASD Hips/Shoulders Turn & Camera-Tracking Head:** Hips and shoulders turn naturally into WASD movement in Neutral while Neck/Head smoothly track camera gaze within realistic human limits.
- **Left-Alt Free-Look Combat:** Bound **[Left Alt]** alongside `[C]` for Free-Look and enabled mouse directional selection, swinging, blocking, and feinting while holding Free-Look.
- **Higher Heavy Bardiche Thrust:** Raised Heavy Bardiche Thrust across Windup, Apex, and Follow-Through so the polearm drives cleanly at upper-chest / crosshair height.

## v0.1.35
- **Full Arm Extension & Follow-Through Across All Weapons:** Extended arm reach across Windup, Release Apex, and Follow-Through for 1H Sword, 2H Katana, and Heavy Bardiche with wider elbow clearance.
- **Weight-Scaled Feint Inertia:** Tuned feint windup transitions by weapon weight so light weapons feel crisp and heavy polearms carry real inertia.
- **Heavy Bardiche Lower Ready Stance & Uncramped Grips:** Lowered the Bardiche neutral ready guard and reworked Left/Right swing shaft angles so both hands stay uncramped through the entire swing.
- **2H Katana Left Swing Grip & Ready Off-Hand Guard:** Fixed the 2H Left windup hand grip and raised the 2H Neutral left arm into a poised combat guard.
- **1H Sword Right Windup Left Arm Fix:** Corrected the 1H Right windup off-hand elbow bend.
- **Grounded Melee Footwork Stabilizer:** Damped vertical jog-hop bounce and settled stance height during combat footwork for natural melee steps.
- **Upgraded Humanoid & Sword Audio:** Overhauled footsteps, sword slashes, hit/stagger grunts, and death groans.
- **6 Multiplayer-Synced Emotes:** Added Duel Salute, Weapon Flourish, Taunt, War Cry, Respectful Bow, and Wave via **[G]** Emote Menu (1-6) or instant **Numpad 1-6**, synced across all players and cleanly cancelled on movement or combat actions.

## v0.1.34
- **1H Arming Sword Left-Hand Wrist & Neutral Arms Fix:** Fixed backward left-hand wrist twist and extended Neutral Ready arms comfortably away from the torso.
- **Heavy Bardiche Grip & Left-Side Stab Clearance:** Tightened Bardiche two-handed grip spacing, extended Neutral & Left poses, and cleared Bardiche Thrust cleanly outside the torso.
- **Weight-Scaled Zero-Whip Feints & Feint Charge Tax:** Scaled feint windup duration by weapon weight and added a small charge cost per carried feint (floored at 50%).

## v0.1.33
- **Heavy Bardiche Extended Left Hook-Slash:** Extended the Heavy Bardiche polearm further away from the body across Left Windup, Release Apex, and Follow-Through while keeping the hook-slash blade angle.

## v0.1.32
- **Reduced Server Input & Hitreg Delay:** Tightened server input processing so swings, blocks, and hit registration stay tightly synced with client actions.
- **Smoother Feint & Riposte Transitions:** Fixed mid-feint and post-block release snaps online.
- **Fluid Chamber Draw-Back:** Replaced the instant Chamber snap with a smooth rapid draw-back that locks in full-charge power and buffers early release.
- **Readable AI Combo Pacing:** AI bots now pace follow-up swings and hold windups longer for better readability.
- **1H Arming Sword Neutral Carry & Windup Rework:** Relaxed the 1H Neutral ready stance, pulled Right/Left/Thrust windups further back, and improved swing-chain and feint arcs.

## v0.1.31
- **Independent Blocking Deadzone Slider:** Added a dedicated **Blocking Deadzone** slider right below **Swing Deadzone** in `[P]` Personal Settings, saved automatically across Offline Practice & Multiplayer.

## v0.1.30
- **Jump-Floating Fix:** Prevented landing/floating on top of AI bots' or players' heads when jumping nearby.
- **Instant Block After Hit:** Pressing/holding RMB right after connecting a hit (including Cleave) immediately cancels into Blocking (whiffs still keep their recovery window).
- **Hitbox Alignment & Precision Sweeps:** Locked remote character visuals 1:1 with hitboxes, tuned 2H Katana reach, upgraded server hit sweeps for smoother fast-swing detection, and improved online hit registration against Co-op Horde bots.

## v0.1.29
- **Co-op Horde AI Smooth Real-Time Swing Sync:** Upgraded Co-op Horde bots to the same real-time sync pipeline as players, eliminating choppy/delayed bot swings and impacts.
- **Center Block Dual Up/Down Reticle:** Center Block lights up both Up and Down reticle arcs & chevrons.
- **Stability:** Fixed post-death movement warnings.

## v0.1.28
- **Eliminated Blocking Spin-Blur:** Synced local camera yaw/pitch cleanly and damped blocking guard springs so fast spins stay razor-sharp.
- **Real-Time Combat Sync:** Improved combat state and impact networking so remote swings, feints, blocks, and impacts stay responsive under packet jitter.
- **Smoother Remote Swings:** Reduced visual lag on remote enemy releases so swings track accurately.
- **Melee-Tuned Hit Registration:** Tuned online hit registration and defensive timing so hits better match what defenders see on screen.

## v0.1.27
- **Real-Time Remote Enemy Swings & Feints:** Improved combat transition sync so enemy windups, feints, releases, and blocks arrive together cleanly.
- **Perfect Block Riposte Draw-Back:** Perfect Block return swings rapidly draw back to full 100% charge with clear animation readability.
- **Perfect Block Super Armor (80% DR):** Increased Perfect Block Super Armor damage reduction from 75% to **80%** (unstunable during the riposte window).

## v0.1.26
- **Draggable UI Windows & Input Isolation:** All in-game menus can now be dragged around and cleanly block accidental swings/clicks while open.
- **Faster Stun-to-Block Recovery:** Shortened post-stun block lockout for snappier defensive recovery.
- **Tighter Weapon Hitboxes:** Matched weapon hit sweeps more closely to visible blade length to eliminate phantom hits.
- **Windup Charge-Sprint:** Hold Shift while charging a swing to move faster between walking and sprinting at a heavy stamina drain.
- **Perfect Block Super Armor:** Added immediate unstunable Super Armor + high damage reduction after landing a Perfect Block.
- **Multiplayer Jump Stutter Fix:** Fixed grounded-check snapping during jump takeoff.

## v0.1.25
- **Team Fight Mode (`[T]`):** Added Red vs. Blue team lobby with Admin Pick, Balanced Auto-Queue (using persistent player stats), and Random Auto-Queue, plus team-colored nameplates and friendly-fire protection.
- **Combat Keybinds Menu (`[P]` - Combat Keybinds):** Rebindable directional swings, blocks, feint, kick, and crouch.
- **Center Block:** Unified Up + Down blocking into a single Center Block using the low guard animation across all weapons.
- **Perfect Block Window:** Tuned Perfect Block timing for clearer counterplay.
- **Tidy `[Esc]` Main Menu:** Reorganized main menu into a clean 3-section layout.

## v0.1.24
- **Quieter Footsteps:** Reduced footstep and landing audio volume by ~75%.
- **Own Overhead Nameplate:** Players can now see their own nameplate and health bar in Third-Person view.

## v0.1.23
- **Player Names & Overhead Nameplates:** Custom player names and persistent Unique IDs displayed above health bars.
- **Server-Side Admin Controls:** Admin permissions controlled strictly server-side.
- **Co-op Horde Revive Fix:** Fixed players being unable to swing or block after reviving or respawning in Horde Mode.

## v0.1.22
- **Block Adrenaline Mechanic:** Each block stacks +20% Adrenaline (up to 100%) that converts into starting charge on your next swing.
- **Chamber Full Charge:** Successfully chambering an attack immediately snaps your active windup to 100% full charge and grants damage immunity during the swing.
- **Heavy Stagger Gate:** Stagger/stun only triggers on swings charged >= 80%.
- **Server Build Verification:** Added optional build verification for hosted servers.

## v0.1.21
- **Local Server Settings Save:** Save custom server address/port locally on the client.
- **Combat Readability & AI Improvements:** Wider 4-direction windup silhouettes, varied AI swing charges, stronger hit flinch/stagger, and automatic updater cleanup.

## v0.1.20
- **Clean Release Packages:** Switched playtest builds to standalone IP-free release packages.
- **Defensive Counter Tiers:** Implemented Perfect Block, Regular Block, and Chamber counter mechanics.
