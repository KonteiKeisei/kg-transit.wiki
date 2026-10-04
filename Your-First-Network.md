# Your First Network

This walks through building a network on any scene. The same steps apply whatever the setting; [[Fantasy Settings]], [[Modern Settings]] and [[Futuristic Settings]] add ideas for each.

## 1. Give the scene a scale

Travel times come from the distance between stations on the map, so the scene must know how big a grid square is. **Do this before placing stations.**

1. Open the scene's settings, **Grid** tab.
2. Set **Grid Units** to `mi` (miles).
3. Set **Grid Scale** to how many miles one square covers: about 0.1 mi for a city map, 1 mi or more for a region or a kingdom.

Until the grid is in miles, the editor shows a warning with a **Scene settings** button. (KG Cities scenes are drawn at real scale and need nothing.)

## 2. Open the network editor

As GM, choose the **Journal Notes** controls on the left of the canvas and click **Transit network** (the train icon). The first time on a scene, transit turns on and the editor opens with a **sample network**: four lines, every kind of train and three transfer stations, with every stop waiting to be placed. Rename it, recolour it, delete what you do not need, or use it as a pattern.

Every change saves straight away.

## 3. Lines

Lines are listed on the left. **New line** adds one. Across the top of the selected line:

| Field | What it does |
|---|---|
| Name | Shown on the map, in the ride and in chat. |
| Colour | The line's colour, on the map icons and in the ride. |
| Type | The train: **Metro**, **Light rail**, **Tram** and **Express** ride in the subway car; **Steam** rides in the steam coach with smoke past the windows. The type sets the speed and how long trains wait at stops. |
| Theme | The look of this line. **Inherit** follows the scene. |

Speeds and stops: Metro 36 km/h and 30 s, Light rail 28 km/h and 25 s, Tram 16 km/h and 20 s, Express 60 km/h and 40 s, Steam 40 km/h and 60 s.

## 4. Stations

The selected line runs down the editor as a line diagram. For each stop:

- **Grip**: drag to change its place on the line.
- **Name**: click and type.
- **Place** (crosshair): the editor tucks away; click the map where the station stands. Click again later to move it.
- **Stop options** (sliders): transfers, the stop's own theme, and its platform.
- **Remove** (x): takes it off this line.

**Add stop** adds one at the end. **Place next** in the footer places every unplaced stop in turn, one click each. While the editor is open you can also drag the station icons on the map.

## 5. Transfers

A station on two lines is a transfer: riders change trains there by themselves. In a stop's options, toggle the other lines it should also be on. The map icon splits between the lines' colours, and the change takes the **Transfer** time from the network settings (4 minutes by default).

## 6. Scenery and time between stations

Between each pair of stations, pick what the riders see:

- **Underground:** Tunnel (theme), Tunnel: brick, Tunnel: rock cave, Tunnel: cyber.
- **Urban:** City, Downtown towers, Old town, Fantasy city, Elevated over the city, Industrial, Dockside.
- **Open:** Suburbs, Countryside, Forest, Mountains, Coast, Bridge over water.

The **minutes** box is optional: empty, the time comes from the length of the track on the map (the grey number is that estimate); type a number to set it yourself.

**Curved track.** A stretch between two stops runs straight until you give it travel nodes. While the editor is open every line is drawn on the map, the selected line on top with its nodes as white dots: **double-click the track** to add a node, **drag** a node to bend the line through it, and **double-click** (or right-click) a node to remove it. A curved stretch shows its node count in the editor, with a **Straighten** button. The tokens ride along the curves, and travel times count the real length.

## 7. Network settings

Click the summary line near the top to open them: **Name** (it speaks the chat messages), **Badge** (one or two letters on every icon), **Fare** (amount and coin, per rider, any distance), **Transfer** minutes, **Party token** (optional: that token rides the line and its members are ticked as riders), and per-car **Sound** and **Interior** for this network.

## 8. Ride it

1. Hover a station to see its name and lines.
2. As GM, **double-click** a station to open **Board**.
3. Tick the riders (or let the party token's members be ticked), pick a destination from the list or click it on the map, and see the route, the changes, the trip length and the arrival time.
4. Choose who pays (each rider, or the party's funds) and who sees the ride (riders only, or everyone).
5. **Board.**

Time runs one game second per real second; pausing the game pauses the train. On the map the ride's tokens travel single file along the track, the party token in front, bobbing gently while the train moves.

The GM's buttons in the ride window (players only get the full screen button):

- **Skip to next stop**: on to the next stop over 5 seconds, then the ride carries on in real time.
- **Get off next stop**: off here if the train is standing at a stop, or on to the next stop over 5 seconds and off there.
- **Arrive**: the rest of the trip over 15 seconds.
- **Emergency stop** (red): the train stops where it is and everyone gets off there.

Getting off, the tokens gather just below the stop in as tight a circle as they make: the party token in the middle, the rest in evenly spaced rings around it.
