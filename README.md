# SST — security system simulator

Design an alarm system for a floor plan, arm it, then run intruders at it and
see whether your design catches them. Use the built-in House, load a ready-made
location (warehouse, museum, hospital, office or store), or draw your own
building.

A single self-contained `SST_Simulator.html` file — markup, styles and script in the same
document, no build step, no package manager, no server, no dependencies.

**Run it:** open [`SST_Simulator.html`](SST_Simulator.html) in a browser (`file://` works), or
serve the folder if you prefer — `python -m http.server 8000`, then open
`http://localhost:8000/SST_Simulator.html`.

---

## Architecture

![Architecture of SST_Simulator.html](architecture.svg)

The plan is the only building geometry that is stored. Walls, the solids that
block line of sight, the room graph and the scenario list are all *derived* from
the rooms and openings, and re-derived after every edit — which is what lets you
draw your own building and have everything downstream still work.

---

## Build

Drag devices from the left palette onto the plan. Nine types, each with a price,
so the design has a budget attached to it:

| Device | Price | Notes |
| --- | --- | --- |
| Control Panel | $199 | Required before the system will arm. One only. |
| Keypad | $59 | Where a resident disarms. Put it near the entry door. |
| Contact | $25 | Reed switch for a door or window. Trips when it opens or is smashed. |
| Motion (PIR) | $45 | Cone of detection, raycast against the walls. |
| Glass Break | $55 | Acoustic, omnidirectional, hears glass smashed in range. |
| Camera | $129 | Records evidence. Only alarms if AI detection is switched on. |
| Siren | $79 | Without one, an alarm is silent. |
| Smoke Detector | $49 | 24-hour zone — fires even when the system is disarmed. |
| Panic Button | $35 | Manual hold-up button. Press it in the inspector, or use the header Panic button / `P`; it raises a silent alarm instantly, armed or not. |

Contacts refuse to go anywhere except a door or window, and refuse to double up
on one that is already covered. Room sensors have to be inside a room.
Everything snaps, and an invalid drop tells you why instead of silently
failing. Drag a placed device back off the plan to delete it. Panic buttons can
also be placed straight from Blueprint mode with the **Panic button** tool
(`B`). Layouts saved by older versions are migrated automatically — their door
and window contacts become the single Contact type.

## Configure

Click a device for the inspector: zone name, zone type, partition, range, field
of view, aim, pet immunity, camera AI detection, door chime, and zone bypass.
Rename a zone in the inspector, or double-click its label in the Zones list;
clear the name to return to the automatic label. The
inspector also shows the loop type (EOL, DEOL, supervised or IP), response time
and ULC listing, and the same summary follows the cursor while you drag a
device onto the plan or move one around. Aim a sensor with the slider, by
dragging the handle on the end of its cone, or with `[` and `]`.

Select a **keypad** and you can program the exit delay from it, the way you
would on a real panel. It is a system-wide setting, so it stays in step with the
Exit delay slider in the sidebar whichever one you move. Set it to zero and
arming takes effect the moment you press Arm.

Detection cones are raycast against the walls, so they spill through doorways
and get cut off by partitions — which is the whole point of placing a sensor
well rather than just dropping it in the middle of a room.

## Arm

The zone model follows how real panels behave:

- **Perimeter** — instant alarm.
- **Entry / Exit** — starts the entry countdown so a resident can reach the keypad.
- **Interior follower** — alarms instantly *unless* an entry delay is already
  running, and is ignored entirely in Arm Home.
- **24-hour** — always live, armed or not.

**Arm Home** watches the perimeter only, so people can move around inside.
**Arm Away** watches everything. Exit and entry delays are adjustable, the panel
refuses to arm a partition while one of its contacts is open, and the monitoring
centre is notified a few seconds into an alarm.

## Partitions

A partition is a separately armable area — House, Garage, Shed, the upstairs
flat. Give each zone a partition in the inspector and it is watched, counts
down and alarms independently of the rest.

- **Add partition** in the Partitions panel. The highlighted one receives new
  devices; click a name to rename it, or a zone group header to make it active.
- Each partition card has its own **Home**, **Away** and **Off** buttons and its
  own status (Off / Home / Away / Entry / Exit / Alarm).
- The header buttons are the master controls: they arm or disarm **every**
  partition at once.
- The Zones panel is grouped by partition, so you can see at a glance which
  areas are live and which are quiet.
- Arming checks only the contacts of the partitions being armed. Deleting a
  partition moves its devices to the first one rather than losing them.

This is how a real multi-area panel behaves: leave the garage armed while the
house is occupied, or arm the house while the shed stays on its own schedule.

## Simulate

Pick a scenario and press Run:

- Intruder through the front door, the back door, or the garage
- Intruder smashing a living-room or bedroom window
- Two intruders entering at opposite ends of the house
- A resident coming home — does the entry path let them disarm in time?
- A resident already inside, walking from the office to the kitchen — does
  Arm Home actually let someone move around?
- A pet roaming — does your motion configuration false-alarm?
- A kitchen fire — a 24-hour zone test

In commercial locations, the resident scenarios are worded as employees and
after-hours activity. Panic buttons are 24-hour zones: press the one in the
inspector, the header **Panic** button, or `P` and the alarm starts immediately.
It is a hold-up alarm, so the siren stays quiet, but the alarm state, status
indicator and monitoring dispatch still work.

