# Directional Combat - Changelog

## v0.2.9
- **Team Fight Leaderboard Bot & Player-vs-Bot Tracking:** Fixed Best-of-3 Team Fight scoreboard so Player->Bot, Bot->Player, and Bot->Bot damage, kills, and deaths all record accurately for both players and Team Bots on [Tab] and post-match screens.
- **Last-Alive Bot Kill Round-End Fix:** Fixed an issue where being killed by a Team Bot as the last person alive on your team left the round stuck in InProgress (blocking respawn); added immediate ServerNotifyPlayerDied hooks on bot-to-player kills plus a 0.35s round-completion watchdog so rounds can never hang.
## v0.2.8
- **Deferred Hit Confirmation (<=50ms Defender-RTT Grace Buffer):** Unblocked hits against networked human defenders (>=28ms RTT) are held briefly on the server for min(halfRTT, 50ms); if the defender's in-flight Block, Perfect Block, Chamber, or Dodge escape arrives in time, the server retroactively upgrades the verdict ([GRACE SAVE]) so 80-100ms players never get hit through a block they saw land.
- **100ms Deterministic Action Input Buffer & Block-Raise Latency Credit:** Buffers Attack, Block, Kick, and Dodge inputs across recovery/hitstun/jitter so actions execute cleanly on the exact first legal tick, paired with up to 55ms block-raise latency grace.
- **Competitive Fair-Play Parity Floor (0ms / 33ms / 50ms):** Server-synced equalized input & remote visual lead horizon (default 33ms, switchable live in [O] Admin Tools -> Game Mode & Broadcast -> PING PARITY) so 10ms and 100ms players see identical unclipped windup and feint startup frames.
- **Dev Latency & Jitter Simulator:** Built-in FishNet Transport latency harness in [O] Admin Tools (OFF / 50ms RTT / 80ms RTT / 100ms RTT) + live [F3] Ping Parity telemetry readout.
- **Server Ping-Fairness Telemetry & Glicko-2 1v1 Rating:** Tracks defense rates, deferred saves, K/D, and win rates across 0-35ms / 36-70ms / 71-110ms RTT bands (ping_fairness_report.json) and upgrades persistent server stats to full Glicko-2 skill ratings (rating, RD, volatility, avgPingMs).
## v0.2.6
- **2H Katana & Greatsword Swing & Thrust Rework:** Rebuilt horizontal Left/Right swings into clean shallow-diagonal wide arcs with mirrored palm grip roll (eliminating 180-degree wrist stutter), raised/tucked elbow clearance, and a direct straight-line thrust with dedicated ElevenLabs audio.
- **1H Arming Sword Stance, Angled Block & Calm Off-Hand:** Relaxed hanging neutral ready pose, angled blade-edge blocking across all 4 directions, and subtle off-hand block motion.
- **4-Way Blocking & Smooth Weight-Scaled Guard Transitions:** Switched back to 4-way blocking (with developer toggle preserving Center Block) plus smooth mass-scaled block raise, switch, and lower animations requiring end-range guard to successfully block.
- **Separate Horizontal & Vertical Blocking Controls:** Split Blocking Deadzone and Blocking Sensitivity into independent Horizontal and Vertical sliders under Settings -> Combat & Controls.
- **Medieval UI Overhaul & HUD Cleanup:** Blender-forged iron/gold 9-slice UI panels + ElevenLabs UI sounds, centered main menu buttons without side subtitles, decluttered server browser & blank Direct Connect fields (no pre-filled 127.0.0.1/7770), removed bottom-left keybinds & stamina notch line, and clean weapon names without 1H/2H prefixes.
- **Camera Defaults:** Players now spawn in 3P by default ([V] switches to 1P) with default 3P zoom of 4.0m and default 1P FOV of 105 deg.
- **Death Sound Cooldown:** Added a 3-second global cooldown on death vocals, bypassed automatically for the final death on a team.
- **Hero Knight Visuals:** Updated Hero Knight model and materials.

