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

**要決定的事：** 下一台空力車選 X-LAB AD9 的 M 或 L，可能收網路上的二手車，或買新車架。Reacto IV 那條線已經放下，因為二手車是 L 號。

**舒適區（2026-12-06 二次修訂）：** 實際握持位置在五通前方 540–570 mm、上方 610–650 mm，由 RB-660 #5、#7、10A 和 CAAD10 #8、10B 圍出（10B 是刻意退握約 2.5 cm）。#6 用包握 hood 量的，不列入。量測誤差約 1 cm。座高：兩台都調到 78 cm（2026-12-06，這個高度比較好發力）；網頁以 78 cm 為基準。座墊前後只當大概參考：CAAD10 的座墊已經推到最前面（刻意多用股四頭），RB-660 在一般位置，新車打算回到一般位置。

**手位算法：** 一體把的手位＝把頭中心＋前 85 mm、高 28 mm。這組偏移是用 CAAD10 輪跡一體把（90 mm、−10°、reach 75）實測反推的，換把手時依 reach 差修正（Branta reach 70 → 前 80）。RB-660 的舊彎把另有自己的偏移（前 130、高 20）。

**比較基準（2026-12-06）：**
- 先比原廠配置：M、L 都配 Branta 一體把 100 mm。
- 墊圈一律假設 20 mm。二手車常被裁過轉向管，這是保守估計。
- 不夠的話，再看能不能靠改裝補上（例如換抬升把），不行就找墊圈較多的車、買新車架，或放棄該尺寸。

| 原廠配置（Branta 100＋墊圈 20 mm） | 手位預估 X／Y | 比舒適區中心（555／630） |
| --- | --- | --- |
| AD9 M | 550／629 | 在舒適區內 |
| AD9 L | 559／647 | 在舒適區內（高度接近上緣 650） |

預估誤差約 ±1–2 cm。

| 原廠配置（Vision Metron 5D EVO＋墊圈 20 mm） | 手位預估 X／Y | 比舒適區中心（555／630） |
| --- | --- | --- |
| Reacto IV S（把立 100 mm，推估） | 563／638 | 在舒適區內 |
| Reacto IV M（把立 110 mm） | 579／653 | 超出舒適區：遠約 1 cm、高 3 mm；墊圈全拿掉並換 90 mm 把立約 565／630 |

| 原廠配置（Cube 一體把 100 mm＋墊圈 20 mm，把手 reach 假設 80） | 手位預估 X／Y | 結果 |
| --- | --- | --- |
| Cube Litening AERO C:68X 54（舊款，Stack 542／Reach 389） | 563／637 | 在舒適區內；幾何幾乎等於 Reacto S |
| Cube Litening AERO C:68X 56（舊款，Stack 563／Reach 398） | 572／657 | 超出舒適區（偏遠、偏高）；墊圈全拿掉並換 90 mm 才約 568／636 |

Cube 資料來源：Cube 官網舊款頁面（商品編號 827310、827110，28 mm 胎、−6° 把立）；2027 改款（1133xxx，34 mm 胎、−10°）的 Stack／Reach 相同，但頭管長和把手配置不同，不要混用。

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
