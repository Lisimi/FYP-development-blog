---
title: "Scene / level design conclusion for semi1 "
description: Map and level design structure change for the pass month
date: 2026-12-10
reportingMonth: 2026-12
authors:
  - lam-man-ho
category: Monthly report
cover: /images/a1-1.png
coverAlt: Map
draft: false
---
# Map Progress Diary

## Period: November 2026 – December 2026

## 1. Project Overview

During this period, the map design changed significantly from an earlier **spiral-road layout with a high-ground boss area** into the current version, which focuses more on **multi-route combat, clearer battlefield roles, and stronger stage readability**.

The main goal of this iteration was not only to improve the terrain itself, but also to improve how the stage plays:

- clearer route identity
- better base attack / defense flow
- less useless traversal
- fewer areas that exist visually but have little gameplay value

![image.png](/images/image-13.png)

![image.png](/images/image-14.png)

![image.png](/images/image-22.png)

---

## 2. Initial Version (Early November)

At the beginning of this period, the map was built around:

- a **spiral road structure**
- a **raised boss area / high platform**
- a more obvious “outer route leading toward a special zone” structure

![image.png](/images/image-27.png)

![image.png](/images/image-16.png)

### Main characteristics

- The terrain had a strong directional flow.
- The high-ground boss area acted like a major visual landmark.
- Routes were easier to read at first glance, but the overall structure was relatively simple.
- Several roads existed mainly as traversal space rather than meaningful combat space.

### Main issues identified

- The boss area occupied a large amount of terrain space but later no longer matched the updated gameplay direction.
- Some routes felt too long and too empty.
- Certain side paths were visually present, but did not contribute much to combat decisions.
- The map had areas that felt disconnected from the core defend-and-push gameplay loop.

---

## 3. Mid Iteration (Mid November)

After internal review and further play / layout thinking, the team began moving away from the original boss-oriented structure.

### Major direction change

The design focus shifted from:

- **“a map with a special boss destination”**

toward:

- **“a combat map with multiple functional fronts and clearer route roles”**

![image.png](/images/image-20.png)

### Map changes in this phase

- The importance of the original high-ground boss area was reduced.

![image.png](/images/image-24.png)

![image.png](/images/image-25.png)

- Terrain was adjusted to lower certain overly dominant raised sections.
- More attention was placed on how the existing roads could support actual gameplay instead of just shaping the map visually.
- The team began reconsidering whether every road really needed to remain active.

### Stage design changes in this phase

- The map started moving toward a **base defense + offensive push** structure.
- Instead of one strong destination area, the design began supporting **pressure from multiple directions**.
- The idea of each route having its own tactical purpose became more important.
- The player’s decisions started shifting from “go forward along the main shape” to “respond to threats and choose routes.”

---

## 4. Structural Rework Phase (Late November)

In the later stage of November, the design language became more grounded and practical.

### Key terrain changes

- The old **boss-area logic was effectively removed** from the map structure.
- The team reduced emphasis on paths that felt like leftovers from the previous layout.
- More effort was placed on reading the map based on **existing terrain roads and elevation flow**.
- Some road-edge shaping and slope smoothing ideas were introduced to make the terrain feel less artificial.

### Problems that guided this rework

- Some parts of the map felt too close to the edge of the terrain.
- Certain upper or outer routes existed, but did not add enough gameplay value.
- The map still contained traces of an older structure that no longer matched the intended experience.
- The battlefield needed to feel more “alive” in the middle and less like separate disconnected zones.

### Stage design impact

- The gameplay loop moved further away from a “single objective destination.”
- The stage became more about **controlling fronts, responding to route pressure, and moving between tactical spaces**.
- Route complexity started to matter more than raw terrain size.

---

## 5. Current Version Development (Early December)

By early December, the team had moved into the current version of the map logic.

## 5.1 Current Battlefield Role Setup

The map now has a much clearer role distribution:

- `A` = Player Base
- `B` = Enemy Spawn 1
- `C` = Enemy Spawn 2
- `D` = Enemy Spawn 3
- `E` = Originally Enemy Spawn 4, now repurposed

