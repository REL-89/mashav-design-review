# MASHAV — CURRENT PRODUCT & DESIGN SYSTEM HANDOFF

State documented: source revision `59390d0`, 17 December 2026 (the version deployed that day). Nothing in the application was changed for this document.

**How to read the evidence marks**

| Mark | Meaning |
|---|---|
| **[CODE]** | Verified in the source file named beside it |
| **[SEEN]** | Seen in a screenshot of the running application taken for this document (section 11) |
| **[MEASURED]** | Size or contrast measured in the running application, or computed from the code's own values |
| **[INFERRED]** | A conclusion from the code that was not observed |
| **[DOC]** | Comes only from project documentation (`docs/SPEC.md` and others) |
| **[UNKNOWN]** | Could not be verified |

Screenshots were taken in headless Microsoft Edge at 393 × 852 CSS px, scale 2, with live weather, live radar and live routing. Position was simulated. They are **not** photographs of a phone, so they prove layout and colour, not sunlight legibility, vibration, glove use or frame rate.

---

# 1. Executive summary

**What it is.** Mashav (Hebrew: משב, "gust") is a Hebrew, right-to-left navigation web app for Israel. It is installed as a PWA and runs in portrait. It plans a route, predicts the weather the rider will meet at each point of it at the time they get there, and then navigates turn by turn with spoken Hebrew instructions and hazard alerts.

**Who it is for.** The owner rides a motorcycle and uses an Android phone (Xiaomi POCO X7 Pro). The brief describes a motorcycle-only product. **The implementation is wider**: it has four travel modes, motorcycle (default), bicycle, car and walking, which change wind sensitivity, routing and the available settings. [CODE `src/core/profile.ts`]

**Structure.** There is one full-bleed map and no page navigation. Everything else is laid over it: a radar bar at the top, a bottom sheet, and full-screen panels for search and settings. During a ride, one dedicated screen replaces all of that.

**The visual language today.** Rebuilt on 16–17 December 2026 after Apple Maps: quiet grey sheets with white cards, filled controls without outlines, one blue accent, pill and circle shapes, Phosphor icons, and a custom set of 12 hazard glyphs in level-coloured badges. The base map is a nearly colourless grey (day) or near-black (night) so that route, radar and hazards carry the colour.

**The three colour languages that share the screen**
1. Blue for *navigation and action*: accent, route line, position.
2. Green, yellow, orange, red for *risk level only*.
3. A second blue scale for *rain intensity*.

The overlap between 1 and 3 is the most important colour question for a redesign (section 9).

**Maturity.** The app is feature-complete against its own plan and deployed. **No real ride has been made with it yet.** Every claim about use on a motorcycle is therefore untested.

**The five findings that matter most for a redesign**
1. On the planning screen the destination ends up at the edge of the sheet or under it, because the map is fitted for a smaller sheet than the real one (A1).
2. The night map has almost no road hierarchy, and its place names have a contrast of only 3.4 : 1 (A2, A3).
3. Light rain is barely visible, especially at night and in the forecast, and the radar legend has no numbers (A4, A5).
4. The yellow level is used so often that a whole route can be yellow, which weakens it as a signal (A6).
5. Route risk is shown as a 3 px edge beside a blue line. Red has the same brightness as that blue (1.01 : 1), so the edge depends on hue alone (A7).

---

# 2. Complete product and screen inventory

## 2.1 Structure and stacking

`src/App.svelte` mounts `MapView` always, and then exactly one of: first run, ride screen, or radar bar + search sheet. [CODE]

| Layer (z-index) | Component | When |
|---|---|---|
| base | `MapView` (map canvas, HTML markers inside it: badges auto, destination 1, my position 2) | always |
| 5 | `RadarBar` (radar bar, warning line, map buttons) and the home sheet in `SearchSheet` | idle and planning |
| 6 | `TripSheet` | a destination is chosen |
| 7 | `RideScreen` (riding, and arrival) | navigation |
| 10 | `FirstRun` | first open only |
| 20 | Search panel (full screen) | searching |
| 30 | `SettingsPanel` (full screen) | settings |
| browser top layer | `BottomDialog` (native `<dialog>`) | layers, warnings |

**State flow** [CODE]

```
first run (4 steps) → IDLE ──tap field / pull sheet──▶ SEARCH ──pick──▶ PLANNING (trip sheet)
                       │  ▲                                              │        │
                       │  └───────────── X on the sheet ◀────────────────┘        │ "יציאה"
                       ├─ gear ▶ SETTINGS ▶ subject page ▶ sub-page               ▼
                       ├─ map button ▶ LAYERS dialog                        RIDING ⇄ whole route
                       └─ warning line ▶ WARNINGS dialog                      │ arrival (automatic, 30 m)
                                                                              ▼
                                                                          ARRIVED ─"סיום"▶ IDLE
```

There is no router. Only the settings screen uses browser history, so the phone's back gesture works there and nowhere else. [CODE `SettingsPanel.svelte`; a repository search found no other `pushState`]

Responsive rule: every sheet and panel has `max-width: 35rem` (560 px) and is centred; the radar bar has 420 px. There are no breakpoints or landscape layout. The manifest locks portrait. All sizes in `rem` follow the Android text-size setting. [CODE]

## 2.2 Idle map

*Purpose:* where am I, is it raining near me, where to?  *Files:* `RadarBar.svelte`, `MapControls.svelte`, `WarningLine.svelte`, `SearchSheet.svelte`

| Element | Position and size at 393 px [MEASURED] | Appearance | Behaviour |
|---|---|---|---|
| Radar bar | 12 px from top and sides, 369 × 115 | Sheet colour, radius 18, soft shadow. Row 1: play/pause, time label, legend. Row 2: scrubber. Row 3: credit (12 px) | See section 4. Replaced by a small chip when hidden |
| Play / pause | 48 × 48 target, 22 px icon, right end | Accent-coloured icon, no fill | Toggles the loop |
| Chip "אין גשם באזור" | Centred, fits its text | Same surface, 14 px secondary text | Shown instead of the bar when radar is on "auto" and there is no rain within 20 km |
| Warning line | Centred under the bar, ≥ 48 high | Pill: 24 px badge + "ערפילי הרים · עד 18:00" + "ועוד 2" | Only if an official warning covers my position. Opens the warnings dialog |
| Map buttons | Left edge, 50 × 98 (50 × 50 with one button) | Vertical pill, two 48 px buttons with a hairline between | "What the map shows"; "back to my position" (only when there is a position) |
| Home sheet | 8 px margins, 377 × 178, floating | Radius 28 on all corners, shadow | Pulling the handle up > 24 px opens search |
| Handle grip | 38 × 5 | Grey pill | Touch only; hidden from screen readers |
| Search field | 289 × 48 | Pill, fill colour, "לאן?" in secondary text | A button that opens the search panel |
| Settings | 48 × 48 circle | Gear, 24 px | Opens settings |
| Place buttons | 54 px discs, name under (14 px) | Home blue `#0A66E8`, work brown `#8A5A3C`, add = fill with accent plus | Home/work: go there, or set it when empty. Add: search and save |
| Map credit | 8 px above the sheet | MapLibre attribution, recoloured | Starts open as a full text line, collapses to an ⓘ button |

**States:** radar loading (bar absent until frames arrive); radar stale (> 30 min: "מכ״ם לא מעודכן"); radar fallback ("מכ״ם IMS לא זמין · מוצג RainViewer"); radar unavailable; source failures listed as bold 14 px lines inside the bar, one per source. With the fallback and three failures the bar grew to about 206 px, a quarter of the screen. [SEEN during development, not in section 11]

## 2.3 Layers dialog and warnings dialog

`BottomDialog.svelte`: native `<dialog>` from the bottom, max height 80 %, radius 28 on top, title 20 px bold, round X (48 px), **transparent backdrop** (the map is not dimmed). Closes by X, tap outside, Escape.

- **Layers** ("מה מוצג על המפה"), 393 × 316: radar visibility (auto / always / never), warning areas on the map, radar above the route.
- **Warnings** ("אזהרות באזור שלך · region"): one card, a row per warning type with a 30 px badge, name, colour in words and end time; credit under it.

## 2.4 Search

`SearchSheet.svelte` (panel) and `src/search/PlaceSearch.svelte`. Full screen, sheet colour.

- Pill field 305 × 50 with a magnifier, clear button (16 px X in a 48 px target) and a separate round X to leave.
- Empty query: cards "מקומות שמורים" and "אחרונים". From 2 characters: live results.
- Row 60 px: 36 px disc with a kind icon (town, address pin, stop, clock, star, home, work), name 16/600, area 14, distance at the far end. Dividers start under the text.
- States in words: searching, no results, busy, offline, error; hint that the keyboard's search key searches wider.
- The same component is reused for setting home/work and saving a place (title above, no saved list).

## 2.5 Planning (trip sheet)

`TripSheet.svelte`. Three sizes: smallest = content height (401 px of 852 in the sample; nominal 22 %), half = 55 % or smallest + 200 px, full = 92 %. Drag, or tap the handle to step. 250 ms ease-out.

**Smallest size**
- Destination name 24/700 (one line, ellipsis); round X (cancels the destination).
- Main card: duration 28/700; "66 ק״מ · הגעה 16:25" 14 secondary; button "יציאה" 92 × 56, radius 18, 18/700, accent.
- Verdict row under a divider: 28 px level badge + one sentence, 16/600.
- Optional notes (14 secondary): stronger gusts possible; freeway note; weather unavailable.
- If the verdict is orange or red: up to two suggestion pills (leave later; other route) and "כדאי לבדוק שוב לפני היציאה".
- Two pills that open content in place: "יציאה: עכשיו" and "2 מסלולים".

**Opened parts**
- *Departure:* a **native browser range input** (now to +3 h, 10-minute steps), a small green mark on the best time, link "החלון הטוב ביותר: 18:00". The radar follows the chosen time.
- *Routes:* a row per route with radio dot, duration, distance, one comparison tag, 22 px badge and a 6 px mini timeline.

**Below**
- Card: timeline bar (12 px high, by arrival time, coloured by level; unknown = diagonal stripes; 4 time ticks), "מוצא" / destination, then one row per hazard section: 28 px badge, cause and place 16/600, then time, speed, confidence and source in 14 px. Official warnings show their full text. Rain rows have an expandable chance of rain.
- "נתונים": max gust, max crosswind, rain total, temperature range (2 × 2).
- "מקורות · נבדק עכשיו", folded; the official credit (12 px) always visible.

**States:** locating; loading route; no origin, busy, offline, no route, error (each with retry); weather loading (hollow dot + "טוען תחזית…"); weather missing (route without colours).

## 2.6 Riding

`src/ui/ride/RideScreen.svelte`. Text ≥ 24 px and targets ≥ 64 px, except the 12 px credit. Sizes at 393 px [MEASURED]:

| Element | Size | Content and behaviour |
|---|---|---|
| Turn card | 369 × 117, 12 px from the edges, radius 28 | 72 px arrow; distance 52/700; unit 24; road name 24/600, up to 2 lines |
| "ואז" band | +53 high, inside the same card, fill colour | Word under the big arrow, 36 px arrow under the road name. Only for close turns |
| Notice card | 369 × 61 | Replaces the turn card: waiting for GPS, off the route, approximate location |
| Message card | under the turn card | Better route offered (button), no Hebrew voice, screen will not stay on |
| Speed-limit sign | 64 × 64 + 2 px white line | Round Israeli sign, red ring 7 px `#C8102E`. Only where the limit is known |
| My speed | pill | Off by default |
| Sound, map buttons | 64 × 64 circles, 36 px icons, right edge | Sound cycles all → alerts only → silent and shows the mode's name for 2.5 s; map = whole route ⇄ follow |
| Bottom sheet | full width, 280 px high in the sample | Contains the rows below, 12 px apart |
| Hazard card | 369 × 98 min | 52 px badge; cause 24/600; second line: distance and time, or "עכשיו, בקטע הזה". Green: 28 px dot + "אין סיכון משמעותי ב־45 הדקות הקרובות" |
| Rain row | inside the hazard card | 40 px drop + "גשם בעוד כ־20 דק׳" |
| Age and gust notes | 24 px secondary | Old forecast, old radar, stronger gusts possible |
| Arrival strip | 369 × 80 target | Arrival, remaining time, remaining distance: 32/700 over 24 px labels; 44 px chevron |
| Opened strip | two buttons 66 high | "עצירת ניווט", "שיתוף" |

**Interaction while moving.** Above 10 km/h every control needs a 500 ms press (a fill grows from the right). A short tap shows "לחיצה ארוכה" for 2 s. Can be switched off. [CODE `HoldButton.svelte`, `navigation/ride.ts`]

**Arrival** is automatic at 30 m: sheet 393 × 514 with "הגעת ליעד", destination, a card of up to five rows (time, distance, rain, max gust, warnings), notes, and "סיום" (369 × 64).

## 2.7 Settings

`src/ui/settings/`. A list that fits one screen, and a page per subject. Header: title 24/700 with a round X (list) or round back arrow (page).

- **List:** vehicle card (58 px disc, mode, engine and sensitivity), then 7 rows with a 30 px blue icon tile (grey for "about"), name, current value, chevron.
- **Vehicle:** 4 mode tiles; engine size ▸ page; electric; wind sensitivity 1–5; own limits ▸ page.
- **Sound and alerts:** mode (list with ticks), volume (3-part track), what is spoken (3 switches), how far ahead (± steppers), voice test.
- **Route preferences:** avoid tolls, unpaved, highways; "vehicle does not reach 60 km/h".
- **Ride screen:** 3D/flat, keep screen on, speed-limit sign, my speed, lock while riding.
- **Colours and accessibility:** theme (by the sun / phone / light / dark), high contrast, level shapes, accessible colours.
- **Radar and warnings:** visibility, colours (blue / official), warning areas.
- **Saved places:** home, work, saved, add, clear search history.
- **About:** disclaimer, sources, credit, phone advice, phone check, delete all data (with confirmation), version.

## 2.8 First run

`FirstRun.svelte`, sheet from the bottom, 4 steps with progress dots: welcome (84 px app icon, disclaimer), vehicle and engine, location permission (84 px symbol, privacy text), home and work. Skips the location step when permission already exists.

## 2.9 Phone check page

`src/check/CheckPage.svelte`, opened from About or `/?check`. A temporary diagnostic tool. It still has the older look (older surface colours, outlined buttons) and is meant to be removed. [CODE comment] Not part of a redesign.

## 2.10 Notifications

There are **no system or push notifications, toasts or vibration**. All messages are inside the screens above. Spoken alerts and two tones (one for turns, one for hazards, used when the phone has no Hebrew voice) are the only other channel. [CODE `src/voice/speaker.ts`; no use of vibration found]


---

# 3. Map and navigation specification

## 3.1 Engine and base style

- MapLibre GL JS 5.24.1 (WebGL 2), vector tiles from OpenFreeMap (OpenMapTiles schema, data to zoom 14), no raster layers. [CODE `src/map/createMap.ts`, `style.ts`]
- Two base styles stored in the project and adjusted at start: OpenFreeMap **Positron** (day) and **Dark** (night), `src/map/styles/*.json`. Adjustments in code: Hebrew names first (`name:he`, else `name`), US road shields removed, background colour from the tokens, street names recoloured, a 3D building layer added.
- Map fonts are **Noto Sans** (from the tile server), not Heebo. Labels do not follow the phone's text size.
- Opening view: 34.85, 31.75, zoom 7 (the whole country). Choosing my position or a place: zoom 15.
- Idle map: pan, zoom, rotate and tilt by touch are all enabled. There is no compass or "north up" button. [CODE: only the two buttons of 2.2 exist]

## 3.2 Layer order, bottom to top

Enforced in code after every style or radar change (`src/map/layerOrder.ts`), and tested.

1. Base map without names (including flat and 3D buildings)
2. `radar`
3. `warnings-fill`
4. `route-alt-casing`, `route-alt`
5. `route-hairline`, `route-casing`, `route-risk`, `route-line`, `route-travelled`
6. All names: places, streets, road numbers
7. `position` (accuracy circle)
8. HTML markers: start, hazard badges, destination (1), my position (2)
9. Interface (section 2.1)

