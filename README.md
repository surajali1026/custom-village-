# Custom Village — Smart District Simulator

A mobile-friendly village and district development simulation prototype.

## Current prototype
- Fictional village planning board with roads, homes, shops, schools, health centres, water, internet towers, farms, parks, solar and markets
- Village treasury, population, employment, happiness and infrastructure indicators
- Monthly income and expense simulation
- Multiple villages managed in one district, with separate village progress snapshots
- Real-world place search in India using OpenStreetMap Nominatim
- Interactive street map and Esri World Imagery satellite layer
- OpenStreetMap reference import for visible road lines and building footprints via Overpass
- Place planned development assets at real-world map coordinates
- Regular village elections, by-elections after a seat becomes vacant, fictional vote counts, election history and no-confidence motion
- Local save/load in browser storage

## Run
Open [index.html](./index.html) in a modern browser with an internet connection. Map features load from external providers.

## Map and data notes
The real map view is a location/planning reference, not a live satellite feed. Satellite imagery is provided by Esri and is subject to Esri's terms and attribution requirements. OpenStreetMap data is © OpenStreetMap contributors and is available under the ODbL. Nominatim and Overpass are community services with usage policies; avoid bulk or high-frequency requests. Imported OSM roads/buildings are a visual reference layer and are not yet converted into editable 3D terrain or a complete cadastral model. Coverage and accuracy vary by village.

## Important limitations
- The current build board is 2D and fictional; the real map view is a separate geospatial planning layer.
- Placed real-map assets are saved as proposed project markers, not construction permits or real-world changes.
- Election results, candidates, voter counts and political events are fictional game simulation data, not actual election results.
- There is no real-time satellite imagery, live citizen data, online multiplayer, or native Android package yet.

## Roadmap
1. Convert imported geospatial features into editable village plots and 3D terrain
2. Add richer citizen, household, business, agriculture, transport and utility simulations
3. Add district-level budgets, inter-village roads and shared services
4. Expand governance: ward seats, terms, nomination rules, re-election and election calendar
5. Build a full 3D client and package for Android/PC
