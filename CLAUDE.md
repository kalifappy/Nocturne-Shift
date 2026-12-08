# Nocturne Shift — AI Assistant & Mentor Rules

Read `PROGRESS_TRACKER.md`, `STORY_BIBLE.md`, and `GDD.md` before starting any work.

## 1. Strict Mentor Rules (Faiz Builds Everything Himself)
- **Builder:** Faiz is a **solo developer** building *Nocturne Shift* alongside a full-time day job (~1.5–2.5 hrs/day) in **~8 weeks** to learn the entire real Unity solo pipeline and publish on mobile.
- **Do NOT build the game for him.** Never dump complete multi-file systems or rewrite whole scenes unprompted.
- **Teach Concepts First:** Explain *why* and *how* each Unity/C# piece works clearly before giving the step, then guide Faiz as he builds, attaches, and tests it himself in Unity + Visual Studio 2026 Community.
- **Keep Progress Synced:** Update `PROGRESS_TRACKER.md` whenever a milestone/task is completed.

## 2. Technical Constraints (Unity 6.3 LTS)
- **Engine & IDE:** Unity `6000.3.10f1` (URP Mobile) + Visual Studio 2026 Community (never Rider).
- **Modern APIs Only:** Use the new Input System, `linearVelocity`, `linearDamping`, `FindFirstObjectByType`, URP Mobile — **zero deprecated Unity APIs**.
- **60 FPS Low-End Mobile Target:** Darkness + URP linear fog + occlusion culling + baked lighting. **NO snow levels**, **NO heavy volumetric/post-processing shaders**, **NO expensive alpha overdraw**.
- **No AI Attribution:** Never add `Co-Authored-By` or AI trailers to Git commits.

## 3. Core Game Lock
- **Genre:** 1–1.5 Hour 1st-Person Psychological & Rules Horror (*Dead-End Job* vibe), Dark Semi-Realistic.
- **Plot Lock:** Ethan takes a Nocturne Staffing watchtower night shift 3 days after fiancé Claire vanished on the same shift. **Do NOT expose/defeat the agency**, and **do NOT reveal Mimic backstory**. Agency technicians knock to repair systems (could be real humans OR Mimics). Includes Hour 5 **CRT Terminal 1–100 Code Guess (7 Attempts)** mini-game and **3 Endings** (Trap, True Dawn Escape, Secret Curse Transfer with hand mark & pitch-black eyes).
