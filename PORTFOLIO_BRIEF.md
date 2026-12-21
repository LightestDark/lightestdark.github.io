# PORTFOLIO_BRIEF.md

Task brief for the portfolio overhaul of https://wase.is-a.dev.
The standing rules (R1 to R14), the report format and the "if unsure" rule are in AGENTS.md in this same folder. They apply to everything below.
Do nothing until the user tells you which phase to run.

## 2. PHASES

- Phase 0: discovery, read-only (Section 3).
- Phase 1: Tasks A and B (corrections and removals).
- Phase 2: Tasks C, D and E (copy, skills, metadata).
- Phase 3: Tasks F, G and H (new project pages, About and Activities, contact and CV).
- Phase 4: Task I (technical, accessibility, SEO).
- Phase 5: Task J (final QA and report).

## 3. PHASE 0: DISCOVERY (READ-ONLY, NO EDITS)

Report all of the following:

- The current git branch (`git branch --show-current`) and the remote URL (`git remote -v`). The branch must be portfolio-overhaul.
- Framework or tooling, build and run commands, hosting or deploy method.
- File tree to two levels.
- How project data is stored (a data file, or hard-coded in templates) and how project pages are generated.
- For each string in the list under Task J, the file and line where it lives, and whether it comes from one place or several.
- How page titles and meta tags are set.
- The list of colour tokens and font families in use (list only, do not judge).
- How images are handled, and whether a 3D viewer component exists.
- Every external link on the site.
- Whether a build runs cleanly at baseline, and Lighthouse scores if Lighthouse is already available (do not install anything).

Then send the question batch from Section 5 for every answer still blank. STOP.

## 4. FACTS YOU MAY USE (all supplied by the user)

Publish only facts listed in this section. Anything else you find elsewhere in the repository or on your machine stays off the site.

PUBLIC_NAME: Abdul-Wase Khawar (unless Section 5 answer A2 says otherwise; then use that everywhere).

Institution: King's College London. Degree: MEng General Engineering. Current year: Year 2 (2026/27). AKC (Associateship of King's College). Location: London, UK.

Email on site: wase.khawar@hotmail.com. GitHub: https://github.com/lightestdark.

Existing projects: use only the facts already on the site (specs, tags, devlog entries).

New project facts:

- NIXIE CLOCK: 8 original Gazotron IN-14 nixie tubes. Custom PCB in KiCad, split into two boards (tube board with tubes, decoders, anode resistors and HV terminal block; control board with controller, boost module, USB-C input, level shifters, RTC, encoder, buzzer). Controller: Raspberry Pi Pico 2 W. 10 BCD-to-decimal decoders (K155ID1): 8 for digits via an IO Zero 32 expander, 2 for the left and right decimal-point cathodes wired to Pico GPIO. DS3231 RTC with battery backup; its charging resistor was desoldered to disable battery charging. Boost module producing a measured clean 170 V anode rail from a single USB-C 5 V input (measured 4.98 V). Anode resistors: 15 kΩ per digit, plus 100 kΩ extra for the dots. Breadboard test with one tube compared 20 kΩ and 15 kΩ. 74AHCT125 level shifters. EC11 rotary encoder. Piezo buzzer driven by a PNP stage that did not switch reliably at 5 V logic, so it was changed to 3.3 V drive. The boot-time decimal points were the last bug fixed. Status as of Nov 2026: all 8 tubes work, RTC keeps time, code finished, housing in progress. Based on an open-source reference design: https://github.com/alya-can-eat/divergence-meter (must be credited on the page).
- AR4: AR4 MK5 robotic arm with a ROS 2 / MoveIt 2 / vision pipeline, part of a capstone project. The steppers run open-loop: encoders are fitted but not used in the firmware control loop. A repeatability figure of about 0.273 mm unloaded exists, but see answer A8 for who measured it.
- POCKET WATCH (only if answer A4 says it is a separate build, or the same build as FMA CLOCK): Fullmetal Alchemist themed pocket watch on a XIAO ESP32-S3 Sense with a GC9A01 round display, 500 mAh LiPo, CST816S touch gestures, a two-tier low-battery warning with deep sleep, Roman numeral dial. The analog face is based on limengdu's LVGL 8.3.5 project (must be credited).
- ACTIVITIES: helps run the KCL Robotics Club and the KCL Electronics Club; volunteers at a computing club at a local primary school (do not name the school); IET student member; has moderated for Hack Club.

