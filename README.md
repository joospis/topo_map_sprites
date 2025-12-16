# FGDC Geologic Map Icons for use in MapLibre/Mapbox

Icons extracted from the [FGDC Digital Cartographic Standard for Geologic Map Symbolization](https://github.com/davenquinn/geologic-patterns). Spritesheets were generated using [spreet](https://github.com/flother/spreet).

Includes `test_server.py` for testing the sprites in [Maputnik](https://github.com/maplibre/maputnik).

## Commands used to generate spritesheets

```bash
spreet svg fgdc_icons --ratio 4
spreet svg fgdc_icons@2x --ratio 8

