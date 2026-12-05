# 公路車幾何與規格對照：Reacto IV M、AD9 M／L、CAAD10 56／58

Dec 4, 2026 · @Evan Ting I Lu

## 互動幾何疊圖

五台車架以五通對齊疊在一起：游標移到車管、頭管頂端或輪軸會顯示數字，下方表格同步標示；點上方色塊可隱藏或顯示該車。

[▶ 互動幾何疊圖（車架＋把手＋座墊）— 原始碼：widgets/geometry-overlay.jsx](../widgets/geometry-overlay.jsx)

**重要數字（以 Reach、Stack 計算，座墊固定在 CAAD10 58 的位置）**

1. CAAD10 58 → AD9 M：後退 1.2 cm（Reach 399 → 387），下沉 4.5 cm（Stack 579 → 534）
2. CAAD10 58 → AD9 L：後退 0.4 cm（Reach 399 → 395），下沉 2.6 cm（Stack 579 → 553）

[▶ 幾何名詞圖解 — widgets/terms-diagram.jsx](../widgets/terms-diagram.jsx)

| 中文 | English | 量的是 |
| --- | --- | --- |
| Stack（車頭高） | Stack | 五通中心到頭管頂端的垂直高度 |
| Reach（前伸） | Reach | 五通中心到頭管頂端的水平距離 |
| 有效上管 | Effective top tube | 從座管軸線水平量到頭管頂端 |
| 座管長 | Seat tube length | 五通中心沿座管往上到座管頂端（各家量法不同） |
| 座管角 | Seat tube angle | 座管軸線和水平線的夾角 |
| 頭管角 | Head tube angle | 頭管軸線和水平線的夾角 |
| 頭管長 | Head tube length | 頭管上緣到下緣 |
| 後下叉 | Chainstay length | 五通中心到後輪軸 |
| 五通下沉 | BB drop | 前後輪軸連線到五通中心的高度差 |
| 五通離地高 | BB height | 五通中心到地面 |
| 前中心 | Front center | 五通中心到前輪軸 |
| 軸距 | Wheelbase | 前輪軸到後輪軸的水平距離 |
| 前叉偏移 | Fork offset (rake) | 前輪軸到轉向軸線的垂直距離 |
| 前叉長 | Fork length (axle-to-crown) | 前輪軸到前叉肩 |
| Trail（拖曳距） | Trail | 轉向軸線落地點到輪胎著地點 |
| 跨高 | Standover height | 上管中段到地面 |

## 重點摘要

AD9 L 和 Reacto IV M 幾乎是同一個車頭位置（Stack 553／557、Reach 都是 395、座管角都是 73.5°），也接近 CAAD10 56。AD9 M 小一號：車頭比 AD9 L 低約 2.1 cm、近約 1.5 cm。

[▶ 車頭相對座墊位置點圖（舊算法，座高 74.2 cm）— widgets/frame-position-vs-caad58.jsx](../widgets/frame-position-vs-caad58.jsx)

跟現有的 CAAD10 58 比，AD9 M 的車頭相對座墊低約 4.9 cm，AD9 L 低約 2.8 cm，差距要靠墊圈或抬升把補回。

## 車架幾何總表

單位：長度 mm、角度 °。所有長度以五通中心為基準。

| 項目 | Reacto IV M | AD9 M | AD9 L | CAAD10 56 | CAAD10 58 |
| --- | --- | --- | --- | --- | --- |
| Stack（車頭高） | 557 | 534 | 553 | 560 | 579 |
| Reach（前伸） | 395 | 387 | 395 | 394 | 399 |
| 座管角 | 73.5 | 74 | 73.5 | 73.5 | 73 |
| 頭管角 | 73.5 | 72.5 | 73 | 73 | 73.5 |
| 頭管長 | 140 | 130 | 148 | 155 | 175 |
| 有效上管 | 560 | 540 | 559 | 560 | 575 |
| 座管長 | 540 | 515 | 540 | 540 | 560 |
| 五通下沉 | 66 | 70 | 70 | 69 | 67 |
| 五通離地高 | 275 | 269 | 269 | 268 | 270 |
| 後下叉 | 408 | 410 | 410 | 408 | 408 |
| 前中心 | 591 | 583 | 592 | 597 | 601 |
| 軸距 | 990 | 982 | 992 | 993 | 999 |
| 前叉偏移 | 45 | 43 | 43 | 45 | 45 |
| Trail | 54.1 | 64 | 61 | 55.7 | 53 |
| 前叉長 | 385 | 未公布 | 未公布 | 未公布 | 未公布 |
| 跨高 | 810 | 792 | 811 | 801 | 822 |

