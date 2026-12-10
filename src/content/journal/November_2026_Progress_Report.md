---
title: November 2026 Progress Report
description: >-
  November progress on dual-form combat, enemy camps, resource defence, and the
  development of Pando, garden assets, and the mobile HUD.
date: 2026-12-10
reportingMonth: 2026-11
authors:
  - li-shimin
  - chau-chi-chung
category: Monthly report
cover: /images/gameplay-core-cover.png
coverAlt: >-
  Pando aiming the bamboo gun at a turtle-shell enemy in the Unity combat
  sandbox.
draft: false
---
## 1. Progress overview

November's work turned the dual-form movement prototype into a repeatable combat and resource defence loop. In the Unity sandbox, players could shoot in normal form or damage enemies and camps with high-speed ball impacts. Thieves travelled to the central stockpile to steal resources, and players could intercept them and return the recovered cargo. A two-camp test confirmed that destroying a camp stopped its reinforcements and caused its surviving members to panic.

Character and environment work progressed alongside the gameplay prototype. Chau Chi Chung completed Pando's C-version retopology, colour and material work, grip revisions and curl animation. The environment assets included a modular garden wall, a moon gate and a bamboo camp with intact and destroyed models. The player courtyard reached the layout design stage, and the mobile HUD gained a visual direction and production plan. Lam Man Ho's separate level-design update documents the central defence area, uphill route and elevated boss area.

This report covers 1–30 November 2026. Follow-up checks cover the sandbox, character integration and HUD prototype.

## 2. Design discussions and decisions

- **Dual-form combat.** In normal form, the player automatically targets visible enemies or camps within range and reloads when the magazine runs out. Ball form builds on the existing charge dash, bounce and directional boost. The new minimum impact speed makes contact and a damaging hit behave differently.
- **Resource flow.** A thief reduces the central stockpile when it takes cargo. Defeating the thief transfers that cargo to the player, and returning to the centre deposits it. Separate outbound and return waypoints let thieves take different routes.
- **Camp ownership.** Each camp manages its own reinforcements and surviving members. Destroying a camp stops its spawners and changes the behaviour of its own enemies. The art uses distinct intact and destroyed models so players can recognise the state of a camp from the map.
- **Character scale.** Pando's standing height of about 1.51 m was used to check the garden gate's proportions. Clearance and collision still need testing in the integrated Unity level.

## 3. Gameplay programming and implementation

**Developer — LI Shimin**

### 3.1 Dual-form combat and player feedback

November's work connected the existing automatic targeting system to projectile hits and reloading in normal form. Switching to ball form stops new shots while projectiles already in flight continue travelling. Ball impacts use the speed just before contact. A slow collision still produces a bounce, and reaching the configured threshold also damages the enemy or camp.

Enemy attacks reduce player health when they connect. The faster the player rolls in ball form, the less damage the player takes. The sandbox also gained a health bar and a defeat and restart flow. Starting a new run resets player health and enemy state.

The `Auto Projectile Weapon` component exposes magazine capacity, the interval between shots, reload time and damage per shot. The minimum impact speed and damage for ball attacks are configured separately on `Ball Impact Damage`.

![Unity Inspector showing automatic weapon settings and the animated aiming reference](/images/gameplay-core-weapon-inspector.png)

*Figure 1. Automatic weapon settings in the sandbox. The values shown are for testing.*

![Pando switching between standing and rolling in the Unity sandbox](/images/november-gameplay-form-switch.gif)

*Figure 2. Pando curls from the standing gun pose, rolls and unfolds back into normal form.*

### 3.2 Ball movement and controls

Pushing the joystick farther now raises the target speed as the ball accelerates from rest. After a dash, players can steer while carrying momentum. On release, the ball continues along its current path and gradually comes to a stop. Reversing the stick slows the ball along its original path before it accelerates in the opposite direction. These changes make stopping distance and turns easier to judge. `Ball Acceleration` under `Top Down Player Motor → Ball Roll` controls how quickly speed builds.

![Ball movement test with the virtual joystick visible in the lower-left corner](/images/november-gameplay-ball-movement.gif)

*Figure 3. The virtual joystick shows when input is applied or released, alongside Pando's movement in the sandbox.*