## v0.2.5
- **Zero-Stutter Online Weapon Swaps:** Synced WeaponSwapCooldownTimer in Reconcile, deferred visual weapon mesh switching until post-replay completion, pre-warmed all 4 weapon instances on spawn, and smoothly blended left-hand off-hand grip transitions.

## v0.2.4
- **Combat & Dedicated Server Tuning:** Added 2.0s post-stun/stagger immunity window, synced active Initiative windup reduction in Reconcile, visual-only micro-hitstop gated to active strike arc, smooth knockback absorption, and 120 FPS headless Dedicated Server with 60 Hz tick-aligned bots.
## v0.2.2
- **New 1.0s Right-Leg Kick Mechanic (Blender + ElevenLabs):** Authored a custom 1.00-second right-leg front push kick animation and 6 ElevenLabs audio clips (3 kick exertion grunts + 3 heavy guard-break impacts), wired across Offline Practice, Multiplayer PvP, and Co-op Horde. Kicker movement speed is slowed to `50%` during the kick animation, connects anywhere across the enemy model capsule, and **only triggers when hitting an opponent holding a block**. Successful guard-break kicks stagger the victim for **`1.20s` (no swinging)**, **`0.50s` (no blocking)**, and **`50%` movement speed for the full `1.20s` stagger**, while cancelling kick recovery and granting the kicker an immediate **`100%` full-charged punish swing**.
- **Dedicated Server Admin Control Panel (`[O]`) & Streamlined Main Menu:** Consolidated Team Fight, Co-op Horde, Respawn, server broadcasts, and game mode controls into a dedicated Admin-Only menu on `[O]` (with automatic local admin access on hosted servers and Offline Practice), slimmed the Main Menu down to essential connection/settings/quit actions, added **Offline Practice Horde Mode**, and added a top-right menu keybinds HUD card.
- **Best-of-3 Team Fight Arena Staging & Leaderboard:** Integrated the expanded arena for Best-of-3 Team Fights with South/North corner staging barriers, `[R]` Ready Check, 3-2-1 start countdown, and a live dual-team Kill & Damage Leaderboard.
- **Cleaner Swing Charge Bar:** Updated the charge bar progression to stay White until stagger range (`80%`), turn Orange at stagger range, and turn solid Red at `100%` full charge (removed `MAX POWER` text and pulsing gold blade glow).

## v0.2.1
- **Zero Ghost Weapon Range (1:1 Visible Blade Reach):** Removed stale `ReachMeters * 0.90` analytical sweep override and synced all 4 weapon profiles to their exact Blender `GripMain -> BladeTip` lengths (`1.429m` 1H Sword, `1.262m` 2H Katana, `1.410m` 2H Greatsword, `1.932m` Heavy Bardiche), inset offline blade sweep endcaps flush at the visible tip, and matched Horde Bandit hitboxes (`0.34m`) to PvP torso radius.
- **More Forgiving Hilt / Haft & Regular Blade Hits:** Tightened `HaftMax` to match actual hilt/guard/shaft geometry (`0.13` 1H, `0.11` Katana, `0.14` Greatsword, `0.54` Bardiche), widened sweet-spot zones, raised Offline/PvP efficiency (`0.62-0.78` hilt, `0.82-1.00` inner blade, `1.00` sweet spot, `0.90` tip), and raised Co-op Horde haft multiplier (`0.45x -> 0.75x`, regular `1.00x`, sweet spot `1.20x`).
- **Calibrated AI Weapon Spacing, `0.90x` Move Speed & Box-In Circling:** Scaled Horde & Offline AI dueling distances to each weapon's real sweet-spot range (`1.62m` Katana, `1.77m` Greatsword, `1.79m` 1H Sword, `2.29m` Bardiche with `>=1.36m` backpedal floor), set AI move speed to `0.90x` player speed, stopped AI sprinting once semi-close (`strikeRange + 3.2m`), and added tactical circling & multi-bot flank/rear encirclement to box players in while preserving the 2-engager limit and friendly-fire avoidance.
- **Sleek Crescent Block Indicator & Decluttered UI:** Replaced the block indicator with a 360-degree hairline compass ring, tapered crescent guard blade, and faceted diamond-kite shield crest (twin crests for Center Block, royal gold filigree for Guard-Lock), removed verbose block text prompts, and trimmed parenthetical clutter across the HUD and menus.