- 座管長各家量法不同（量到座管頂端或上管中心），只適合同一品牌內比較。
- AD9 的座管角、頭管角取 bikeinsights 的小數值；XDS 官網四捨五入成整數（M 74°／73°、L 74°／73°）。Trail 依官網；bikeinsights 推算為 M 61.8、L 58.7。CAAD10 56 的 Trail 與 Reacto 的 Trail 是 bikeinsights 依幾何推算，其餘依原廠。

## 原廠規格與配置

| 項目 | Reacto IV 9000 M（2026 款） | AD9 M | AD9 L |
| --- | --- | --- | --- |
| 建議身高 | 175–185 cm | 170–178 cm | 178–185 cm |
| 把組 | Vision Metron 5D ACR EVO 一體把 | Branta 一體把（reach 70、drop 125、−6°） | 同 M |
| 龍頭長度 | 110 mm | 100 mm | 100 mm |
| 把寬 | 400 mm | 380 mm | 380 mm |
| 曲柄長度 | 170 mm | 165 mm | 165 mm |
| 座管 | 碳纖空力座管，後移 15 mm | 碳纖空力座管，後移 0 mm，長 350 mm | 同 M |
| 五通規格 | BB86.5 壓入式 | T47 86 mm 內嵌螺牙 | 同 M |
| 輪軸 | 前 100×12、後 142×12 | 前 100×12、後 142×12 | 同 M |
| 輪胎寬度上限 | 30C | 未查到 | 未查到 |

- Reacto 的建議身高取自日本官網（Merida 54 號 = M）；曲柄、龍頭、把寬取自台灣官網 2026 款 9000。同一台車其他年份的配置可能不同（例如較早年份 M 號配 172.5 mm 曲柄）。
- AD9 的 Branta 一體把有 18 種寬度與長度組合，龍頭 90–140 mm；車架只相容 Branta 一體把。
- CAAD10 是 2010 年代的框煞鋁車架，原廠配件隨年份與套件不同，此表不列。Cannondale 公路車的經銷商尺寸表：56 號身高 179–182 cm（跨高 84–86 cm），58 號 183–188 cm（跨高 87–90 cm）。

## 名詞說明

挑尺寸和看騎姿，主要看 Stack、Reach、座管角三個；其他多半影響操控。

**跟騎姿有關**

- **Stack**：頭管頂端比五通高多少。決定把手的基本高度。
- **Reach**：頭管頂端在五通前方多遠。決定把手的基本遠近；跨品牌比較最準。
- **座管角**：座管和水平線的夾角。越陡，同座高下座墊越前面；差 1° 約差 1.3–1.4 cm。
- **有效上管**：從座管軸線水平量到頭管頂端，等於 Reach 加上座墊往後退的距離。
- **頭管長**：同一款車不同尺寸，Stack 的差距大多來自頭管長度。
- **座管長**：五通沿座管往上量，各家量法不同。
- **跨高**：上管中段離地高度，確認跨得過去即可。

**跟操控有關**

- **頭管角**：越斜轉向越穩，越陡越靈敏。
- **前叉偏移、Trail**：Trail 是轉向軸落地點到輪胎著地點的距離。越大直線越穩、越不靈敏。
- **軸距**：越長越穩，越短越靈活。
- **後下叉**：越短加速與爬坡反應越直接。
- **五通下沉、五通高**：下沉越多重心越低越穩，但過彎時踏板比較容易刮地。
- **前中心**：五通到前輪軸的距離，影響前後重量分配與腳尖是否碰到前輪。

