# Neon Dystopia

原創電影感桌布，以厚重混凝土、工業基礎設施、霾雨雪、克制色域與實際光源構成反烏托邦城市。人物為原創成年女性；不使用電影劇照、演員肖像或可讀品牌。

## 正式素材

- 保留 `0.jpg`–`23.jpg` 共 24 個實體時段檔，皆為 3840×2160 RGB JPEG。
- 目前共有 19 個獨特畫面；`0–2`、`3–5`、`21–22` 各為相同畫面的複本，沒有 symlink。
- `15` 為蛋白培養廠記憶俱樂部；`16` 為活體高訂培育室；`17–20` 保留城市 OS 系列。
- 完整時段與研究見 [主題 brief 的現況對照](task-blade-runner-2049.md#現況對照)。該文件另保留早期配置提案，不代表現行檔案映射。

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

`_trials/` 是本機試作與備份區，已由 `.gitignore` 忽略。後續局部修改從選定 PNG 接續；新試作另存版本，正式圖片依使用者指示更新。
