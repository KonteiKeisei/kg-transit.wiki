# KG Cities

**[KG Cities](https://github.com/KonteiKeisei/kg-cities)** is a good module on its own: it generates scenes of real US cities from OpenStreetMap, in the 1980s or today, with landmarks and the city's look of the period. KG Transit works directly with it and adds two things to those scenes.

## Automatic metros

The first time the GM views a KG Cities scene that has no network yet, KG Transit sets up the city's real rail network on it, turns it on, and says so in a message:

- the real lines in their real colours, branches split into their own services;
- every station in its real place on the map, with transfers where the lines meet;
- the lines following the real track KG Cities draws, curves and all, so the party rides where the trains really run (traced as travel nodes you can still drag; **Follow the tracks** in the editor traces them again);
- tunnels, elevated track and bridges where they really are, with underground and above-ground platforms to match;
- the fare of the time, and the original subway ride sound.

**The era decides the network.** A 1980s scene gets the network as it ran in its year (1986 unless KG Cities says otherwise): lines and stations that had not opened yet are left out, and stations that had other names then get them. A modern scene gets today's network. A city with no rail in that year says when its first line opened.

| City | Modern | 1986 |
|---|---|---|
| Boston | MBTA Red, Orange, Blue, Green B to E, Mattapan | The exact 1986 MBTA, hand-built, with the Washington Street Elevated |
| New York | NYC Subway (every service), Staten Island Railway, PATH | The stations open in 1986 |
| Washington | Metrorail, all six lines | Red, Orange, Blue and Yellow as far as they were built |
| Philadelphia | Market–Frankford, Broad Street, Norristown, PATCO | The same lines |
| Baltimore | Metro SubwayLink, Light RailLink | The Metro as built by 1986 |
| Atlanta | MARTA Red, Gold, Blue, Green | The North–South and East–West lines |
| Chicago | CTA 'L', all eight lines | The routes of the time under their 1986 names |
| San Francisco | BART, Muni Metro | BART's four routes, Muni J, K, L, M, N |
| Miami | Metrorail, Metromover | Metrorail and the first Metromover loop |
| St. Louis, Detroit, Los Angeles, Las Vegas, Austin | Their rail lines | No rail yet in 1986 (Detroit's People Mover from 1987) |

Everything stays editable like any other network. **Reset to city network** in the editor puts the original back (keeping your party token). Turn the automatic setup off with **Set up city networks** in the module settings; the **Transit network** button then sets it up when you open the editor.

Stations and routes come from OpenStreetMap, opening years from Wikidata. Boston 1986 is exact; other cities' 1986 networks are today's with later lines and stations taken out.

## Flights between cities

KG Cities draws each city's 1986 airports on its maps. With KG Transit, double-clicking an airport books a flight to another city, and the whole trip plays out: the terminal, the jet bridge, the plane in its airline's colours, and arrival in the destination city's scene, generated if you do not have one yet. See [[Air Travel]].

## Without KG Cities

KG Transit works on any scene without it: build your own networks with the editor ([[Your First Network]]). KG Cities without KG Transit is a complete city map module.

## Getting KG Cities

KG Cities is on GitHub at [KonteiKeisei/kg-cities](https://github.com/KonteiKeisei/kg-cities). Install it in Foundry from its manifest URL (**Add-on Modules > Install Module**):

```
https://github.com/KonteiKeisei/kg-cities/releases/latest/download/module.json
```