## 原廠幾何圖表（全尺寸）

以下為三家原廠公布的完整幾何，保留原廠的代號與量法，方便對照原廠圖。

### Merida Reacto 第四代（官網）

![Merida Reacto 第四代官方幾何表與幾何圖](../images/reacto-iv-official-geometry.png)

| 代號 | 項目 | 3XS | XXS | XS | S | M | L | XL |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ST | 立管 | 440 | 470 | 500 | 520 | 540 | 560 | 590 |
| TT | 上管 | 505 | 520 | 536 | 545 | 560 | 575 | 590 |
| CS | 後下叉 | 408 | 408 | 408 | 408 | 408 | 408 | 408 |
| HTA | 頭管角度（°） | 70.5 | 70.5 | 72 | 72.5 | 73.5 | 73.5 | 74 |
| STA | 立管角度（°） | 75.5 | 74.5 | 74 | 74 | 73.5 | 73 | 73 |
| BD | 五通下沉量 | 70 | 70 | 70 | 66 | 66 | 66 | 66 |
| HT | 頭管高度 | 100 | 105 | 112 | 128 | 140 | 155 | 176 |
| FL | 前叉長度 | 385 | 385 | 385 | 385 | 385 | 385 | 385 |
| R | Reach | 373 | 377 | 384 | 390 | 395 | 400 | 409 |
| S | Stack | 512 | 517 | 529 | 542 | 557 | 571 | 593 |
| WB | 輪距 | 979 | 985 | 983 | 990 | 990 | 999 | 1010 |
| SH | 跨高 | 727 | 746 | 771 | 792 | 810 | 826 | 853 |

單位 mm，車胎 28 吋（700C）。

### XDS X-LAB AD9（官網）

![XDS AD9 官方幾何圖與基本幾何](../images/ad9-official-geometry.png)

![XDS AD9 官方配件幾何](../images/ad9-official-components.png)

| 代號 | 項目 | XS | S | M | L | XL |
| --- | --- | --- | --- | --- | --- | --- |
| A | 座管長 | 470 | 495 | 515 | 540 | 565 |
| B | 上管長 | 504 | 523 | 540 | 559 | 579 |
| C | 頭管長 | 105 | 118 | 130 | 148 | 171 |
| D | 座管角（°） | 75 | 75 | 74 | 74 | 73 |
| E | 頭管角（°） | 71 | 72 | 73 | 73 | 73 |
| F | 後下叉 | 410 | 410 | 410 | 410 | 410 |
| G | 軸距 | 970 | 978 | 982 | 992 | 1007 |
| H | 五通下沉 | 72 | 72 | 70 | 70 | 70 |
| I | Stack | 505 | 520 | 534 | 553 | 575 |
| J | Reach | 371 | 379 | 387 | 395 | 405 |
| K | 前中心 | 575 | 582 | 583 | 592 | 607 |
| O | 跨高 | 753 | 774 | 792 | 811 | 834 |
| — | 前叉偏移 | 48 | 48 | 43 | 43 | 43 |
| — | Trail | 67 | 63 | 64 | 61 | 59 |

**原廠配件（Component geometry）**

| 項目 | XS | S | M | L | XL |
| --- | --- | --- | --- | --- | --- |
| 把寬 | 360 | 360 | 380 | 380 | 400 |
| 龍頭 | 90 | 90 | 100 | 100 | 120 |
| 曲柄 | 160 | 160 | 165 | 165 | 170 |
| 座管長度 | 300 | 300 | 350 | 350 | 350 |
| 建議身高（cm） | 150–160 | 160–170 | 170–178 | 178–185 | 185–191 |

**Branta 一體把（M、L 相同）**：reach 70 mm、drop 125 mm、龍頭角度 −6°；把寬 360／380／400 mm，龍頭 90–140 mm，共 18 種組合。

### Cannondale CAAD10（2013 官方型錄）

[▶ CAAD10 幾何代號 A–O 示意圖 — widgets/caad10-letter-diagram.jsx](../widgets/caad10-letter-diagram.jsx)