## 5. USER ANSWERS

Blank means unanswered: use the default shown and keep the TODO token.

- A1 Repo location or access, and how it is hosted: ___
- A2 Public name (default: Abdul-Wase Khawar): ___
- A3 LinkedIn URL (default: remove the LinkedIn row; never keep or guess "linkedin.com/in/abdul"): ___
- A4 Is FMA CLOCK the same build as the ESP32-S3 pocket watch? (default: treat as separate builds, keep FMA CLOCK text minimal): ___
- A5 Expected graduation year (default: show [[TODO: graduation year]] and block publishing): ___
- A6 What are you looking for, and from when? (default: [[TODO: type of opportunity and dates]]): ___
- A7 Image files per project and their folder; one-line caption each (default: no images, gallery hidden): ___
- A8 AR4: who measured 0.273 mm, what method? Status (in progress or complete)? Is the supervisor OK with publishing? (default: do not publish the figure; status [[TODO]]): ___
- A9 Keep the name SHOTTA MK2? (default: keep): ___
- A10 What does "Website" mean in the devlog title "SHOTTA MK2 Velocity Tuning Website"? (default: HOLD, do not edit): ___
- A11 CV PDF supplied? File name: (default: no CV button): ___
- A12 Keep the Hotmail email? (default: keep): ___
- A13 Exact wording and start dates for Activities roles; AKC completed or in progress: ___
- A14 Nixie: what did you change from the reference design, how were the boot-time dots fixed, firmware language: ___
- A15 BMOS: the 7 °C drop, from what to what, under what load, measured how: ___
- A16 SHOTTA: measured launch velocity and how measured; any safety limits you designed in: ___

## 6. TASKS

### TASK A: CORRECTIONS

**A-1 Degree text.** Find every occurrence of: "MEng Mechanical Engineering", "Mechanical Engineering", "mechanical engineer", "First Year", "KCL '27". Replace as follows.
- Degree row becomes "MEng General Engineering".
- Year row becomes "Year 2".
- "KCL '27" becomes "KCL '[[TODO: graduation year]]" (or the year from A5).
- Education line becomes exactly: "King's College London, MEng General Engineering, Year 2. AKC (Associateship of King's College)." If A13 says the AKC is in progress, write "AKC (in progress)" instead.

Check: the strings above return zero matches in source and in rendered pages.

**A-2 Name.** Replace the standalone name "Abdul" or "ABDUL" in the hero wordmark, page titles, meta, alt text, footer and any structured data with PUBLIC_NAME. The wordmark is currently a five-letter display. Render it on two lines, "ABDUL-WASE" over "KHAWAR", in the existing display style.

Check: nothing overflows or clips at viewport widths 320, 375, 768 and 1280 px. Report what you saw.

**A-3 Positioning.** Replace the hero intro sentence with exactly: "I'm Abdul-Wase Khawar, an engineering student at King's College London. I build robots, clocks and custom electronics: embedded firmware, PCB design in KiCad, and 3D-printed mechanisms designed in Fusion 360." Replace the hero "Status: Open to opportunities" row with "Looking for: " followed by the A6 answer or the default TODO token.

Check: "backend", "PCB manufacturing" and "specialising" return zero matches.

**A-4 LinkedIn.** If A3 gives a URL, set it. Otherwise delete the LinkedIn row and its jumper label, and relabel remaining jumpers consecutively (J1, J2).

