# Nocturne Shift — 8-Week Solo-Dev Tracker & Pipeline Roadmap

> **Builder:** Faiz (Solo Developer — Building Hands-On Alongside Day Job, ~1.5–2.5 hrs/day)  
> **Engine & Tools:** Unity `6000.3.10f1` (URP Mobile), Visual Studio 2026 Community, Blender 4.5  
> **Target:** 1–1.5 Hour 1st-Person Watchtower Psychological Horror | Smooth **60 FPS on low-end Android** | Ship on Google Play in **~8 Weeks**  
> **Docs in This Folder:** [STORY_BIBLE.md](STORY_BIBLE.md) | [STORY_BIBLE_HI.md](STORY_BIBLE_HI.md) | [GDD.md](GDD.md) | [GDD_HI.md](GDD_HI.md) | [CLAUDE.md](CLAUDE.md)

---

## Phase 0: Pre-Production Lock *(Complete!)*
- [x] Pivoted to realistic 2-month shippable genre: **1st-Person Dead-End Job Watchtower Horror ("Nocturne Shift")**
- [x] Story locked: *Ethan & Claire debt + Agency repair visitors + No Mimic backstory + Agency untouched + 3 Endings (Trap, True Escape, Secret Curse Transfer)*
- [x] Anti-walking-simulator active gameplay + **6 Jumpscares** + **Hour 5 CRT 1–100 (7-Try) Override** + Asset Checklist locked in `GDD.md`
- [x] Portable GDD & Tracker folder created at `C:\My Game GDD\Nocturne Shift`

---

## Week 1: Project Setup, 60 FPS Profile & First-Person Controller *(NEXT UP!)*
- [x] Create Unity `6000.3.10f1` URP Mobile project (`Nocturne Shift/` subfolder) + `.gitignore`
- [ ] Push initial clean repo to `https://github.com/kalifappy/Nocturne-Shift.git`
- [ ] Configure URP Low-End 60 FPS Settings (`Render Scale 0.85`, `Application.targetFrameRate = 60`, Optimized Frame Pacing)
- [ ] Build 1st-person player movement, crouch, sprint stamina & mobile touch controls (Left virtual stick, Right touch-look drag, Crouch/Sprint/Torch/Interact buttons)
- [ ] Implement toggleable **Flashlight** (Spot Light + White/Red-UV mode toggle + click SFX)

---

## Week 2: Greybox Watchtower + Interaction System
- [ ] Greybox Watchtower Interior (Desk, Radio, CRT Terminal, Fax Printer, Breaker Box, Door with Peephole, Stairs) + Compact Forest Loop (Generator Shed, Signal Cabin, Storm Hatch)
- [ ] Build clean **Raycast Interaction Interface (`IInteractable`)** + crosshair prompt UI
- [ ] Build **Rulebook & Note Reader UI** (inspect Claire's sticky notes, Agency Rulebook pages)
- [ ] Build **Shift Mission Clipboard UI** (updates dynamically from `12:00 AM` to `6:00 AM`)

---

## Week 3: Radio, CRT Override Terminal & Visitor Inspection
- [ ] Build **Radio Frequency Tuner** (`104.7 MHz` Mimic temptation vs. static channels + 10s timer rule penalty!)
- [ ] Build **CRT Terminal 1–100 Override Mini-Game** (7 attempts max, `TOO HIGH` / `TOO LOW` feedback, alarm Stalker penalty + reset on 0 attempts)
- [ ] Build **Cassette Player / Subtitle System** for Claire's clues (3D/UI audio + subtitles)
- [ ] Build **Door Knock & Agency Visitor System**: Dispatch Fax check -> Peephole camera + UV peek -> 2 inspection dialogue choices -> **Let In / Lock Out** consequences

---

## Week 4: Stalker Horror AI & Forest Stealth Loop
- [ ] Build **1 Stalker Entity** using NavMesh (Patrol woods -> Investigate loud sprint/white flashlight -> Chase -> Return when player bolts Watchtower door or hides in locker!)
- [ ] Add Breaker trip / Signal repair interactables outside in the woods
- [ ] Add Iron Locker **Breath-Hold** stealth survival & jumpscare/capture state + checkpoint restart

---

## Week 5: Real Budget Android 60 FPS Test + Audio Atmosphere
- [ ] Build Android APK and test **real 60 FPS + touch comfort** on a budget Android phone
- [ ] Add 3D Spatial Horror Audio (creaking wood, wind outside, distant Mimic knocks, heartbeat, radio static, footsteps, 6 jumpscare stings)
- [ ] Add **Secret Ending Trigger Mechanic** (cursed object / shelter scratch mark flag!)

---

## Week 6: Dark Semi-Realistic Art & Lighting Pass
- [ ] Source/import cohesive legal horror props (Watchtower wood/desk, flashlight, forest trees, shed, rainless fog)
- [ ] Set up **Moody Lighting + Occlusion Culling** (warm desk lamp vs cold forest moonlight + fog hiding distance cleanly at 60 FPS!)
- [ ] Add Visitor & Stalker silhouettes + Mixamo animations (idle/knock/walk/sprint/grab)

---

## Week 7: Full Shift Flow (12 AM – 6 AM) & 3 Endings
- [ ] Wire full 6-hour progression (`12 AM` through `6 AM`), all Agency Visitors, all Claire clues, and Storm Shelter code puzzle
- [ ] Build all **3 Endings** (Trap Ending + True Dawn Escape + **Secret Curse Transfer Ending** with pitch-black eyes / hand mark!)
- [ ] Add JSON **Save/Continue Shift** system + Main Menu + Graphics/Sensitivity Settings

---

## Week 8: Final Polish, Monetization & Play Store Launch
- [ ] Add Free Trial (`12 AM – 2 AM`) -> One-Time Full Shift Unlock IAP (Google Play Billing)
- [ ] Full start-to-finish playtesting on 2+ Android phones (fix all UI overlaps, brightness, softlocks)
- [ ] Store icons, screenshots, short trailer, Privacy Policy, and **Publish on Google Play!**
