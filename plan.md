# Pest Patrol: Game Development Plan

## 1. Project Overview

- **Game Name:** Pest Patrol
- **Version:** 1.0
- **Genre:** Shooting Gallery
- **Platform:** Desktop Web Browser
- **Theme:** Shoo cartoon mosquitoes out of a Filipino sari-sari store before closing time.
- **Objective:** Earn the highest possible score within 60 seconds by clicking mosquitoes of different sizes.
- **Development Approach:** Incremental development, with a functional and playable game at the end of each development step.

## 2. Game Specifications

| Feature | Specification |
|---|---|
| Environment | Colorful cartoon sari-sari store |
| Camera | Fixed single-screen view |
| Controls | Mouse to aim, left-click to shoot |
| Target | Cartoon mosquitoes |
| Target Movement | Slow, random flight |
| Active Targets | Between 1 and 5 mosquitoes during active gameplay |
| Target Sizes | Large, medium, and small |
| Round Duration | 60 seconds |
| Difficulty | Constant throughout the round |
| Game Mode | High-score challenge |
| Round Start | Start Patrol button |
| Round End | Final score and restart option |
| Missed Shots | No penalty |
| Health and Lives | None |

### Scoring System

| Mosquito Size | Points |
|---|---:|
| Large | 10 |
| Medium | 20 |
| Small | 30 |

Smaller mosquitoes are more difficult to hit and therefore award more points. Each mosquito can only be scored once.

The game has no winning or losing condition. The round ends when the timer reaches zero.

## 3. Technical Requirements and Constraints

The following requirements apply to all development steps:

- Use a single file named `index.html`.
- Embed all HTML, CSS, and JavaScript inside `index.html`.
- Use HTML5 Canvas 2D for all game graphics.
- Use vanilla JavaScript for all game logic.
- Use `requestAnimationFrame()` for animation.
- Do not use external libraries or frameworks.
- Do not use external images, fonts, or sound files.
- Do not use external APIs, CDN resources, or network requests.
- Do not require a web server, installation, or build process.
- The game must run by double-clicking `index.html`.
- The game must work without an internet connection.
- If sound is introduced in a future version, use the Web Audio API.
- Maintain readable, organized, and commented source code suitable for a beginner.
- Each development step must leave the game in a fully runnable state.

## 4. Development Plan

### Step 1: First Playable

**Objective**

Create the fixed game environment and implement the primary gameplay mechanics of aiming at and clicking mosquitoes.

**Development Tasks**

- [ ] Create the `index.html` file with embedded HTML, CSS, and JavaScript.
- [ ] Initialize the HTML5 Canvas and its rendering context.
- [ ] Establish a fixed logical canvas resolution of 960 × 540 pixels.
- [ ] Create the main game animation loop.
- [ ] Draw a colorful cartoon sari-sari store background.
- [ ] Include shelves, packaged snacks, hanging sachets, jars, and a store counter.
- [ ] Draw cartoon mosquitoes using Canvas shapes and paths.
- [ ] Implement three visually distinguishable mosquito sizes.
- [ ] Implement simple wing-flapping animation.
- [ ] Spawn mosquitoes at random positions within the playable area.
- [ ] Maintain between one and five active mosquitoes during normal gameplay.
- [ ] Implement slow, randomized mosquito flight.
- [ ] Prevent mosquitoes from moving outside the playable area.
- [ ] Assign mosquitoes a limited, randomized appearance duration.
- [ ] Remove expired mosquitoes and spawn replacements.
- [ ] Track the mouse position accurately within the canvas.
- [ ] Draw a crosshair that follows the mouse.
- [ ] Detect left-click collisions with mosquitoes.
- [ ] Remove a mosquito immediately after a successful hit.
- [ ] Display a brief visual effect when a mosquito is hit.
- [ ] Ensure that clicking empty space does not cause errors.

**Scope Restrictions**

Do not implement the following features during this step:

- Scoring system
- Countdown timer
- Start menu
- Health or lives
- End-of-round screen
- Restart button
- Sound effects

The game should open directly into the playable scene and continue indefinitely.

**Expected Deliverable**

A standalone `index.html` containing a playable sari-sari store shooting gallery where mosquitoes appear, fly around, disappear, and respond to mouse clicks.

**Acceptance Checks**

