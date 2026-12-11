# Finding Humanity

A third-person zombie survival shooter set in a rain-drenched industrial warehouse, blending tactical gunplay, vehicle traversal, and interactive AI-driven NPC dialogue.

## Team
| Name | Student No | GitHub | Role |
|------|------------|--------|------|
| Arda Aydemir | 240404032 | Parlay-TR | Creative Director, UI/UX & Sound Design |
| Muhammed Emin Köşgen | 240404036 | eminkosgen | Lead Architect & Unity Integration |

## 1. Concept
**Finding Humanity** is a third-person zombie survival shooter developed in Unity 6 (URP) where players fight to stay alive inside a rain-soaked, post-apocalyptic industrial warehouse district. Players scavenge supplies, fend off waves of zombies using responsive firearm mechanics, drive vehicles across the compound, and interact with an AI-powered police NPC driven by the Abacus.AI API. The goal is to survive the infected zone, gather vital intelligence from the surviving officer, and uncover a path back to safety.

## 2. Genre & Mood
- **Genre:** Third-Person Survival Shooter & Exploration
- **Mood:** Bleak, tense, and atmospheric. Heavy rain, dim industrial lighting, and unpredictable zombie threats keep the player on edge, contrasted by brief moments of grounded human connection when conversing with the AI police NPC.

## 3. Core Loop
Explore the rainy warehouse compound → Listen for zombie groans & footsteps → Scavenge weapons, ammo, and supplies → Engage zombies in third-person combat or traverse via vehicle → Talk to the AI police NPC for clues & direction → Survive and advance through the zone.

## 4. Controls
| Key | Action |
|-----|--------|
| WASD | Move / Drive Vehicle |
| Shift | Sprint |
| Space | Jump / Handbrake |
| Mouse | Camera Look & Aim |
| Left Click | Fire Weapon |
| Right Click | Aim Over Shoulder |
| R | Reload |
| E | Interact / Collect Item / Enter Vehicle / Talk to NPC |
| Esc / Tab | Pause / Custom UI Menu |

## 5. Scope
- **Size:** One playable vertical-slice level featuring a rain-drenched industrial warehouse environment, drivable vehicles, zombie combat encounters, custom Figma-designed UI menus, and one interactive AI police NPC (~10–15 minutes of gameplay).
- **Out of Scope (Not in the game):**
  - Open-world multi-city map or multiple story chapters
  - Online multiplayer or co-op
  - Complex base-building or crafting trees
  - Voice-acted cutscenes (NPC uses live AI text dialogue)

## 6. Audio Vision
- **World Soundscape:** Steady rain pattering against metal warehouse roofs, distant thunder, puddles splashing underfoot, echoing gunshots, and low guttural zombie groans cutting through the storm.
- **3 Most Important Sounds:**
  1. **Zombie Aggro & Proximity Groans (3D Spatial):** Alerts the player to off-screen zombies in dark warehouse corners before they get within melee range.
  2. **Gunshot & Impact Foley:** Delivers punchy ballistic feedback and confirms hits during fast-paced third-person combat.
  3. **Heavy Rain & Warehouse Ambience:** Anchors the desolate, post-apocalyptic atmosphere and masks distant footsteps to build tension.
- **Gameplay Through Sound:** Because rain and dark warehouse shadows limit visibility, directional 3D audio lets the player pinpoint approaching zombies behind cover, judge distances by footstep surfaces (concrete vs. puddles), and recognize when the AI police NPC or a vehicle is nearby.

## 7. Sound List
| # | Sound | Category | Trigger | Where / When | Source | Why | Status |
|---|---|---|---|---|---|---|---|
| 1 | Footsteps (wet concrete / puddles) | Foley | Movement (animation event) | Player running outdoors or in warehouse | Own recording | Grounds character weight & environment wetness | Planned |
| 2 | Heavy rain & metal roof patter | Ambience | Always on (2D/3D loop) | Entire warehouse level | Internet (Pixabay – [link]) | Establishes bleak rainy atmosphere | Planned |
| 3 | Rifle / Pistol gunshot | SFX | Key press (Left Click) | Player fires weapon | Internet (Freesound – [link]) | Immediate weapon power & combat feedback | Planned |
| 4 | Empty gun dry-fire click | SFX | Key press (Left Click, 0 ammo) | Player pulls trigger with empty mag | Own recording | Signals reload urgency under pressure | Planned |
| 5 | Zombie idle & aggro groan | Voice | Distance (3D) / Game state | Zombie patrols or spots player | Own recording (pitched/layered) | Warns player of nearby zombie direction | Planned |
| 6 | Item pickup & loot chime | SFX | Enter trigger / Key press (E) | Player collects ammo or supplies | Internet (Pixabay – [link]) | Clear scavenging reward feedback | Planned |
| 7 | Vehicle engine idle & rev | SFX | Speed / Game state | Player enters and drives vehicle | Internet (Freesound – [link]) | Communicates vehicle speed & state | Planned |
| 8 | Custom UI button hover & click | UI | UI click | Main menu, HUD & settings screens | Own recording | Polishes Figma-designed UI responsiveness | Planned |
| 9 | AI Police NPC radio / dialogue beep | UI / Voice | Key press (E) / Game state | Interacting with the AI police officer | AI – Suno / ElevenLabs, prompt: "short police walkie-talkie static squelch" | Signals active AI NPC conversation | Planned |

## 8. Credits & Licences
- **3D Environment & Character Assets:** Synty Studios (Polygon / Apocalypse Pack) — Licence: Unity Asset Store Standard EULA
- **Rain & Weather Ambience SFX:** [Pixabay.com – Link] — Licence: Pixabay Content License
- **Weapon & Vehicle SFX:** [Freesound.org – Link] — Licence: CC0 1.0 Universal
- **AI Police NPC Dialogue System:** Powered by Abacus.AI API
