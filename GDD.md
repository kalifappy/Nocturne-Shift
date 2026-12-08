# Nocturne Shift — Full-Proof Game Design Document (GDD)

> **Engine:** Unity `6000.3.10f1` (URP Mobile) | **Target:** 60 FPS on 4GB RAM Android  
> **Runtime:** 75–90 Minutes (`12:00 AM – 6:00 AM` Shift) | **Solo Build Target:** ~8 Weeks Part-Time  
> **Core Anti-Walking-Simulator Rule:** The player is *never* passively walking and reading notes. Every minute combines **active resource pressure**, **hands-on tactile tasks**, **deduction under time/sound pressure**, and **stealth/chase survival with real jumpscares**.

---

## 1. Core Gameplay Loop (*Why Players Stay Hooked & Scared*)

The game alternates tightly between **High-Tension Tower Defense/Investigation** and **Heart-Pounding Forest Stealth Runs**:

```mermaid
flowchart TD
    M["1. Check Shift Clipboard Mission + Desk Rulebook"] --> E{"2. Power / Radio Event Triggers"}
    E -->|"Agency Knock at Door"| V["Check Dispatch Fax -> Peephole + UV Light -> 2 Questions"]
    V -->|"Trust & Let In"| V1["Tech Repairs Fast / Adds Helper — OR Mimic Breaches Tower!"]
    V -->|"Turn Away / Fault Outside"| F["Descend Into Dark Forest With Flashlight"]
    F --> S["Stealth Past Stalker (Red Light / Crouch) -> Fix Breaker / Grab Claire Tape"]
    S -->|"Spotted or Late"| C["Sprint Back Up Stairs & Bolt Door Inches Before Grab!"]
    S -->|"Back Safe"| R["Play Claire Tape + Unlock Shelter Digits + Next Shift Hour"]
    R --> M
```

---

## 2. Active Survival Mechanics (*No Passive Walking!*)

### **1. Dual-Mode Flashlight & Desk Charger**
- **White Beam (High Visibility):** Long range, temporarily stuns/slows shadows at doorways—**but drains battery fast AND alerts the Stalker from far away in the woods!**
- **Red / UV Mode (Stealth & Clues):** Low battery drain, doesn't attract the Stalker at medium range, and **reveals hidden UV clues** (Claire's secret UV ink messages on walls, black veins/fake badge ink on door visitors!).
- **Recharge Pressure:** Battery recharges ONLY at the Watchtower desk dock—which makes a loud mechanical hum for 10 seconds while charging!

### **2. Watchtower Power & Breaker Load**
- Tower has a **3-Slot Power Panel** (`Floodlights`, `Heater/Lights`, `Radio/Radar`).
- Turning everything ON at once risks tripping the outside Main Breaker (forcing a dangerous forest run!). Turning lights OFF saves power—but plunges the room into pitch darkness where window shadows creep closer.

