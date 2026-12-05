# 公路車幾何分析與 Fitting

## 👉 [打開互動網頁](https://claude.ai/artifact/2xBdv4AB47C3YrGEkjxefa)

> **https://claude.ai/artifact/2xBdv4AB47C3YrGEkjxefa**
> 完整的互動頁面：車架、把手、座墊疊圖（游標停留看數字）、名詞圖解、官方幾何圖、全尺寸表。頁面目前是私人的，只有 Evan 的帳號開得了。

本機也能開：在 repo 根目錄執行 `python3 -m http.server`，再開 http://localhost:8000 （直接雙擊 index.html 不行，因為頁面要讀取同目錄的檔案）。

---

**這個 repo 本身就是網頁的原始碼，也是 source of truth：**

- `index.html` 只是外殼。
- 內容都來自 `doc/geometry-and-fitting.md`（文字、表格、圖片）和 `widgets/*.jsx`（互動圖）。

改內容就改這些檔案，網頁會跟著變，不需要 build。

舊的 Claude Doc 版（https://claude.ai/artifact/CkNpPb5RVbwrRt8pjimDUn ）停在 2026-12-05，不再同步。

## 目前的結論（2026-12-05）

**要決定的事：** 下一台空力車選 X-LAB AD9 的 M 或 L（朋友有一台 AD9 M，附標配 Branta 一體把）。Reacto IV 那條線已經放下，因為二手車是 L 號。

**舒適區（2026-12-05 用 RB-660 實測）：** hood 頂端中間在五通前方 560–580 mm、上方 610–650 mm（實驗 #5–#7）。座墊條件：座高約 76–77 cm，鼻尖在五通後約 70 mm。

**握把點的算法：** 先算把手夾持中心（A 點），再加實測偏移：前 130 mm、高 20 mm（RB-660 舊彎把往上轉），並依把手 reach 差修正，例如 Branta reach 70 → 前 120。

**CAAD10 校正：** 現況推算 hood 約在 598／662；拿掉墊圈、再往後收 2 cm 約在 585／637，和舒適區邊緣吻合，與 Evan 的體感一致。

| 方案 | 墊圈 | hood 預估 X／Y | 結果 |
| --- | --- | --- | --- |
| **AD9 M + Branta 90 mm** | 約 30 mm | 577／630 | 在舒適區內 |
| **AD9 M + HB-22 85 mm** | 約 13 mm | 579／630 | 在舒適區內 |
| AD9 M + Branta 100 mm（朋友車現況） | 20 mm | 約 590／620 | 遠 1–2 cm |
| AD9 L + Branta 90 mm（最短） | 約 13 mm | 591／630 | 遠 1 cm 多 |
| AD9 L + HB-22 85 mm | 0 mm | 591／636 | 遠 1 cm 多，無法再降 |

結論：M 可以剛好調進舒適區；L 會遠 1–2 cm，除非用 85 mm 以下的龍頭。預估誤差約 ±1 cm。

**尚未確認：** AD9 M 轉向管還能加多少墊圈、HB-22 的實際上手感受。

## Evan 的數據與現有車

- 跨高（inseam）84 cm，用書本量。
- 曲柄 167.5 mm（計畫換）。
- **座高 77 cm**（五通中心到座墊頂）。CAAD10 上是 78 cm，因為採 TT 姿勢刻意調高；RB-660 上是 76 cm；網頁統一以 77 cm 為基準。（公式 840 × 0.883 ＋ 2.5 ≈ 74.4 cm 已不採用）
- 現有車 **CAAD10 58**：輪跡碳纖一體把 38 × 9 cm（把立 90 mm、−10°、reach 75、drop 125、夾持高 38 mm），墊圈 26 mm。
- 堅持自己是 M 號身材；不喜歡 CAAD10 的操控手感。

## Repo 內容