## v0.2.0
- **New 2H Greatsword (Slot `[4]`) & Sculpted 4-Weapon Blender Overhaul:** Added the medieval European 2H Greatsword (`1.78 kg`, +15% heavier and +15% damage vs. Katana) with dedicated animations and audio, rebuilt all 4 weapons in Blender with sculpted ergonomic grips and authored sockets, flattened the Greatsword Left swing to a ~25-degree shallow horizontal sweep, fixed single-edged Katana & Bardiche left-swing blade-edge flips, and fixed the Bardiche off-hand grip weld.
- **WASD Double-Tap Directional Dodge & Shoulder Choreography:** Double-tap `W/A/S/D` to execute a directional burst dodge (20% stamina cost, `1.5s` cooldown, disabled while blocking) with explosive directional shoulder/clavicle lean, FishNet prediction/reconciliation + remote visual sync, and studio ElevenLabs armored dodge + warrior grunt SFX.
- **Realistic Hero Knight Player Model & Gravity/Collision Cape:** All real-world players now spawn as the sculpted steel-armored Hero Knight with visored helmet, upright combat posture, slimmed vambraces (zero wrist clipping), and a fixed 15-bone Verlet cloth cape with gravity & multi-capsule body collision (skipped on headless dedicated servers).
- **New Medieval Enemy — Bandit Footman + Smarter AI & Friendly Fire:** Modeled the 1:1-scale Bandit Footman (Kettle Hat, padded coif, scarf, quilted gambeson, baldric) with 12 ElevenLabs brigand voice clips (taunts, swing/hit grunts, deaths), added AI-vs-AI friendly fire (75% damage + stagger), widened AI combat spacing & decisive backpedaling, added target-switching/turn-taking crowd tactics, and added organic breathing/sway/stride/hit-recoil torso motion.
- **20% Expanded 2-Step Sunken Horde Arena & Gated Spawn Rooms:** Expanded the octagonal arena pit (`24m -> 28.8m`) with taller anti-jump-out containment walls, removed dummy statues, added a two-step sunken floor, South **Players' Corner**, and North **Gated Enemy Spawn Room** with an animated Iron Portcullis (`Arena_EnemyGate`) and exact round scaling (`players in corner`, `+1` enemy per round).
- **Combat Polish, Smooth Swing Curve & Wrist/Finger Fixes:** Replaced the piecewise swing release curve with a continuous C-infinity monotonic curve (eliminating the mid-swing stall/speed-up hitch), reduced block switch speed by 20% for fluid local & remote guard transitions, fixed 360-degree finger double-curling & thumb hooks during emotes/jumps, fixed extreme camera-pitch wrist folding across all weapons, straightened 1H/2H Thrust windups, widened 2H Katana Left swing by 20%, sped up feints by 10%, tightened 1H Right Block reach & verticality, and locked head tracking during `[Alt]`/`[C]` Free-Look.
- **96-Clip ElevenLabs 3D Audio Overhaul:** Upgraded swings, Greatsword + matched pitched-up 1H Arming Sword broad-steel audio, reworked flesh impacts, leather boot footsteps, combat grunts, distinct player vs. enemy death groans, Bandit voices, portcullis chains, and Horde war horn / wave-clear fanfares — with all 88 3D-spatialized combat/gate clips mastered to Mono for crisp positional audio.
- **Rollback-Capable Auto-Updater:** Upgraded `UpdateAndPlay.ps1` with backward-compatible rollback support (`allowDowngrade`) while keeping `v0.1.36` preserved on GitHub Releases.

All notable playtest updates for Directional Combat are tracked here.

---