### Important change

`E` is no longer treated as a normal enemy spawn point.

Instead, it is being redefined as:

- a **dense forest area**
- a **special teleport gate zone**
- a tactical / event-based area rather than a regular frontline spawn

![image.png](/images/image-28.png)

![image.png](/images/image-29.png)

---

## 5.2 Current Map Changes

Compared with the original spiral-road + boss-area version, the current map has changed in the following ways:

### Removed / reduced elements

- The original **high-ground boss area direction** is no longer the center of the map’s identity.
- Several less useful outer or leftover paths are being reduced in importance.
- Route sections that do not contribute clearly to pressure, connection, or decision-making are being weakened.

### Route cleanup

The team identified that not every road should remain equally important.

Some roads are now treated as:

- reduced paths
- background terrain flow
- non-primary traversal space

This helps the map feel less bloated and improves route clarity.

### New route logic

- `B` holds a more specific offensive identity.
- `D` also has a clearer route identity instead of sharing too much redundant space.
- `C`, which previously felt more isolated, is planned to receive a **Z-shaped connection path** so it can interact more naturally with the rest of the battlefield.
- A **universal route layer** is also part of the design so that not every encounter becomes too predictable.

![image.png](/images/image-21.png)

![image.png](/images/image-17.png)

---

## 5.3 Current Stage Design Changes

The stage design changed just as much as the terrain.

### Old stage design emphasis

- landmark-heavy
- boss-area driven
- simpler directional progression
- fewer clearly differentiated combat roles between routes

### Current stage design emphasis

- multi-front pressure
- clearer route function
- stronger attack / defend rhythm
- better relationship between terrain shape and gameplay purpose

### Current gameplay philosophy

The stage is no longer designed around reaching a special high-ground boss zone.

Instead, it is designed around:

- defending the player base
- attacking enemy positions through multiple route layers
- reacting to threats from different directions
- using the full map more meaningfully

---

## 6. Key Design Improvements

### 6.1 Better route identity

One of the biggest improvements is that the routes now have stronger intended roles.

Instead of many roads simply existing, the map is moving toward:

- dedicated pressure routes
- connection routes
- special-purpose routes
- event / teleport-supported areas

### 6.2 Better use of terrain space

The earlier version had some large spaces that were visually strong but less useful in active gameplay.

The current version tries to make each area serve a clearer function.

### 6.3 Better match with actual game type

Since the game is not only about exploration but about:

- switching form
- defending the base
- pushing enemy positions
- reacting to pressure

the stage now better supports that kind of loop.

### 6.4 Reduction of obsolete layout logic

Removing the old boss-area logic is important because it prevents the map from being trapped between two different design goals:

- old “special arena” thinking
- new “multi-front combat” thinking

The current version is more consistent.

---

## 7. Remaining Concerns / Ongoing Work

Although the map has improved a lot, several design concerns still remain:

- Some removed paths may still leave visual traces that need careful cleanup.
- The new route logic must remain readable to players.
- `C` needs stronger integration so it does not feel isolated.
- `E` must feel meaningful as a forest / teleport zone, not just as a former spawn point with a new label.
- The final route balance still depends on how pressure distribution and enemy behavior are implemented.

---

## 8. Overall Conclusion

From November to December, the map evolved from a **spiral-road map with a high-ground boss area** into a more mature **multi-route combat map**.

This period of iteration did not only change the terrain shape, but also changed the stage design philosophy.

### Overall progress summary

- reduced dependence on the old boss-area structure
- improved route purpose and clarity
- removed or weakened less meaningful paths
- redefined spawn roles and zone functions
- shifted the stage from landmark-driven progression to function-driven battlefield design

### Final result of this period

The current version is:

- less boss-centric
- more system-oriented
- more suitable for defend-and-push gameplay
- more flexible for future enemy pathing and event design

---

## 9. Short Reflection

This iteration period was important because it transformed the map from a strong visual concept into a stronger gameplay structure.

The biggest change was not just “terrain modification,” but the shift in design thinking:

from a map shaped around a boss destination  

to a map shaped around battlefield roles, route pressure, and stage function.