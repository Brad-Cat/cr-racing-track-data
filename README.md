# cr-racing-track-data

Race track data for the **CR-Racing** app: start/finish lines, sector lines and track outlines.
Data only, no application source.

賽道資料：起終線、分段線、路線圖。只有資料，沒有程式。

| File | Content | Licence |
|---|---|---|
| `venues.json` | Venues, layouts, start/finish and sector lines | see `LICENSE.md` |
| `shapes.json` | Track outlines | ODbL 1.0 |
| `tracks.trk` | Both of the above, packed for the watch (draft format) | see `LICENSE.md` |
| `manifest.json` | Version, sizes, SHA-256, sources | |

`confirmed` is `false` until a person has checked the item. **Everything is unconfirmed in this version.**
Lines go from `left` to `right` as seen in the driving direction. Coordinates are WGS 84 latitude, longitude.

Do not use this data for navigation or safety decisions. 不可用於導航或安全判斷。

## Credits

- Track outlines © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), ODbL 1.0
- Circuit data based on [LapViz.com](https://lapviz.com), modified — [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- Some lines in Japan: [国土地理院 全国最新写真（シームレス）](https://maps.gsi.go.jp/development/ichiran.html)を加工して作成