Option "radar above the route" moves the radar between 5 and 6.

## 3.3 Route

| Part | Width px | Day | Night | Opacity |
|---|---|---|---|---|
| Outer hairline | 14 | `#1C1F24` | none | 0.55 |
| Casing | 12 | `#FFFFFF` | `#0C0C0C` | 1 |
| Risk edge (only on yellow or worse) | 14 | level colour | level colour | 0.85 |
| Route line | 8 | `#0088FF` | `#0091FF` | 1 |
| Ridden part (covers all the above) | 14 | `#C3C8CE` | `#3A3F46` | 1 |
| Alternative: casing / line | 8 / 5 | `#6B737D` / `#A3AAB3` | `#0C0C0C` / `#8A929C` | 1 |

Round joins and caps. Widths are constant at every zoom. The risk edge is visible as about 3 px on each side of the blue line. Green sections have no edge, and unchecked sections look the same as green ones on the map. [CODE `routeLayers.ts`] Tapping an alternative selects it (10 px tolerance).

Fitting a route: padding 120 top, 320 bottom, 40 sides, 600 ms; once per set of routes. [CODE `FIT_PADDING`]

## 3.4 Markers

| Marker | Size | Look | Behaviour |
|---|---|---|---|
| My position, idle | 64 px box; dot radius 7.5, white ring to 11, thin line at 12.5 | Accent dot; 72° heading cone at 32 % when a heading exists | Upright; accuracy circle below at 12 % |
| My position, riding | 52 px wide, 52 px high flat, 104 px high at 60° tilt | Accent arrow with a notch, 3.8 px white outline, 6.5 px dark hairline | Lies on the map, turns with the heading, glides between GPS fixes |
| Position uncertain | same | Turns grey (`#A3AAB3` / `#8A929C`) | After 10 s without a fix (idle), or poor GPS (riding) |
| Destination | 36 × 46 | Violet drop `#6B5CFF → #4B3BD9`, white disc with a flag; outline white / near-black | Always upright, above badges |
| Start | 18 × 18 | Circle with a 3 px ring | Under the position marker at the start |
| Hazard badge | 34 (planning), 46 (riding), 40 (whole route), plus pointer | Section 3.5 | Section 3.5 |

Saved places are **not** drawn on the map. [CODE: no such marker exists]

## 3.5 Hazard badges on the route (`hazardBadges.ts`, `hazardMarkers.ts`)

- One at the start of each hazard section, its point exactly where the coloured edge begins. A drop shape in the level colour with the cause glyph; official warnings add a small "IMS" tag.
- Rules: never over my position or the destination pin; where two would collide the worse one stays; the same kind closer than two widths merges into one; they separate on zooming in. While riding only hazards still ahead are shown, and none when off the route.
- Consequence: a hazard that starts near the destination is hidden until the rider zooms in. [SEEN]
- Not interactive; taps pass through to the map.

## 3.6 Camera while riding (`navigation/camera.ts`, `map/rideCamera.ts`)

| Situation | Behaviour |
|---|---|
| Moving | 60° tilt, heading up, about 20 s of road ahead (at least 150 m), zoom 13–18 |
| Below 5 km/h for more than 5 s | Flat |
| From 150 m before a roundabout or two close turns | Flat until passed |
| Setting "always flat" | Flat, still heading up |
| Arrow position | 70 px above the bottom sheet |
| Smoothing time constants | zoom 900 ms, tilt 350 ms, bearing 300 ms |
| Whole route | Flat, north up, fitted between the cards (24 px extra; 100 px on the right for the buttons) |

Map gestures are disabled while riding. 3D buildings are on, 70 % opacity, from zoom 14. With "reduce motion" the view moves once per GPS fix instead of gliding.

## 3.7 Base map layers: day (OpenFreeMap Positron, adjusted)

| # | Layer id | Type | Zoom | Colour | Width / size | Opacity |
|---|---|---|---|---|---|---|
| 0 | `background` | background | – | #F2F3F0 |  |  |
| 1 | `park` | fill | – | rgb(230, 233, 229) |  |  |
| 2 | `water` | fill | – | rgb(194, 200, 202) |  |  |
| 3 | `landcover_ice_shelf` | fill | –8 | hsl(0,0%,98%) |  | 0.7 |
| 4 | `landcover_glacier` | fill | –8 | hsl(0,0%,98%) |  | `["interpolate",["linear"],["zoom"],0,1,8,0.5]` |
| 5 | `landuse_residential` | fill | –16 | rgb(234, 234, 230) |  | `["interpolate",["exponential",0.6],["zoom"],8,0.8,9,0.6]` |
| 6 | `landcover_wood` | fill | 10– | rgb(220,224,220) |  | `["interpolate",["linear"],["zoom"],8,0,12,1]` |
| 7 | `waterway` | line | – | hsl(195,17%,78%) |  |  |
| 8 | `building` | fill | 12– | rgb(234, 234, 229) |  |  |
| 9 | `buildings-3d` | fill-extrusion | 14– | rgb(234, 234, 229) |  | 0.7 |
| 10 | `tunnel_motorway_casing` | line | 6– | rgb(213, 213, 213) | `["interpolate",["exponential",1.4],["zoom"],5.8,0,6,3,20,40]` | 1 |
| 11 | `tunnel_motorway_inner` | line | 6– | rgb(234,234,234) | `["interpolate",["exponential",1.4],["zoom"],4,2,6,1.3,20,30]` |  |
| 12 | `aeroway-taxiway` | line | 12– | hsl(0,0%,88%) | `["interpolate",["exponential",1.55],["zoom"],13,1.8,20,20]` | 1 |
| 13 | `aeroway-runway-casing` | line | 11– | hsl(0,0%,88%) | `["interpolate",["exponential",1.5],["zoom"],11,6,17,55]` | 1 |
| 14 | `aeroway-area` | fill | 4– | rgba(255, 255, 255, 1) |  | `["interpolate",["linear"],["zoom"],13,0,14,1]` |
| 15 | `aeroway-runway` | line | 11– | rgba(255, 255, 255, 1) | `["interpolate",["exponential",1.5],["zoom"],11,4,17,50]` | 1 |
| 16 | `road_area_pier` | fill | – | rgb(242,243,240) |  |  |
| 17 | `road_pier` | line | – | rgb(242,243,240) | `["interpolate",["exponential",1.2],["zoom"],15,1,17,4]` |  |
| 18 | `highway_path` | line | – | rgb(234, 234, 234) | `["interpolate",["exponential",1.2],["zoom"],13,1,20,10]` | 0.9 |
| 19 | `highway_minor` | line | 8– | hsl(0,0%,88%) | `["interpolate",["exponential",1.55],["zoom"],13,1.8,20,20]` | 0.9 |
| 20 | `highway_major_casing` | line | 11– | rgb(213, 213, 213) | `["interpolate",["exponential",1.3],["zoom"],10,3,20,23]` |  |
| 21 | `highway_major_inner` | line | 11– | #fff | `["interpolate",["exponential",1.3],["zoom"],10,2,20,20]` |  |
| 22 | `highway_major_subtle` | line | –11 | hsla(0,0%,85%,0.69) | 2 |  |
| 23 | `highway_motorway_casing` | line | 6– | rgb(213, 213, 213) | `["interpolate",["exponential",1.4],["zoom"],5.8,0,6,3,20,40]` | 1 |
| 24 | `highway_motorway_inner` | line | 6– | `["interpolate",["linear"],["zoom"],5.8,"hsla(0,0%,85%,0.53)",6,"#fff"]` | `["interpolate",["exponential",1.4],["zoom"],4,2,6,1.3,20,30]` |  |
| 25 | `highway_motorway_subtle` | line | –6 | hsla(0,0%,85%,0.53) | `["interpolate",["exponential",1.4],["zoom"],4,2,6,1.3]` |  |
| 26 | `railway_transit` | line | 16– | #dddddd | 3 |  |
| 27 | `railway_transit_dashline` | line | 16– | #fafafa | 2 |  |
| 28 | `railway_service` | line | 16– | #dddddd | 3 |  |
| 29 | `railway_service_dashline` | line | 16– | #fafafa | 2 |  |
| 30 | `railway` | line | 13– | #dddddd | `["interpolate",["exponential",1.3],["zoom"],16,3,20,7]` |  |
| 31 | `railway_dashline` | line | 13– | #fafafa | `["interpolate",["exponential",1.3],["zoom"],16,2,20,6]` |  |
| 32 | `highway_motorway_bridge_casing` | line | 6– | rgb(213, 213, 213) | `["interpolate",["exponential",1.4],["zoom"],5.8,0,6,5,20,45]` | 1 |
| 33 | `highway_motorway_bridge_inner` | line | 6– | `["interpolate",["linear"],["zoom"],5.8,"hsla(0,0%,85%,0.53)",6,"#fff"]` | `["interpolate",["exponential",1.4],["zoom"],4,2,6,1.3,20,30]` |  |
| 34 | `boundary_3` | line | 8– | hsl(0,0%,70%) | `["interpolate",["linear",1],["zoom"],7,1,11,2]` |  |
| 35 | `boundary_2` | line | – | hsl(0,0%,70%) | `["interpolate",["linear"],["zoom"],3,1,5,1.2,12,3]` | `["interpolate",["linear"],["zoom"],0,0.4,4,1]` |
| 36 | `boundary_disputed` | line | – | hsl(0,0%,70%) | `["interpolate",["linear"],["zoom"],3,1,5,1.2,12,3]` |  |
| 37 | `waterway_line_label` | symbol | 10– | hsl(0,0%,66%) halo rgba(255,255,255,0.7) 1.5 | 14 |  |
| 38 | `water_name_point_label` | symbol | – | #495e91 halo rgba(255,255,255,0.7) 1.5 | `["interpolate",["linear"],["zoom"],0,10,8,14]` |  |
| 39 | `water_name_line_label` | symbol | – | #495e91 halo rgba(255,255,255,0.7) 1.5 | 14 |  |
| 40 | `highway-name-path` | symbol | 15.5– | #5B6672 halo #F2F3F0 2 | `["interpolate",["linear"],["zoom"],13,12,14,13]` |  |
| 41 | `highway-name-minor` | symbol | 15– | #5B6672 halo #F2F3F0 2 | `["interpolate",["linear"],["zoom"],13,12,14,13]` |  |
| 42 | `highway-name-major` | symbol | 12.2– | #5B6672 halo #F2F3F0 2 | `["interpolate",["linear"],["zoom"],13,12,14,13]` |  |
| 43 | `highway-shield-non-us` | symbol | 11– |  | 10 |  |
| 44 | `airport` | symbol | 11– | #666 halo #ffffff 1 | 12 |  |
| 45 | `label_other` | symbol | 8– | #333 halo #fff 1 | `["interpolate",["linear"],["zoom"],8,9,12,10]` |  |
| 46 | `label_village` | symbol | 9– | #000 halo #fff 1 | `["interpolate",["exponential",1.2],["zoom"],7,10,11,12]` |  |
| 47 | `label_town` | symbol | 6– | #000 halo #fff 1 | `["interpolate",["exponential",1.2],["zoom"],7,12,11,14]` |  |
| 48 | `label_state` | symbol | 5–8 | #333 halo #fff 1 | `["interpolate",["linear"],["zoom"],5,10,8,14]` |  |
| 49 | `label_city` | symbol | 3– | #000 halo #fff 1 | `["interpolate",["exponential",1.2],["zoom"],4,11,7,13,11,18]` |  |
| 50 | `label_city_capital` | symbol | 3– | #000 halo #fff 1 | `["interpolate",["exponential",1.2],["zoom"],4,12,7,14,11,20]` |  |
| 51 | `label_country_3` | symbol | 2–9 | #000 halo #fff 1 | `["interpolate",["linear"],["zoom"],3,9,7,17]` |  |
| 52 | `label_country_2` | symbol | –9 | #000 halo #fff 1 | `["interpolate",["linear"],["zoom"],2,9,5,17]` |  |
| 53 | `label_country_1` | symbol | –9 | #000 halo #fff 1 | `["interpolate",["linear"],["zoom"],1,9,4,17]` |  |

## 3.8 Base map layers: night (OpenFreeMap Dark, adjusted)

| # | Layer id | Type | Zoom | Colour | Width / size | Opacity |
|---|---|---|---|---|---|---|
| 0 | `background` | background | – | #0C0C0C |  |  |
| 1 | `water` | fill | – | rgb(27 ,27 ,29) |  |  |
| 2 | `landcover_ice_shelf` | fill | –8 | rgb(12,12,12) |  | 0.7 |
| 3 | `landcover_glacier` | fill | –8 | hsl(0,1%,2%) |  | `["interpolate",["linear"],["zoom"],0,1,8,0.5]` |
| 4 | `landuse_residential` | fill | –9 | hsl(0,2%,5%) |  | 0.4 |
| 5 | `landcover_wood` | fill | 10– | rgb(32,32,32) |  | `["interpolate",["exponential",0.3],["zoom"],8,0,10,0.8,13,0.4]` |
| 6 | `landuse_park` | fill | – | rgb(32,32,32) |  |  |
| 7 | `waterway` | line | – | rgb(27 ,27 ,29) |  |  |
| 8 | `water_name` | symbol | – | hsla(0,0%,0%,0.7) halo hsl(0,0%,27%)  | 12 |  |
| 9 | `building` | fill | 12– | rgb(10,10,10) |  |  |
| 10 | `buildings-3d` | fill-extrusion | 14– | rgb(10,10,10) |  | 0.7 |
| 11 | `aeroway-taxiway` | line | 12– | #181818 | `["interpolate",["exponential",1.55],["zoom"],13,1.8,20,20]` | 1 |
| 12 | `aeroway-runway-casing` | line | 11– | rgba(60,60,60,0.8) | `["interpolate",["exponential",1.5],["zoom"],11,5,17,55]` | 1 |
| 13 | `aeroway-area` | fill | 4– | #000 |  | 1 |
| 14 | `aeroway-runway` | line | 11– | #000 | `["interpolate",["exponential",1.5],["zoom"],11,4,17,50]` | 1 |
| 15 | `road_area_pier` | fill | – | rgb(12,12,12) |  |  |
| 16 | `road_pier` | line | – | rgb(12,12,12) | `["interpolate",["exponential",1.2],["zoom"],15,1,17,4]` |  |
| 17 | `highway_path` | line | – | rgb(27 ,27 ,29) | `["interpolate",["exponential",1.2],["zoom"],13,1,20,10]` | 0.9 |
| 18 | `highway_minor` | line | 8– | #181818 | `["interpolate",["exponential",1.55],["zoom"],13,1.8,20,20]` | 0.9 |
| 19 | `highway_major_casing` | line | 11– | rgba(60,60,60,0.8) | `["interpolate",["exponential",1.3],["zoom"],10,3,20,23]` |  |
| 20 | `highway_major_inner` | line | 11– | hsl(0,0%,7%) | `["interpolate",["exponential",1.3],["zoom"],10,2,20,20]` |  |
| 21 | `highway_major_subtle` | line | 6–11 | #2a2a2a | `["interpolate",["linear"],["zoom"],6,0,8,2]` |  |
| 22 | `highway_motorway_casing` | line | 6– | rgba(60,60,60,0.8) | `["interpolate",["exponential",1.4],["zoom"],5.8,0,6,3,20,40]` | 1 |
| 23 | `highway_motorway_inner` | line | 6– | `["interpolate",["linear"],["zoom"],5.8,"hsla(0,0%,85%,0.53)",6,"#000"]` | `["interpolate",["exponential",1.4],["zoom"],4,2,6,1.3,20,30]` |  |
| 24 | `road_oneway` | symbol | 15– |  |  |  |
| 25 | `road_oneway_opposite` | symbol | 15– |  |  |  |
| 26 | `highway_motorway_subtle` | line | –6 | #181818 | `["interpolate",["exponential",1.4],["zoom"],4,2,6,1.3]` |  |
| 27 | `railway_transit` | line | 16– | rgb(35,35,35) | 3 |  |
| 28 | `railway_transit_dashline` | line | 16– | rgb(12,12,12) | 2 |  |
| 29 | `railway_minor` | line | 16– | rgb(35,35,35) | 3 |  |
| 30 | `railway_minor_dashline` | line | 16– | rgb(12,12,12) | 2 |  |
| 31 | `railway` | line | 13– | rgb(35,35,35) | `["interpolate",["exponential",1.3],["zoom"],16,3,20,7]` |  |
| 32 | `railway_dashline` | line | 13– | rgb(12,12,12) | `["interpolate",["exponential",1.3],["zoom"],16,2,20,6]` |  |
| 33 | `highway_name_other` | symbol | – | #9AA6B3 halo #0C0C0C 2 | 10 |  |
| 34 | `highway_name_motorway` | symbol | – | #9AA6B3 halo #0C0C0C 2 | 10 |  |
| 35 | `boundary_state` | line | – | hsl(0,0%,21%) | `["interpolate",["exponential",1.3],["zoom"],3,1,22,15]` | 1 |
| 36 | `boundary_country_z0-4` | line | –5 | hsl(0,0%,23%) | `["interpolate",["exponential",1.1],["zoom"],3,1,22,20]` | 1 |
| 37 | `boundary_country_z5-` | line | 5– | hsl(0,0%,23%) | `["interpolate",["exponential",1.1],["zoom"],3,1,22,20]` | 1 |
| 38 | `place_other` | symbol | –14 | rgb(101,101,101) halo rgba(0,0,0,0.7) 1 | 10 |  |
| 39 | `place_suburb` | symbol | –15 | rgb(101,101,101) halo rgba(0,0,0,0.7) 1 | 10 |  |
| 40 | `place_village` | symbol | –14 | rgb(101,101,101) halo rgba(0,0,0,0.7) 1 | 10 |  |
| 41 | `place_town` | symbol | –15 | rgb(101,101,101) halo rgba(0,0,0,0.7) 1 | 10 |  |
| 42 | `place_city` | symbol | –14 | rgb(101,101,101) halo rgba(0,0,0,0.7) 1 | 10 |  |
| 43 | `place_city_large` | symbol | –12 | rgb(101,101,101) halo rgba(0,0,0,0.7) 1 | 14 |  |
| 44 | `place_state` | symbol | –12 | rgb(101,101,101) halo rgba(0,0,0,0.7) 1 | 10 |  |
| 45 | `place_country_other` | symbol | –8 | rgb(101,101,101) halo rgba(0,0,0,0.7) 1.4 | `["interpolate",["linear"],["zoom"],0,9,1,11]` |  |
| 46 | `place_country_minor` | symbol | –8 | rgb(101,101,101) halo rgba(0,0,0,0.7) 1.4 | `["interpolate",["linear"],["zoom"],0,10,6,12]` |  |
| 47 | `place_country_major` | symbol | –6 | rgb(101,101,101) halo rgba(0,0,0,0.7) 1.4 | `["interpolate",["exponential",1.4],["zoom"],0,10,3,12,4,14]` |  |