## v0.1.36
- **Character Turn-Speed Caps (+30% Tuned):** Added authoritative phase- and weapon-weight-scaled character turn caps enforced on both client camera and dedicated server (**545 deg/s** Neutral, **470 deg/s** Blocking, **425/388/290 deg/s** Windup/Feint for 1H/2H/Bardiche, **338/293/215 deg/s** Release, **405 deg/s** Recovery) — preserves limited spin-feints while eliminating helicopter-spinning and keeping hit-sweeps continuous.
- **Multiplayer Feint-Timing Fix:** Fixed a double-tick and FishNet 60 Hz replay acceleration bug that made multiplayer feint transitions run 3x-10x too fast; both < 50% and >= 50% feint-chains now run at the true weight-scaled speed (**0.64s** 1H / **0.68s** 2H / **1.00s** Bardiche) across owner, server, and remote players.
- **Anatomical Forearm-Aligned Handle Grips & 2H Behind-Tsuba Offset:** Replaced blade-edge-locked hand roll with a forearm-aligned cylindrical handle grip solver + 2-pass 0mm palm weld so both wrists smoothly turn over across left/right/overhead swings (right hand always on top for 2H weapons, zero backward wrist folding), and shifted the 2H Katana grip cleanly onto the red tsuka behind the tsuba.
- **Floppy Feet Fix:** Removed the inverted 
ootBone.up ground-leveler that flipped toes upward during steps while keeping subtle hip bounce damping for grounded combat footwork.
- **Natural WASD Hips/Shoulders Turn & Camera-Tracking Head:** Hips and shoulders now turn naturally into WASD movement in Neutral while Neck/Head smoothly track camera gaze within realistic human neck limits (+/-68 deg yaw, +/-42 deg pitch).
- **Left-Alt Free-Look Combat:** Bound **[Left Alt]** alongside [C] for Free-Look and enabled mouse directional selection, swinging, blocking, and feinting while holding Free-Look (moved offline God Mode to [F4]).
- **Higher Heavy Bardiche Thrust:** Raised Heavy Bardiche Thrust across Windup, Apex, and Follow-Through so the polearm drives cleanly at upper-chest / crosshair height (synced 1:1 with server hit-sweeps).
## v0.1.35
- **Full Arm Extension & Follow-Through Across All Weapons:** Extended arm reach across Windup, Release Apex, and Follow-Through for 1H Sword, 2H Katana, and Heavy Bardiche (85-95% athletic arm extension with wider elbow clearance and matched 1:1 analytical hit-sweep reach).
- **Weight-Scaled Feint Inertia:** Tuned feint windup transitions by weapon weight (**0.64s** 1H Arming Sword, **0.68s** 2H Odachi Katana, **1.00s** Heavy Bardiche) so light feints aren't twitchy and heavy polearms carry real inertia.
- **Heavy Bardiche Lower Ready Stance & Uncramped Left/Right Grips:** Lowered the Bardiche neutral ready guard with both arms 77-85% extended and reworked Left/Right swing shaft angles so both hands stay uncramped and cleanly extended through the entire swing.
- **2H Katana Left Swing Grip & Ready Off-Hand Guard:** Fixed the 2H Left windup hand grip (uncrossed hands, never gripping the blade) and raised the 2H Neutral left arm into a poised forward-left combat ready guard when moving or standing.
- **1H Sword Right Windup Left Arm Fix:** Corrected the 1H Right windup left elbow pole so the off-hand bends naturally instead of reversing forward.
- **Grounded Melee Footwork Stabilizer:** Damped vertical jog-hop bounce and settled stance height during combat footwork for natural full melee steps instead of bouncing on toes.
- **Upgraded Humanoid & Sword Audio + Custom Clip Loader:** Overhauled footsteps, sword slashes, hit/stagger grunts, and death groans, with automatic drop-in loading for custom .wav/.ogg clips placed in Assets/Resources/Audio/<Category>/.
- **6 Multiplayer-Synced Emotes:** Added Duel Salute, Weapon Flourish, Taunt, War Cry, Respectful Bow, and Wave via **[G]** draggable Emote Menu (1-6) or instant **Numpad 1-6**, synced across all players and cleanly cancelled on movement or combat actions.
## v0.1.34
- **1H Arming Sword Left-Hand Wrist & Neutral Arms Fix:** Fixed the 180° backward left-hand wrist twist and extended both Neutral Ready arms comfortably away from the torso.
- **Heavy Bardiche Grip & Left-Side Stab Clearance:** Tightened Bardiche two-handed grip spacing (.715m -> 0.44m) so both hands stay locked on the shaft, extended Neutral & Left poses further out, and moved Bardiche Thrust cleanly outside the left side of the torso (zero chest meshing).
- **Weight-Scaled Zero-Whip Feints & -5% Feint Charge Tax:** Scaled feint windup-to-end-range duration by weapon weight (**0.55s** 1H / **0.61s** 2H / **0.76s** Bardiche with smooth S-curve & +0.10s settle) and added a -5% charge cost per carried feint (floored at 50%).
## v0.1.33
- **Heavy Bardiche Extended Left Hook-Slash:** Extended the Heavy Bardiche polearm further away from the body across Left Windup, Release Apex, and Follow-Through while keeping the hook-slash blade angle, and matched analytical hitbox hand extension (.64m).
## v0.1.32
- **~200ms Server Input & Hitreg Delay Eliminated:** Capped FishNet's server replicate queue (15 ticks / 250ms -> 3 ticks / 50ms) so swings, blocks, and hit registration stay tightly synced with your client.
- **Reconcile Buffer Fixes:** Synced FeintCarryReleaseBuffered and PerfectBlockReleaseBuffered in FighterReconcileData to eliminate mid-feint release snaps.
- **Fluid Chamber Draw-Back:** Replaced the 1-frame Chamber teleport with a smooth .30s rapid draw-back that locks in 100% full-charge power and buffers early release.
- **Readable AI Combo Pacing:** AI bots no longer machine-gun 0s-cooldown chains off hit combos and now hold windups at least +0.18s-0.32s past minimum windup.
- **1H Arming Sword Neutral Carry & Extended Windup/Feint/Chain Rework:** Relaxed the 1H Neutral ready stance (zero outward flare), pulled 1H Right/Left/Thrust windups clearly back behind the shoulder/hip, and upgraded swing-chain & feint arcs to reach full extended windups early and cleanly.
## v0.1.31
- **Independent Blocking Deadzone Slider:** Added a dedicated **Blocking Deadzone** slider (1-45 px) right below **Swing Deadzone** in [P] Personal Settings, saved automatically across Offline Practice & Multiplayer.
## v0.1.30
- **Jump-Floating Fix:** Prevented landing/floating on top of AI bots' or players' capsules when jumping nearby (clean slide-off + airborne stepOffset disabled).
- **Instant Block After Hit:** Pressing/holding RMB right after connecting a hit (including Cleave) immediately cancels into Blocking (whiffs still keep the 50% recovery window).
- **Hitbox Alignment & 240 Hz Sweeps:** Locked remote meshes 1:1 to hitboxes, restored 2H Katana reach (1.51m), upgraded server hit sweeps to 240 Hz (4x sub-steps per tick), matched PvP torso radius (.34m), and added RTT position rewind for Co-op Horde bots.
## v0.1.29
- **Co-op Horde AI Full-FPS Real-Time Swing Sync:** Upgraded Co-op Horde bots to the same real-time remote-proxy pipeline as players - unreliable-sequenced combat RPC + 30 Hz active-combat refresh, RTT lead, 58 Hz Release analytical tracking, full-framerate client ticking (fixing choppy/delayed bot swings), single-authority yaw, and unreliable impact VFX/audio.
- **Center Block Dual Up/Down Reticle:** Center Block now lights up both the Up (Overhead) and Down (Thrust) reticle arcs & chevrons and labels the guard CENTER (UP / DOWN).
- **Stability:** Fixed CharacterController.Move warnings after death.
## v0.1.28
- **Eliminated Blocking Spin-Blur:** Synced local networked yaw/pitch to the render-frame camera (removing 60 Hz stair-stepping), decoupled third-person shoulder offset from pivot smoothing, and damped blocking guard springs so fast spins stay razor-sharp.
- **Unreliable-Sequenced Real-Time Combat Sync:** Switched combat state transitions and impact effects to Channel.Unreliable with sequence ordering and 30 Hz active-combat refresh so remote swings, feints, blocks, and impacts never stall behind reliable retransmits.
- **Zero Double-Filtering on Remote Swings:** Remote weapon releases now track the analytical swing arc (~15ms settle) with bounded velocity lead (<= 40ms) and single-authority remote yaw.
- **Melee-Tuned Hit Registration:** Tightened attacker lag rewind (150ms -> 60ms) and expanded defender block/parry/chamber grace (55ms -> 85ms) so hits match what defenders see on screen.

