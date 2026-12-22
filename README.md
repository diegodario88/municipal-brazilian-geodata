## Municipal Brazilian Geodata

Boundaries and geolocation of all 5571 Brazilian municipalities. The data is split by state: each file is named after the federative unit initials, so Paraná is at `data-output/PR.json`.

## Format

Each file is a JSON array with one object per municipality (one per line, no indentation). It is not a GeoJSON `FeatureCollection`: `perimetro` and `centroide` are [GeoJSON](https://geojson.org/) geometry objects embedded in each record.

| Key | Description |
|---|---|
| `codigo_ibge` | 7-digit IBGE municipality code |
| `nome` | Municipality name |
| `uf` | Federative unit initials |
| `perimetro` | Boundary, `Polygon` or `MultiPolygon` |
| `centroide` | Reference point of the municipality, `Point` |
| `capital` | Whether it is the state capital |
| `codigo_siafi` | SIAFI code |
| `ddd` | Area code |
| `fuso_horario` | IANA time zone |

Coordinates are `[longitude, latitude]` in SIRGAS 2000 (EPSG:4674), which matches WGS 84 within centimeters. Boundaries use 5 decimal places.

## Example

Shortened to the first three points of the boundary, and indented for reading:

```json
  {
    "codigo_ibge": 1200013,
    "nome": "Acrelândia",
    "uf": "AC",
    "perimetro": {
      "type": "Polygon",
      "coordinates": [[
        [-67.12466, -9.96985],
        [-67.12424, -9.9697],
        [-67.11396, -9.96597]
      ]]
    },
    "centroide": { "type": "Point", "coordinates": [-66.8972, -9.82581] },
    "capital": false,
    "codigo_siafi": 643,
    "ddd": 68,
    "fuso_horario": "America/Rio_Branco"
  }
```

## Loading notes

- Boundaries were simplified with a tolerance of about 11 m, preserving the borders shared by neighbors (PostGIS `ST_CoverageSimplify`).
- Rounding leaves a couple of self-touching rings, so run `ST_MakeValid` (or equivalent) when loading.
- The two IBGE "operational areas" (Lagoa Mirim and Lagoa dos Patos) are not municipalities and are not included; a point inside them belongs to no record.

## Source

- Boundaries: [IBGE](https://www.ibge.gov.br) *Malha Municipal Digital* 2025 (`BR_Municipios_2025` shapefile).
- `centroide`, `capital`, `codigo_siafi`, `ddd` and `fuso_horario`: [Kelvins](https://github.com/kelvins/municipios-brasileiros).

## Issues / Pull Requests

If you find any problem with this dataset, please let me know.

If you have a change to propose, create a pull request.

## TODO list

- Add Topojson data
- Add SQL version
- Add Check constraint on pipeline

## Inspired on
- [Kelvins](https://github.com/kelvins/Municipios-Brasileiros)
- [Luiz Pedone](https://github.com/luizpedone/municipal-brazilian-geodata)

## License

[MIT License](LICENCE) (c) 2022 Diego Dario