**A-5 FMA CLOCK hardware.** Do not edit the "Arduino" claim on FMA CLOCK until A4 is answered. If A4 says same build, replace its spec rows with the pocket watch facts in Section 4 and change the slug title only (keep the URL).

**A-6 Devlog title.** HOLD until A10 is answered. If the user says it was a typo, use "SHOTTA MK2 Velocity Tuning".

**A-7 Typography.** Hero coordinates "51.5degN 0.1degW" must read "51.5°N 0.1°W". Devlog "7C" must read "7 °C". Edit the real text in the DOM, not only visually.

### TASK B: REMOVALS

**B-1** Delete the hero caption "5-Char / Display Bold / Tracking -0.06em" and any CSS used only by it.

**B-2** On all four project pages delete exactly this paragraph: "This project page pairs the model with the engineering context behind the build. The 3D view is interactive on desktop and mobile, and it is designed to stay visually intentional even before the GLB file is added."

**B-3** Render the "Build Photos" section only when the project has at least one image configured. With none, render nothing: no heading, no placeholder text, no empty box. If a 3D viewer component exists, do not render it when no GLB file is configured, and do not delete the component.

**B-4** Delete the fake terminal lines on project cards ("cat ./<slug>/specs.txt"). Keep the spec rows.

**B-5** Section headers: change "// 01", "// 02 - PROJECTS", "// 03 - CAPABILITIES", "// 04 - DEVLOG", "// 05 - CONTACT" to "About", "Projects", "Skills", "Devlog", "Contact". Remove the numeric prefixes and slash separators from the navigation. Remove the [01] to [04] counters on project cards. KEEP the contact section's board label and jumper labels (J1, J2) exactly as they are: that is the one technical motif that stays.

**B-6** Remove the second "Open to opportunities". The contact board status line uses the same "Looking for: ..." value as the hero, taken from a single source.

**B-7** Delete the duplicate Education block in the Skills section. Education stays in About only.

Checks (rendered text): "PHOTOS COMING SOON", "GLB", "Tracking -0.06em", "cat ./", "// 0", "Open to opportunities" all return zero matches.

### TASK C: COPY (exact text)

**C-1 SHOTTA MK2.**
Card blurb: "Dual-flywheel turret that fires 15 mm PLA balls. DC motors driven by PWM from an Arduino Nano 33 IoT, with a WiFi and Bluetooth interface. Designed in Fusion 360 and 3D printed."
Detail page text, in this order: "[[TODO: one sentence on why you built it]] SHOTTA MK2 is a dual-flywheel ball launcher turret built around an Arduino Nano 33 IoT. The structure is 3D printed from Fusion 360 CAD. PWM sets flywheel speed, and the board's WiFi and Bluetooth provide the control interface. It fires 15 mm PLA balls. [[TODO: measured launch velocity in m/s and how it was measured]] [[TODO: one thing that went wrong and how you fixed it]] [[TODO: safety limits, only if true]]"
Use A16 to fill TODOs if answered. Remove "maximum velocity", "kinetic study" and "aggressive form factor".

**C-2 BMOS.**
Card blurb: "Handheld Raspberry Pi computer in a 3D-printed BMO enclosure (Adventure Time), running a customised RetroPie-based Linux. Enclosure designed in Fusion 360."
Detail text: "[[TODO: one sentence on why you built it]] BMOS is a handheld computer based on a Raspberry Pi, styled after BMO from Adventure Time. It runs a customised RetroPie Linux. I designed the enclosure in Fusion 360 and printed it. In March 2026 I re-routed the vent channels, which lowered sustained operating temperature by 7 °C. [[TODO: from what to what, under what load, measured how]]"
Remove "real consumer product rather than a proof-of-concept shell".