- [ ] AC-1.1: Double-click `index.html` while disconnected from the internet. Confirm that the sari-sari store and cartoon mosquitoes appear in the browser.
- [ ] AC-1.2: Observe the game for at least 20 seconds. Confirm that mosquitoes of different sizes fly around, disappear automatically, and are replaced by new mosquitoes.
- [ ] AC-1.3: Move the mouse around the playing area and click several mosquitoes. Confirm that the crosshair follows the mouse accurately, clicked mosquitoes disappear with a visual effect, and clicking empty space causes no problems.

**Completion Criteria**

All Step 1 acceptance checks must pass before proceeding to Step 2.

---

### Step 2: The Full Game

**Objective**

Transform the first playable version into a complete 60-second high-score game with scoring, round management, a result screen, and restart functionality.

**Development Tasks**

- [ ] Preserve all working features from Step 1.
- [ ] Implement three game states: Ready, Playing, and Game Over.
- [ ] Create a welcome screen containing the game title.
- [ ] Add a Start Patrol button.
- [ ] Start gameplay only when the Start Patrol button is clicked.
- [ ] Initialize the player's score to zero.
- [ ] Display the current score during gameplay.
- [ ] Award 10 points for hitting a large mosquito.
- [ ] Award 20 points for hitting a medium mosquito.
- [ ] Award 30 points for hitting a small mosquito.
- [ ] Prevent the same mosquito from awarding points more than once.
- [ ] Display a brief floating point indicator after each successful hit.
- [ ] Ensure that missed clicks do not affect the score.
- [ ] Implement a 60-second countdown timer using elapsed time.
- [ ] Display the remaining time in seconds.
- [ ] Add a visual countdown progress bar.
- [ ] Maintain constant difficulty throughout the round.
- [ ] Stop mosquito movement, spawning, and scoring when the timer reaches zero.
- [ ] Display a result screen with the heading "Closing Time!"
- [ ] Display the player's final score.
- [ ] Display a friendly round completion message.
- [ ] Add a Play Again button.
- [ ] Reset the score, timer, targets, animation effects, and game state when restarting.
- [ ] Prevent duplicate animation loops and timers when restarting.

**Game Flow**

1. The player opens `index.html`.
2. The welcome screen appears.
3. The player clicks Start Patrol.
4. The score starts at zero and the timer starts at 60 seconds.
5. Mosquitoes appear and fly around the store.
6. The player aims and clicks mosquitoes to earn points.
7. The timer reaches zero.
8. Gameplay stops.
9. The Closing Time result screen displays the final score.
10. The player clicks Play Again to start a fresh round.

**Expected Deliverable**

A complete and independently playable version of Pest Patrol with a welcome screen, scoring system, countdown timer, result screen, and functional restart mechanism.

**Acceptance Checks**

- [ ] AC-2.1: Open the game and click Start Patrol. Confirm that the score begins at zero, the timer starts at 60 seconds, and mosquitoes begin appearing.
- [ ] AC-2.2: Click mosquitoes of different sizes. Confirm that large mosquitoes award 10 points, medium mosquitoes award 20 points, and small mosquitoes award 30 points. Confirm that missed clicks do not deduct points.
- [ ] AC-2.3: Allow the timer to reach zero. Confirm that gameplay stops and the final score appears. Click Play Again and confirm that the score returns to zero, the timer returns to 60 seconds, and a fresh round begins. Repeat the restart to check consistency.

**Completion Criteria**

All Step 1 and Step 2 acceptance checks must pass before proceeding to Step 3.

---

### Step 3: Ready to Share

**Objective**

Improve the game's presentation, usability, reliability, and portability before releasing version 1.0.

**Development Tasks**

- [ ] Preserve all working features from Steps 1 and 2.
- [ ] Set the browser tab title to "Pest Patrol".
- [ ] Refine the welcome screen layout.
- [ ] Improve the consistency of colors, typography, and buttons.
- [ ] Polish the sari-sari store background.
- [ ] Improve mosquito visibility against the background.
- [ ] Refine the crosshair and successful-hit effects.
- [ ] Display the game tagline: "Shoo the mosquitoes before closing time!"
- [ ] Display the control instructions: "Move to aim. Click to shoot."
- [ ] Display a short explanation of the scoring system.
- [ ] Add a credits line: "Created by [Developer Name]".
- [ ] Display the game version: "Version 1.0".
- [ ] Scale the canvas to fit different desktop screen sizes.
- [ ] Preserve the original canvas aspect ratio when resizing.
- [ ] Maintain accurate mouse positioning when the canvas is resized.
- [ ] Display "Best on a computer" on phone-sized or touch-only devices.
- [ ] Display the mobile message without preventing desktop gameplay.
- [ ] Review the code for unnecessary duplication.
- [ ] Add comments to important functions and game logic.
- [ ] Check for browser console errors.
- [ ] Test the complete game in Chrome, Edge, and Firefox where available.
- [ ] Verify that no external resources or network connections are required.
- [ ] Confirm that the final game remains contained in one `index.html` file.

