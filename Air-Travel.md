# Air Travel

Flights need **[KG Cities](https://github.com/KonteiKeisei/kg-cities)**: its scenes draw each city's airports of 1986 in violet, terminals as buildings and the airfield's edge dashed. Hover one to read about it; as GM, double-click it to book a flight.

## Booking

1. **Who's flying**: tick the travellers, or **Whole party**. **Waive** lets someone fly free.
2. **Destination**: a city (every other city with an airport), then one of its airports. **Checking bags** adds the ticket counter and the baggage carousel.
3. The plan appears: the airline and aircraft of the day for that route (Eastern, Delta, TWA, Pan Am, United, American, Northwest and others; the 747, DC-10, L-1011, A300 and 767), the distance, and every step curb to curb with its time.
4. **Fare**: the 1986 coach fare for the distance (the government's fare level, revised every six months), converted to coins by **Plane tickets: copper per dollar**. Pay from each traveller or the party's funds.
5. **Encounter on the way** (optional): one of your scenes, at a point of the trip: the departing airport, on the plane before takeoff, during the flight, on the plane after landing, or the arriving airport.
6. **Fly.**

## The trip

The trip runs in real time from curb to curb, so the table can play it out; pausing the game stops the clock.

The trip is eight scenes, each filling the free part of the canvas (under the scene navigation, beside the scene controls and the sidebar, above the chat's bottom line and any camera dock), with Foundry's interface on top as usual:

1. **Departure terminal** (curb to gate): that airport's own 1980s terminal, still, the tarmac out of the windows by day or at dusk and the weather falling past the glass. The terminal's ambiance plays.
2. **Jet bridge** (boarding), the ambiance quieter.
3. **Cabin, taxiing out**: the cabin full screen, a generic airport out of its windows in perspective. Taxiway lights and signs come from the front and slide back past the window, with the runway, hangars, the terminal and its parked planes, and the city beyond. The cabin sounds of taxiing play, and the captain speaks to the cabin as it sets off. The last 20 seconds are the takeoff: full power, the runway rushes by faster and faster, the nose comes up, and the ground falls away until there is only sky. The takeoff's roar is timed so its wheels leave the runway with the plane's, and carries on into the flight, fading into the cruise. After dark the airport is lit and the cabin lights are turned down.
4. **Flight** (in the air): the plane from the side in its airline's tail colour (or your own livery), buffeted gently by the weather, the jets roaring. After dark the plane flies with its lights on: lit windows, navigation lights, flashing beacons and strobes. The cabin shows in its own window, like the subway ride window: in the corner beside the sidebar, above the chat's bottom line, resizable, with an expand button anyone can use to fill the screen.
5. **Landing**: the last 20 seconds of the flight, seen from the cabin. Only sky at first, then the ground coming up, a flare, and touchdown as the flight ends, the landing's sound timed so its touchdown and reverse thrust fall on that moment. The captain's word before landing starts with the descent.
6. **Cabin, taxiing in**: the rollout slowing on the runway, then taxiing to the gate and rolling to a stop.
7. **Jet bridge** (off the plane).
8. **Arrival terminal** (baggage claim and leaving the airport).

- Each change of scene fades to black and back up on the next one, once its art has loaded; steps within a scene change nothing on screen.
- The status line shows each step and the time it has left ("Boarding · 14 min left"); the arrival time stays top right.
- **Music**: any playing playlists stop when the flight is booked (and when it continues after an encounter); the arrival scene starts its own.
- **The captain's announcements** can be your own: **Flights: captain's word at taxi** and **Flights: captain's word before landing** in the module settings take any audio file, any length.
- **Weather**: the departure city's until halfway through the flight, then Calendaria rolls the destination's (its scene's climate zone) and the rest of the trip, the arrival terminal and the destination scene show it.

## The GM's controls

- **Speed** ×1 to ×60: the clock and the weather run faster; the plane and the clouds never do.
- **Skip to** the next step: boarding, taxi, takeoff, landing, the gate, baggage claim, arrival. **Takeoff** lands 10 seconds before the roll and **landing** just before the descent, so both play out in full. The clock moves straight there (no time-skip cinematic), the screen changes scene if needed, and the sounds pick up where they belong, crossfading rather than starting over. When an encounter comes first, the button is **Skip to encounter** and stops there.
- **Continue flight** (after an encounter): the trip picks up where it stopped.

## Arrival

Behind the flight, the destination city's scene is found (one of that city and era whose map covers the airport) or generated by KG Cities. At the end the travellers' tokens move to the arrival terminal, gathered in a tight circle with the party's group token in the middle, the scene opens for everyone, and every view centres on the party.
