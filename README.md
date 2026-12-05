# 公路車幾何分析與 Fitting

## 👉 [打開互動頁面（Claude Doc）](https://claude.ai/artifact/CkNpPb5RVbwrRt8pjimDUn)

> **https://claude.ai/artifact/CkNpPb5RVbwrRt8pjimDUn**
> 互動疊圖（車架＋把手＋座墊，游標停留看數字）、官方幾何圖、全尺寸表都在這個頁面。頁面目前是私人的，只有 Evan 的帳號能開。

---

這個 repo 是那份 Claude Doc 的快照，加上繼續討論需要的背景（身體數據、目前設定、算法和假設），讓新的工作 session 讀完就能接著做。

**Source of truth 是 Claude Doc。** repo 是備份兼交接。改了 Doc 之後，記得把變動同步回這裡（做法見最後一節）。

## 目前的結論（2026-12-05）

**要決定的事：** 下一台空力車選 X-LAB AD9 的 M 或 L（朋友有一台 AD9 M，附標配 Branta 一體把）。Reacto IV 那條線已經放下，因為二手車是 L 號。

**目標握把位置：** 以 CAAD10 58 現況為基準，**下降 2.5 cm、往後 2 cm**。這是 Evan 實測得到的：拿掉 2.6 cm 墊圈，覺得意外舒服；握把再往後約 2 cm 會更好。

**座墊：** 相對五通固定在 CAAD10 58 的位置。

| 方案 | 墊圈 | 握把比目標 前後／高低 | 說明 |
| --- | --- | --- | --- |
| AD9 M + Branta 100 mm（現況） | 20 mm | 遠 12 mm／**低 16 mm** | 賣家車只剩約 2 cm 墊圈 |
| **AD9 M + HB-22 抬升把 85 mm** | 20 mm | −1 mm／0 | 剛好落在目標上 |
| AD9 M + Branta 90–100 mm | 37–39 mm | −3～+7 mm／0 | 需要的墊圈比現有的多 |
| AD9 L + Branta 90 mm | 20 mm | 遠 11 mm／0 | Branta 最短 90 mm，再短就沒有了 |

重點：M 和 L 在高度上都調得到；但「往後 2 cm」只有 M 能用正常長度的把立做到。AD9 M 的座管角 74°，要坐到同一點，座管得比直座管多往後約 14 mm。

**尚未確認：** AD9 M 轉向管還能加多少墊圈、HB-22 的實際上手感受。

## Evan 的數據與現有車

- 跨高（inseam）84 cm，用書本量。
- 曲柄 167.5 mm（計畫換）。
- 推算座高：五通到座墊頂 = 840 × 0.883（LeMond 公式）＋（170 − 167.5）≈ **74.4 cm**。
- 現有車 **CAAD10 58**：輪跡碳纖一體把 38 × 9 cm（把立 90 mm、−10°、reach 75、drop 125、夾持高 38 mm），墊圈 26 mm。
- 堅持自己是 M 號身材；不喜歡 CAAD10 的操控手感。

## Repo 內容

```
README.md                         ← 你在這裡
doc/geometry-and-fitting.md       ← Claude Doc 全文匯出（表格、名詞、來源）；圖片和互動元件只有連結
widgets/geometry-overlay.jsx      ← 互動疊圖：車架＋墊圈＋把立＋把手＋座墊＋目標握把（所有數據都在檔案開頭的 sources）
widgets/terms-diagram.jsx         ← 幾何名詞圖解（中英對照）
widgets/frame-position-vs-caad58.jsx ← 舊的點圖（座高 74.2、座管後移相同的舊算法，僅供參考）
widgets/caad10-letter-diagram.jsx ← CAAD10 型錄 A–O 代號示意圖
```

widgets 是 Claude Docs 的 widget 原始碼（JSX、`claude.Visualize`），只在 Claude Doc 裡跑得起來，不是獨立網頁。

## 算法與假設（改數字前先看）

- **比較基準：** 座墊相對五通固定，所以兩台車的把手差異只看 ΔReach、ΔStack。不要用有效上管比，它量在頭管頂的高度，會誇大低 stack 車架之間的差異。
- **把手位置模型**（`geometry-overlay.jsx` 的 `cpk`）：
  1. 從頭管頂沿頭管角往上 = 碗組上蓋 10 mm＋墊圈＋夾持高的一半。
  2. 把立方向 = 垂直轉向管再加上把立角度。
  3. 握把點 = 把頭中心往前加把手 reach（hood 位置的近似）。
- **座墊位置：** 沿 CAAD10 58 的 73° 座管角，距五通 74.4 cm。
- **小假設直接用合理值，不必找 Evan 確認**（例如碗組上蓋一律 10 mm）；只有會改變結論的才問。
- **規格：** Branta：reach 70、drop 125、−6°、把立 90–140 mm。HB-22：抬升 25 mm、−10°、reach 70、drop 125、把立 85–135 mm。
- **幾何來源：** 見 `doc/geometry-and-fitting.md` 最後一節。

## 在新 session 繼續

1. 讀這份 README，需要細節再讀 `doc/` 和 `widgets/`。
2. 要改互動頁面，用 **Claude Docs connector**：
   - Doc id：`5f22f3de-464f-4b11-871c-10070ff1cceb`，container `{"kind":"project","id":"5f22f3de-464f-4b11-871c-10070ff1cceb"}`
   - Tab（file）id：`fd749a5c-3084`；body node：`5358694f-485b`
   - Widget node ids：
     - 互動疊圖 `8a1fe675-c82f`
     - 名詞圖解 `7120bab6-f1a2`
     - 舊點圖 `96b5f745-b420`
     - CAAD10 代號圖 `e5a81cc5-438a`
   - 改 widget：`read`（engine `widget`）拿到 code 和 pub → `update` 用 `draft-edit`（小改）或 `draft` + `basePub`（整份）→ `read` 加 `{"kind":"screenshot"}` 看一下 → `update` `{"kind":"publish"}`。
   - Doc 上的留言用 `query` utterance 讀，回覆用 `create` utterance（parent = 留言串第一則的 id）。
3. **改完同步回 repo：**
   - 匯出 tab 為 markdown 覆蓋 `doc/geometry-and-fitting.md`。
   - 把改過的 widget code 貼回對應的 `widgets/*.jsx`。
   - commit + push。

## 工作偏好（Evan）

- 只改要求的東西；要改既有做法先問。
- 小細節用合理假設，不要反覆確認。
- 圖要畫成具象的車架幾何圖，不要抽象散點圖；數據必須正確、切題。
- Less is more，不要疊床架屋。