**Reading of these values.** By day, roads are white on a light grey ground, separated mainly by thin `rgb(213,213,213)` edges; motorways and major roads are the same white and differ only in width. By night, motorways are **black** (`#000`) on near-black (`#0C0C0C`) with a grey edge, and minor roads are `#181818`. Day names use black text of 10–20 px; night place names use `rgb(101,101,101)` at 10–14 px.

---

# 4. Rain radar specification

## 4.1 Data

- Source: Israel Meteorological Service (IMS) radar, a 940 × 940 picture about every 5 minutes, through the project's own server. About two hours of frames. Fallback: RainViewer, resampled to the same grid. [CODE `src/radar/`]
- Each pixel becomes one of 16 rain classes. A motion field calculated on the phone moves the newest frame forward for a **forecast of 60 minutes in 5-minute steps**. The forecast is at a quarter of the resolution (235 × 235), so it looks softer. [SEEN]
- Delay: a frame usually appears about 7–15 minutes after its time [DOC `docs/ALGORITHMS.md`].

## 4.2 Rendering (`src/map/radarLayer.ts`)

A custom WebGL 2 layer. The class field is smoothed (bicubic B-spline), then cut back into **crisp, anti-aliased steps between classes**, so it reads as flat shapes with clear edges, not as a blurred cloud. Between two real frames the cells are moved along the motion field, with a cross-fade where the two disagree.

Global opacity, automatic only: day 0.75, night 0.60, riding 0.50. It multiplies the class opacity below. The forecast is also faded to 55 % and lose 35 % of their colour toward +60 minutes.

## 4.3 Intensity scale

| Class | ≥ mm/h | IMS colour | Blue bin | Day colour · opacity | Night colour · opacity |
|---|---|---|---|---|---|
| 1 | 0.1 | `#0165ef` | 1 | `#9ED8EE` · 0.6 | `#163A52` · 0.55 |
| 2 | 0.2 | `#00c3c9` | 1 | `#9ED8EE` · 0.6 | `#163A52` · 0.55 |
| 3 | 0.7 | `#00a09b` | 1 | `#9ED8EE` · 0.6 | `#163A52` · 0.55 |
| 4 | 1.2 | `#008c4d` | 2 | `#4FB0E0` · 0.68 | `#1F5F8A` · 0.6375 |
| 5 | 2 | `#00b02c` | 2 | `#4FB0E0` · 0.68 | `#1F5F8A` · 0.6375 |
| 6 | 4 | `#01d31c` | 3 | `#1E7FD0` · 0.77 | `#2F86C4` · 0.725 |
| 7 | 6 | `#12f218` | 3 | `#1E7FD0` · 0.77 | `#2F86C4` · 0.725 |
| 8 | 9 | `#7cff21` | 4 | `#2247A8` · 0.84 | `#62AEEA` · 0.8125 |
| 9 | 13 | `#fefd19` | 4 | `#2247A8` · 0.84 | `#62AEEA` · 0.8125 |
| 10 | 18 | `#ffcf00` | 4 | `#2247A8` · 0.84 | `#62AEEA` · 0.8125 |
| 11 | 24 | `#ffa800` | 5 | `#3A1D7A` · 0.92 | `#B5DDFF` · 0.9 |
| 12 | 30 | `#ff7d01` | 5 | `#3A1D7A` · 0.92 | `#B5DDFF` · 0.9 |
| 13 | 40 | `#fb3f00` | 5 | `#3A1D7A` · 0.92 | `#B5DDFF` · 0.9 |
| 14 | 50 | `#e10a12` | 5 | `#3A1D7A` · 0.92 | `#B5DDFF` · 0.9 |
| 15 | 100 | `#d00078` | 5 | `#3A1D7A` · 0.92 | `#B5DDFF` · 0.9 |
| 16 | 200 | `#ff00fe` | 5 | `#3A1D7A` · 0.92 | `#B5DDFF` · 0.9 |

Two palettes: **blue** (default, 5 bins) and **official IMS** (16 colours, same opacities). By day stronger rain is darker and shifts to violet; by night stronger rain is **lighter**. The direction of the scale is therefore reversed between the themes.

## 4.4 Time and controls (`RadarBar.svelte`, `radar/timing.ts`)

- The loop starts by itself on the idle map: 1.2 s per 5-minute step, 1.5 s hold on "now", then the forecast, 1 s hold, 0.6 s fade.
- Label states: "15:15 · לפני 16 דק׳" (real), "≈14:15 · אינטרפולציה" (between frames), "תחזית · 16:15" (forecast); the last two are lighter. Over 15 minutes old the age is shown; over 30 minutes "מכ״ם לא מעודכן".
- Scrubber: 4 px track, 14 px knob, 32 px touch height; filled from the right (the past) to the left. It has no mark for "now" and no visible boundary between observation and forecast. [SEEN]
- Legend: 5 steps of 14 × 8 px (16 with the IMS palette). **No numbers, units or words.** It is hidden from screen readers.
- Planning: no loop and no scrubber; the radar shows the chosen departure time, "לפי שעת היציאה".
- Riding: the newest observed frame only, no loop and no bar. Over 15 minutes old, its age is written in the bottom sheet; over 30 minutes it is hidden.

## 4.5 Visibility

"Auto" (default) shows the radar only when there is rain within 20 km of me or of the route. "Always" and "never" are options in two places, the layers dialog and the settings.

## 4.6 Coexistence with the route

The radar lies under the route, so the white (day) or black (night) casing is what separates them. The contrast of the blue route against the five blue bins of 4.3 is 2.7, 2.1, 1.5, **1.0**, 1.5 by day (light to heavy) and 5.4, 4.5, 3.3, 2.2, 1.3 by night. By day the casing carries the separation almost entirely from bin 3 up. [MEASURED]

## 4.7 Other weather, and where each appears

| Phenomenon | Verdict / list | Route edge + badge | Ride card | Voice | Map layer |
|---|---|---|---|---|---|
| Gusts | yes, km/h | yes | yes | orange, red | no |
| Crosswind | yes, km/h | yes | yes | orange, red | no |
| Rain, heavy rain | yes, chance % | yes | yes + rain row | yes | radar |
| First rain, wet road | yes | yes | yes | by level | no |
| Thunderstorm | yes | yes | yes | by level | no |
| Low visibility | yes, distance | yes | yes | by level | no |
| Possible ice | yes | yes | yes | by level | no |
| Low sun (glare) | yes | yes | yes | by level | no |
| Official IMS warnings: wind, flash flood, snow, flooding, frost, thunderstorms, reduced visibility, mountain mist, heavy rainfall | yes, with text | yes, "IMS" tag | yes, "IMS" tag | yes | optional areas, 16 % fill |
| Temperature | range only | no | no | no | no |
| Heat | **not implemented**; a glyph exists and is unused | – | – | – | – |
| Live wind arrows, current conditions | **not implemented** | – | – | – | – |

Levels: green (no significant risk), yellow, orange, red, and "not known" (hollow ring or stripes). All limits are provisional and are marked so in the app.

---

# 5. Complete visual design inventory

## 5.1 Colour tokens

Source of truth: `src/design/tokens.ts`. Components use CSS variables only; a test refuses literal colours in components.

| Token | Light | Dark |
|---|---|---|
| `surface1` | `#FFFFFF` | `#1E2128` |
| `surface2` | `#F4F5F7` | `#16181D` |
| `sheet` | `#F2F2F6` | `#1C1C1F` |
| `card` | `#FFFFFF` | `#27282D` |
| `fill` | `#E4E5EA` | `#34363C` |
| `separator` | `#E1E2E7` | `#3C3E45` |
| `text` | `#1C1F24` | `#F5F7FA` |
| `textSecondary` | `#5B6672` | `#9AA6B3` |
| `accent` | `#0A66E8` | `#4D8DFF` |
| `onAccent` | `#FFFFFF` | `#1C1F24` |
| `routeBlue` | `#0088FF` | `#0091FF` |
| `routeCasing` | `#FFFFFF` | `#0C0C0C` |
| `routeHairline` | `#1C1F24` | `null` |
| `routeHairlineAlpha` | `0.55` | `0` |
| `routeTravelled` | `#C3C8CE` | `#3A3F46` |
| `altRoute` | `#A3AAB3` | `#8A929C` |
| `altRouteCasing` | `#6B737D` | `#0C0C0C` |
| `pin.from` | `#6B5CFF` | `#6B5CFF` |
| `pin.to` | `#4B3BD9` | `#4B3BD9` |
| `pin.outline` | `#FFFFFF` | `#0C0C0C` |
| `pin.flag` | `#4B3BD9` | `#4B3BD9` |
| `startFill` | `#FFFFFF` | `#1E2128` |
| `startRing` | `#1C1F24` | `#F5F7FA` |
| `positionRing` | `#FFFFFF` | `#FFFFFF` |
| `positionHairline.colour` | `#1C1F24` | `#F5F7FA` |
| `positionHairline.alpha` | `0.55` | `0.3` |
| `risk.default.green` | `#34C759` | `#30D158` |
| `risk.default.yellow` | `#FFCC00` | `#FFD600` |
| `risk.default.orange` | `#FF8D28` | `#FF9230` |
| `risk.default.red` | `#FF383C` | `#FF4245` |
| `risk.highContrast.green` | `#008932` | `#4AD968` |
| `risk.highContrast.yellow` | `#A16A00` | `#FEDF43` |
| `risk.highContrast.orange` | `#C55300` | `#FFA056` |
| `risk.highContrast.red` | `#E9152D` | `#FF6165` |
| `risk.accessible.green` | `#137047` | `#4CC38A` |
| `risk.accessible.yellow` | `#F2C200` | `#FFF08A` |
| `risk.accessible.orange` | `#EB8A2A` | `#FF8C1A` |
| `risk.accessible.red` | `#6E0F3A` | `#D62A6E` |
| `glyphOn.default.yellow` | `#1C1F24` | `#1C1F24` |
| `glyphOn.default.orange` | `#1C1F24` | `#1C1F24` |
| `glyphOn.default.red` | `#FFFFFF` | `#FFFFFF` |
| `glyphOn.highContrast.yellow` | `#1C1F24` | `#1C1F24` |
| `glyphOn.highContrast.orange` | `#1C1F24` | `#1C1F24` |
| `glyphOn.highContrast.red` | `#FFFFFF` | `#1C1F24` |
| `glyphOn.accessible.yellow` | `#1C1F24` | `#1C1F24` |
| `glyphOn.accessible.orange` | `#1C1F24` | `#1C1F24` |
| `glyphOn.accessible.red` | `#FFFFFF` | `#FFFFFF` |
| `badgeRing` | `#FFFFFF` | `#0C0C0C` |
| `radar` | `#9ED8EE #4FB0E0 #1E7FD0 #2247A8 #3A1D7A` | `#163A52 #1F5F8A #2F86C4 #62AEEA #B5DDFF` |
| `radarOpacity` | `0.6 0.68 0.77 0.84 0.92` | `0.55 0.6375 0.725 0.8125 0.9` |
| `mapBackground` | `#F2F3F0` | `#0C0C0C` |

Static values, the same in both themes:

- `typeScale`: `{"caption":12,"secondary":14,"body":16,"title":20,"navText":24,"eta":28,"navStat":32,"navNumerals":52}`
- `space`: `{"xxs":4,"xs":8,"s":12,"m":16,"l":24,"xl":32}`
- `radius`: `{"control":12,"card":18,"sheet":28,"pill":999}`
- `placeColours`: `{"home":"#0A66E8","work":"#8A5A3C","on":"#FFFFFF"}`
- `target`: `{"min":48,"navigation":64}`
- `roadSign`: `{"ring":"#C8102E","face":"#FFFFFF","ink":"#1C1F24"}`
- `highContrastSurfaces`: `{"light":{"surface1":"#FFFFFF","surface2":"#FFFFFF"},"dark":{"surface1":"#000000","surface2":"#000000"}}`
- `font`: `{"family":"'Heebo Variable', Heebo, system-ui, sans-serif","weight":{"regular":400,"semibold":600,"bold":700}}`

**Purpose by group**

| Group | Tokens |
|---|---|
| Action, position | `accent`, `onAccent` |
| Surfaces | `sheet` (panels) → `card` (groups) → `fill` (controls) → `separator` |
| Older surfaces | `surface1`, `surface2`: page background, unknown stripes, phone check page, start marker, browser colours |
| Text | `text`, `textSecondary` |
| Risk | `risk.default`, `risk.highContrast`, `risk.accessible`; `glyphOn.*` |
| Route | `routeBlue`, `routeCasing`, `routeHairline`, `routeTravelled`, `altRoute*` |
| Rain | `radar`, `radarOpacity` |
| Places | `placeColours` |
| Disabled | no token; opacity 0.4 (stepper), 0.55 (switch), 0.6 (main button) |
| Shadow | `--float`: `0 1px 10px rgba(0,0,0,0.2)` in both themes; a 1 px line in high contrast |

**Brand.** There is no separate brand colour. The app icon uses a blue gradient `#2E8BFF → #084EC4` that appears nowhere else.

## 5.2 Contrast, computed from the tokens [MEASURED]