### 3.3 Enemy behaviour, spawning and routes

The turtle-shell enemy uses Unity NavMesh to pursue the player around obstacles. A fan-shaped warning appears before a melee hit is resolved. The sandbox supports enemies placed to spawn once at the start of a run, as well as timed camp reinforcements. Attackers and thieves have separate spawners with their own `Spawn Interval` and `Max Alive` settings.

Two intermediate points, `LeftGate` and `RightGate`, sit along the branches between a camp and the centre. A thief chooses one reachable waypoint for its outbound journey and chooses again for the return. It can approach on one side and return on the other. The `Thief Camp Routes` component exposes both waypoint lists and can log the selected route through `Log Choices`.

![Red fan-shaped melee warning in front of the turtle-shell enemy](/images/gameplay-core-melee-warning.png)

*Figure 4. Attack-area warning before a melee strike.*

![Inspector showing the separate attacker and thief spawners](/images/gameplay-core-spawners-inspector.png)

*Figure 5. Independent spawn intervals and active enemy limits for attackers and thieves.*

![LeftGate and RightGate listed as candidates for both legs of a thief route](/images/gameplay-core-thief-routes-inspector.png)

*Figure 6. Outbound and return waypoint settings.*

### 3.4 Recovering and returning resources

The resource loop now covers theft, escape, interception and deposit. When a thief takes a resource, the stockpile decreases immediately. Defeating a thief carrying cargo transfers it to the player, and returning to the centre deposits it in either form. At zero stock, camps pause thief reinforcements and empty-handed thieves head back. Attackers continue to follow their usual spawn rules.

In a sandbox run starting with three resources, a thief took one, leaving two at the centre. Defeating it outside the deposit radius moved one resource into the player's inventory. Returning to the centre restored the stockpile to three and reset the player's carried amount to zero. The `Recovered` and `Returned` messages in the Unity Console were used to verify the stockpile and carried amounts. Figure 8 shows where the thief and Pando move relative to the central resource point's trigger boundary.

![Central resource point Inspector showing initial stock, the manual test component and deposit radius](/images/gameplay-core-resource-point-inspector.png)

*Figure 7. Central resource point settings, with three resources at the start of the run and a deposit radius of two Unity world units.*

