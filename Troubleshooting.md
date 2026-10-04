# Troubleshooting

**Every trip takes about a minute a stop.** The scene's grid is still in feet. Set Grid Units to `mi` and the Grid Scale in the scene's settings ([[Your First Network]], step 1).

**There is no Transit network button.** It is in the **Journal Notes** controls, for GMs only.

**Station icons do not show.** They fade out when you zoom far out; zoom in. Stops that are not placed have no icon: open the editor and click **Place**.

**"No line connects these stops."** The two stations are on lines with no transfer between them. Make a shared station a transfer in its stop options.

**The token does not move.** It needs a party token (set in the network settings, or standing at the boarding station), and the stations on the route must be placed on this scene.

**A stop is underground but should be outside (or the other way round).** Its platform is on Auto, which follows the tunnels. Set **Platform** in the stop's options.

**A KG Cities scene has no network.** Check **Set up city networks** is on, or open the editor with the **Transit network** button. The editor says if the city had no rail line in the scene's year. If the scene had a network before (the sample one, say), use **Use city network** in the editor.

**No sound.** Pick a ride sound for the car in the module settings (or the network settings), and check the Environment volume in Foundry's audio settings.

**The flight cannot reach its destination.** [KG Cities](https://github.com/KonteiKeisei/kg-cities) must be active to find or generate the destination city's scene.

Something else? Open an issue on the [repository](https://github.com/KonteiKeisei/kg-transit/issues).