## v0.1.27
- **Real-Time Remote Enemy Swings & Feints:** Added atomic 60 Hz combat transition sync so enemy windups, feints, releases, and blocks arrive together in one packet.
- **Perfect Block Riposte Draw-Back (.30s):** Perfect Block return swings rapidly draw the weapon back over .30s to full 100% charge with clear animation readability (early release is buffered so the draw-back completes).
- **Perfect Block Super Armor (80% DR):** Increased Perfect Block 1.5s Super Armor damage reduction from 75% to **80%** (incoming damage reduced to 20% + unstunable).

## v0.1.26
- **Draggable UI Windows & Input Isolation:** All in-game menus can now be dragged around and cleanly block accidental swings/clicks while open.
- **Faster Stun-to-Block Recovery:** Reduced stun-to-block lockout to .10s.
- **Tighter Weapon Hitboxes:** Matched analytical weapon sweep reach to actual weapon blade length and tightened torso hit radius to eliminate phantom hits.
- **Windup Charge-Sprint:** Hold Shift while charging a swing to move faster between walking and sprinting at a heavy stamina drain.
- **Perfect Block Super Armor (1.5s):** Immediate unstunable Super Armor + high damage reduction after landing a Perfect Block.
- **Multiplayer Jump Stutter Fix:** Fixed grounded-check reconciliation snapping during jump takeoff.

