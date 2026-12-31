# Licence

The two layers below are independent and are kept separate. Each has its own terms.

## 1. Track outlines — ODbL 1.0

`shapes.json`, and the outline points inside `tracks.trk`, include OpenStreetMap and Open Racetrack DB traces.

> © OpenStreetMap contributors. Available under the Open Database License 1.0.

Full text: `LICENSES/ODbL-1.0.txt`. You may copy, share and adapt this layer if you credit OpenStreetMap
and offer any adapted database under the same licence.

### Additional trace attribution

Batches 3–7 include © OpenStreetMap contributors and [Open Racetrack DB](https://github.com/markthebault/open-racetrack-db/blob/2ca6e8834c6f3d9d23b9d53f2e56138e970f082b/DATA_LICENSE.md) catalogue and trace data under ODbL 1.0. The supplementary catalogue fields and provenance.json are part of this database. Only the trace coordinates were imported as geometry. We selected closed paths, converted coordinate order and grouped shared geometry. TRK1 additionally simplifies and quantizes the coordinates. No supplemental borders, terrain models or track imagery are included.

Keep the source credits recorded per layout in provenance.json, including the original imagery credits where applicable. See [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) and [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/). These database terms do not relicense separate timing material.

## 2. Timing lines

The `source` field of every line in `venues.json` tells which terms apply. The lines in `tracks.trk` are the same ones.

- **`lapviz:…`** — based on LapViz.Circuits, CC BY 4.0. Full text: `LICENSES/CC-BY-4.0.txt`.
  > Circuit data based on LapViz.com (https://lapviz.com), modified — CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/)

  Changes: converted to our format, matched to layouts, lines that did not fit the track left out.
- **`own:…`** — measured by us. © the repository owner, all rights reserved. Published for use by the CR-Racing
  app and watch only; no licence to reuse, redistribute or build other products is granted.
  Lines marked `own:gsi-seamlessphoto` were made by processing 国土地理院 全国最新写真（シームレス）.

The data is provided as is, without warranty.

## Compatibility index

The identifier crosswalk in compat.json follows the LapViz attribution and CC BY 4.0 terms above for LapViz-derived entries. No additional rights in other project materials are granted. This does not change the ODbL terms on OpenStreetMap geometry.