```
README.md                         ← 你在這裡
index.html                        ← 網頁外殼：把 md 轉成 HTML，並把指向 .jsx 的連結換成互動圖
doc/geometry-and-fitting.md       ← 頁面全文（表格、名詞、來源）；在 GitHub 上也能直接讀
widgets/geometry-overlay.jsx      ← 互動疊圖：車架＋墊圈＋把立＋把手＋座墊＋目標握把（所有數據都在檔案開頭的 sources）
widgets/terms-diagram.jsx         ← 幾何名詞圖解（中英對照）
widgets/frame-position-vs-caad58.jsx ← 舊的點圖（座高 74.2、座管後移相同的舊算法，僅供參考）
widgets/caad10-letter-diagram.jsx ← CAAD10 型錄 A–O 代號示意圖
images/                           ← 官方幾何截圖（Reacto IV、AD9 幾何與配件）
```

**互動圖的運作方式：**
- 每個 widget 是一個 React 元件（JSX），沿用 Claude Docs 的寫法：`<claude.Visualize sources={...}>{fn}</claude.Visualize>`。
- `index.html` 用 React＋Babel（CDN）即時編譯，並提供一個極簡的 `claude.Visualize` 替身（把 `sources` 裡的 data 傳給繪圖函式）。
- 顏色用 `--cds-*` CSS 變數，深色模式在 `index.html` 裡定義。

**要加新的互動圖：**
1. 新增 `widgets/xxx.jsx`，寫法照現有檔案（`export default () => ...`，可以用 `React.useState`）。
2. 在 md 裡寫一行只含連結的段落：`[▶ 圖名](../widgets/xxx.jsx)`。

## 算法與假設（改數字前先看）

- **比較基準：** 座墊相對五通固定，所以兩台車的把手差異只看 ΔReach、ΔStack。不要用有效上管比，它量在頭管頂的高度，會誇大低 stack 車架之間的差異。
- **把手位置模型**（`geometry-overlay.jsx` 的 `cpk`）：
  1. 從頭管頂沿頭管角往上 = 碗組上蓋 10 mm＋墊圈＋夾持高的一半。
  2. 把立方向 = 垂直轉向管再加上把立角度。
  3. 握把點 = 把頭中心往前加把手 reach（hood 位置的近似）。
- **座墊位置：** 沿 CAAD10 58 的 73° 座管角，距五通 77 cm。
- **小假設直接用合理值，不必找 Evan 確認**（例如碗組上蓋一律 10 mm）；只有會改變結論的才問。
- **規格：** Branta：reach 70、drop 125、−6°、把立 90–140 mm。HB-22：抬升 25 mm、−10°、reach 70、drop 125、把立 85–135 mm。
- **幾何來源：** 見 `doc/geometry-and-fitting.md` 最後一節。

## 在新 session 繼續

1. 讀這份 README，需要細節再讀 `doc/` 和 `widgets/`。
2. 改 `doc/geometry-and-fitting.md` 或 `widgets/*.jsx`，然後 commit + push，GitHub Pages 會自動更新。`.nojekyll` 不能刪，刪了 md 檔會被 Jekyll 轉掉，網頁就讀不到。
3. （選擇性）更新 claude.ai 上的備用版（artifact slug `0fcd99d8-a3ba-47ec-82b7-3d891ed0d9c9`）：
   - 用 claude-artifacts 的 `publish_files`，帶 `slug` 和 `base_version`（先用 `get_artifact` 拿）。
   - 把改過的檔案以相同路徑（`as`）重新發布。
   - 新增的檔案也一起送。
4. 驗證：可以用 node 安裝 `@babel/standalone`、`react`、`react-dom`，對每個 widget 跑 `renderToString`，確認沒有語法或執行錯誤。

## 工作偏好（Evan）

- 只改要求的東西；要改既有做法先問。
- 小細節用合理假設，不要反覆確認。
- 圖要畫成具象的車架幾何圖，不要抽象散點圖；數據必須正確、切題。
- Less is more，不要疊床架屋。