![Green wireframe in the Unity Scene view marking the central resource point's trigger area](/images/november-gameplay-resource-trigger-range.gif)

*Figure 8. The Unity Scene view shows the trigger area and the positions of the thief and Pando as they move around it.*

### 3.5 Camp destruction and enemy reactions

Gunfire and sufficiently fast ball impacts can damage a camp. Its health bar appears after the first hit. In the two-camp test, destroying Camp A stopped its reinforcements and left surviving members in a panic state. Attacks that had yet to land were interrupted, and thieves kept their cargo so it could still be recovered. Camp B continued operating.

Proximity-based pursuit passed testing in a separate Unity scene. A follow-up test confirmed that a surviving turtle-shell attacker hit from outside the proximity radius began pursuing the player. A thief hit from the same distance lost health but kept its cargo and remained in panic until approached. 

![Damaged test camp with a visible health bar in the lower-left corner](/images/gameplay-core-camp-health.png)

*Figure 9. The camp health bar after taking damage.*

![Surviving thieves highlighted with red boxes during the panic test](/images/gameplay-core-camp-panic.png)

*Figure 10. Surviving enemies during a camp panic test.*

![Top-down sandbox footage of Pando moving and firing among turtle-shell enemies](/images/november-gameplay-camp-combat.gif)

*Figure 11. Combat footage from the camp test. Figure 10 highlights the surviving thieves.*

### 3.6 Pando integration and aiming while moving

November tests with the grey model covered curling, rolling, unfolding, four-direction movement while holding the weapon, and firing while moving. The team then integrated the refined, textured Pando into `GameplaySandbox_PandoTest` using the existing controls, camera and combat systems.

Two Unity Editor test rounds covered transformation, the roll animation stopping during charge, and dashing. They also checked independent movement and aiming. The lower body plays the appropriate steps for the direction of travel, while the upper body keeps the bamboo gun aimed at a visible target. Pando could strafe and back away while firing. Walls interrupted fire, and fire resumed when a target became visible again. Ball form blocked new shots, and Pando aimed again after unfolding.

![Textured Pando moving while aiming the bamboo gun at a turtle-shell enemy in the Unity sandbox](/images/november-gameplay-moving-aim.gif)

*Figure 12. Textured Pando keeps the bamboo gun pointed at a visible target while moving.*

## 4. Art asset development

**Developer — Chau Chi Chung**

### 4.1 Pando modelling and textures

After selecting the C-version grey model, the character work refined the fingers, the side openings of the vest and the edge flow around the joints in Blender. Retopology produced seven mesh objects and 42,260 quad faces across the body, clothing and bamboo gun. UVs, materials and textures were then added, including the eye markings, green vest and bamboo grain. The two-handed grip was refined to reduce intersections between the hands and the weapon.

![Pando's retopologised quad mesh with edge loops around the major joints](/images/november-art-pando-wireframe.png)

*Figure 13. Pando's quad wireframe after retopology.*

![Front, side and back views of the textured C-version Pando at the same scale](/images/november-art-pando-turnaround.png)

*Figure 14. Textured C-version Pando turnaround.*

### 4.2 Curl animation and deformation checks

Skinning weights and deformation corrections were transferred to the new mesh. The resulting animation takes Pando from a standing gun pose through the curl and back to standing. The weapon moves in with both hands, disappears during the curl and returns as Pando unfolds. After the grip revision, 56 whole frames and 55 in-between poses were checked in Blender for issues around the clothing and forearms. Pando measures about 1.51 m while standing and about 0.96 m in height in the fully curled pose. Level clearance will be verified using the gameplay collider.

![Three synchronised views of Pando stowing the weapon, curling and unfolding in Blender](/images/november-art-pando-curl.gif)

*Figure 15. Blender curl and unfold preview from front-oblique, side and rear views. The original 56-frame animation runs for about 2.33 seconds.*

![C-version grey model in the Unity Windows player during weapon handling, curling, rolling and unfolding](/images/november-art-pando-unity-greybox.png)

*Figure 16. C-version grey model tested in the Unity Windows player. After export, the textured model was tested in the Unity Editor as described in section 3.6.*

### 4.3 Garden modules and camps

Front, side and rear designs established the garden wall and moon gate dimensions before modelling. The straight wall was designed as a repeatable module, and Pando provided a scale reference for the moon gate. After modelling, two straight sections were assembled around the gate in Blender to check the roof tiles, stone base and joints. The gate has a clear height of 2.10 m.

![Pre-modelling front, side and rear designs for the modular garden wall](/images/november-art-garden-wall-design.png)

*Figure 17. Garden wall design sheet showing dimensions and how the pieces join.*

![Pre-modelling moon gate views and a Pando scale reference](/images/november-art-moon-gate-design.png)

*Figure 18. Moon gate design sheet showing the opening and character scale.*

![Blender assembly of two straight garden walls and the moon gate, with Pando for scale](/images/november-art-garden-assembly.png)

*Figure 19. Blender assembly used to check the wall joins and gate proportions.*

The enemy camp was planned with front, side and rear views before its intact and destroyed versions were modelled. The destroyed model retains the stone footings, fallen flag and scattered bamboo so the site is still recognisable. Collision and switching between the two models will be checked during Unity integration.

![Pre-modelling enemy camp sheet showing front, side and rear views with dimensions](/images/november-art-enemy-camp-design.png)

*Figure 20. Enemy camp design showing dimensions, character scale and placement.*

![Blender comparison of the intact and destroyed bamboo camp at matching scale](/images/november-art-enemy-camp-states.jpg)

*Figure 21. Intact and destroyed enemy camp models rendered in Blender.*

The player courtyard reached the concept and layout stage. Its layout identifies the starting point, bamboo deposit basket, exits and space to turn or roll. The house, basket and removable bamboo bundles are planned modelling tasks.

![Courtyard plan marking the spawn point, deposit basket and entrances](/images/november-art-player-courtyard.png)

*Figure 22. Player courtyard layout proposal.*

### 4.4 UI art direction and prototype

The November UI plan uses woven bamboo, grey roof tiles, white walls and warm painted colours. It covers icons, buttons, health-bar frames and dialog panels. A follow-up Unity prototype included the landscape HUD, sprite assets and interaction scripts. The HUD placed health, a damage reduction shield, resource indicators and pause controls along the top, with the joystick and transformation button near the bottom corners. Connecting it to gameplay values and testing input and layout on physical devices remain open.

![Photograph of the landscape HUD prototype in Unity Device Simulator](/images/ui-nov-image.jpeg)

*Figure 23. HUD prototype preview using the iPhone 12 Pro Max preset in Unity Device Simulator.*

## 5. Problems and responses

| Problem | Response and result |
| ------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| Ball stopping and reversal were difficult to judge. | Gradual acceleration, deceleration on release and deceleration before reversal made changes in speed easier to anticipate. |
| Defeating a thief gave little visible evidence of where its cargo went. | Recovery and deposit were logged separately so stockpile and carried amounts could be checked in the Console. |
| Destroying one camp needed to affect only its own enemies. | Enemy ownership links spawners and enemies to their camp. A two-camp test confirmed that the other camp could continue operating. |
| Curling could cause grip intersections or clothing deformation. | The joint topology and grip were revised, then checked across whole frames and in-between poses. |
| The UI scene could not be reopened for a fresh screenshot while compiling the report. | The available project files and the Device Simulator photograph provided evidence of the prototype layout. |

## 6. Individual contributions

| Team member | Contribution |
| ------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **LI Shimin** | Gameplay programming and sandbox integration, including shooting, reloading, impact damage, enemy navigation and spawning, resource flow and camp reactions. Also handled the later textured character integration and moving aim verification. |
| **Chau Chi Chung** | Character, environment and UI work. Delivered Pando's retopology, textures and transformation animation, the modular garden wall and moon gate, both enemy camp models and the player courtyard layout. Developed the UI plan and the follow-up HUD prototype. |
| **Lam Man Ho** | Terrain and level layout. The separate map update records the central defence area, spiral uphill route, elevated boss area and surrounding mountains, together with proposed enemy spawn positions. |

## 7. Verification and current boundaries

| Area | Verified progress |
| ------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Combat, resource flow and camp destruction | Unity sandbox checks covered firing and reloading, ball impact damage, theft and return, independent camp spawning and panic. |
| Enemy reactions after panic | Proximity and projectile reactions passed separate scene tests. Main sandbox acceptance is pending. |
| Pando and environment assets | The grey model was tested in the Unity Windows player. Textured Pando later passed two rounds of testing in the Unity Editor. Garden and camp models were reviewed in Blender. |
| Production level, HUD and Android | Terrain integration and HUD data binding still require verification. The Android build entry still uses the robot sandbox. The textured character and revised controls require device testing. |

## 8. Proposed December work plan

| Priority | Owners | Planned work | Completion evidence |
| ----------------------------------- | ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| Finish sandbox acceptance | LI Shimin | Verify proximity and ranged-hit reactions in the main sandbox and open the second-stage entrance after all three camps are destroyed. | A recording showing the different enemy reactions and the entrance opening after the third camp falls. |
| Integrate the production terrain | LI Shimin and Lam Man Ho | Start with one camp and two routes. Check slopes, collision, navigation and resource transfers before expanding to three camps. | One complete theft, interception and return cycle on the production terrain. |
| Integrate the art assets | Chau Chi Chung and LI Shimin | Align scale and collision for the garden modules and camp models, and check Pando's clearance. | Pando passes through the gate and the camp correctly switches between intact and destroyed models. |
| Connect the HUD and test on Android | Chau Chi Chung and LI Shimin | Bind health, carried resources and transformation controls, then build and test on a physical device. | A readable landscape HUD with changing values and simultaneous joystick and transformation input. |

## 9. Development reflection

The main advance was putting movement, combat and resource defence into one repeatable test loop. Console records and the two-camp comparison helped locate problems in resource transfers and enemy ownership. Starting with the grey model separated checks on rigging, animation and scale from the later review of how the textured character reads in the gameplay camera. The next step is to repeat those checks on the production terrain and on a phone, where the team can assess how clearly the systems communicate and how the controls feel in context.