| 代號 | 項目 | 54 | 56 | 58 |
| --- | --- | --- | --- | --- |
| A | 水平上管 | 545 | 560 | 575 |
| B | 量測尺寸（五通中心至上管頂，沿座管） | 520 | 540 | 560 |
| C | 座管角（°） | 73.5 | 73.5 | 73 |
| D | 頭管角（°） | 73 | 73 | 73.5 |
| E | 後下叉 | 408 | 408 | 408 |
| F | 前叉偏移 | 45 | 45 | 45 |
| G | 五通離地高 | 268 | 268 | 270 |
| H | 軸距 | 978 | 993 | 999 |
| I | Trail | 未讀出 | 未讀出 | 53 |
| J | 跨高（上管中點） | 785 | 801 | 822 |
| K | 五通下沉 | 69 | 69 | 67 |
| L | 前中心 | 580 | 597 | 601 |
| M | 頭管長 | 140 | 155 | 175 |
| N | Stack | 546 | 560 | 579 |
| O | Reach | 383 | 394 | 399 |

型錄原表以公分標示，已換成 mm。後下叉、前叉偏移有幾格型錄文字讀不出來，以 bikeinsights（2015 款）的值補上。「58」號的量測尺寸其實是 56 cm，這就是 CAAD10 標號比座管長大一號的原因。

## 資料來源與限制

全尺寸表與原廠圖：Reacto 依 Merida 官網幾何頁（截圖）；AD9 依 [XDS 官網 AD9 頁](https://xds.co/en-intl/products/ad9)（截圖與表格）；CAAD10 依 [Cannondale 2013 官方公路車型錄](https://www.cannondale.com/-/media/files/manual-uploads/manuals/cannondaleRoad-2013_usa.pdf)，型錄的幾何圖無法擷取，改為重繪示意圖。總表中 CAAD10 的五通離地高、跨高、Trail 已改用型錄數字。

- **Reacto IV M**：幾何取自 [bikeinsights（2022 款，原始資料 Merida）](https://bikeinsights.com/bikes/5f552504910ad70017eedf31-merida-bikes-reacto?version=2022)，與 [Merida 日本官網 2026 款 REACTO 4000](https://shop.merida.jp/products/reacto-4000) 的 54（M）號座管、上管、頭管角、座管角、頭管長一致，視為第四代通用。規格取自 [Merida 台灣官網 REACTO 9000 26'](https://www.merida-bikes.com/zh-tw/bike/5630/reacto-9000-26)。
- **AD9 M、L**：幾何取自 [bikeinsights（2024 款）](https://bikeinsights.com/bikes/67af293ddde11200208cadd9-xds-x-lab-ad9) 與 [XDS 官網 AD9](https://xds.co/products/ad9)；身高對照取自 [XDS 官網 AD9 Frameset](https://xds.co/products/ad9-frameset)；跨高與 Trail 另見 [Contender Bicycles](https://contenderbicycles.com/products/xds-x-lab-ad9)；座管後移、五通、把組規格取自 [Power Meter City](https://powermetercity.com/product/xds-x-lab-ad9-road-bike/)。
- **CAAD10 56、58**：幾何取自 bikeinsights 整理的 2015 款（[56](https://bikeinsights.com/bike-geometries/5eb5f3f4f58bdf0017253424-2015-cannondale-bikes-caad10-base-56)、[58](https://bikeinsights.com/bike-geometries/5eb5f3f4f58bdf0017253425-2015-cannondale-bikes-caad10-base-58)），原始資料來自美國車店 Montgomery Cyclery，不是 Cannondale 官方型錄；不同年份可能有幾 mm 差異。尺寸身高對照取自 [英國經銷商 Hot Pursuit Cycles 的 Cannondale 尺寸表](https://www.clublasanta.com/app/webroot/uploads/pages/sports/cycling/cannondale-sizing-chart.pdf)，非 CAAD10 專屬。
- 重點摘要中的「座墊到頭管頂端」數字是推算值：假設座高 74.2 cm（跨下高 84 cm × 0.883）、座管後移相同，只比較車架本身，不含龍頭、墊圈、把手。
