# Neon Dystopia

原創電影感桌布，以厚重混凝土、工業基礎設施、霾雨雪、克制色域與實際光源構成反烏托邦城市。人物為原創成年女性；不使用電影劇照、演員肖像或可讀品牌。

## 正式素材

- 保留 `0.jpg`–`23.jpg` 共 24 個實體時段檔，皆為 3840×2160 RGB JPEG。
- 目前共有 19 個獨特畫面；`0–2`、`3–5`、`21–22` 各為相同畫面的複本，沒有 symlink。
- `15` 為蛋白培養廠記憶俱樂部，`16` 為活體高訂培育室，`17` 為私人身分裁決室，`18` 為氣候引擎塔的窗邊等候凹室，`19` 為風味重建餐廳。`20` 保留城市 OS 系列。
- 完整時段與研究見 [主題 brief 的現況對照](task-blade-runner-2049.md#現況對照)。該文件另保留早期配置提案，不代表現行檔案映射。

## 15 點定案：蛋白培養廠記憶俱樂部

2026-11-24 定案，正式檔為 [15.jpg](15.jpg)。酒紅紗幔圍住下沉圓形舞台，左側玻璃後可見仍在運作的乳白培養槽，右側退役高壓罐改為包廂。銀灰短髮人物微側站立並直視鏡頭，穿銀灰低寬單肩短禮服、煙灰薄褲襪與銀色尖頭高跟鞋。

![15 點的蛋白培養廠記憶俱樂部](15.jpg)

- 以選定的 v7 作為參考，透過 Image API 的 `gpt-image-2.6-sunburst` 直接生成 3840×2160 sRGB PNG。正式檔以原尺寸轉存為 sRGB JPEG，quality 97、4:4:4。[v7 參考圖](_trials/15-memory-club-face-reference-full-body-v7-soft-light-smoke-tights.png) · [原生 4K PNG](_trials/15-memory-club-final-4k.png) · [定案提示詞](_trials/15-memory-club-final-4k-prompt.txt)
- 舊版檔案保存在本機試作區。[前一版記憶俱樂部](_trials/15-memory-club-c-s3-v1k-3840.jpg) · [舊版城市 OS](_trials/15-before-memory-club.jpg)

## 16 點定案：活體高訂培育室

2026-11-11 定案，正式檔為 [`16.jpg`](16.jpg)。

![16 點：活體高訂培育室](16.jpg)

場景是持續養護珍貴活體衣料的私人培育室：濕冷混凝土、凝結水玻璃櫃、營養細管、工作台，以及櫃中懸掛的另一件禮服。人物與櫃中衣料的細脈絡、低調微光互相呼應。

人物保留深色低髮髻、自然成熟面容、交錯站姿與扶門框的手勢。石墨黑短禮服搭配肩腰柔軟透光薄膜，絲襪設定為 **1 den 煙灰黑、近乎透明、乾爽細微尼龍光澤**。

選定版本包含：

1. A＋C：細微絲襪反光、臉部與前腿柔和補光。
2. 1＋3：柔化肩腰培育薄膜，局部收低右上窗光；保留前一輪臉部與絲襪像素。

### 製作來源與規格

- 模型：`gpt-image-2.6-sunburst`，透過 Image API 生成與遮罩編輯，再局部合成及調整窗光。
- 選定工作底圖：[`_trials/16-living-couture-v3-membrane-window.png`](_trials/16-living-couture-v3-membrane-window.png)，1672×941。
- 正式檔：3840×2160、sRGB、JPEG quality 97、4:4:4。直接由選定 PNG 以 Lanczos 放大、微量置中裁切至 16:9；不是原生 4K 生成細節。
- 正式輸出副本：[`_trials/16-living-couture-v3-membrane-window-3840.jpg`](_trials/16-living-couture-v3-membrane-window-3840.jpg)。
- 舊版城市 OS 備份：[`_trials/16-before-living-couture.jpg`](_trials/16-before-living-couture.jpg)。
- [完整產製與定案紀錄](_trials/16-living-couture-v3-membrane-window.json)、[初版提示詞](_trials/16-living-couture-v1-prompt.txt)、[A＋C 提示詞](_trials/16-living-couture-v2-ac-prompt.txt)、[1＋3 提示詞](_trials/16-living-couture-v3-membrane-window-prompt.txt)。

## 17 點定案：私人身分裁決室

正式檔為 [`17.jpg`](17.jpg)。冷灰厚牆與連牆的石座圍出密談席，空椅面向人物，桌上留兩只杯子，半開門透入廊光。銀色短髮的成熟女性側坐回眸，穿冰灰露背兩件式、極薄透明膚色褲襪，以及接近平底的水藍色細帶瑪莉珍鞋。

![17 點：私人身分裁決室](17.jpg)

- 現行正式檔以選定底圖為參考，透過 Image API 的 `gpt-image-2.6-sunburst` 指定 `size=3840x2160` 重新生成。API 原圖為 3840×2160 sRGB PNG，正式檔以原尺寸轉存為 sRGB JPEG，quality 97、4:4:4。[原生 4K PNG](_trials/17-private-adjudication-native-4k.png) · [原生 4K 提示詞](_trials/17-private-adjudication-native-4k-prompt.txt)
- 前一版以第五輪試作為參考，使用內建 `imagegen` 生成 1672×941 PNG，並沿用第五輪的鞋部。當時以 Lanczos 和微量置中裁切輸出 3840×2160。[第五輪試作](_trials/17-private-adjudication-v5-soft-toe-highlight.png) · [內建生成原圖](_trials/17-private-adjudication-final-generated.png) · [合成底圖](_trials/17-private-adjudication-final-source.png) · [前一版提示詞](_trials/17-private-adjudication-final-prompt.txt) · [放大版備份](_trials/17-private-adjudication-final-3840.jpg) · [舊版城市 OS 備份](_trials/17-before-private-adjudication.jpg)

## 18 點定案

氣候引擎塔的窗邊等候凹室在黃昏俯瞰城市與熱交換百葉。人物斜躺在石墨灰皮革長榻上，一腿伸、一腿屈，穿深綠雙側開衩絲緞禮服、煙灰薄褲襪與銅色 T 字帶鞋。正式檔為 [18.jpg](18.jpg)。

![18 點的氣候引擎塔窗邊等候凹室](18.jpg)

- 以第十一輪選定圖為參考，透過 Image API 的 `gpt-image-2.6-sunburst` 指定 `size=3840x2160` 重新生成。API 原圖為 3840×2160 sRGB PNG。正式檔以原尺寸轉存為 sRGB JPEG，quality 97、4:4:4。[第十一輪參考圖](_trials/18-climate-engine-reclined-v11-high-side-slits.png) · [原生 4K PNG](_trials/18-climate-engine-reclined-final-4k.png) · [正式版提示詞](_trials/18-climate-engine-reclined-final-4k-prompt.txt)
- 舊版黃昏城市 OS 已備份於本機試作區。[舊版備份](_trials/18-before-climate-engine-window-alcove.jpg)

## 19 點定案

風味重建餐廳用保存的風味與質地紀錄重現焦糖烤梨。左側是雙人試菜席與玻璃料理艙，右側人物穿黑櫻桃色單肩洋裝、煙玫瑰棕混莓酒紅薄褲襪與低跟露趾涼鞋，全身站在桌邊通道。正式檔為 [19.jpg](19.jpg)。

![19 點的風味重建餐廳](19.jpg)

- 以使用者選定的第四輪臉部試作為參考，透過 Image API 的 `gpt-image-2.6-sunburst`，指定 `size=3840x2160` 直接生成 sRGB PNG。正式檔以原尺寸轉存為 sRGB JPEG，quality 97、4:4:4。[第四輪參考圖](_trials/19-flavor-reconstruction-restaurant-v4-face-reference.png) · [原生 4K PNG](_trials/19-flavor-reconstruction-restaurant-final-4k.png) · [正式版提示詞](_trials/19-flavor-reconstruction-restaurant-final-4k-prompt.txt)
- 前一張城市 OS 圖片已備份於本機試作區。[舊版備份](_trials/19-before-flavor-reconstruction-restaurant.jpg)

`_trials/` 是本機試作與備份區，已由 `.gitignore` 忽略。後續局部修改從選定 PNG 接續；新試作另存版本，正式圖片依使用者指示更新。