## v0.1.25
- **Team Fight Mode ([T]):** Added Red vs. Blue team lobby with Admin Pick, Balanced Auto-Queue (using persistent player stats), and Random Auto-Queue, plus team-colored nameplates and friendly-fire protection.
- **Combat Keybinds Menu ([P] - Combat Keybinds):** Rebindable directional swings, blocks, feint, kick, and crouch.
- **Center Block:** Unified Up + Down blocking into a single Center Block using the low guard animation across all weapons.
- **Perfect Block Window:** Tuned Perfect Block timing to .50s.
- **Tidy [Esc] Main Menu:** Reorganized main menu into a clean 3-section layout.

## v0.1.24
- **Quieter Footsteps:** Reduced footstep and landing audio volume by ~75%.
- **Own Overhead Nameplate:** Players can now see their own nameplate and health bar in Third-Person view.

## v0.1.23
- **Player Names & Overhead Nameplates:** Custom player names and persistent Unique IDs displayed above health bars.
- **Server-Side Admin Controls:** Admin permissions controlled strictly server-side.
- **Co-op Horde Revive Fix:** Fixed players being unable to swing or block after reviving or respawning in Horde Mode.

## v0.1.22
- **Block Adrenaline Mechanic:** Each block stacks +20% Adrenaline (up to 100%) that converts into starting charge on your next swing (holds 1.0s, decays over 1.0s, getting hit stalls decay by 2.0s).
- **Chamber Full Charge:** Successfully chambering an attack immediately snaps your active windup to 100% full charge and grants damage immunity during the swing.
- **Heavy Stagger Gate:** Stagger/stun only triggers on swings charged >= 80%.
- **Optional Server Integrity Auth:** Added opt-in client checksum verification for hosted servers.

## v0.1.21
- **Local Server Settings Save:** Save custom server address/port locally on the client.
- **Combat Readability & AI Improvements:** Wider 4-direction windup silhouettes, varied AI swing charges, stronger hit flinch/stagger, and automatic updater cleanup for native builds.

## v0.1.20
- **Native IL2CPP Builds:** Switched playtest builds to native IL2CPP with clean, IP-free release packages.
- **Defensive Counter Tiers:** Implemented Perfect Block, Regular Block, and Chamber counter mechanics.