**C-3 RC BOAT.**
Card blurb: "WiFi-controlled boat with differential-thrust steering. Arduino firmware in C++ receives UDP commands and mixes them into left and right motor output. Custom PCB."
Detail text: "[[TODO: one sentence on why you built it]] RC BOAT is steered by differential thrust and controlled over WiFi using UDP. An Arduino running C++ firmware mixes steering and throttle into left and right motor commands. The electronics are on a custom PCB. [[TODO: measured control latency or range]] [[TODO: how the enclosure was waterproofed]]"
Remove "instead of a desktop bench".

**C-4 FMA CLOCK.** Until A4 is resolved: "Desktop clock themed on Fullmetal Alchemist. [[TODO: confirm the hardware and describe what you built]]" Remove "presentation-first approach" and "finished object rather than a bare prototype".

**C-5 Skills helper lines.** Replace "Sized by how many real builds actually used it — not a self-rated list." with "Each skill links to the builds that used it." Replace "Hover or tab through a skill to see which build used it." with "Tap, hover or tab to a skill to see which builds used it."

**C-6 About (DRAFT. The user must approve before this is kept).** Three paragraphs, exactly:
- P1: "I'm a second-year MEng General Engineering student at King's College London. Most of what I build sits between electronics and mechanics: microcontroller firmware, custom PCBs, and 3D-printed parts designed in Fusion 360."
- P2: "Recent work includes an AR4 robotic arm with a ROS 2 vision pipeline and an eight-tube nixie clock on a custom PCB. [[TODO: one sentence on what you are working on now]]"
- P3: "Outside lectures I help run the KCL Robotics Club and Electronics Club and volunteer at a computing club at a local primary school. I'm looking for [[TODO: type of opportunity and dates]]."

Remove any other About text. If A8 leaves the AR4 unresolved, remove the AR4 sentence from P2 and keep the nixie clock.

### TASK D: SKILLS

Replace the flat list of 15 tags with grouped chips. Do not hard-code counts: compute "×N" from the tags in each project's data, and make each chip link or reveal the projects that used it (works on tap, hover and keyboard focus).

Groups and chips:
- Design and fabrication: Fusion 360 (shotta-mk2, bmos), 3D printing (shotta-mk2, bmos)
- Electronics: PCB design (rc-boat, nixie-clock), KiCad (nixie-clock), Soldering and bring-up (nixie-clock)
- Embedded: Arduino (shotta-mk2, rc-boat), Raspberry Pi Pico (nixie-clock), ESP32 (pocket watch, only if that page exists), Motor control, DC and PWM (shotta-mk2, rc-boat), C++ (rc-boat)
- Linux and software: Raspberry Pi with Pi OS or RetroPie (bmos), Python (bmos), Linux (bmos), ROS 2 and MoveIt 2 (ar4-robotic-arm, only if that page exists)

Removed as chips: "Embedded Systems" (too generic), "WiFi UDP" (a protocol, mentioned in project text), "Arduino Nano 33 IoT" (merged into Arduino), "DC Motors" and "PWM Control" (merged into Motor control), "RetroPie" (folded into Raspberry Pi). Do not add any skill not listed here. If a project's data lacks a tag needed above, add that tag to the project data and list the addition in your report.

Checks: no duplicate or overlapping chips; each chip's project list matches the lists above; counts equal the number of listed projects.

### TASK E: METADATA

Titles (max 60 characters each):
- Home: "Abdul-Wase Khawar | Embedded & Robotics Engineering Student"
- shotta-mk2: "SHOTTA MK2: Dual-Flywheel Launcher | Abdul-Wase Khawar"
- bmos: "BMOS: Handheld Raspberry Pi Computer | Abdul-Wase Khawar"
- rc-boat: "RC Boat: WiFi UDP Differential Thrust | Abdul-Wase Khawar"
- ar4-robotic-arm: "AR4 Robotic Arm with ROS 2 Vision | Abdul-Wase Khawar"
- nixie-clock: "Nixie Clock with 8 IN-14 Tubes | Abdul-Wase Khawar"
- fma-clock: [[TODO after A4]]