Reference: WCAG AA is 4.5 for text and 3.0 for large text and interface parts.

| Pair | Light | Dark |
|---|---|---|
| text on sheet | 14.80 | 15.84 |
| text on card | 16.52 | 13.71 |
| secondary text on sheet | 5.24 | 6.86 |
| secondary text on card | 5.85 | 5.94 |
| secondary text on fill | 4.65 | 4.88 |
| on-accent on accent | 5.15 | 5.17 |
| accent on sheet | 4.61 | 5.32 |
| accent on card | 5.15 | 4.60 |
| fill on sheet (control edge) | 1.13 | 1.41 |
| fill on card (control edge) | 1.26 | 1.22 |
| card on sheet | 1.12 | 1.16 |
| separator on card | 1.29 | 1.38 |
| sheet on map background | 1.00 | 1.15 |
| risk green on card | 2.22 | 7.28 |
| risk green on map background | 1.99 | 9.68 |
| risk green beside route blue | 1.59 | 1.60 |
| risk yellow on card | 1.51 | 10.42 |
| risk yellow on map background | 1.36 | 13.85 |
| risk yellow beside route blue | 2.33 | 2.29 |
| risk orange on card | 2.31 | 6.59 |
| risk orange on map background | 2.07 | 8.76 |
| risk orange beside route blue | 1.52 | 1.45 |
| risk red on card | 3.57 | 4.28 |
| risk red on map background | 3.20 | 5.70 |
| risk red beside route blue | 1.01 | 1.06 |
| route blue on map background | 3.16 | 6.05 |
| route casing on map background | 1.11 | 1.00 |
| travelled on map background | 1.51 | 1.84 |
| alternative on map background | 2.10 | 6.22 |
| accent vs route blue | 1.46 | 1.01 |
| radar class 1 (composited at its own opacity) on map background | 1.16 (#CCE7EF) | 1.12 (#0F1B23) |
| route blue on radar class 1 | 2.72 | 5.41 |
| radar class 2 (composited at its own opacity) on map background | 1.48 (#9FD1E8) | 1.35 (#132C3C) |
| route blue on radar class 2 | 2.14 | 4.47 |
| radar class 3 (composited at its own opacity) on map background | 2.08 (#78B0DE) | 1.82 (#1B415C) |
| route blue on radar class 3 | 1.52 | 3.32 |
| radar class 4 (composited at its own opacity) on map background | 3.18 (#6F87C3) | 2.72 (#365B78) |
| route blue on radar class 4 | 1.01 | 2.22 |
| radar class 5 (composited at its own opacity) on map background | 4.88 (#735F9F) | 4.57 (#677D8F) |
| route blue on radar class 5 | 1.54 | 1.32 |

Additional pairs: high-contrast yellow with its dark glyph 3.60; high-contrast orange 3.63; white glyph on red 3.57 (day), 3.43 (night); night place names on the map 3.36; night street names 7.90; day street names 5.25; violet pin on the night map 2.73; work disc on the night sheet 2.92.

## 5.3 Typography

- Interface: **Heebo Variable**, self-hosted, Hebrew and Latin subsets, `font-display: swap`. Map: Noto Sans.
- Weights in use: 400, 600, 700. Base line height 1.4; ride screen 1.2; large numerals 1.0–1.1.
- Scale: 12 caption · 14 secondary · 16 body · 20 title · 24 navigation text and page titles · 28 ETA · 32 arrival strip · 52 turn distance. Emitted in `rem`. On the ride screen large text is capped by screen width and never goes under 24.
- Numbers: tabular figures everywhere. Speeds are rounded to 5 km/h, clock times to 5 minutes, distances to 50 m or 0.1 km.
- Right to left: `<html dir="rtl">`, logical CSS properties throughout. Clock times, signed numbers and Latin names are isolated left to right. Turn arrows and the map are never mirrored. Progress, timelines and scrubbers run from right to left. "Back" is an arrow to the right, "open" a chevron to the left.
- Abbreviations use Hebrew marks: ק״מ, דק׳, קמ״ש.

## 5.4 Shape, spacing, depth

Spacing grid 4, 8, 12, 16, 24, 32. Radii: 12 controls, 18 cards and main buttons, 28 sheets, full for pills and circles; icon tiles in settings use 8. One shadow level. No blur or transparency on any surface.

## 5.5 Components

| Component | File | Specification |
|---|---|---|
| Sheet | several | `sheet` colour, radius 28, shadow, 24 px handle zone |
| Card | `.card` in `styles/base.css` | `card` colour, radius 18, padding 12 × 16, no border |
| Round button | `.round` | 48 px circle, `fill` |
| Ride round button | `RideScreen` | 64 px circle, `sheet`, shadow |
| Main button | `.go`, `.primary`, `.done` | accent, radius 18, 56–64 high |
| Pill button | `.pill` | 48 high, `fill`, 16/600 |
| Text action row | `.action` | 54 high, accent text |
| Level badge | `LevelBadge.svelte` | circle in the level colour, 2 px ring + 1 px hairline, glyph 70 %; level 0 = 12 px dot; unknown = hollow dot; optional diamond / triangle |
| List row | `NavRow` | 54 high, 30 px tile, value, chevron |
| Choice list | `CheckList` | 50 high rows, accent tick |
| Choice track | `Segmented` | `fill` track, chosen part accent, radius 12, 48 high |
| Switch | `SwitchRow` | 52 × 32. Off: outline and small knob; on: accent and large knob; 150 ms |
| Stepper | `Stepper` | 48 px minus and plus, value between |
| Slider A | `RadarBar` | custom: 4 px track, 14 px knob |
| Slider B | `TripSheet` | **native browser slider** tinted with the accent |
| Timeline | `Timeline.svelte` | 12 px (6 compact), hard colour steps |
| Text input | search, numbers | pill (search), radius 12 (numbers), `fill` |
| Tooltip | none | not used |
| Progress | dots in first run; hold fill on ride buttons | no spinners; loading is written in words |

## 5.6 Motion

| What | Timing |
|---|---|
| Trip sheet height | 250 ms ease-out; follows the finger while dragged |
| First-run entrance | 250 ms, 24 px rise and fade |
| Switch, fold arrow | 150 ms |
| Hold to press | 500 ms linear fill |
| Route fit | 600 ms |
| Radar loop | section 4.4 |
| Ride camera and arrow | section 3.6 |

Settings pages, dialogs, search and the change to the ride screen have **no transition**. `prefers-reduced-motion` switches animation off globally.

---

# 6. Icon and graphic asset inventory

A picture of every asset below, drawn by the application's own code, is in section 11 (symbols board).

## 6.1 Interface icons

Library: Phosphor (`@phosphor-icons/core` 2.1.1, MIT), 256 × 256 viewBox, inlined as SVG in the text colour by `src/ui/Icon.svelte` from `src/ui/icons.ts`. Rule: things and places are *fill* weight, actions are *bold* line.

| Name in code | Phosphor file | Weight |
|---|---|---|
| `add` | `plus-bold.svg` | bold |
| `back` | `arrow-right-bold.svg` | bold |
| `collapse` | `caret-down-bold.svg` | bold |
| `expand` | `caret-up-bold.svg` | bold |
| `check` | `check-bold.svg` | bold |
| `close` | `x-bold.svg` | bold |
| `less` | `minus-bold.svg` | bold |
| `open` | `caret-left-bold.svg` | bold |
| `follow` | `gps-fix-bold.svg` | bold |
| `search` | `magnifying-glass-bold.svg` | bold |
| `settings` | `gear-six-bold.svg` | bold |
| `share` | `share-network-bold.svg` | bold |
| `address` | `map-pin-fill.svg` | fill |
| `alertsOnly` | `bell-ringing-fill.svg` | fill |
| `bicycle` | `bicycle-fill.svg` | fill |
| `car` | `car-fill.svg` | fill |
| `favourite` | `star-fill.svg` | fill |
| `info` | `info-fill.svg` | fill |
| `looks` | `sun-horizon-fill.svg` | fill |
| `roads` | `path-fill.svg` | fill |
| `home` | `house-fill.svg` | fill |
| `motorcycle` | `motorcycle-fill.svg` | fill |
| `myLocation` | `navigation-arrow-fill.svg` | fill |
| `overview` | `map-trifold-fill.svg` | fill |
| `pause` | `pause-fill.svg` | fill |
| `play` | `play-fill.svg` | fill |
| `recent` | `clock-fill.svg` | fill |
| `silent` | `speaker-x-fill.svg` | fill |
| `soundAll` | `speaker-high-fill.svg` | fill |
| `stop` | `stop-fill.svg` | fill |
| `stopPlace` | `bus-fill.svg` | fill |
| `town` | `buildings-fill.svg` | fill |
| `walk` | `person-simple-walk-fill.svg` | fill |
| `work` | `briefcase-fill.svg` | fill |

`rain` is the project's own glyph (24 × 24), reused so that rain looks the same everywhere.

| Used for | Sizes px |
|---|---|
| Map and bar buttons | 22 |
| Sheet buttons, field icons | 16–26 |
| Settings tiles / vehicle disc | 20 / 34 |
| Ride screen | 24–40 |
| First-run symbol | 44 |

## 6.2 Hazard glyphs

Custom, `src/ui/hazardGlyphs.json`, 24 × 24, `currentColor`, two drawings each (`badge` and a narrower `triangle`). Tested to be centred within 0.25 units.

| Glyph | Cause | Official warning types |
|---|---|---|
| `wind` | gusts | strong winds |
| `crosswind` | crosswind (windsock) | – |
| `rain` | rain | – |
| `heavyrain` | heavy rain | heavy rainfall |
| `slippery` | wet road | – |
| `firstrain` | first rain | – |
| `glare` | low sun | – |
| `ice` | possible ice | snow, frost |
| `flood` | – | flash flood, flooding |
| `fog` | low visibility | reduced visibility, mountain mist |
| `storm` | thunderstorm | thunderstorms |
| `heat` | **unused** | – |

## 6.3 Navigation and map graphics

| Asset | Source | viewBox | Notes |
|---|---|---|---|
| Turn arrows: straight, slight, turn, sharp, U-turn | `TurnIcon.svelte` | 48 × 48 | custom, 6-unit round strokes; left is the mirror of right |
| Roundabout | same | 48 × 48 | circle with the **exit number** inside |
| Arrive flag | same | 48 × 48 | custom |
| Riding arrow | `map/markers.ts` `arrowArt` | 52 × 52 | stretched with the tilt |
| Position dot and cone | `PositionMarker.svelte` | 64 × 64 | custom |
| Destination pin | `markers.ts` | 36 × 46 | custom |
| Start marker | `markers.ts` | 18 × 18 | custom |
| Badge outlines | `hazardBadges.ts`, `hazardGlyph.ts` | 40 × 48.8, 24 × 24, 24 × 26 | drop, diamond, triangle |
| Speed-limit sign | CSS in `RideScreen` | – | `roadSign` tokens |
| Legend, timeline, small caret on pills | CSS | – | the caret is drawn with borders, not an icon |
| One-way arrows, road-number frames | OpenFreeMap sprite | – | external |

## 6.4 Brand assets

`src/brand/icon.svg` (100 × 100, maskable: cloud with rain over a road) and `icon-monochrome.svg`. Exported to `public/icons/`: 32, 180, 192, 512 px, monochrome 512 px. There is no wordmark, splash artwork or illustration.

## 6.5 Hazard glyph source

**wind**
```svg
<!-- badge --> <g transform="translate(-0.03 1)"><g stroke="currentColor" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round"><path d="M3 9H15A2.5 2.5 0 1 0 12.8 5.4"/><path d="M3 13H18.5A2.5 2.5 0 1 1 16.3 16.6"/><path d="M3 17H11.5"/></g></g>
<!-- triangle --> <g stroke="currentColor" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round"><g transform="translate(1.962 3.978) scale(0.8396)"><path d="M5.5 11.5H15A2 2 0 1 0 13.2 8.6"/><path d="M5 15H17.2A2 2 0 1 1 15.5 18"/><path d="M5.5 18.5H11.5"/></g></g>
```
**crosswind**
```svg
<!-- badge --> <g transform="translate(-0.45 0)"><path d="M4.6 3.4V20.6" stroke="currentColor" stroke-width="2.4" stroke-linecap="round"/><path fill="currentColor" d="M4.6 5.2H7.3L10.4 5.7V11.1L7.3 11.6H4.6V10.0H6.8V6.8H4.6ZM12.1 6.0L15.6 6.5V10.3L12.1 10.8ZM17.3 6.8L20.4 7.3A1.1 1.1 0 0 1 20.4 9.5L17.3 10.0Z"/></g>
<!-- triangle --> <g transform="translate(1.336 2.184) scale(0.9449)"><path d="M7.3 9.0V18.8" stroke="currentColor" stroke-width="2.1" stroke-linecap="round"/><path fill="currentColor" d="M7.3 10.0H9.4L12.1 10.4V14.0L9.4 14.4H7.3V13.1H9.0V11.3H7.3ZM13.5 10.7L17.3 11.3A.85.85 0 0 1 17.3 13.0L13.5 13.6Z"/></g>
```
**rain**
```svg
<!-- badge --> <g transform="translate(-0.2 0.94)"><path fill="currentColor" d="M6.8 12.2h10.4a2.8 2.8 0 0 0 .3-5.58A4.6 4.6 0 0 0 8.5 6.0a3.1 3.1 0 0 0-1.7 6.2z"/><path fill="currentColor" d="M8.2 14.4c-1.1 1.6-1.7 2.5-1.7 3.4a1.7 1.7 0 0 0 3.4 0c0-.9-.6-1.8-1.7-3.4zm4.3 0c-1.1 1.6-1.7 2.5-1.7 3.4a1.7 1.7 0 0 0 3.4 0c0-.9-.6-1.8-1.7-3.4zm4.3 0c-1.1 1.6-1.7 2.5-1.7 3.4a1.7 1.7 0 0 0 3.4 0c0-.9-.6-1.8-1.7-3.4z"/></g>
<!-- triangle --> <g transform="translate(-0.314 1.035) scale(1.0286)"><path fill="currentColor" d="M8.8 13.4h6.4a1.9 1.9 0 0 0 .2-3.78A3.1 3.1 0 0 0 9.6 9.2a2.1 2.1 0 0 0-.8 4.2z"/><path fill="currentColor" d="M9.0 15.1c-.8 1.2-1.2 1.8-1.2 2.5a1.2 1.2 0 0 0 2.4 0c0-.7-.4-1.3-1.2-2.5zm3.0 0c-.8 1.2-1.2 1.8-1.2 2.5a1.2 1.2 0 0 0 2.4 0c0-.7-.4-1.3-1.2-2.5zm3.0 0c-.8 1.2-1.2 1.8-1.2 2.5a1.2 1.2 0 0 0 2.4 0c0-.7-.4-1.3-1.2-2.5z"/></g>
```
**heavyrain**
```svg
<!-- badge --> <g transform="translate(-0.15 0.35)"><path fill="currentColor" d="M6.8 11.4h10.4a2.8 2.8 0 0 0 .3-5.58A4.6 4.6 0 0 0 8.5 5.2a3.1 3.1 0 0 0-1.7 6.2z"/><g stroke="currentColor" stroke-width="1.95" stroke-linecap="round"><path d="M7.5 13.8L5.3 20.5"/><path d="M11.1 13.8L8.9 20.5"/><path d="M14.7 13.8L12.5 20.5"/><path d="M18.3 13.8L16.1 20.5"/></g></g>
<!-- triangle --> <g transform="translate(-0.314 0.243) scale(1.0286)"><path fill="currentColor" d="M8.8 13.2h6.4a1.9 1.9 0 0 0 .2-3.78A3.1 3.1 0 0 0 9.6 9.0a2.1 2.1 0 0 0-.8 4.2z"/><g stroke="currentColor" stroke-width="1.75" stroke-linecap="round"><path d="M9.4 14.9L7.9 19.2"/><path d="M12.5 14.9L11.0 19.2"/><path d="M15.6 14.9L14.1 19.2"/></g></g>
```
**slippery**
```svg
<!-- badge --> <g transform="translate(0 0.26)"><path fill="currentColor" fill-rule="evenodd" d="M9.4 3.2H14.6L18.8 14H5.2ZM11.39 4.8H12.61L12.75 6.7H11.25ZM11.1 8.7H12.9L13.17 12.3H10.83Z"/><path d="M3.2 18.4C5.8 16.4 8.4 20.4 12 18.4C15.6 16.4 18.2 20.4 20.8 18.4" stroke="currentColor" stroke-width="2.6" stroke-linecap="round"/></g>
<!-- triangle --> <g transform="translate(-0.343 -1.078) scale(1.0286)"><path fill="currentColor" fill-rule="evenodd" d="M10.1 8H13.9L16.8 15.6H7.2ZM11.45 10.2H12.55L12.82 13.8H11.18Z"/><path d="M5.5 19C7.8 17.4 10 20.6 12 19C14 17.4 16.2 20.6 18.5 19" stroke="currentColor" stroke-width="2.3" stroke-linecap="round"/></g>
```
**firstrain**
```svg
<!-- badge --> <g transform="translate(0.65 0.39)"><path fill="currentColor" fill-rule="evenodd" d="M6.9 7.2H11.89A5.3 5.3 0 0 0 13.86 12.87L16.8 21.4H2ZM8.78 9.4H10.02L10.17 11.7H8.63ZM8.45 14.4H10.35L10.66 19.2H8.14Z"/><path fill="currentColor" fill-rule="evenodd" d="M17 1.8C15.15 4.66 13.3 6.56 13.3 8.6A3.7 3.7 0 0 0 20.7 8.6C20.7 6.56 18.85 4.66 17 1.8Z"/></g>
<!-- triangle --> <g transform="translate(2.107 5.503) scale(0.7211)"><path fill="currentColor" fill-rule="evenodd" d="M6.9 7.2H11.89A5.3 5.3 0 0 0 13.86 12.87L16.8 21.4H2ZM8.46 13.6H10.34L10.7 18.8H8.1Z"/><path fill="currentColor" fill-rule="evenodd" d="M17 1.8C15.15 4.66 13.3 6.56 13.3 8.6A3.7 3.7 0 0 0 20.7 8.6C20.7 6.56 18.85 4.66 17 1.8Z"/></g>
```
**glare**
```svg
<!-- badge --> <g transform="translate(0 0.45)"><path d="M7 16.5A5 5 0 0 1 17 16.5H7Z" fill="currentColor"/><path d="M3 18.5H21" stroke="currentColor" stroke-width="2.5" stroke-linecap="round"/><path d="M12 4.5V7.8M5.8 7.5L8 9.8M18.2 7.5L16 9.8M3.8 13L6.6 13.6M20.2 13L17.4 13.6" stroke="currentColor" stroke-width="2.3" stroke-linecap="round"/></g>
<!-- triangle --> <g transform="translate(-0.151 -0.068) scale(1.0126)"><path d="M8.5 18A3.5 3.5 0 0 1 15.5 18H8.5Z" fill="currentColor"/><path d="M5.5 19.6H18.5" stroke="currentColor" stroke-width="2.3" stroke-linecap="round"/><path d="M12 9.4V11.8M7.8 11.6L9.4 13.2M16.2 11.6L14.6 13.2" stroke="currentColor" stroke-width="2.1" stroke-linecap="round"/></g>
```
**ice**
```svg
<!-- badge --> <g stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><path d="M12 3V21M4.2 7.5L19.8 16.5M4.2 16.5L19.8 7.5"/><path d="M9.8 4.4L12 6.6L14.2 4.4M9.8 19.6L12 17.4L14.2 19.6"/><path d="M5 10.2L7.8 9.5L7.1 6.7M19 13.8L16.2 14.5L16.9 17.3"/><path d="M7.1 17.3L7.8 14.5L5 13.8M16.9 6.7L16.2 9.5L19 10.2"/></g>
<!-- triangle --> <g stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><g transform="translate(1.059 1.519) scale(0.9118)"><path d="M12 8.8V20.2M7 11.6L17 17.4M7 17.4L17 11.6"/><path d="M10.4 9.8L12 11.4L13.6 9.8M10.4 19.2L12 17.6L13.6 19.2"/></g></g>
```
**flood**
```svg
<!-- badge --> <g transform="translate(0 -0.86)"><path d="M12 3.5L4.5 9.6H7V13.8H17V9.6H19.5L12 3.5Z" fill="currentColor"/><path d="M3 17C5.4 15.4 7.8 18.6 10.2 17C12.6 15.4 15 18.6 17.4 17C19 16 20 16.4 21 17" stroke="currentColor" stroke-width="2.3" stroke-linecap="round"/><path d="M3 20.6C5.4 19 7.8 22.2 10.2 20.6C12.6 19 15 22.2 17.4 20.6C19 19.6 20 20 21 20.6" stroke="currentColor" stroke-width="2.3" stroke-linecap="round"/></g>
<!-- triangle --> <g transform="translate(0.042 -1.280) scale(0.9965)"><path d="M12 8.2L6.8 12.4H8.6V15.4H15.4V12.4H17.2L12 8.2Z" fill="currentColor"/><path d="M5.5 18.2C7.6 16.8 9.8 19.6 12 18.2C14.2 16.8 16.4 19.6 18.5 18.2" stroke="currentColor" stroke-width="2.2" stroke-linecap="round"/><path d="M6.5 21C8.3 19.9 10.2 22 12 21C13.8 19.9 15.7 22 17.5 21" stroke="currentColor" stroke-width="2" stroke-linecap="round"/></g>
```
**fog**
```svg
<!-- badge --> <g transform="translate(0 -0.5)"><g stroke="currentColor" stroke-width="2.5" stroke-linecap="round"><path d="M4.5 6.5H19.5"/><path d="M3 10.5H21"/><path d="M5.5 14.5H18.5"/><path d="M8 18.5H16"/></g></g>
<!-- triangle --> <g stroke="currentColor" stroke-width="2.3" stroke-linecap="round"><g transform="translate(-0.343 0.585) scale(1.0286)"><path d="M8.5 11.2H15.5"/><path d="M6.8 14.6H17.2"/><path d="M5.2 18H18.8"/></g></g>
```
**heat**
```svg
<!-- badge --> <g transform="translate(-1.32 0.21)"><path fill="currentColor" fill-rule="evenodd" d="M10 3C8.3 3 7 4.3 7 6V13.2A4.3 4.3 0 1 0 13 13.2V6C13 4.3 11.7 3 10 3ZM9 6A1 1 0 1 1 11 6V10.5H9V6Z"/><path d="M16.5 6.5L18.5 5M17 10.5H19.8M16.5 14.5L18.5 16" stroke="currentColor" stroke-width="2.3" stroke-linecap="round"/></g>
<!-- triangle --> <g transform="translate(-1.060 -0.438) scale(1.0279)"><path fill="currentColor" fill-rule="evenodd" d="M10.5 8.5C9.3 8.5 8.4 9.4 8.4 10.6V15.4A3.1 3.1 0 1 0 12.6 15.4V10.6C12.6 9.4 11.7 8.5 10.5 8.5ZM9.8 10.6A0.7 0.7 0 1 1 11.2 10.6V13.6H9.8V10.6Z"/><path d="M15.2 12.8H17.4M15 16L16.8 17.2" stroke="currentColor" stroke-width="2.1" stroke-linecap="round"/></g>
```
**storm**
```svg
<!-- badge --> <g transform="translate(-0.2 0)"><path fill="currentColor" d="M6.8 12.2h10.4a2.8 2.8 0 0 0 .3-5.58A4.6 4.6 0 0 0 8.5 6.0a3.1 3.1 0 0 0-1.7 6.2z"/><path fill="currentColor" d="M13.2 11.2L8.8 16.6h3.2l-1.4 4.8 5.2-6.0h-3.2l.6-4.2z"/></g>
<!-- triangle --> <g transform="translate(-0.314 0.381) scale(1.0286)"><path fill="currentColor" d="M8.8 13.4h6.4a1.9 1.9 0 0 0 .2-3.78A3.1 3.1 0 0 0 9.6 9.2a2.1 2.1 0 0 0-.8 4.2z"/><path fill="currentColor" d="M12.6 12.6L9.6 16.4h2.2l-1.0 3.4 3.8-4.2h-2.2l.2-3.0z"/></g>
```


---

# 7. Light mode, dark mode and accessibility

## 7.1 Theme switching

`src/core/theme.ts`, `stores/theme.ts`. Four settings: **by the sun** (default: sunrise and sunset at the last known position), follow the phone, always light, always dark. The result is `data-theme` on `<html>`; two further attributes, `data-contrast="high"` and `data-colours="accessible"`, override parts of the variables. The map style switches with the theme. The map's risk colours follow the same palettes. When both accessibility switches are on, the accessible colours win.

## 7.2 What changes

| Component | Light | Dark | High contrast | Accessible colours |
|---|---|---|---|---|
| Sheets, cards, controls | `#F2F2F6` / `#FFFFFF` / `#E4E5EA` | `#1C1C1F` / `#27282D` / `#34363C` | all pure white or pure black; 1 px outlines and dividers appear in the secondary text colour | – |
| Shadow | soft black, 20 % | the same, hardly visible on black | replaced by a 1 px line | – |
| Accent | `#0A66E8`, white text | `#4D8DFF`, dark text | – | – |
| Risk colours | Apple system | Apple system, night | Apple "increase contrast" set | palette tested for colour blindness |
| Badge | white ring, dark hairline | near-black ring, no hairline | night red takes a dark glyph | – |
| Badge shape | circle | circle | – | unchanged; **shapes are a separate switch**: yellow circle, orange diamond, red triangle |
| Route | white casing and hairline | near-black casing, no hairline | only the risk edge changes | only the risk edge changes |
| Radar | light to dark blue, violet | dark to light blue | – | – |
| Map | Positron | Dark | – | – |
| Start marker | white with dark ring | dark with light ring | – | – |
| Destination pin, place discs, speed sign | identical in both, except the pin's outline | | – | – |

Not affected by high contrast: the base map, radar, place names and route line. [CODE]

## 7.3 Implemented accessibility

- Every level is named in text as well as colour (verdict, hazard list, ride card, switches for shapes).
- Targets: 48 px, and 64 px while riding. Measured exceptions: the radar scrubber has 32 px of touch height; the chevron in the arrival strip is 44 px, but the whole 80 px strip is the target.
- Ride text ≥ 24 px, icons ≥ 36 px, except the credit (12), map badges (46, glyph about 30) and the "IMS" tag on them (13).
- Android text size respected (`text-scale`), layouts checked at 130 % on 360 px.
- Visible focus ring; focus moves into and out of panels; native dialogs; live regions for verdicts; labels on icon buttons.
- `prefers-reduced-motion` respected, including the map camera and the radar loop.
- Automated tests: WCAG AA of token pairs, colour-vision simulation, glyph centring.

## 7.4 Missing or weak

- On the **map**, the level of a section is colour only (unless level shapes are on, and then only at the badge). The planned chevrons on orange and red sections do not exist.
- The radar is not described to screen readers, and the legend is hidden from them. The map has no text alternative for the route's hazards other than the list in the trip sheet.
- Timeline: one text label for the whole bar.
- Vibration as a channel: none.

---

# 8. Technical architecture relevant to design

| Topic | Facts |
|---|---|
| Framework | Svelte 5 (runes), TypeScript 6 strict, Vite 8; no UI library, no CSS framework |
| Map | MapLibre GL 5.24.1, loaded separately (about 265 KB gzip) |
| Hosting | Cloudflare Worker with static files; PWA with Workbox (works offline) |
| Size budget | 300 KB gzip of JavaScript without MapLibre; now 133 KB. Enforced |
| Styling | Scoped CSS in each component; `styles/base.css` holds `.card` and `.round`; `ui/settings/pages.css` is shared by the settings pages |
| Tokens | `src/design/tokens.ts` → `design/css.ts` writes CSS variables into the page at start. **Changing a token changes the app and the map drawing** |
| State | Svelte stores in `src/stores/`; settings in LocalStorage with no migrations |
| Text | All Hebrew text in one file, `src/i18n/he.ts`. A test forbids certain words |
| Icons | SVG strings, inlined, coloured by `currentColor` |
| Map markers | Plain HTML with SVG inside MapLibre markers; they follow CSS variables |
| Route, warnings, accuracy | MapLibre vector layers, colours passed from the tokens |
| Radar | One WebGL 2 layer; colours are a 17-entry table, so a new palette needs no shader change |
| Loading | Search and planning at start; ride screen, settings and first run on demand |
| Tests | 892 automated tests, including contrast, layer order, wording and size |

## 8.1 Hard constraints

Product rules (from `CLAUDE.md`, enforced by tests where possible):

1. The word "safe" (בטוח) must never appear. Green is always "אין סיכון משמעותי". No riding instructions (speed, lean, braking, grip).
2. Old data is never shown as live: every value has a source and an age.
3. The IMS credit and its no-liability sentence must be visible wherever its data is shown. It is a condition for using the data.
4. Layer order of section 3.2. Route lines fully opaque, one casing, round joins.
5. The map credit (OpenStreetMap, OpenMapTiles, OpenFreeMap) must stay reachable.
6. Forecast radar must not look like an observation.

Technical:

- No `filter` or `drop-shadow` on moving map symbols, and no blur behind panels without a real-device test (frame rate, heat).
- Semi-transparent route lines darken at every bend in MapLibre; a glow must be an opaque, pre-mixed colour.
- Map label fonts must exist as glyph files on the tile server, or be hosted by the project.
- The base map has OpenMapTiles data only: no lane data, no traffic, no relief.
- Web limits: no background navigation, no system notifications yet, no control of other apps' sound.

## 8.2 Reusable parts

`Icon`, `LevelBadge`, `BottomDialog`, `Segmented`, `CheckList`, `SwitchRow`, `Stepper`, `NavRow`, `ModePicker`, `Timeline`, `PlaceSearch`, `HoldButton`, `TurnIcon`, and the classes `.card` and `.round`. There is no shared button or sheet component: the home, trip, ride, arrival, first-run and dialog sheets each repeat the same styles.

---

# 9. Current design problems and opportunities

## A. Confirmed in the current implementation

**A1. The destination is partly or fully hidden while planning.** The map is fitted with 320 px of space at the bottom, but the sheet was 401 px high in the sample (screens `07`, `08`). It starts at about 230 px while the forecast loads and then grows, after the map was fitted. The pin, and any hazard near it, end up under the sheet. [CODE `FIT_PADDING`, MEASURED, SEEN]

**A2. Weak road hierarchy on the map.** By night motorways are black on near-black. By day motorways and major roads are the same white. In both, the roads a motorcyclist chooses between look alike. [CODE, SEEN `20`, `21`]

**A3. Night place names are faint** (3.36 : 1, 10–14 px), while street names were raised to 7.9 : 1. Towns are therefore less readable than side streets. [MEASURED, SEEN]

**A4. Light rain nearly disappears.** The two lowest bins have a contrast of 1.16 and 1.48 with the day map, 1.12 and 1.35 with the night map; forecast frames fade further. [MEASURED, SEEN `18`, `19`]

**A5. The radar legend explains nothing.** Five small colour steps, no numbers or words, and the scale runs dark = strong by day and light = strong by night. With the 16-colour palette the legend also squeezes the time label into three lines. [SEEN `18-radar-ims`]

**A6. Yellow is overused.** In the sample trip the timeline and the route were yellow for most of 53 minutes (wet road, mist, gusts), and the hazard list ran past the bottom of the full-size sheet with the same hazard repeated (wet road three times, crosswind three times in the visible part). A signal that is nearly always on stops being one. This is a question of rules as much as design. [SEEN `10`]

**A7. Risk on the route depends on hue.** Against the blue line, brightness contrast is 2.3 (yellow), 1.5 (orange) and 1.0 (red): the worst level separates least. On the light map, yellow itself has 1.4. [MEASURED]

**A8. Blue has too many jobs.** Accent, position, route, home button, radar and app icon all use blue. Radar bin 3 by day (`#1E7FD0`) is close to the route (`#0088FF`), and their brightness contrast is 1.5. [MEASURED, SEEN]

**A9. Two different sliders.** The radar scrubber is custom; the departure slider, the most important control of planning, is the browser's own with a thin outlined track. The "best time" mark is a 4 × 10 px green tick without a label. [SEEN `08`]

**A10. The scrubber does not show "now".** Observation and forecast share one line with no boundary. [SEEN `18`, `19`]

**A11. The top of the idle screen is heavy.** Radar bar, credit text, warning line and map buttons stack in the same corner. Their shapes differ: card, pill, vertical pill, chip. When sources fail, messages can fill a quarter of the screen. [SEEN `01`]

**A12. The credit sentence takes space and repeats.** Two lines of 12 px in the radar bar, again in the trip sheet and on the ride screen. The content is required; its form is not.

**A13. Street names in the tilted ride view are unreadable.** They stay at 12–13 px (10 at night), stand on end along the road and now lie on the route line. [SEEN `12`]

**A14. Duplicate small parts.** Two kinds of caret (an icon, and one drawn with borders), six copies of the sheet style, "visibility of the radar" and "warning areas" in two places.

**A15. Browser bar colours are out of date.** `theme-color` uses the older surface colours and follows the phone's setting instead of the app's theme, so at night by the sun a light bar can remain. [CODE `index.html`, `manifest.ts`]

**A16. High-contrast yellow and orange** give their glyph only 3.6 : 1, less than the normal palette (10.9 and 7.2). The switch improves the map edge but weakens the badge. [MEASURED]

**A17. The home and work discs are the only brown and the largest coloured objects** on the idle screen, although they are secondary. [SEEN]

**A18. Sheets barely separate from the map.** Sheet against map is 1.00 : 1 by day and 1.15 : 1 by night. Only the shadow separates them, and on black it is almost invisible. [MEASURED, SEEN]

**A19. Many elements compete on the planning sheet.** The destination (24/700) and the duration (28/700) have almost the same weight; then come a sentence, up to two suggestion pills, a note and two more pills. The suggestion "יציאה ב־18:00: בלי קטע כתום" and the control "יציאה: עכשיו" look the same but do different things. [SEEN `07`]

**A20. No identity of its own.** (Assessment, not a measurement.) The interface follows Apple Maps closely. The only distinctive parts are the hazard glyphs and the app icon, and the icon's gradient, road and cloud are not echoed in the interface.

## B. Needs a real device, sun or a ride

- B1. Legibility in direct sun, through a visor, and with vibration: every screen.
- B2. Whether the hazard card, at 24 px, can be taken in at a glance, and whether a two-line cause is too much.
- B3. 500 ms presses with gloves, and whether the growing fill is noticed.
- B4. Whether the 46 px map badge is seen in time at road speed.
- B5. Frame rate and heat with 3D buildings, radar and badges together. A simulated drive in Tel Aviv showed 60 fps before badges and the current look were added [DOC].
- B6. Night brightness: 24–52 px white text on near-black.
- B7. Whether the grey 3D buildings help or compete with the route by day. They are the largest dark shapes on the day ride screen. [SEEN `12`]
- B8. A street name was once drawn upside down on the phone; the cause is unknown and it did not return.
- B9. Radar blue against the sea, and colour shift under polarised visors.

## C. Works well; change only with a good reason

- C1. The turn card: one large arrow, one large number, one road name. Highest contrast and clearest hierarchy in the app.
- C2. Risk colours reserved for risk. The main button is blue, "stop" is not red, and the destination is violet.
- C3. Hazard glyphs: one family, tested, solid shapes that read at small sizes, shared by map, list and ride card.
- C4. Level always in words; honest "not known" state; visible age of data.
- C5. One time axis: the departure time moves the radar, the colours and the arrival together.
- C6. The arrow that stays readable at 60° tilt, and the camera rules.
- C7. Names above the route; solid (not translucent) surfaces.
- C8. Settings: current value visible beside each row.
- C9. The token system. A visual redesign can largely be done in `tokens.ts`, the base styles and the map style files.
- C10. Crisp class edges in the radar instead of a blur.

## D. Opportunities (directions, not designs)

1. A map style of the project's own, with a real road hierarchy for riders and equal attention to night.
2. One intensity scale for rain that keeps its direction in both themes, has numbers, and stays away from the route's blue.
3. A route risk treatment that works by shape, width or pattern as well as hue.
4. Fewer, larger hazard statements: group sections, keep yellow for what matters.
5. A shared sheet, button and slider, so that surfaces stop being copies.
6. A visual identity derived from what is already unique: wind, road, time.

---

# 10. Changes compared with the project's documentation

Compared with `docs/SPEC.md` 0.5, `docs/research/*` and earlier design briefs. The code wins.

**Changed on 16–17 December 2026.** Any document or screenshot from before these dates shows a different application.

| Topic | Before | Now |
|---|---|---|
| Interface icons | mixed set | Phosphor |
| Hazard glyphs | version 4 (`docs/research/09-hazard-glyphs.json`) | version 5, "Bold & Sculptural" |
| Home, planning, search, settings, ride, arrival, first run | white panels, outlined controls | grey sheets, cards, filled controls |
| Turn card | arrow in a blue tile, "ואז" as a separate chip | arrow in text colour, band in the same card |
| Hazard card | coloured edge | colour only in the badge |
| Arrival strip | one line of text | three large numbers |
| Hazard badges on the map | not present | present |
| Warning areas | outlines and fill, always on | soft fill, off by default; a line of text instead |
| Official warning types | 6 | 9 (added snow, frost, mountain mist) |
| Names on the map | under the route | above the route |
| Settings | one page of about five screens | list and pages |
| Removed settings | radar opacity, round position marker | automatic only, arrow only |
| Sources in planning | always open | folded |

**In the specification but not in the application** [CODE: looked for and not found]

- "Conditions here" chip on the idle map (§5.1).
- Radar colours, stations and map style in the layers menu; tapping the legend to hide the radar (§5.1).
- Hazard icons on the timeline, and tapping the timeline to highlight the map (§5.3).
- Sunset time and crosswind direction in the trip data (§5.3).
- Saved-place markers on the map (§5.6).
- Chevrons on orange and red route sections (§14.2).
- Glass surfaces on small controls (§14.2); cross-fade of level colours (§14.4).
- Heat as a hazard (§9.4).

**Conflicts to be aware of**

- The specification says search raises the sheet; it opens a full-screen panel.
- `surface1` and `surface2` are described as the surfaces of the app; they are now leftovers.
- The incoming brief calls Mashav a motorcycle application. The product has four travel modes.

---

# 11. Visual evidence

All pictures show the actual application, revision `59390d0`, taken on 17 December 2026. Three states were produced by setting the app's own state by hand, because they cannot be caused on demand: "off the route", "arrived" (its numbers are sample values) and "waiting for GPS" (its lower half still shows the previous state, so judge only the top card there).

## Idle map, layers and search

![light-01-home](shots/light-01-home.jpg)
![dark-01-home](shots/dark-01-home.jpg)
![light-03-layers](shots/light-03-layers.jpg)
![dark-03-layers](shots/dark-03-layers.jpg)
![light-05-search](shots/light-05-search.jpg)

## Planning a trip

![light-06-trip-loading](shots/light-06-trip-loading.jpg)
![light-07-trip-peek](shots/light-07-trip-peek.jpg)
![dark-07-trip-peek](shots/dark-07-trip-peek.jpg)
![light-08-trip-departure](shots/light-08-trip-departure.jpg)
![light-09-trip-routes](shots/light-09-trip-routes.jpg)
![light-10-trip-full](shots/light-10-trip-full.jpg)
![light-11-trip-end](shots/light-11-trip-end.jpg)

## Riding and arrival

![light-12-ride](shots/light-12-ride.jpg)
![dark-12-ride](shots/dark-12-ride.jpg)
![light-13-ride-open](shots/light-13-ride-open.jpg)
![dark-13-ride-open](shots/dark-13-ride-open.jpg)
![light-14-ride-overview](shots/light-14-ride-overview.jpg)
![dark-14-ride-overview](shots/dark-14-ride-overview.jpg)
![light-15-ride-offroute — state set by hand](shots/light-15-ride-offroute.jpg)
![light-16-ride-waiting — state set by hand; lower half shows the previous state](shots/light-16-ride-waiting.jpg)
![light-17-arrived — state set by hand, sample numbers](shots/light-17-arrived.jpg)

## High contrast (light) and accessible colours with level shapes (dark)

![hc-01-home](shots/hc-01-home.jpg)
![hc-07-trip-peek](shots/hc-07-trip-peek.jpg)
![hc-12-ride](shots/hc-12-ride.jpg)
![hc-14-ride-overview](shots/hc-14-ride-overview.jpg)
![cvd-01-home](shots/cvd-01-home.jpg)
![cvd-07-trip-peek](shots/cvd-07-trip-peek.jpg)
![cvd-12-ride](shots/cvd-12-ride.jpg)
![cvd-14-ride-overview](shots/cvd-14-ride-overview.jpg)

## Radar

![18-radar-light](shots/18-radar-light.jpg)
![18-radar-dark](shots/18-radar-dark.jpg)
![18-radar-ims — official 16-colour palette](shots/18-radar-ims.jpg)
![18-radar-areas — warning areas switched on](shots/18-radar-areas.jpg)
![19-radar-forecast-light](shots/19-radar-forecast-light.jpg)
![19-radar-forecast-dark](shots/19-radar-forecast-dark.jpg)

## Base map without radar

![20-basemap-street-light](shots/20-basemap-street-light.jpg)
![20-basemap-street-dark](shots/20-basemap-street-dark.jpg)
![21-basemap-region-light](shots/21-basemap-region-light.jpg)
![21-basemap-region-dark](shots/21-basemap-region-dark.jpg)

## Settings

![22-settings-light](shots/22-settings-light.jpg)
![22-settings-dark](shots/22-settings-dark.jpg)
![23-settings-vehicle-light](shots/23-settings-vehicle-light.jpg)
![23-settings-sound-light](shots/23-settings-sound-light.jpg)
![23-settings-sound-dark](shots/23-settings-sound-dark.jpg)
![23-settings-route-light](shots/23-settings-route-light.jpg)
![23-settings-ride-light](shots/23-settings-ride-light.jpg)
![23-settings-looks-light](shots/23-settings-looks-light.jpg)
![23-settings-radar-light](shots/23-settings-radar-light.jpg)
![23-settings-places-light](shots/23-settings-places-light.jpg)
![23-settings-about-light](shots/23-settings-about-light.jpg)

## First run

![25-firstrun-1](shots/25-firstrun-1.jpg)
![25-firstrun-2](shots/25-firstrun-2.jpg)
![25-firstrun-3](shots/25-firstrun-3.jpg)
![25-firstrun-4](shots/25-firstrun-4.jpg)

## Symbols board (existing assets only)

![24-symbols](shots/24-symbols.jpg)

---

# 12. Missing information and unresolved questions

**Could not be verified**

- Anything that needs the phone: sun, gloves, vibration, helmet sound, battery, heat, real frame rate with the current look.
- Real use: no ride has been made with the app.
- Screens not photographed for this document: message cards (no Hebrew voice, screen off, better route), speed-limit sign, "my speed", low-visibility and ice states, red level on the ride card, search errors, first-run place search, large text. They are described from the code.
- Appearance in other browsers: only Chromium was used.

**Questions for the owner before a redesign**

1. Motorcycle only, or keep bicycle, car and walking? It decides how much the settings and first run can shrink.
2. How far should the new identity move from Apple Maps? The owner asked for a clean, modern look like Apple Maps and approved the current one from pictures on 17 December.
3. May the hazard rules change (A6), or only their presentation?
4. Is a custom map style in scope? It is the largest single visual gain and needs the most work.
5. Must the official 16-colour radar palette stay as an option?
6. Are the 3D buildings wanted, or only the tilt?
7. Is a landscape layout needed for handlebar mounts? Today it is locked to portrait.
8. Should the app work for others soon? Then the first run, empty states and About matter more.

**Known preferences of the owner** (from decisions recorded in `docs/DECISIONS.md`)

- Clean map; disliked coloured area outlines and dense screens.
- Wants to see pictures before anything is built.
- Street names must stay above the route.
- Technical sources should stay out of the way.
- Liked: Phosphor icons, solid glyphs, round badges.

---

# Appendix A. Generated CSS variables

```css
:root {
  --font-family: 'Heebo Variable', Heebo, system-ui, sans-serif;
  --font-weight-regular: 400;
  --font-weight-semibold: 600;
  --font-weight-bold: 700;
  --font-size-caption: 0.75rem;
  --font-size-secondary: 0.875rem;
  --font-size-body: 1rem;
  --font-size-title: 1.25rem;
  --font-size-nav-text: 1.5rem;
  --font-size-eta: 1.75rem;
  --font-size-nav-stat: 2rem;
  --font-size-nav-numerals: 3.25rem;
  --space-xxs: 0.25rem;
  --space-xs: 0.5rem;
  --space-s: 0.75rem;
  --space-m: 1rem;
  --space-l: 1.5rem;
  --space-xl: 2rem;
  --radius-control: 12px;
  --radius-card: 18px;
  --radius-sheet: 28px;
  --radius-pill: 999px;
  --place-home: #0A66E8;
  --place-work: #8A5A3C;
  --place-on: #FFFFFF;
  --sign-ring: #C8102E;
  --sign-face: #FFFFFF;
  --sign-ink: #1C1F24;
  --target-min: 3rem;
  --target-navigation: 4rem;
}

:root, :root[data-theme="light"] {
  --surface-1: #FFFFFF;
  --surface-2: #F4F5F7;
  --sheet: #F2F2F6;
  --card: #FFFFFF;
  --fill: #E4E5EA;
  --separator: #E1E2E7;
  --control-border: transparent;
  --float: 0 1px 10px rgba(0, 0, 0, 0.2);
  --text: #1C1F24;
  --text-secondary: #5B6672;
  --accent: #0A66E8;
  --on-accent: #FFFFFF;
  --route-blue: #0088FF;
  --route-casing: #FFFFFF;
  --route-hairline: rgba(28, 31, 36, 0.55);
  --route-travelled: #C3C8CE;
  --badge-ring: #FFFFFF;
  --position-ring: #FFFFFF;
  --position-hairline: rgba(28, 31, 36, 0.55);
  --position-stale: #A3AAB3;
  --map-background: #F2F3F0;
  --risk-green: #34C759;
  --risk-yellow: #FFCC00;
  --risk-orange: #FF8D28;
  --risk-red: #FF383C;
  --glyph-on-yellow: #1C1F24;
  --glyph-on-orange: #1C1F24;
  --glyph-on-red: #FFFFFF;
  --radar-1: #9ED8EE;
  --radar-opacity-1: 0.6;
  --radar-2: #4FB0E0;
  --radar-opacity-2: 0.68;
  --radar-3: #1E7FD0;
  --radar-opacity-3: 0.77;
  --radar-4: #2247A8;
  --radar-opacity-4: 0.84;
  --radar-5: #3A1D7A;
  --radar-opacity-5: 0.92;
  color-scheme: light;
}

:root[data-theme="light"][data-contrast="high"] {
  --surface-1: #FFFFFF;
  --surface-2: #FFFFFF;
  --sheet: #FFFFFF;
  --card: #FFFFFF;
  --fill: #FFFFFF;
  --separator: #5B6672;
  --control-border: #5B6672;
  --float: 0 0 0 1px #5B6672;
  --risk-green: #008932;
  --risk-yellow: #A16A00;
  --risk-orange: #C55300;
  --risk-red: #E9152D;
  --glyph-on-yellow: #1C1F24;
  --glyph-on-orange: #1C1F24;
  --glyph-on-red: #FFFFFF;
}

:root[data-theme="dark"] {
  --surface-1: #1E2128;
  --surface-2: #16181D;
  --sheet: #1C1C1F;
  --card: #27282D;
  --fill: #34363C;
  --separator: #3C3E45;
  --control-border: transparent;
  --float: 0 1px 10px rgba(0, 0, 0, 0.2);
  --text: #F5F7FA;
  --text-secondary: #9AA6B3;
  --accent: #4D8DFF;
  --on-accent: #1C1F24;
  --route-blue: #0091FF;
  --route-casing: #0C0C0C;
  --route-hairline: transparent;
  --route-travelled: #3A3F46;
  --badge-ring: #0C0C0C;
  --position-ring: #FFFFFF;
  --position-hairline: rgba(245, 247, 250, 0.3);
  --position-stale: #8A929C;
  --map-background: #0C0C0C;
  --risk-green: #30D158;
  --risk-yellow: #FFD600;
  --risk-orange: #FF9230;
  --risk-red: #FF4245;
  --glyph-on-yellow: #1C1F24;
  --glyph-on-orange: #1C1F24;
  --glyph-on-red: #FFFFFF;
  --radar-1: #163A52;
  --radar-opacity-1: 0.55;
  --radar-2: #1F5F8A;
  --radar-opacity-2: 0.6375;
  --radar-3: #2F86C4;
  --radar-opacity-3: 0.725;
  --radar-4: #62AEEA;
  --radar-opacity-4: 0.8125;
  --radar-5: #B5DDFF;
  --radar-opacity-5: 0.9;
  color-scheme: dark;
}

:root[data-theme="dark"][data-contrast="high"] {
  --surface-1: #000000;
  --surface-2: #000000;
  --sheet: #000000;
  --card: #000000;
  --fill: #000000;
  --separator: #9AA6B3;
  --control-border: #9AA6B3;
  --float: 0 0 0 1px #9AA6B3;
  --risk-green: #4AD968;
  --risk-yellow: #FEDF43;
  --risk-orange: #FFA056;
  --risk-red: #FF6165;
  --glyph-on-yellow: #1C1F24;
  --glyph-on-orange: #1C1F24;
  --glyph-on-red: #1C1F24;
}

:root[data-theme="light"][data-colours="accessible"] {
  --risk-green: #137047;
  --risk-yellow: #F2C200;
  --risk-orange: #EB8A2A;
  --risk-red: #6E0F3A;
  --glyph-on-yellow: #1C1F24;
  --glyph-on-orange: #1C1F24;
  --glyph-on-red: #FFFFFF;
}

:root[data-theme="dark"][data-colours="accessible"] {
  --risk-green: #4CC38A;
  --risk-yellow: #FFF08A;
  --risk-orange: #FF8C1A;
  --risk-red: #D62A6E;
  --glyph-on-yellow: #1C1F24;
  --glyph-on-orange: #1C1F24;
  --glyph-on-red: #FFFFFF;
}
```

# Appendix B. All interface text (`src/i18n/he.ts`)

```ts
/**
 * All Hebrew UI strings (SPEC §7: one he.ts file). SPEC §2 rule 1 applies (wording guard), no physical riding
 * instructions. Spoken text has its own short forms (PLAN 3.5).
 */
export const he = {
  appName: 'משב',
  travelMode: { motorcycle: 'אופנוע', bicycle: 'אופניים', car: 'רכב', walk: 'הליכה' },
  engineSize: {
    '50': '50 סמ״ק',
    '125': '125 סמ״ק',
    '250': '250 סמ״ק',
    '400+': '400 סמ״ק ומעלה',
    other: 'אחר',
    unknown: 'לא ידוע',
  },
  units: {
    metres: (n: number) => `${n} מ׳`,
    km: (n: string) => `${n} ק״מ`,
    cc: (n: number) => `${n} סמ״ק`,
    /** "56 דק׳", "שעה", "שעה ו־5 דק׳", "3 שע׳ ו־17 דק׳" */
    duration: (h: number, m: number) => {
      const hours = h === 1 ? 'שעה' : `${h} שע׳`;
      if (h === 0) return `${m} דק׳`;
      return m === 0 ? hours : `${hours} ו־${m} דק׳`;
    },
  },
  actions: { continue: 'המשך', back: 'חזרה', start: 'בואו נתחיל', notNow: 'לא עכשיו', done: 'סיום', skip: 'דלג', change: 'שינוי' },
  search: {
    placeholder: 'לאן?',
    label: 'חיפוש יעד',
    clear: 'ניקוי החיפוש',
    close: 'סגירת החיפוש',
    recent: 'אחרונים',
    saved: 'מקומות שמורים',
    results: 'תוצאות',
    loading: 'מחפש…',
    none: 'לא נמצאו תוצאות',
    widerHint: 'אפשר ללחוץ על חיפוש במקלדת לחיפוש רחב יותר',
    busy: 'שירות החיפוש עמוס כרגע. כדאי לנסות שוב בעוד רגע.',
    offline: 'אין חיבור לרשת. החיפוש יחזור כשהחיבור יחזור.',
    error: 'החיפוש לא הצליח. כדאי לנסות שוב.',
    home: 'בית',
    work: 'עבודה',
    add: 'הוספה',
    addPlace: 'שמירת מקום',
    setHome: 'קביעת בית',
    setWork: 'קביעת עבודה',
    destination: 'יעד',
    clearDestination: 'ביטול היעד',
  },
  settings: {
    title: 'הגדרות',
    open: 'הגדרות',
    close: 'סגירת ההגדרות',
    vehicle: 'הרכב שלי',
    ridePage: 'מסך הניווט',
    looks: 'צבעים ונגישות',
    radarPage: 'מכ״ם ואזהרות',
    /** the value beside a row of the settings page */
    short: {
      tolls: 'בלי אגרה',
      unpaved: 'בלי עפר',
      highways: 'בלי מהירים',
      slow: 'עד 60 קמ״ש',
      noPrefs: 'בלי הגבלות',
      prefs: (n: number) => `${n} העדפות`,
      view3d: 'תלת־ממד',
      view2d: 'שטוח',
      bySun: 'לפי השמש',
      places: (named: string, more: number) =>
        named ? (more ? `${named} ועוד ${more}` : named) : more === 1 ? 'מקום אחד' : more ? `${more} מקומות` : 'לא נקבעו',
    },
    sensitivity: 'רגישות לרוח',
    lessSensitive: 'פחות רגיש',
    moreSensitive: 'יותר רגיש',
    /** shown once the app uses the rider's own pace */
    ownPace: (n: number) => `זמן ההגעה מחושב לפי הקצב שלך ב־${n} הנסיעות האחרונות.`,
    sensitivityStep: (n: number) => `רגישות ${n} מתוך 5`,
    sensitivityOf: (n: number) => `רגישות לרוח ${n} מתוך 5`,
    vehicleNote: 'לפי אלה משב מעריך כמה הרוח מורגשת ובוחר מסלול.',
    advanced: 'גבולות משלי',
    ownOn: 'פעיל',
    ownOff: 'כבוי',
    advancedLead: (mode: string) => `הגבולות של ${mode}. רוח בקמ״ש: מתחת לראשון ירוק, ואחר כך צהוב, כתום ואדום.`,
    gustLimits: 'משבי רוח',
    crosswindLimits: 'רוח צד',
    heavyRain: 'גשם עז מ־(מ״מ לשעה)',
    limitsInvalid: 'כל מספר צריך להיות גדול מהקודם (מצהוב לאדום), ועד 200 קמ״ש; גשם עז בין 0.5 ל־100.',
    save: 'שמירה',
    reset: 'חזרה לברירת המחדל',
    savedNote: 'נשמר',
    sound: 'קול והתראות',
    soundMode: 'מצב קול',
    soundAll: 'הכל',
    soundAlerts: 'רק התראות',
    soundSilent: 'שקט',
    volume: 'עוצמה',
    volumeSoft: 'חלש',
    volumeNormal: 'רגיל',
    volumeLoud: 'חזק',
    spokenLevels: 'מה להשמיע',
    spokenOrange: 'רמה כתומה',
    spokenRed: 'רמה אדומה',
    spokenIms: 'אזהרות השירות המטאורולוגי',
    speakAhead: 'להתריע מראש',
    aheadDistance: 'מרחק',
    aheadTime: 'זמן',
    aheadKm: (n: number) => `${n} ק״מ`,
    aheadMin: (n: number) => (n === 1 ? 'דקה' : `${n} דקות`),
    less: (what: string) => `פחות: ${what}`,
    more: (what: string) => `יותר: ${what}`,
    aheadNote: 'המוקדם מבין השניים',
    testVoice: 'בדיקת קול',
    phoneCheck: 'בדיקת הטלפון',
    testVoiceText: 'בדיקת קול. משבים עד 60 בעוד 8 קילומטר.',
    noHebrewVoice: 'אין קול עברי בטלפון — ההתראות יושמעו כצלילים. להתקנה: הגדרות ← שירותי דיבור של Google ← עברית',
    routePrefs: 'העדפות מסלול',
    avoidTolls: 'בלי כבישי אגרה (כביש 6, מנהרות הכרמל)',
    avoidUnpaved: 'בלי דרכי עפר',
    avoidHighways: 'בלי כבישים מהירים',
    cannotDo60: 'הרכב שלי לא מגיע ל־60 קמ״ש',
    cannotDo60Hint: 'לפי תמרור 216, רכב כזה לא נוסע בדרך מהירה. זמן הנסיעה מחושב עד 50 קמ״ש',
    prefsHint: 'כשאחת מאלה פעילה, המסלול מחושב בשירות אחר (Valhalla) ועשוי להיות ארוך יותר.',
    theme: 'ערכת צבעים',
    themeAuto: 'אוטומטי לפי השמש',
    themeSystem: 'לפי הטלפון',
    themeLight: 'תמיד בהיר',
    themeDark: 'תמיד כהה',
    highContrast: 'ניגודיות גבוהה',
    accessibleColours: 'צבעים נגישים (לעיוורון צבעים)',
    radar: 'מכ״ם',
    radarVisibility: 'הצגת מכ״ם',
    radarAuto: 'אוטומטי',
    radarAlways: 'תמיד',
    radarNever: 'אף פעם',
    radarColours: 'צבעי מכ״ם',
    radarBlue: 'כחול',
    radarIms: 'צבעי השירות המטאורולוגי',
    radarAboveRoute: 'מכ״ם מעל המסלול',
    warningAreas: 'אזורי אזהרה על המפה',
    warningAreasHint: 'גם כשהם מוסתרים, אזהרות השירות המטאורולוגי נכללות בתכנון ובנסיעה.',
    speedLimitSign: 'תמרור מהירות מותרת (כשידוע)',
    showMySpeed: 'להציג את המהירות שלי',
    keepScreenOn: 'מסך דולק',
    keepNavigating: 'רק בזמן ניווט',
    keepAlways: 'כל זמן שהאפליקציה פתוחה',
    shown: 'מה מוצג',
    navView: 'מבט בזמן ניווט',
    navAuto: 'תלת־ממד בתנועה, שטוח בעצירה',
    nav2d: 'תמיד שטוח',
    lockWhileRiding: 'לנעול חיפוש והגדרות בזמן רכיבה',
    accessibility: 'נגישות',
    levelShapes: 'צורות לפי רמה (עיגול, מעוין, משולש)',
    home: 'בית',
    work: 'עבודה',
    notSet: 'לא נקבע',
    set: 'בחירה',
    change: 'שינוי',
    remove: 'הסרה',
    removeNamed: (name: string) => `הסרת ${name}`,
    saved: 'מקומות שמורים',
    addPlace: 'הוספת מקום',
    clearHistory: 'ניקוי היסטוריית החיפוש',
    historyCleared: 'ההיסטוריה נוקתה',
    about: 'אודות ונתונים',
    sourcesTitle: 'מקורות',
    /** [Hebrew label, Latin names] — the names are shown in <bdi> (SPEC §7) */
    sources: [
      ['תחזית', 'Open-Meteo (ICON-EU, ECMWF, AIFS)'],
      ['מסלולים', 'FOSSGIS (OSRM, Valhalla)'],
      ['חיפוש', 'Photon, Nominatim'],
      ['מפה', 'OpenFreeMap, OpenStreetMap'],
    ] as const,
    imsCredit: 'נתוני מכ״ם ואזהרות: השירות המטאורולוגי הישראלי. השירות המטאורולוגי אינו אחראי למידע המוצג כאן ואינו צד לפרסומו.',
    unvalidated: 'ספי הסיכון הם הערכה ראשונית ועוד לא אומתו מול נתוני אמת. משב הוא כלי עזר, לא תחליף לשיקול הדעת שלך בדרך.',
    phoneTitle: 'ניווט רציף בטלפון',
    /** Xiaomi [V] */
    phone: [
      'משב מנווט רק כשהוא פתוח על המסך. כשעוברים לאפליקציה אחרת או מכבים את המסך, ההנחיות נעצרות וממשיכות כשחוזרים.',
      'במצב חיסכון בסוללה הטלפון עלול לכבות את המסך ולהאט את ה־GPS. בשיאומי: הגדרות ← אפליקציות ← ניהול אפליקציות ← הדפדפן ← חיסכון בסוללה ← ללא הגבלות.',
    ],
    version: (v: string) => `גרסה ${v}`,
    clearAll: 'מחיקת כל הנתונים',
    clearAllConfirm: 'למחוק את כל ההגדרות, המקומות, ההיסטוריה והתחזיות השמורות בטלפון? אי אפשר לבטל את זה.',
    clearAllYes: 'למחוק הכל',
    cancel: 'ביטול',
  },
  levelName: { 1: 'צהוב', 2: 'כתום', 3: 'אדום' } as Record<1 | 2 | 3, string>,
  levelLabel: ['אין סיכון משמעותי', 'רמה צהובה', 'רמה כתומה', 'רמה אדומה'] as const,
  /** the official warnings at my place, on the idle map */
  warningsHere: {
    level: { 1: 'אזהרה צהובה', 2: 'אזהרה כתומה', 3: 'אזהרה אדומה' } as Record<1 | 2 | 3, string>,
    title: (region: string) => `אזהרות באזור שלך · ${region}`,
    until: (when: string) => `עד ${when}`,
    tomorrow: 'מחר',
    more: (n: number) => `ועוד ${n}`,
    other: 'אזהרת מזג אוויר',
    close: 'סגירת האזהרות',
  },
  cause: { gust: 'משבי רוח', crosswind: 'רוח צד', rain: 'גשם', heavyRain: 'גשם עז', firstRain: 'גשם ראשון', wetRoute: 'כביש רטוב', glare: 'שמש נמוכה', ice: 'ייתכן קרח', thunderstorm: 'סופת רעמים אפשרית', lowVisibility: 'ראות מוגבלת', imsWarning: 'אזהרת השירות המטאורולוגי' },
  confidence: { high: 'ודאות גבוהה', medium: 'ודאות בינונית', low: 'ודאות נמוכה' },
  trip: {
    sheet: 'תכנון נסיעה',
    expand: 'הרחבת הגיליון',
    collapse: 'כיווץ הגיליון',
    close: 'סגירת התכנון',
    arrival: (hhmm: string) => `הגעה ${hhmm}`,
    go: 'יציאה',
    routes: (n: number) => (n === 1 ? 'מסלול אחד' : `${n} מסלולים`),
    departure: 'שעת יציאה',
    departurePill: (when: string) => `יציאה: ${when}`,
    now: 'עכשיו',
    departAt: (hhmm: string) => `יציאה ב־${hhmm}`,
    bestWindow: (hhmm: string) => `החלון הטוב ביותר: ${hhmm}`,
    timeline: 'ציר הנסיעה',
    origin: 'מוצא',
    alternatives: 'מסלולים',
    whatCanIDo: 'מה אפשר לעשות',
    altRoute: (m: number) => (m <= 0 ? 'מסלול חלופי' : `מסלול חלופי: \u2066+${m}\u2069 דק׳`),
    checkAgain: 'כדאי לבדוק שוב לפני היציאה',
    hazards: 'לאורך הדרך',
    noHazards: 'אין קטעים צהובים ומעלה',
    stats: 'נתונים',
    maxGust: 'משב מרבי',
    maxCrosswind: 'רוח צד מרבית',
    rainTotal: 'גשם בדרך',
    tempRange: 'טמפרטורה',
    sources: 'מקורות',
    forecastSource: (run: string) => `תחזית ICON-EU + ECMWF + AIFS${run ? ` · ריצה ${run}` : ''}`,
    checkedAgo: (m: number) => (m < 1 ? 'נבדק עכשיו' : `נבדק לפני ${m} דק׳`),
    loadingWeather: 'טוען תחזית…',
    weatherBusy: 'שירות התחזית עמוס כרגע; המסלול מוצג בלי מזג אוויר.',
    weatherOffline: 'אין חיבור לרשת; המסלול מוצג בלי מזג אוויר.',
    weatherError: 'התחזית לא נטענה; המסלול מוצג בלי מזג אוויר.',
    kmh: (v: number) => `${v} קמ״ש`,
    mm: (v: string) => `${v} מ״מ`,
    deg: (a: number, b: number) => (a === b ? `${a}°` : `${a}°–${b}°`),
    source: { model: 'תחזית', ims: 'השירות המטאורולוגי', station: 'נמדד בתחנה', sun: 'לפי מיקום השמש', radar: 'לפי המכ״ם', airport: 'נמדד בשדה התעופה' },
    /** IMS credit wherever IMS warnings are shown (rule 4) */
    imsRadar: 'מכ״ם',
    imsStations: 'מדידות',
    imsWarnings: 'אזהרות',
    imsCredit: (what: readonly string[]) => `${what.join(', ')}: השירות המטאורולוגי הישראלי, שאינו אחראי למידע ואינו צד לפרסומו`,
    imsWarningsCredit: 'אזהרות: השירות המטאורולוגי הישראלי, שאינו אחראי למידע ואינו צד לפרסומו',
    fastest: 'המהיר ביותר',
    sameTime: 'אותו זמן',
    /** "+6" wrapped in a left-to-right isolate so the sign stays in front of the number in RTL */
    plusMin: (m: number) => `\u2066+${m}\u2069 דק׳`,
    noLevel: (color: string) => `בלי קטע ${color}`,
    lessRain: 'פחות זמן בגשם',
    weakerGusts: 'משבים חלשים יותר',
    leaveAtNoLevel: (hhmm: string, color: string) => `יציאה ב־${hhmm}: בלי קטע ${color}`,
    leaveAtLessRain: (hhmm: string, m: number) => `יציאה ב־${hhmm}: כ־${m} דק׳ פחות בגשם`,
  },
  /** Risk wording, SPEC §7. `place` may be empty: the sentence then leaves the place out. */
  risk: {
    road: (ref: string) => `כביש ${ref}`,
    clear: 'אין סיכון משמעותי לאורך המסלול',
    clearPartial: (n: number) => `אין סיכון משמעותי ב־${n} הדקות הראשונות; המשך המסלול לא נבדק`,
    noData: 'אין נתוני מזג אוויר כרגע',
    gustAt: (v: number, place: string, hhmm: string) => `משבי רוח עד ${v} קמ״ש${place ? ` ליד ${place}` : ''} בסביבות ${hhmm}`,
    gustWindow: (v: number, place: string, from: string, to: string) =>
      `משבי רוח עד ${v} קמ״ש${place ? ` ליד ${place}` : ''} בין ${from} ל־${to}`,
    gustMaybe: (v: number, place: string, conf: string) => `ייתכנו משבי רוח של ${v} קמ״ש${place ? ` ליד ${place}` : ''} (${conf})`,
    crosswind: (place: string) => `רוח צד חזקה צפויה${place ? ` ליד ${place}` : ''}`,
    /** \u2060 keeps the hours on one line */
    rainChance: (p: number, place: string, from: string, to: string) => `${p}% סיכוי לגשם${place ? ` ליד ${place}` : ''}, ${from}\u2060–\u2060${to}`,
    rainChanceMeans: (p: number) => `ב־${p / 10} מתוך 10 מצבים כאלה יורד גשם במקום הזה בשעה הזו`,
    rainModel: (place: string, hhmm: string) => `גשם צפוי${place ? ` באזור ${place}` : ''} בסביבות ${hhmm} (תחזית)`,
    heavyRain: (place: string) => `גשם עז${place ? ` ליד ${place}` : ''}: ראות מוגבלת ומים על הכביש`,
    wetRoute: (m: number) => `הכביש עשוי להיות רטוב אחרי גשם שירד לפני כ־${m} דק׳`,
    firstRain: 'גשם ראשון אחרי תקופה יבשה: הכביש עלול להיות חלק מהרגיל',
    glare: (place: string) => `שמש נמוכה מול כיוון הנסיעה${place ? ` ליד ${place}` : ''}`,
    ice: (place: string) => `טמפרטורה נמוכה${place ? ` ליד ${place}` : ''}: ייתכן קרח`,
    thunderstorm: (place: string, hhmm: string) => `סופת רעמים אפשרית${place ? ` ליד ${place}` : ''} בסביבות ${hhmm}, לפי המכ״ם`,
    lowVisibility: (place: string, v: string) => `ראות מוגבלת${place ? ` ליד ${place}` : ''}: כ־${v}, נמדד בשדה התעופה`,
    /** beside the verdict: adds no level (SPEC §9.4) */
    strongerGusts: 'גשם עז בסביבה: משבים חזקים מהתחזית אפשריים',
    singleModel: 'התחזית מבוססת על מודל יחיד; אי־ודאות גבוהה',
    /** SPEC §7 */
    imsWarning: (color: string, label: string, region: string) => `אזהרת השירות המטאורולוגי (${color}): ${label}${region ? ` — באזור ${region}` : ''}`,
    confidenceMedium: 'ודאות בינונית',
    confidenceLow: 'ודאות נמוכה',
  },
  map: { myPosition: 'המיקום שלי', layers: 'מה מוצג על המפה', closeLayers: 'סגירה', locate: 'חזרה למיקום שלי' },
  /** rain ahead while riding, from the radar (SPEC §7, §9.4) */
  rain: {
    rain: 'גשם',
    possible: 'גשם אפשרי',
    heavy: 'גשם עז',
    maybeHeavy: 'ייתכן גשם עז',
    here: 'בקטע הזה',
    soon: 'בדקות הקרובות',
    byRadar: 'לפי המכ״ם',
    screen: {
      about: (m: number) => `בעוד כ־${m} דק׳`,
      between: (a: number, b: number) => `בעוד ${a}–${b} דק׳`,
      within: (m: number) => `ב־${m} הדקות הקרובות`,
    },
    voice: {
      about: (m: number) => `בעוד ${m} דקות`,
      between: (a: number, b: number) => `בעוד ${a} עד ${b} דקות`,
      within: (m: number) => `ב־${m} הדקות הקרובות`,
    },
  },
  /** spoken (SPEC §7): short, no abbreviations */
  voice: {
    gusts: (v: number) => `משבים עד ${v}`,
    crosswind: 'רוח צד חזקה',
    here: 'בקטע הזה',
    inMinutes: (n: number) => (n === 1 ? 'בעוד דקה' : n === 2 ? 'בעוד שתי דקות' : `בעוד ${n} דקות`),
    silentOn: 'מצב שקט',
    newRoute: 'מסלול חדש',
    /** "המסלול החדש עובר במשבים בעוד 12 קילומטר" (SPEC §5.4) */
    newRouteThrough: (what: string, where: string) => `המסלול החדש עובר ${what} ${where}`,
    through: {
      gust: 'במשבים',
      crosswind: 'ברוח צד חזקה',
      rain: 'בגשם',
      heavyRain: 'בגשם עז',
      firstRain: 'בגשם ראשון',
      wetRoute: 'בכביש רטוב',
      glare: 'מול שמש נמוכה',
      ice: 'באזור שבו ייתכן קרח',
      thunderstorm: 'ליד סופת רעמים אפשרית',
      lowVisibility: 'באזור עם ראות מוגבלת',
      imsWarning: (type: string) => `באזור עם אזהרת השירות המטאורולוגי: ${type},`,
    },
    calmerRoute: (min: number) => `יש מסלול עם פחות סיכון, ארוך יותר ב${min === 1 ? 'דקה' : min === 2 ? 'שתי דקות' : `־${min} דקות`}`,
  },
  /** ride screen (SPEC §5.4) */
  ride: {
    screen: 'ניווט',
    m: 'מ׳',
    km: 'ק״מ',
    min: 'דק׳',
    hours: 'שעות',
    kmh: 'קמ״ש',
    eta: 'הגעה',
    then: 'ואז',
    waiting: 'מחכה לקליטת GPS…',
    offRoute: 'מחוץ למסלול',
    rerouting: 'מחשב מסלול מחדש',
    rerouteOffline: 'מחוץ למסלול. אין אינטרנט, ננסה שוב.',
    rerouteFailed: 'מחוץ למסלול. לא הצלחנו לחשב מסלול חדש, ננסה שוב.',
    rerouteStopped: 'מחוץ למסלול. לחישוב חדש: עצירת ניווט ויציאה מחדש.',
    takeCalmer: (min: number) => `לעבור למסלול עם פחות סיכון (+${min} דק׳)`,
    offRouteRisk: 'הסיכון בדרך לא ידוע מחוץ למסלול',
    noArrival: 'שעת ההגעה לא ידועה',
    approximate: 'הטלפון משתף רק מיקום משוער. לניווט צריך מיקום מדויק: הגדרות הטלפון ← אפליקציות ← הדפדפן ← הרשאות ← מיקום ← מיקום מדויק.',
    /** tag of an official warning (SPEC §14.7) */
    imsTag: 'אזהרת IMS',
    here: 'עכשיו, בקטע הזה',
    inDistance: (km: string, min: string) => `בעוד ${km} · ${min}`,
    gusts: (v: number) => `משבים עד ${v} קמ״ש`,
    clearFor: (n: number) => `אין סיכון משמעותי ב־${n} הדקות הקרובות`,
    clearAll: 'אין סיכון משמעותי עד היעד',
    limit: (v: number) => `מהירות מותרת ${v} קמ״ש`,
    sound: (mode: string) => `קול: ${mode}. לחיצה מחליפה`,
    gotIt: 'הבנתי',
    screenRefused: 'הטלפון לא מאפשר להשאיר את המסך דולק, כנראה בגלל חיסכון בסוללה. בלי מסך דולק הניווט נעצר.',
    screenUnsupported: 'הדפדפן הזה לא יודע להשאיר את המסך דולק. בלי מסך דולק הניווט נעצר.',
    overview: 'כל המסלול',
    follow: 'חזרה למיקום שלי',
    holdHint: 'לחיצה ארוכה',
    strip: (at: string, time: string, km: string) => `הגעה ב־${at}, עוד ${time}, ${km}. עוד אפשרויות`,
    stop: 'עצירת ניווט',
    share: 'שיתוף',
    shareText: (to: string, at: string) => `אני בדרך אל ${to}. הגעה משוערת: ${at}`,
    arrived: 'הגעת ליעד',
    rideTime: 'זמן נסיעה',
    rideDistance: 'מרחק',
    rainOnWay: 'גשם בדרך',
    none: 'ללא',
    unknown: 'אין נתונים',
    oldForecast: (m: number) => `תחזית מלפני ${m} דק׳`,
    warningsCrossed: 'אזהרות בדרך',
    summaryNote: 'גשם ומשבים: לפי התחזית, המכ״ם והתחנות בזמן שעברת בכל מקום.',
  },
  /** source chips (SPEC §6 flow 5) */
  health: {
    warnings: 'אזהרות השירות המטאורולוגי לא זמינות כרגע',
    stations: 'תחנות המדידה לא זמינות כרגע',
    visibility: 'מדידות הראות משדות התעופה לא זמינות כרגע',
  },
  /** Radar bar on the map (SPEC §11.4, §14.6, §2 rules 3–4) */
  radar: {
    bar: 'מכ״ם גשם',
    play: 'הפעלת אנימציית המכ״ם',
    pause: 'עצירת אנימציית המכ״ם',
    scrub: 'זמן המכ״ם',
    /** times in a left-to-right isolate so "≈" stays in front of the clock in RTL */
    interpolated: (hhmm: string) => `\u2066≈${hhmm}\u2069 · אינטרפולציה`,
    /** display forecast (SPEC §11.4): never shown as an observation */
    forecastWord: 'תחזית',
    forecast: (hhmm: string) => `תחזית · \u2066${hhmm}\u2069`,
    ago: (hhmm: string, m: number) => `\u2066${hhmm}\u2069 · לפני ${m} דק׳`,
    stale: 'מכ״ם לא מעודכן',
    noRain: 'אין גשם באזור',
    unavailable: 'מכ״ם לא זמין כרגע',
    atDeparture: 'לפי שעת היציאה',
    latestFrame: 'התמונה האחרונה',
    legendLight: 'חלש',
    legendHeavy: 'חזק',
    credit: 'מכ״ם: השירות המטאורולוגי הישראלי, שאינו אחראי למידע ואינו צד לפרסומו',
    /** fallback (SPEC §7 rule 5) */
    fallback: 'מכ״ם IMS לא זמין · מוצג RainViewer',
    creditRainViewer: 'מכ״ם: RainViewer',
  },
  route: {
    locating: 'מאתר את המיקום שלך…',
    loading: 'מחשב מסלול…',
    noOrigin: 'צריך את המיקום שלך כדי לחשב מסלול.',
    busy: 'שירות המסלולים עמוס כרגע. כדאי לנסות שוב בעוד רגע.',
    offline: 'אין חיבור לרשת. המסלול יחושב כשהחיבור יחזור.',
    noRoute: 'לא נמצא מסלול ליעד הזה.',
    error: 'חישוב המסלול לא הצליח. כדאי לנסות שוב.',
    retry: 'לנסות שוב',
    alternatives: (n: number) => (n === 1 ? 'מסלול חלופי אחד' : `${n} מסלולים חלופיים`),
    /** "no highways" is on, but the route still enters one */
    hasFreeway: 'במסלול הזה יש קטע בכביש מהיר',
    otherWithoutFreeway: 'במסלול הזה יש קטע בכביש מהיר. יש מסלול אחר בלי',
    viaValhalla: 'לפי העדפות המסלול שלך',
  },
  firstRun: {
    stepOf: (n: number, total: number) => `שלב ${n} מתוך ${total}`,
    welcome: {
      title: 'משב',
      lead: 'משב מראה לך את מזג האוויר שתפגוש בכל קטע של הדרך, בשעה שתגיע אליו, ומנווט אותך לשם.',
      judgement: 'משב הוא כלי עזר, לא תחליף לשיקול הדעת שלך בדרך.',
      unvalidated: 'ספי הסיכון הם הערכה ראשונית ועוד לא אומתו מול נתוני אמת.',
    },
    profile: {
      title: 'איך נוסעים?',
      lead: 'לפי זה משב מעריך כמה הרוח מורגשת ובוחר מסלול. אפשר לשנות בהגדרות.',
      engineTitle: 'נפח מנוע',
      ccLabel: 'נפח בסמ״ק',
      electric: 'חשמלי',
      ccError: 'נא להזין נפח במספר שלם, עד 5000 סמ״ק',
      sizeError: 'נא לבחור נפח מנוע',
    },
    location: {
      title: 'מיקום',
      lead: 'משב צריך את המיקום שלך כדי להתחיל את המסלול ממך ולהתריע על מה שמחכה בהמשך הדרך.',
      privacy:
        'המיקום נשמר רק בטלפון. לחישוב המסלול והתחזית נשלחות נקודות הדרך לשירותי המפה ומזג האוויר, בלי שם ובלי חשבון.',
      allow: 'אפשר מיקום',
      waiting: 'מחכה לאישור…',
      denied: 'המיקום לא אושר. אפשר להפעיל אותו אחר כך בהגדרות הדפדפן.',
      unavailable: 'לא הצלחנו לקבל מיקום כרגע. ננסה שוב כשתפתח מסלול.',
    },
    places: {
      title: 'בית ועבודה',
      lead: 'אפשר לשמור עכשיו כתובת בית ועבודה ולהגיע אליהן בלחיצה אחת. לא חובה.',
      set: 'בחירה',
    },
  },
} as const;
```