### **3. Tactile Physical Mini-Interactions *(Hands-On Feel)***
- **Manual Radio Dial:** Drag a touch dial across static to lock onto emergency stations while risking `104.7 MHz` (stay >10s -> Rule #3 penalty!).
- **Breaker Switch & Fuse Slotting:** Physically tap burnt fuses out and flip 3 heavy breaker switches in the Generator Shed while listening for footsteps outside!
- **CRT Terminal Override (1–100 Code in 7 Tries):** To unlock the Agency's high-security Extraction/Shift Lock on the green CRT monitor, the terminal generates a random code from `1–100`, giving you **only 7 attempts** with `TOO HIGH` / `TOO LOW` feedback! Panic and waste all 7 tries -> **Breach Siren blares**, luring the Stalker up the stairs while the system locks for 20s before resetting a fresh code (100% mathematically solvable via binary search under horror pressure!).
- **Iron Locker Breath-Hold:** When the Stalker enters the Watchtower or passes close, hide inside the metal supply locker and **hold/tap a steady heartbeat rhythm** to stay silent while eyes peer through the locker slits!

### **4. Agency Visitor Door Inspection *(Paranoia Loop)***
When someone knocks loudly at the lower/upper steel door:
1. Check **Dispatch Fax** on your desk (Did Nocturne Staffing actually send a technician at this time? Does the Badge ID match?).
2. Look through the **Peephole** + toggle **UV Light** (Check for unblinking black eyes, missing reflections, crooked neck posture, or UV veins!).
3. Ask **2 Quick Questions** -> **Let In** or **Lock Out**.

---

## 3. Jumpscare Design (*6 Earned, Heart-Stopping Scares — Zero Cheap Spam*)

Good horror jumpscares rely on **silence -> weird detail -> audio/visual shock**, never random PNG spam:

1. **The Lightning Window Figure *(Hour 1)*:** Calm moment checking the radar -> thunderclap lights up the wide glass behind the desk -> a tall silhouette stands inches outside staring in -> gone on the next flash!
2. **The Shutter Lunge *(Visitor Fail)*:** Staring too long through the peephole at an imposter—or noticing their smile stretch too wide too late—triggers pale hands slamming violently against the glass slot!
3. **The `104.7` Radio Static Burst *(Rule Break)*:** Lingering over 10 seconds on fake Claire's crying voice causes the radio speaker to screech, spark violently, and trigger a shadowy lunging hallucination!
4. **The Locker Vent Peek *(Stealth Failure)*:** During the Cold-Blue Light event, if you hold Flashlight ON inside the locker or fail the breath-hold mini-game, footsteps stop outside, a gaunt face slides past the metal slits, and **the locker doors rip open!**
5. **The Stairwell Chase Grab *(Outdoor Run Fail)*:** Sprinting back up the wooden stairs while the Stalker roars behind you—arriving 1 second late to pull the iron door bolt triggers a terrifying turn-around grab!
6. **Ending 3 Slow-Dread Scare *(Secret Finale)*:** After warm bright sunrise music tricks players into relaxing, Ethan checks his hand (black spreading mark) -> looks into the truck mirror -> **snap zoom + screeching sting as eyes turn pitch black!**

---

## 4. Hour-by-Hour Mission Breakdown (`12:00 AM – 6:00 AM`)

### **Hour 1 (`12:00 AM – 1:00 AM`) — *Check-In & First Knock* *(Free Trial Part 1)***
- **Missions:**
  1. Read **Rulebook Page 1** & inspect Watchtower systems (Desk, Radar, Breaker, Radio).
  2. Log 3 Radar Beacons; swap 1 burnt fuse in the desk panel.
  3. Find **Claire’s Note #1** taped under the drawer (*"Check everything under UV light. Don't open after 1 without fax proof."*).
  4. **12:45 AM Visitor — Tech #1 (Marcus Reed, Badge #409):** Fax confirms his dispatch for the West Floodlight! Verify him cleanly -> **Let In** (he fixes floodlight + leaves spare battery!) OR **Lock Out** (floodlight stays dead, making Hour 2 outside harder!).
- **Hour Cliffhanger:** Lightning Window Scare + Radio snaps itself to `104.7` playing Claire's sobbing voice!

### **Hour 2 (`1:00 AM – 2:00 AM`) — *Blackout & First Forest Run* *(End of Free Trial!)***
- **Missions:**
  1. Main Breaker trips -> tower drops to red emergency glow.
  2. Descend Watchtower stairs into dense night fog -> navigate to **Generator Shed** using **Red Torch**.
  3. Flip the 3 Generator Breakers cleanly while **Stalker Patrols** nearby trees (crouch behind rocks/logs when heavy breathing starts!).
  4. Grab **Claire’s Cassette Tape #1** off the workbench -> **sprint back up the Watchtower stairs & slam the door bolt** as the Stalker charges!
- **Demo Paywall Point:** Safe inside, you play Tape #1—hearing *real* Claire reveal she hid inside the **Storm Shelter**! Right here, Free Trial ends smoothly with *"Unlock Full Shift (2 AM – 6 AM)"*!

### **Hour 3 (`2:00 AM – 3:00 AM`) — *The First Imposter***
- **Missions:**
  1. Listen to Tape #1 -> learn Shelter Digit #1 (`7`) and learn the **Signal Relay** needs rebooting.
  2. **2:30 AM Visitor — "Radio Technician":** Knocks urgently claiming Agency sent him. **Check Fax -> NO dispatch scheduled!** Use UV through peephole -> spot UV black veins/crooked stare!
     - *Lock Out:* It violently circles the tower knocking on every window for 20s; you climb the **back service ladder** to fix the Signal Relay yourself.
     - *Let In (Mistake):* Mimic enters! Intense hide-in-locker survival sequence until it leaves through the lower door.
  3. Restore Relay -> receive coded ping from the **Storm Shelter**!

### **Hour 4 (`3:00 AM – 4:00 AM`) — *The Blue Light & Bleeding Stranger***
- **Missions:**
  1. **3:15 AM Dual Crisis:** Bleeding former Agency worker **Sam** collapses at the lower gate matching Claire's missing-shift list—AT THE SAME MOMENT fake Claire cries on `104.7` claiming *"He's lying, don't open!"*
     - *Choice:* Rescue Sam (adds an ally in the tower who reveals a vital shortcut/clue!) OR lock him out in panic (he dies outside; no shortcut!).
  2. **3:40 AM Cold-Blue Bulb Event:** Ceiling light turns icy blue -> obey Rule #4: kill all lights & survive **Iron Locker Breath-Hold** while Stalker stalks *inside* your room!
  3. Slip out to **Signal Cabin** to retrieve **Shelter Digit #2** + encounter the **Optional Cursed Black Charm / Scratch Trap** *(Secret Ending 3 trigger!)*.

### **Hour 5 (`4:00 AM – 5:00 AM`) — *Final Clues & The 7-Try Terminal Override***
- **Missions:**
  1. Retrieve **Cassette Tape #2** & **Shelter Digit #3** from the far **Ranger Post / Cabin** while the Stalker hunts at high alert speed.
  2. Return to Watchtower & trigger **Agency Final Shift Sign-Off** on the CRT Terminal—entering **Lockdown Override Mode**: crack the computer's random **1–100 access code within 7 attempts** (`TOO HIGH` / `TOO LOW` hints) while banging echoes on the glass outside! *(Fail 7 tries -> Breach Alarm triggers a Stalker rush & 20s cooldown before generating a new code!)*
  3. Terminal unlocks Dawn Extraction Gate -> Rulebook Printer spits Final Page: *"Dawn Gate opens 5:30 AM. Reach extraction road."*

### **Hour 6 (`5:00 AM – 6:00 AM`) — *The Dawn Sprint & 3 Endings***
- **Missions:**
  1. Sprint down into the mist with UV/Flashlight while **two voices call simultaneously**: fake Claire on the dark cliff trail vs. weak metal tapping inside the **Storm Shelter Hatch**.
  2. Punch in the 3-digit lock -> open hatch -> pull injured real Claire out -> **sprint together to the Dawn Extraction Gate**!
- **Triggers:** **Ending 1 (Trapped)**, **Ending 2 (True Escape)**, or **Ending 3 (Secret Curse Transfer — Black Hand Mark & Pitch-Black Eyes)**.

---

## 5. Complete Solo-Dev Asset Checklist (*Mobile 60 FPS Ready*)

### **A. 3D Environment Models *(1 Tower + 1 Compact Forest Loop)***
- [ ] **Watchtower Interior/Exterior:** Elevated wooden lookout cabin, stairs, railings, wrap-around glass windows, heavy steel entry door with peephole/bolt, back service ladder.
- [ ] **Watchtower Props:** Wooden desk, swivel chair, CRT Security Terminal monitor, tall metal supply locker (animated door), wall breaker box + fuses, printer/fax machine, clipboard stand, small cot/shelf.
- [ ] **Forest Loop (Low-Poly / Modular):** 3–4 stylized dark pine/dead tree variations, mossy boulders, dirt trail + wooden signpost, Generator Shed (1 small room), Signal Cabin (1 small shack), Metal Relay Pole, Concrete Underground Storm Shelter Hatch + padlock, Pickup Truck (for Dawn ending!).

### **B. Interactive Hero Props**
- [ ] Heavy Flashlight (with Red/White lens tint swap)
- [ ] Analog Two-Way Radio (rotating dial mesh) + Cassette Player + 2 Cassette Tapes
- [ ] Rulebook & Loose Paper Notes + Polaroid/Photo Clue + **Secret Cursed Charm**

### **C. Characters & Animations *(Humanoid Rig + Mixamo Free)***
- [ ] **1 Stalker / Mimic Mesh:** Tall, thin shadowy humanoid (hooded or pale gaunt silhouette) + Mixamo `Idle`, `Creepy Walk`, `Sprint`, `Look Around`, `Grab/Attack`.
- [ ] **2–3 Visitor Humanoids (Shared Base Rig + Clothing/Color Swap):** Tech Marcus (jacket/hardhat), Worker Sam (bandaged/vest), Claire (torn jacket for Dawn rescue) + Mixamo `Stand`, `Knock`, `Injured Sit`, `Walk`.
- [ ] **Player Hand/Arm Rig (Simple):** Flashlight-holding hand + second hand for door/charm/Ending 3 black-vein reveal!

### **D. VFX & Lighting *(Zero Expensive Shaders!)***
- [ ] Simple translucent cone mesh for Flashlight Beam (fake volumetric—zero GPU lag!).
- [ ] URP Linear Distance Fog (hides far forest edges cleanly at 60 FPS!).
- [ ] Tiny particle bursts: Breaker Electric Sparks, Dust Motes, Radio Static Screen Glitch overlay.

### **E. Audio *(Critical — 50% of Horror Feel!)***
- [ ] **Ambient Loop:** Mountain wind, wooden tower creaks, distant crickets/silence drop before scares.
- [ ] **Interactions:** Flashlight click, heavy iron bolt slide, locker door creak, fax print buzz, cassette snap/whir, radio tuning static hiss.
- [ ] **Horror Cues:** Heartbeat loop (speed scales with proximity), Stalker heavy footsteps + distorted wet breathing, **4–5 sharp Jumpscare Audio Stings**.
- [ ] **Voice Lines (ElevenLabs — Short & Punchy!):** Claire (`12–15` emotional/panic lines across tapes & ending), Marcus & Sam (`6–8` short door lines), Mimic distorted echoes!

### **F. UI Elements**
- [ ] Mobile Touch Controls (Floating left joystick, right look zone, semi-transparent Sprint, Crouch, Torch Toggle, UV Mode, Interact icons)
- [ ] Center Crosshair Dot + Interact Prompt (`[TAP] Read Note`)
- [ ] Rulebook / Note Reader Panel + Mission Clipboard Overlay + CRT Terminal Keypad UI (`1–100`, 7 Attempts) + Peephole Vignette + Breath-Hold Rhythm Bar
- [ ] Main Menu, Pause/Settings (Low/High 60 FPS toggle, Touch Sensitivity), Ending Cards!

---

## 6. Legal Sources for Free/Cheap Solo Assets
- **3D Models:** **Unity Asset Store (Free Horror/Forest/Cabin starter kits)**, **Sketchfab (CC-BY / CC0)**, **Poly Pizza (CC0)**, **Quaternius**, plus simple prop tweaks in **Blender 4.5**.
- **Animations:** **Adobe Mixamo** (100% free commercial use on Humanoid rigs!).
- **SFX & Ambience:** **Freesound.org (CC0 filter)**, **Sonniss GDC Free Audio Bundles**.
- **Voice Acting:** **ElevenLabs** (short crisp lines—generates realistic terrified/emotional voices fast!).