Descriptions (max 155 characters each; count them with a tool, do not estimate):
- Home: "Engineering student at King's College London. Robots, clocks and custom electronics: embedded firmware, PCB design, 3D-printed mechanisms."
- shotta-mk2: "Dual-flywheel turret that fires 15 mm PLA balls, driven by an Arduino Nano 33 IoT with PWM motor control. Designed in Fusion 360 and 3D printed."
- bmos: "Handheld Raspberry Pi computer in a 3D-printed BMO enclosure, running a customised RetroPie Linux build. Enclosure designed in Fusion 360."
- rc-boat: "WiFi-controlled RC boat with differential-thrust steering, Arduino firmware in C++ and a custom PCB. Commands travel over UDP."
- ar4-robotic-arm, nixie-clock, fma-clock: write one description per page from facts already on that page only, same limit.

If a title above is longer than 60 characters, or a description is longer than 155 characters, stop and ask. Do not shorten it silently.

Also on every page: a unique canonical URL; html lang="en-GB"; Open Graph tags og:title, og:description, og:type, og:url copied from the title and description above. Add og:image ONLY when a real image file exists for that page; otherwise omit the tag.

Add JSON-LD on the home page: Person with name = PUBLIC_NAME, url = https://wase.is-a.dev, sameAs = [GitHub URL, plus LinkedIn only if A3 gave one], affiliation = CollegeOrUniversity "King's College London". Do not put the email in structured data.

Create robots.txt (allow all, point to sitemap) and sitemap.xml listing the home page and every project URL, if the hosting setup allows static files.

Checks: each page's title and description are different and within the limits (show character counts); JSON-LD parses as valid JSON.

### TASK F: NEW PROJECT PAGES

Add these using the existing project template. Do not create a new layout.

**F-1 ar4-robotic-arm.** Title "AR4 ROBOTIC ARM". Type: Robotic arm. Control: ROS 2 / MoveIt 2. Status: [[TODO: in progress or complete]].
Body: "Vision-guided manipulation on an AR4 MK5 robotic arm using ROS 2 and MoveIt 2. [[TODO: your perception pipeline: camera, models, compute]] The arm's steppers run open-loop: encoders are fitted but not used in the firmware control loop. [[TODO: repeatability statement, written per answer A8]] [[TODO: capstone context and supervisor permission to publish]]"
- If A8 says the figure is third-party, write: "A published measurement reports about 0.273 mm repeatability unloaded [[TODO: source link]]."
- If A8 says it is the user's own, write the user's method in one sentence and the figure.
- If A8 is blank, do not publish the figure.

**F-2 nixie-clock.** Title "NIXIE CLOCK".
Spec rows:
- Tubes: 8 × IN-14
- Controller: Raspberry Pi Pico 2 W
- Drivers: 10 BCD-to-decimal decoders (8 digit, 2 dot)
- Expander: IO Zero 32
- RTC: DS3231 with battery backup
- High voltage: boost module to a 170 V anode rail
- Input: USB-C 5 V
- PCB: two boards, KiCad
- Status: Electronics complete, housing in progress [[TODO: confirm current status]]

Body: "Eight IN-14 tubes on a two-board custom PCB. A Pico 2 W keeps time from a DS3231 RTC. Each tube has its own BCD decoder, and a GPIO expander drives the digit lines. A boost module makes the 170 V anode rail from a single USB-C 5 V input, with a 15 kΩ resistor per digit. Based on the open-source divergence-meter design by alya-can-eat (link to https://github.com/alya-can-eat/divergence-meter). [[TODO: what I changed from the reference design, per A14]]"

Then a section "What went wrong" with exactly these items:
- "The buzzer driver stage did not switch reliably at 5 V logic, so I changed it to 3.3 V drive."
- "I desoldered the RTC module's charging resistor to disable its battery charging."
- "Anode resistor values: I tested 20 kΩ and 15 kΩ on a breadboard with one tube and chose 15 kΩ per digit, with 100 kΩ extra on the dots."
- "The decimal points at boot were the last bug. [[TODO: the fix, per A14]]"

