INFINITE FRONTIER v0.1.6H.20.16.4 - CITY ARCHITECTURE

WHAT'S NEW
20 core architectural designs are now covered by original GLB models (19 new
core designs + the original tested Atlas Modular Workshop). There are 60 new
scene models covering the wider settlement plot types:
- industrial (16 scenes): weathered industrial buildings, shacks, equipment;
- modular (14 scenes + existing Atlas workshop): machined composite panels;
- garden (15 scenes): lighter structures and green roof/planter details;
- metro (15 scenes): glass towers and layered contemporary sci-fi forms.
The models include shelter, residence, clinic, workshops, depots, markets,
power plants, hangars, greenhouses, water towers, communications, landing
pads and 6/9/12-storey towers. Style-specific variations share an original
1024px embedded texture atlas per pack. There are no external building-model
downloads or paid generation services.

INSTALL
Extract archive to the Files app. Upload all nine game files to the root of
https://github.com/bramleyjr/Infinite-frontier/upload/main
(index.html, sw.js, building-assets.json, building-modular-atlas-workshop.glb,
horizon-scout.glb, city-industrial.glb, city-modular.glb, city-garden.glb,
city-metro.glb). Keep all previous unrelated repository models/icons/manifest.
Do not upload this README. Existing local save key and schemas are unchanged.
Play https://bramleyjr.github.io/Infinite-frontier/ after Pages deploys.
The HUD should show "Building models 20/20" once all assets have loaded.

GAMEPLAY & LIMITATIONS
Existing plot placement, role, settlement economy, population, power,
collision, home interiors, entrances, stairs and ramp remain unchanged.
Existing player-built walls, doors, window frames, pitched/flat roofs, stairs,
foundations and landing pads use the new modular texture atlas; their gameplay
geometry is unchanged. Other equipment, garage internals and furniture have
not been remodeled in this release. New non-home models are exterior visuals,
not new walk-in interiors. Farther buildings and failed asset loads retain
the existing built-in models for mobile performance. Power simulation stays
intact; the new power station exterior is currently a fixed model per style.

VALIDATION
All 60 new model scenes were parsed by the actual game GLB decoder with
verified indices/attributes/UVs, embedded JPEGs, geometry budgets and counts.
Original Atlas GLB remains byte-for-byte unchanged. Four representative
exported models were reimported in Blender and rendered at normalized display
sizes. Preview is a studio render, not an in-game screenshot. JavaScript
syntax and embedded script verified. Package ZIP validated. No full live
mobile benchmark available yet: Josh's phone will be the real performance and
visual check, especially around populated cities. Existing fallback remains.
