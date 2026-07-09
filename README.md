# football-faces

Background-removed **player face cutouts** for ~7,300 footballers, with a metadata
file covering every one — free to use for football data projects, card makers,
visualisations, dashboards, etc.

Each image is a transparent-background PNG headshot, keyed by the player's
Transfermarkt ID, so it joins cleanly to any Transfermarkt-based dataset.

```
faces/{transfermarkt_id}.png    ~7,300 transparent PNG cutouts
metadata.json                   all players, keyed by id (see schema below)
metadata.csv                    same data as a flat CSV
```

## Metadata schema

Both `metadata.json` (keyed by `player_id`) and `metadata.csv` carry, per player:

| field | description |
|-------|-------------|
| `player_id` | Transfermarkt player id (also the face filename) |
| `name` | common name |
| `full_name` | full/birth name where known |
| `position` | detailed position (e.g. `Midfield - Attacking Midfield`) |
| `main_position` | Goalkeeper / Defender / Midfield / Attack |
| `date_of_birth` | ISO date |
| `nationality` | citizenship(s) |
| `country_of_birth`, `place_of_birth` | birthplace |
| `height_cm` | height |
| `foot` | preferred foot |
| `transfermarkt_slug`, `transfermarkt_url` | link back to the source profile |
| `source_image_url` | the original Transfermarkt portrait |
| `face_file` | relative path to the cutout in this repo |

## How the cutouts were made

Source portraits were taken from Transfermarkt and had their backgrounds removed
with [`rembg`](https://github.com/danielgatis/rembg) (ISNet general-use model),
then saved as transparent PNGs. Some source portraits are tightly cropped, so a
few faces are cut at the very top of the head — a known limitation of the source
images, not the cutout process.

## Usage

```python
import json
meta = json.load(open("metadata.json", encoding="utf-8"))
p = meta["28003"]                     # -> Lionel Messi
print(p["name"], p["nationality"])
img = f"faces/{p['player_id']}.png"   # the transparent cutout
```

## Attribution, copyright & disclaimer

Player photos and biographical data originate from **Transfermarkt**
(<https://www.transfermarkt.com>). This repository is an unofficial,
non-commercial community resource and is **not affiliated with or endorsed by
Transfermarkt**. The underlying images and data remain the property of
Transfermarkt and/or their respective rights holders; they are redistributed
here in derived (background-removed) form for research and non-commercial use.
If you are a rights holder and want content removed, open an issue.

Please credit Transfermarkt as the source of the photos and data when you use
these files.