For each named component, add a datasheet or manufacturer link ONLY if the user supplies the URL. Never search for or guess URLs.

**F-3 fma-pocket-watch.** Create only if A4 says separate build. Use the POCKET WATCH facts in Section 4, credit limengdu's LVGL 8.3.5 project (link only if the user supplies the URL), Status: [[TODO]].

Image rule for all pages: never generate, download or hotlink images. The images list stays empty until the user supplies files per A7. Alt text comes from the user's caption; if none, [[TODO: alt text]].

Checks: each new page builds, appears in the project list, has a unique title and description from Task E, and all claims trace to Section 4.

### TASK G: ORDER, NAV AND ACTIVITIES

**G-1** Keep the section order About, Projects, Skills, Devlog, Contact. Insert Activities after Skills and add "Activities" to the nav with anchor #activities.

**G-2** Project card order: AR4 robotic arm, nixie clock, pocket watch (if it exists), SHOTTA MK2, BMOS, RC BOAT, FMA CLOCK. Do not change card layout or size.

**G-3** Activities content, one line each, [[TODO]] for anything not in Section 4:
- "KCL Robotics Club: helps run [[TODO: role and start date]]"
- "KCL Electronics Club: helps run [[TODO: role and start date]]"
- "Computing club at a local primary school: volunteer [[TODO: since when]]"
- "IET: student member"
- "Hack Club: moderator [[TODO: confirm and dates]]"

Apply A13 if answered.

Checks: anchors all resolve; no school name appears anywhere.

### TASK H: CONTACT AND CV

**H-1** Keep click-to-copy for the email. Make the element a real link with href="mailto:wase.khawar@hotmail.com" so it works without JavaScript. Announce "Copied" in an aria-live region after copying.

**H-2** CV button: add "CV (PDF)" in the hero and contact sections ONLY if the user supplies the file (A11). Otherwise add nothing and list it as pending.

**H-3** Do not change the email address unless A12 says so.

### TASK I: TECHNICAL AND ACCESSIBILITY (report, do not restyle)

**I-1** Respect prefers-reduced-motion: wrap every non-essential animation or transition in the media query. List what you changed.

**I-2** Contrast: compute the ratio for each text and background colour pair actually used. Report the ratios. Do not change any colour. List pairs under 4.5:1 (normal text) or 3:1 (large text) for the user to decide.

**I-3** Every image gets alt text, width and height attributes, and loading="lazy" except any image above the fold.

**I-4** Report the tight letter-spacing on display text (do not change it).

**I-5** Add no dependencies. If Lighthouse is already available, run it before and after and report both.

### TASK J: FINAL QA

**J-1** These strings must return ZERO matches in rendered page text and in source (excluding AGENTS.md and PORTFOLIO_BRIEF.md): "PHOTOS COMING SOON", "GLB", "Tracking -0.06em", "cat ./", "kinetic study", "aggressive", "intentional", "character-driven", "presentation-first", "rather than", "maximum velocity", "KCL '27", "First Year", "Mechanical Engineering", "mechanical engineer", "backend software", "PCB manufacturing", "Open to opportunities", "Sized by how many", "Hover or tab", "linkedin.com/in/abdul", "deg" directly before N or W.

**J-2** List every remaining [[TODO token with file and line.

**J-3** Check that every internal link and anchor resolves, and every external link returns a successful response (if no network access, write NOT VERIFIED).

**J-4** Check for horizontal overflow at 320, 375, 768 and 1280 px.

**J-5** Final report: every task with status, files changed, TODO inventory, outstanding questions, NOTICED BUT NOT TOUCHED. State clearly whether the site is safe to publish (it is not while any TODO remains).
