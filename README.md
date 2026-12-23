# 🏥🐾 PawCare Clinic 3D

A cozy, animal-themed **3D nurse caregiver game** built as a **single self-contained HTML file** with a custom pure-JavaScript **WebGL 1.0** engine—zero external libraries, zero downloads, and **no sign-in required** to play.

## ▶️ Play Online (Public — No Sign-In Required)

| Mode | Live Link | Scan QR to Play |
|---|---|---|
| **Main Game** | [https://p86147231.github.io/Clinic-Game-3D/](https://p86147231.github.io/Clinic-Game-3D/) | <img src="assets/qr_main_game.png" width="180" alt="QR Code for PawCare Clinic 3D Main Game" /> |
| **Presenter Demo Mode** *(1-click Doctor, Visitor, Emergency, Soup Tray, Levels & Auto-Tour)* | [https://p86147231.github.io/Clinic-Game-3D/demo.html](https://p86147231.github.io/Clinic-Game-3D/demo.html) | <img src="assets/qr_demo_game.png" width="180" alt="QR Code for PawCare Clinic 3D Presenter Demo" /> |

## 🎬 Gameplay Preview

![PawCare Clinic 3D Live Gameplay Preview](assets/pawcare_demo_preview.gif)

- Download full HD clip: [`assets/pawcare_demo_video.mp4`](assets/pawcare_demo_video.mp4)
- Download Canva-friendly 2-slide deck: [`assets/PawCare_Clinic_3D_2_Slides_Canva.pptx`](assets/PawCare_Clinic_3D_2_Slides_Canva.pptx)

## ✨ Features
- **Custom Pure-JS WebGL 3D Ward:** Sunlit pastel clinic with drifting clouds (or moon & stars on Night Watch), vital monitors with live animated pulses, 4-prong caster IV stands, privacy dividers, Nurse Desk, Pantry, Med Cart, Linen Cabinet, Hand-Wash Sink, Mop Caddy, pedal trash bin, sharps bin, woven laundry basket, pennant bunting, framed paw art, and bed slippers.
- **5 Playable Nurses:** Mochi (Bunny · Mint), Hina (Shiba · Sky), Koko (Cat · Coral), Pip (Red Panda · Berry), and Toby (Otter · Honey).
- **12 Animal Patients & Visible 3D Repositioning:** Turn patients between **Back, Left, Right, and Sitting Up** with tilting backrests, rolled posture, support wedge pillows, and tucked pastel blankets.
- **Daily Care & Clinical Chores:** Water, honey soup, oral medication dose matching, warm towel baths, fresh bed linens, vitals checks, allergy tissue care, chilly warm-ups, mobility rehab stretches, spill mopping, laundry folding, med cart restocking, chart documentation, and hand-wash Clean Streak bonuses.
- **Doctors, Visitors & Emergencies:**
  - Alternating check-up rounds from **Dr. Hoot** (Owl) and **Dr. Whiskers** (Cat Specialist)
  - 6 visiting animal friends bearing flowers, balloons, and fruit baskets
  - Emergencies: Fever Spike, IV Line Alert, Coughing Fit, Fall Risk, and Breathing/Vitals Alert
- **4 Selectable Levels:**
  1. **Morning Calm** (`08:00`, gentle pace)
  2. **Visiting Rush** (`13:00`, busier afternoon & visitors)
  3. **Night Watch** (`20:00`, indigo night sky, quiet sleepers & hall-lamp flicker chore)
  4. **Paw Care Rush** (`09:00`, expert pace, up to 2 simultaneous emergencies)
- **6 Interactive Mini-Games** *(plus optional Auto-Assist toggle)*: Repositioning Roll, Pill Tray Match, Pulse Catch Rhythm, Bubble Scrub, Cozy Sip, and IV Drop Balance.
- **Smart Navigation & Physics:** Grid **A\* pathfinding** with line smoothing around all furniture, sliding `WASD` collision bounds, sidestep avoidance steering, and a 3-pass character-to-character separation solver so nobody clips through tables or each other.
- **Synthesized Web Audio SFX:** Gentle chimes, pops, bells, heartbeats, and species chirps (with mute toggle).

## 🚀 3-Version Evolution

![PawCare Clinic 3D 3-Version Evolution](assets/pawcare_evolution_3_versions.png)

- **v1 · Core 3D Game:** Single-file WebGL 3D ward, patient repositioning, ADLs, emergencies, doctor rounds, visitors, 6 mini-games & Web Audio.
- **v2 · Fixes, Levels & A\* Pathing:** Fixed mesh winding, tucked patients fully inside bedsheets, added A\* furniture pathfinding, unified click/tap/Space mini-game input (`bindTap()`), 4 levels, 12 patients, 5 nurses, 2 doctors & 6 visitors.
- **v3 · Separation & 3D Redesign:** Added sidestep steering and 3-pass actor separation so characters never walk through each other; redesigned nurse/doctor outfits, bins, ceramic soup bowls & trays, water glasses, and clinic decor.

![Before vs After Comparison](assets/pawcare_before_after.png)

## 🎮 Controls
- **Click / Tap** any bed, station, doctor, visitor, spill, task card, or floor tile to walk and act
- **WASD / Arrow keys** to walk · **E** to interact nearby · **P** to pause
- **Right-drag or Q / R** to orbit the 3D camera · **Scroll** to zoom
- **Mini-Games:** Click/tap anywhere inside the card, click the button, or press **Space / Enter**

## 📂 Repository Contents
- `index.html` — Full standalone PawCare Clinic 3D game
- `demo.html` — Presenter Demo Mode with 1-click live triggers & Auto-Tour
- `assets/qr_main_game.png` — Scannable QR code for the main game
- `assets/qr_demo_game.png` — Scannable QR code for presenter demo mode
- `assets/qr_both_games_canva.png` — Both QR codes side-by-side for Canva slides
- `assets/pawcare_demo_video.mp4` & `assets/pawcare_demo_preview.gif` — Live gameplay demos
- `assets/pawcare_evolution_3_versions.png` & `assets/pawcare_before_after.png` — Visual evolution comparisons
- `assets/PawCare_Clinic_3D_2_Slides_Canva.pptx` — Canva-ready 2-slide presentation deck

## 💻 Running Locally
Open `index.html` (or `demo.html`) directly in any modern browser with WebGL enabled (Chrome, Edge, Firefox, Safari). No build step or server required.
