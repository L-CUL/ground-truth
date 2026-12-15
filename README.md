# Ground Truth: BHHS HSIE Fieldwork Hub

Maps and satellites show a place from above. Geographers check them on the ground. Each year group adds a layer:

- Water: Year 7, Killarney Chain of Ponds (from 2027)
- Streets and trees: Year 8, Terry Road and the campus tree inventory (from 2027; trees from 2028)
- Soil: Year 9 (from 2028)
- Canopy and heat: Year 10, Changing Places (from summer 2028–29)

## Files
- `index.html`: the hub.
- `riverstone-topo.webp`: topographic base map from Riverstone 9030-1S (July 2025).
- `data/`: the live data. The hub reads these names exactly:
  - `bom-shanes-park.csv`: Bureau of Meteorology daily rainfall, station 067081. Replace with a fresh download before each sampling day.
  - `streamwatch.csv`, `liveability.xlsx`, `trees.csv`, `heat-loggers.csv`, `heat-readings.csv`, `heat-surfaces.csv`, `legacy.csv`: add each when its first data is collected.
- `templates/`: empty versions of every data file with the correct column headings. Copy one into `data/`, fill it in, and upload.

Before uploading, check a file with "For teachers: preview a data file and check it" at the bottom of the hub.

All contributors are anonymous. No names, faces or addresses are published.

## Credits
Map shapes © OpenStreetMap contributors (ODbL). Topographic map and satellite imagery © State of New South Wales (Spatial Services, a business unit of the Department of Customer Service NSW), CC BY 4.0. Streamwatch archive © Greater Sydney Landcare Network, CC BY. Rainfall © Commonwealth of Australia, Bureau of Meteorology. Census data: Australian Bureau of Statistics, 2016 and 2021 Census QuickStats, CC BY 4.0. Heat method adapted from the 50°C: Climate, Heat and Resilience program (Western Sydney University and Powerhouse).
