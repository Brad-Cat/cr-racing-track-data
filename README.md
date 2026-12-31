# cr-racing-track-data

Race track data for the **CR-Racing** app: start/finish lines, sector lines and track outlines.
Data only, no application source.

賽道資料：起終線、分段線、路線圖。只有資料，沒有程式。

| File | Content | Licence |
|---|---|---|
| `venues.json` | Venues, layouts, start/finish and sector lines | see `LICENSE.md` |
| `shapes.json` | Track outlines | ODbL 1.0 |
| `tracks.trk` | Both of the above, packed for the watch (draft format) | see `LICENSE.md` |
| `provenance.json` | Sources, aliases and credits for batches 3–7 | ODbL 1.0 with source attribution |
| `manifest.json` | Version, sizes, SHA-256, sources | |

`confirmed` is `false` until a person has checked the item. **Everything is unconfirmed in this version.**
Lines go from `left` to `right` as seen in the driving direction. Coordinates are WGS 84 latitude, longitude.

Do not use this data for navigation or safety decisions. 不可用於導航或安全判斷。

## Credits

- Track outlines © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), ODbL 1.0
- Circuit data based on [LapViz.com](https://lapviz.com), modified — [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- Some lines in Japan: [国土地理院 全国最新写真（シームレス）](https://maps.gsi.go.jp/development/ichiran.html)を加工して作成

## 2027.01.01.01 更新

新增 367 筆索引、450 條線形，合計 1,037 筆索引、1,136 個配置。索引包含同場不同配置及歷史鍵，不等於實體賽車場數。TRK1 有 1,015 筆索引及 1,113 個配置，略過無法打包的項目。

- 第三至七批 501 筆保留資料中有 51 筆共用線形。依 provenance.json 的 num、layout_id 和 slot 查來源與別名。slot 是 TRK1 從 1 起算的配置序號。新資料只有線形，沒有已核實的方向、起終線或分段。名稱可能是暫定標籤，不能據此推論場地仍營運、可自由進入或可自動計圈。
- 下載時先取 manifest.json 並核對 SHA-256，所有檔案同版後才替換快取。版本採年月日及當日序號。手錶讀取程式須依場地資料內的單位欄位換算座標，本版有 10、25 或 50 公分的情況。位置索引的檔案位移只適用於當次打包。
- 新增線形來自 [Open Racetrack DB](https://github.com/markthebault/open-racetrack-db/tree/2ca6e8834c6f3d9d23b9d53f2e56138e970f082b) 及 © OpenStreetMap contributors。個別出處請保留 provenance.json 的 sources 和 credit。未包含賽道邊界、使用者紀錄或授權隔離項目。

## 相容性與使用範圍

2027.01.01 保留 2026.12.30 所有舊編號、字串識別碼及走法序號。該版的 670 筆是相容索引，包含同場不同配置。資料皆未經人工核實。請保留原始紀錄與當時圈速，不要用新計時線回算。

- 舊紀錄直接用原來的 num 或 id 和 layout_id 查詢。TRK1 使用原數字編號及配置序號。10107 Brands Hatch Indy 修正了遠離場地的舊線，暫用 GP 計時線，兩者仍是不同配置。
- 新 App 先讀 manifest.json，驗證檔案長度與 SHA-256，再讀 compat.json。entries 中 group 僅用於場地分組，layout 是組內走法。無對照列時直接用場地本身。history_only 為真的 7 筆只供歷史查詢，請從新選取、配對、計圈與排名中排除。
- tracks.trk 是完整參考資料，含歷史項目，並非可直接安裝的韌體。建議手機端挑選場地後再傳輸。compat.json 的對照索引隨場地資料提供，授權見 LICENSE.md。
