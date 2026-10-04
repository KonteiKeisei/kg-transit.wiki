# Custom Art and Sound

## Car interiors

The ride window is a car interior with **transparent windows**, looking down the car at its end door, with the scenery drawn behind it. You can replace it:

- **For every network**: Configure Settings > KG Transit > **Subway car: interior image** or **Steam coach: interior image**.
- **For one network** (a city's own cars, a fantasy line's carriage, a sleek maglev): the network settings in the editor have a **Sound** and **Interior** for each car type, overriding the module settings for that network only.

The art must be **1672 x 941 px**, the windows transparent (PNG or WebP with alpha). Keep the end door in the middle of the image, where the vanishing point is.

## Sounds

- **Ride sound per car**: module settings, or per network in the network settings. Empty is silent. It fades in, switches when the riders change between a subway and a steam line, dips at stops, and fades out on arrival.
- City networks come with the subway loop. Flights use the jet engines in the air and the terminal ambiance on the ground (**Terminal ambiance volume**, 50% by default).

## Airline liveries

Planes fly white with their tail in the airline's colour. For a full livery, point **Plane liveries folder** at a folder of your own side views, nose to the left on a transparent background, named `<airline>-<plane>.webp` or `.png`, for example `united-dc10.webp` or `twa-l1011.png`.

Airlines: `eastern`, `delta`, `panam`, `twa`, `american`, `united`, `northwest`, `western`, `continental`, `people`, `piedmont`. Planes: `747`, `dc10`, `l1011`, `767`, `a300`.

Your liveries light up at night too: their windows are found in the art. Only use livery art you have the right to use.