**Expected Deliverable**

Pest Patrol Version 1.0, packaged as a single, portable, offline-capable HTML file that can be shared and opened directly in a desktop web browser.

**Acceptance Checks**

- [ ] AC-3.1: Open the game and confirm that the browser tab displays "Pest Patrol". Check that the game title, control instructions, scoring guide, credits, and version number are visible.
- [ ] AC-3.2: Resize the browser window to different desktop sizes. Confirm that the game retains its proportions and mouse clicks remain accurate. Resize it to a phone-sized window and confirm that the "Best on a computer" message appears.
- [ ] AC-3.3: Copy `index.html` into a different folder or onto another computer. Disconnect from the internet, open the file, complete a 60-second round, and restart the game. Confirm that all features work without additional files or installation.

**Completion Criteria**

All acceptance checks from Steps 1, 2, and 3 must pass before version 1.0 is considered complete.

---

## 5. Features Reserved for Future Versions

The following features are outside the scope of version 1.0 and must not be implemented during the initial development.

| Feature | Planned Enhancement |
|---|---|
| Sound Effects | Generated audio using the Web Audio API |
| Background Music | Procedurally generated background music |
| Power-ups | Bonus points, extra time, or temporary abilities |
| Multiple Levels | Additional store environments |
| Difficulty Progression | Faster mosquitoes and more challenging movement |
| Saved High Scores | Browser-based score storage |
| Mobile Controls | Touch-based aiming and target interaction |

## 6. Development Progress Tracker

| Development Step | Status |
|---|---|
| Step 1: First Playable | Not Started |
| Step 2: The Full Game | Not Started |
| Step 3: Ready to Share | Not Started |
| Version 1.0 Release | Not Started |

## 7. Instructions for the AI Coding Agent

When implementing this development plan:

1. Read the entire `plan.md` before writing or modifying code.
2. Implement only the currently assigned development step.
3. Do not implement features belonging to subsequent steps prematurely.
4. Create or modify only the `index.html` file for the game implementation.
5. Preserve all previously implemented and working features.
6. Follow all technical requirements and scope restrictions.
7. Keep the implementation simple and understandable for a beginner.
8. Avoid unnecessary abstractions and overengineering.
9. Test the implementation against the acceptance checks for the current step.
10. Report completed tasks, known issues, and any unverified acceptance checks.
11. Do not mark an acceptance check as passed unless it has actually been tested.
12. Stop after completing the assigned step and request user approval before proceeding to the next step.
13. Do not add features outside the approved scope without user authorization.

## 8. Definition of Done

Pest Patrol Version 1.0 is considered complete when:

- [ ] All three development steps are completed.
- [ ] All nine acceptance checks have passed.
- [ ] All approved version 1.0 features are implemented.
- [ ] All graphics are generated using HTML Canvas.
- [ ] Scoring works correctly for all mosquito sizes.
- [ ] The round ends after 60 seconds.
- [ ] The final score is displayed correctly.
- [ ] Restart functionality resets the entire round.
- [ ] The game works without an internet connection.
- [ ] No external dependencies are required.
- [ ] No known critical bugs remain.
- [ ] The entire game is contained in a single `index.html` file.

## 9. Final Project Structure

```
pest-patrol/
├── plan.md
└── index.html
```

The `plan.md` file serves as the development specification. The `index.html` file contains the complete game and is the only file required by players.

## 10. Design Assumptions

- The logical canvas resolution is 960 × 540 pixels, using a 16:9 aspect ratio.
- Mosquito spawning intervals, flight speeds, and appearance durations will be adjusted during testing.
- Visual effects, wing animations, floating points, and the timer progress bar are included as minor gameplay improvements.
- Mobile gameplay is outside the scope of version 1.0.
- The developer name will remain a placeholder until confirmed.
- No implementation or browser testing has been performed at the planning stage.

**End of Development Plan**
