# Licence

The two layers below are independent and are kept separate. Each has its own terms.

## 1. Track outlines — ODbL 1.0

`shapes.json`, and the outline points inside `tracks.trk`, are derived from OpenStreetMap.

> © OpenStreetMap contributors. Available under the Open Database License 1.0.

Full text: `LICENSES/ODbL-1.0.txt`. You may copy, share and adapt this layer if you credit OpenStreetMap
and offer any adapted database under the same licence.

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