Actors path-find room to room through the door graph, but their route is random
each run: they take different doors, wander through side rooms and pause at
different spots instead of walking centre to centre. They never cut through
walls — every room change goes through a real door or archway — and they open
doors behind them and break glass on the way in. You get live zone LEDs, a
timestamped event log, a siren and countdown beeps over WebAudio, and a scored
report at the end: time to detection, time to alarm, camera footage captured,
floor coverage, cost, and specific advice on what to change.

Press **Coverage** at any time for a heatmap of what your motion sensors and
cameras actually see.

## Locations

The Blueprint panel has a location picker with six ready-made buildings:

| Location | Layout |
| --- | --- |
| House | The built-in home: living room, kitchen, garage, hallway, two bedrooms, bathroom and office |
| Warehouse | Open warehouse floor, office, staff room and loading dock |
| Museum | Entrance lobby and main hall leading to three galleries |
| Hospital | Reception, waiting room, clinic, corridor and three wards |
| Office | Reception, open office, meeting room, break room, server room and storage |
| Store | Sales floor, stockroom, office and back hall |

Loading a location replaces the current plan and its devices. The House keeps
its curated scenarios; the other locations generate a scenario list from their
layout. The location is saved with your system, so it is still there next
visit. **House** restores the built-in plan.

## Draw your own plan

Press **Blueprint** to edit the current plan — start from the built-in House or
a loaded location, or clear it and draw your own. The left panel becomes a set
of tools:

| Tool | Key | What it does |
| --- | --- | --- |
| Select / move | `S` | Rename a room, drag it to move it, drag a corner to resize |
| Room | `R` | Drag out a rectangle on a 10px grid |
| Door | `D` | Click a wall — interior or exterior |
| Archway | `A` | An opening with no door, so nothing to put a contact on |
| Window | `W` | Click an exterior wall |
| Panic button | `B` | Click inside a room — a 24-hour hold-up zone |
| Erase | `E` | Click a room or an opening |

A plan is only rooms and openings. **Walls are derived**: put two rooms edge to
edge and the shared edge becomes an interior wall, while anything with open air
on one side is exterior. Doors work out for themselves which two rooms they
join and whether they face outside, and they are named after the room they
serve. Rooms may touch but not overlap, and an opening has to fit inside one
unbroken stretch of wall.

Everything downstream rebuilds from what you draw:

- **Line of sight and sensor cones** are cast against the new walls.
- **The room graph** is rebuilt from the doors, so intruders and residents
  path-find through your layout.
- **The scenario list is regenerated** — intruders for up to four exterior
  doors and two window smashes, a two-intruder split entry, a resident
  arriving, a resident walking between the two rooms furthest apart, a pet,
  and a fire in the largest room. An exterior archway counts as a way in,
  because it is a hole in the wall.
- **Presets become Auto-fit**, which designs a system for the current plan
  rather than for the House.

Devices follow their mounting point: contacts move with their door or window,
and anything whose room or opening you delete is removed with a line in the
event log saying so. Moving a room takes its doors and windows with it;
resizing can leave one with nowhere to sit, and that one is dropped. Corner
handles are only live on the selected room, because rooms that meet at a point
share that corner.

**The first plan edit you make to the built-in House makes it your own plan.**
It then gets saved with your devices, and the hand-written scenario list that
plan came with is replaced by one generated from the rooms and doors that
actually exist — otherwise a scenario could still be pointing at a room you
have just deleted. A scenario is only offered if its entry, its target and the
route between them are all still there.

Press **Done** to go back to building the alarm system. Your plan is saved
alongside your devices, and **House** restores the built-in plan.

## Presets and persistence

Three starting points for the House — Budget ($457), Recommended
($1352), Everything ($2336) — or Auto-fit, with three coverage levels, for a
loaded location or a plan you draw. Your layout, partitions *and your plan* are
saved to `localStorage` and restored next visit.

## Keys

| Key | Action |
| --- | --- |
| `Del` | Remove the selected device, or the selected room/opening in Blueprint |
| `[` `]` | Rotate the selected device |
| `C` | Toggle the coverage heatmap |
| `P` | Press an installed panic button |
| `Space` | Pause / resume a running scenario |
| `Esc` | Deselect, close a dialog |
| `S` `R` `D` `A` `W` `B` `E` | Blueprint tools: select, room, door, arch, window, panic button, erase |

## Worth knowing

**The presets are meant to disagree with each other.** Budget is perimeter-light:
a window smash is usually caught in a few seconds, where Recommended often
catches it almost immediately. Budget misses the kitchen fire completely,
because it has no smoke detectors. Everything typically scores *worse* than
Recommended on both resident scenarios, because contacts on interior doors sit
on instant perimeter zones. Walk from the office to the kitchen on Arm Home and
Recommended stays silent — the motion sensors see you and correctly ignore you —
while Everything often puts the siren on within a second of the office door
opening. Actor routes are random, so exact detection times vary from run to run.
More devices is not the same as a better design.

**A long entry delay is a real trade-off, not a free one.** At the 30-second
default, an intruder through the front door can be in and out before the siren
ever sounds. Shorten it, or put that door on a perimeter zone and accept that
residents have to disarm from outside.

**Coverage percentage is not the score.** A perimeter-first design with modest
interior coverage beats a house full of motion sensors, because it detects at
the boundary instead of after the intruder is already inside.

## Feedback

Bugs, feedback and requests: **pedrockstp@gmail.com**

YouTube: [Pedro Teixeira Pinheiro @pedrockstp](https://www.youtube.com/@pedrockstp)
