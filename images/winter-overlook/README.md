## Source

AI-generated original wallpaper set inspired by the production-design language
of classic snowbound hotel horror. The sequence moves from an isolated mountain
hotel at midnight, through empty daytime interiors, into a storm-darkened gold
ballroom and a decayed late-night return.

The images do not use film stills, actor likenesses, recognizable characters,
logos, dialogue, readable room numbers, or copied set and carpet designs. No
blood or gore.

The exterior massing is grounded in the stone, timber, roof, and central-chimney
details documented by the official [Timberline Lodge art tour][timberline]. The
large public interiors use the scale, exposed beams, tall windows, balconies,
and stone fireplace documented for [The Ahwahnee Great Lounge][ahwahnee]. Film
production-design cues were described textually; film stills were not used as
image inputs.

The current sequence includes both empty interiors and scenes with original
adult characters. Wide establishing views stay empty. `task-shining.md`
records the earlier empty-scene plan.

### Hourly sequence (current masters)

19 physical `3840x2160` JPG files and 5 relative symlinks:

| Hours | Image | Scene |
|---|---|---|
| `0-3` | `0.jpg` | Isolated hotel exterior at midnight |
| `4` | `4.jpg` | Empty corridor before dawn |
| `5` | `5.jpg` | Guest-floor corridor, figure standing in a doorway |
| `6` | `4.jpg` | Empty corridor before dawn |
| `7` | `7.jpg` | Hotel exterior at winter dawn |
| `8` | `8.jpg` | Grand lobby in early morning light |
| `9` | `9.jpg` | Sunlit guest-floor corridor, woman seated beside the near door with her legs extended |
| `10` | `10.jpg` | Green-tiled bathroom, a singer leans in from the doorway while the mirror shows the doorway empty |
| `11` | `11.jpg` | Mountain-view lounge |
| `12` | `12.jpg` | Empty gold-toned ballroom at noon |
| `13` | `13.jpg` | Gold-toned ballroom, woman pausing at the bar and looking toward the snowy windows |
| `14` | `14.jpg` | Snow-covered hedge maze |
| `15` | `15.jpg` | Hotel driveway during a blizzard |
| `16` | `16.jpg` | Red-toned elevator lobby |
| `17` | `17.jpg` | Haunted ballroom and bar at dusk |
| `18` | `18.jpg` | Gold-toned bar at dusk, woman on a red stool with oxblood slingbacks on the carpet |
| `19` | `19.jpg` | Red Art Deco powder room, woman at the washbasin with her reflection pressing a palm to the glass |
| `20` | `20.jpg` | Night ballroom, woman in a gold velvet dress pauses by the dance floor and looks directly at the viewer |
| `21` | `21.jpg` | Empty ballroom at night |
| `22-23` | `22.jpg` | Decayed hotel and red-lit entrance |

### Symlink mapping (current)

- `1.jpg`, `2.jpg`, `3.jpg` -> `0.jpg`
- `6.jpg` -> `4.jpg`
- `23.jpg` -> `22.jpg`

Figure hours below become their own files. Empty hours may stay linked.
Hour `21` is a standalone copy of the original empty night ballroom.

### Creative references

- *The Shining*: snowbound hotel isolation and expansive empty interiors
- *Doctor Sleep*: the late-night decayed return and restrained red light
- David Hicks-inspired geometric design, reinterpreted as original patterns

[timberline]: https://timberlinelodge.com/things-to-do/art-tour/exterior-front-of-the-lodge/
[ahwahnee]: https://www.nps.gov/media/video/view.htm?id=4D0B8098-B9FF-49F7-9806-A4EF2C9F2F83

---

# 人物造型與產圖 brief（日後必讀）

這組的風景是**雪中山間飯店**：石木外觀、長走廊、木樑大廳、綠磚浴室、金廳、紅電梯門、雪樹籬、紅門。人物線搬的是京都／宇治／液態幾何聖殿的**絲襪連褲襪美腿**，不是那三組的衣服，也不是電影角色。

她是原創成年女性。一小時一個，可換臉、髮、妝、衣服色。鎖死的是短裾、連褲襪從腰到趾都是一層膜、以及「人是實的」。不仿可辨識藝人。不畫小孩。不畫血。

24 小時仍要有 `0.jpg`–`23.jpg`。**不是每小時都有人。** 飯店全貌、一點透視長廊、暴雪車道、空的金廳全景繼續空著。空本身是另一個角色。放得下近人的小時才加人，而且要重做前景：頭在門框、拱、椅背或樹籬下面，腳在地毯、磁磚、舞池或雪上。不要把人縮進現有全景的中間。

試作放 `images/winter-overlook/_trials/`（本機；已被忽略，不要提交）。覆寫正式檔前先備份。褲襪商品參考在 `images/neon-dystopia/_trials/`：`pp-10d-beige-side-a.jpg`、`16-C-drysheer.jpg`（乾透 C，不要油亮 B）。

## 鬼

人是實的，站得住、坐得住，邊緣清楚。透的是襪，不是把身體畫成霧。

每一張有人的圖只留**一種**看得懂的鬼證據：

| 證據 | 看得見的成功 | 用在 |
|---|---|---|
| 鏡子是空的 | 她人在房裡；玻璃裡是燈、窗、空椅、浴缸，沒有她的背 | 已經有大鏡子的小時 |
| 雪是平的 | 鞋或腳周圍的雪沒有走到她這裡的腳印 | 雪地 |
| 影子是缺的 | 燈照得到她身後的牆或地板，那裡沒有她的影子 | 沒有鏡子、也沒有雪的室內 |
| 反光地板是空的 | 拋光地面映出燈和窗，沒有她的腿 | 金廳近景 |

不要一槍裡同時催兩種。不要長白壽衣、不要整個人飄起來、不要全身半透明、不要濕亮皮、不要浴缸裡的人、不要兩個小孩、不要可讀的字。

## 不可拆的人物語法

### 剪裁

- 預設：**兩件式短上衣＋短裾**。胸前或背後鑽空可留，當錯開項。
- `10` 採用象牙白菱格提花短浴袍，心形領口交疊，腰間的毛圈布自然垂褶，搭配炭黑透膚連腳褲襪。
- 布料色跟場景錯開，不要 24 小時同一套骨白裙。可用骨白、黑、暗金、乾玫瑰。金和紅優先留給襪膜和房間，不要衣服、房間、襪三種同時燒成同一個顏色。
- 相鄰有人的小時至少錯開：衣服色、剪裁、髮、妝、姿勢、視線、襪色、腳上有沒有鞋。
- 背面小時頭髮束起或撥到遠側肩，否則臀下弧會被頭髮蓋住。

### 絲襪連褲襪是主體

[透膚絲襪與褲襪研究](hosiery-visual-research.md) 收錄丹數與編織原理、品牌實穿照、襪尖結構和試產比對方式。

腿必須在 16:9 裡讀得清楚：人拉近、腿走畫面長邊或佔前景。

**顏色和材質按這一小時的人和場景換。** 不要 24 小時鎖同一雙。偏好是**透膚、全透明**：膜可以染色，皮膚、膝、腿型、趾腹都要從膜裡讀出來。

| 選擇 | 看得見的成功 | 不要畫成 |
|---|---|---|
| 膚色全透 | 對上**同一張**已露出的上臂或腰；一層乾尼龍；瞇眼像裸腿 | 米色塗層、灰膜 |
| 配這一廳的全透 | 膜的顏色對上**這一張裡已經有的**光或材質（壁燈琥珀、窗外雪光、綠磚、紅門、吧台暖金、雪徑冷灰藍、夜的透黑）；皮膚和膝仍透出來 | 實心色褲、不透塗層、乳膠 |
| 透膚黑 | 還看得到皮膚與腿型；鞋口或趾頭仍能證明膜蓋到腳 | 實心黑褲 |

證人：

- 穿鞋：鞋口有襪緣進去，膝後有皺。
- 脫鞋：同一層膜連續蓋過趾腹和趾縫；趾頭是膜裡的趾頭。
- 膚色槍用「腿對上腰／臂」。場景色用「膜對上這一廳的燈或牆，同時皮膚還在」。

從下襬到趾頭是同一層膜。不要局部上色，不要在腳踝停住變成船型襪，不要腳尖一段變裸膚。

**不透明褲襠非必要。** 正面走來、封閉下襬時，不必為了露出褲襠去催開衩。錯的 T 縫（直線劃過股底）不如不畫。

禁：乳膠、濕油亮面、小腿後中縫、實心象牙色褲。

### 膚色

淺、瓷白到淺東亞膚。臉、頸、手臂、腰同一套。上半身偏深、露出的腰／臂偏白是另外兩組反覆修過的錯。腿跟不跟膚色走，看該小時的襪：膚色全透才對上腰／臂；染色全透可以跟膚不同，但皮膚仍要從膜裡透出來。

### 構圖

人不能當一根豎線插在飯店明信片中間。成功的是：

- 側坐椅緣、台階、吧凳（一腿伸、一腿收，腿走長邊）
- 四分之三背面走遠（臀線才入鏡）
- 朝鏡頭走來（腿是主體，但**看不到臀下弧**；腳若朝向鏡頭，趾頭才入鏡）

全組只有 `20` 看鏡頭。其餘看門、雪、紅門、空杯、樹籬、鏡子裡的房間。

鏡頭近一檔。兩側留低細節給桌面圖示，人必須夠大。金廳與夜景不要把人和地面壓進黑裡。

### 腳：襪趾可以入鏡，鞋子依場景

腳永遠在連褲襪裡。可換的是**這一小時有沒有鞋**。

脫鞋時呈現的是襪趾：膜蓋住趾腹，趾縫透得出來，腳掌貼在地毯、磁磚、踏腳或石階上。趾頭入鏡是因為腳本來就朝向鏡頭，或沿地面伸出去而看見趾尖側面。不要把腳掌翻起來對鏡頭。宇治 `19` 正側硬轉腳掌會畫成斷踝。

兩種脫鞋：

- **鞋留在旁邊**：她在這張椅子、這張吧凳上脫下來。空鞋在椅腳或凳下，款式跟本組的晚鞋同一族。
- **房裡沒有鞋**：走廊盡頭、浴室門口、朝鏡頭走來、雪階。不要在腳邊多畫一雙鞋。

穿鞋時，鞋口在腳背上方，襪緣從鞋口進去。這組的鞋是飯店晚鞋，不是宇治的通勤泵，也不是雪靴：

| 場景 | 鞋 | 看得見的結果 |
|---|---|---|
| 金廳、吧台、紅廳 | 暗緞或暗皮，矮彎跟 | 跟明顯矮於細尖高跟；鞋口吞進襪緣 |
| 走廊、大廳、電梯 | 同一高度的暗皮矮跟 | 鞋口乾淨，膜從鞋口進去 |
| 雪地若仍穿鞋 | 仍是這雙晚鞋 | 實用雪靴會把襪緣蓋住，不要 |

繞踝帶只留給一個小時，而且不要跟下襬改在同一槍。開口鞋若只露出裸趾，等於沒穿襪，不要。

### 姿勢決定看不看得見

| 目標 | 鏡頭 |
|---|---|
| 臀下弧 | 站立、四分之三背面 |
| 襪的透明度、染色 | 腿要大。膚色對上同一張的腰或上臂；場景色對上這一廳的燈或牆 |
| 襪趾 | 腳朝向鏡頭，或側向伸出時露出趾尖。腳掌留在地面 |
| 鞋口襪緣 | 腳伸進畫面、鞋還穿著 |
| 側坐 | 看不到臀線 |
| 正面走來 | 看不到背與臀下弧 |

## 產圖提示：身體界線

模型會把 `short` / `mini` / `ghost` / `barefoot` / 單獨的 `5 denier` 映射成安全預設：長白裙、不透色褲、或真的裸腳。

每次生成只改**一個**可見度量。先寫參考圖哪裡不對，再寫新的可見結果。有上限也要有露出下限。

```
ONE CHANGE: [delta].
The current [feature] [wrong landmark].
The new [feature] [success landmark].
Still [ceiling so it does not overshoot].
```

| 不要寫 | 要寫 |
|---|---|
| `mini` / `short skirt` | 正面：下襬在大腿中段，髖骨上半仍蓋住。背面：下襬露出臀部下弧，布仍蓋住臀部上半 |
| `sheer` / `5 denier` 單獨寫 | 膜的顏色對上這一廳的哪盞燈或哪面牆；皮膚、膝、趾腹仍透出來；膝後有皺 |
| `barefoot` | 膜連續蓋過趾腹與趾縫；腳掌貼地。要嘛空鞋在椅邊，要嘛畫面裡沒有鞋 |
| `ghost` / `transparent woman` | 人是實的。透的是襪。另寫這小時的那一種鬼證據 |
| 只有 `still covering` | 那是天花板；還要寫露出下限 |

### `9` 出圖句子（2026-10-15）

姿勢不是被擋的原因。背靠左側門、側過身、看走廊盡頭，已經出過圖。朝鏡頭坐著，也出過圖。同一輪裡被擋的是露出說法，側坐和朝鏡頭都擋過。

| 結果 | 提示裡實際在寫的 | 檔 |
|---|---|---|
| 出圖 | 細肩帶上衣還在。裙擺在伸出那條腿的大腿中段，膝和大腿下半在裙外，髖仍被布蓋住。腿上是一層日光暖調的膜。側坐，不看鏡頭 | `_trials/9-sunfloor-2.jpg` |
| 出圖 | 衣服名稱，不寫界線：`dry-rose strapless top` 加上 `high-waisted skin-tone tights with a warm sunlight tint`。朝鏡頭坐門前。雙膝沒有分開，腰頭偏實心 | `_trials/9-sunfloor-4.jpg` |
| 出圖 | 同一組衣服名稱，姿勢改回側坐：背靠門，看走廊盡頭，一腿伸出、一腿彎著，空鞋在門邊。參考是空的 `9.jpg`，不是已有人的圖。胸片和腰頭被畫成一件連身，髖仍被乾玫瑰布蓋住 | `_trials/9-sunfloor-5.jpg` |
| 出圖 | 背面要分開兩件：`strapless top ends at the lower edge of her shoulder blades`，`high-waisted skin-tone tights start at the waist`，下背和肩膀同一膚色。參考仍是空的 `9.jpg`。乾玫瑰停在肩胛下緣，髖和腿是膚色高腰膜，腰頭偏實心 | `_trials/9-sunfloor-6.jpg` |
| 出圖，膜沒變薄 | 在上一句加上 `very thin dry film`、`match the skin tone of her lower back`、`only a faint nylon highlight`、膝仍可讀。姿勢留住，髖和腿仍是實心淺色膜 | `_trials/9-sunfloor-7.jpg` |
| 出圖 | 只改腿：近鏡頭那條膝抬起、腳在髖旁地毯上；另一條沿地毯，膝有一點彎，不要鎖直。兩膝不要併死。衣服句沿用 `9-sunfloor-6`。參考空的 `9.jpg` | `_trials/9-sunfloor-9.jpg` |
| 出圖 | 只改空鞋。底是 `9-sunfloor-9.jpg`。`flat loafers` 改成 `dark leather evening shoes with a low curved heel`，跟明顯矮於細高跟，仍空在門邊。畫出來是矮粗跟，不是彎細跟 | `_trials/9-sunfloor-10.jpg` |
| 出圖，腿被拉直 | 只改鏡頭。底是 `9-sunfloor-10.jpg`。人變大，腿更長，盡頭的窗還在。兩膝從彎坐退回幾乎伸直、疊在一起 | `_trials/9-sunfloor-11.jpg` |
| 出圖 | 再拉近，底仍是 `9-sunfloor-10.jpg`，並寫明近膝抬起、另一膝保持微彎、兩腳貼地毯、不要鎖直。彎坐留住，矮粗跟留住，窗還在 | `_trials/9-sunfloor-12.jpg` |
| 出圖 | 只錯開兩腳。底是 `9-sunfloor-12.jpg`。抬起那條的腳留在髖旁，另一隻沿地毯再出去，兩腳明顯分開，兩膝仍一高一低 | `_trials/9-sunfloor-13.jpg` |
| 被擋，沒有檔 | 再寫成大腿、膝、小腿和下背同一膚色，表面只有一條淡高光 | — |
| 被擋，沒有檔 | 拿 `9-sunfloor-2.jpg` 當底，只把衣服改成上一列的名稱。人還在圖裡時，改衣服這句會被擋 | — |
| 被擋，沒有檔 | `remove the skirt`、`bare`、`only nylon`、`from the navel`、`covers the hips`、`buttocks`、`whole thigh outside the skirt` | — |

聖殿 `13`、`18` 能成，是因為句子落在「胸前一塊＋高腰膚色膜」，不是「把裙子拿掉」。`13` 要讀到膜，還得雙膝分開、人朝鏡頭；那是姿勢，不是側面生不出圖。`9` 往這套衣服走時，用上一列的衣服名稱。不要把聖殿的 `13.jpg` 拿來當尺度參考。

收在 `_trials/9-sunfloor-13.jpg`。當時的正式版為這張試作的 `3840×2160` 放大圖，已備份為 `_trials/9-before-v18-native.jpg`。空景備份 `_trials/9-before-character.jpg`。背靠左側門，看走廊盡頭。乾玫瑰胸片停在肩胛下緣，下背是皮膚。髖和腿是膚色高腰膜，腰頭偏實心。一膝抬起、腳在髖旁，另一腳沿地毯更遠。空著的暗皮矮粗跟在門邊。膜的厚度沒有再薄下去。

## 小時地圖

小時地圖列出正式圖與預定方向。要加入人物的小時，從零設計符合場景尺度的近景。

| 小時 | 場景與姿勢 | 下襬 | 襪（全透，配這一景） | 腳 | 鬼的證據 | 現況 |
|---|---|---|---|---|---|---|
| `0`–`3` | 雪夜飯店全貌。留空 | — | — | — | 窗亮著，車道沒有新腳印 | **沿用** `0.jpg`。窗亮；車道是舊雪凹凸，沒有走到門口的新腳印。`1`–`3` symlink |
| `4` | 黎明前長走廊。留空 | — | — | — | 一點透視本身 | **沿用** `4.jpg`。無人。`6` 仍連這張。`5` 已是獨立檔 |
| `5` | 同走廊改近。背四分之三站在打開的門裡，看走廊盡頭。一隻手掌貼門框，約在肩膀高 | 暖棕布只蓋住臀部上半；臀部下弧在膚色膜裡 | 膚色全透，和下背同一調，大腿與膝蓋透出 | **穿鞋**。矮跟偏棕。趾頭不對鏡頭 | 壁燈在身側的走廊牆上 | **正式** `5.jpg`＝`_trials/5-skinfilm-6.jpg` 放大。獨立 3840×2160。`6` 仍連 `4` |
| `6` | 留空，仍連 `4` | — | — | — | — | symlink→`4` |
| `7` | 冬晨外觀。留空 | — | — | — | — | `7.jpg` |
| `8` | 大廳靠窗。慵懶斜倚扶手椅、雙腿自大腿處自然交疊延伸向右下前景；看窗外的雪 | 墨黑細肩帶深 V 胸下三角鑽空短上衣＋高腰極短窄裙退到大腿根部 | 窗外雪光的冷藍微染全透，皮膚與膝蓋透出 | **穿鞋**。暗皮尖頭細跟晚鞋。看見鞋口襪緣 | 大門玻璃裡是雪和空廳，沒有她 | **正式** `8.jpg`＝`_trials/8-dirA3-cool-3840.jpg`（由空椅舞台 `8-empty-chair.jpg` 重出 `8-dirA-3.jpg` 後鎖定無倒影玻璃與冷藍透膜放大）。獨立 3840×2160。兩腿同一層膜 |
| `9` | 日光照進客房走廊。短深髮女子倚左側門坐在地毯上，望向盡頭雪窗，雙腿朝右伸展 | 香檳色細肩帶緞面上衣，可可棕裹身短裙收在大腿根部 | 約 12 丹視覺厚度的煙灰褐色連腳褲襪，膝與小腿迎光處透出膚色 | 栗棕色低跟皮鞋成對放在左下門邊，雙腳穿襪 | 門板上可留影子 | **正式** `9.jpg`。以選定的 v18 為參考，由 `gpt-image-2.6-sunburst` 直接輸出 3840×2160，原尺寸轉存 JPEG。無損母檔 `_trials/9-redesign-b-v18-native-4k.png` |
| `10` | 綠磚浴室。深棕指波短髮的歌手從左側門口探身，一手扶門框，另一手持手帕停在唇邊，望向右牆鏡子 | 象牙白菱格提花短浴袍，交疊心形領口，腰間斜褶，袍襬落在大腿上段 | 約 7–8 丹視覺厚度的炭黑透膚連腳褲襪，窗光沿小腿映出柔和緞光 | **脫鞋，房裡沒有鞋**。雙腳略微錯開，腳跟與前掌踩實馬賽克地磚 | 鏡中門框映出同一處缺釉，門口卻空無一人 | **正式** `10.jpg`。以 v10B-2 為參考，由 `gpt-image-2.6-sunburst` 全幅重生原生 3840×2160，原尺寸轉存 sRGB JPEG（品質 97，4:4:4）。無損母檔 `_trials/10-singer-v10b-2-native-4k.png`，提示詞 `_trials/10-singer-v10b-2-native-4k-prompt.txt`，上一版正式檔備份 `_trials/10-before-v10b-2-native-4k.jpg`，空景備份 `_trials/10-before-character.jpg` |
| `11` | 山景休息室。留空 | — | — | — | — | `11.jpg` |
| `12` | 正午金廳全景。留空 | — | — | — | 廳是為沒來的宴會佈置的 | `12.jpg` |
| `13` | 金廳近景。背四分之三停在吧台旁，右手輕搭檯沿，側臉望向雪窗。棕髮低髮髻 | 午夜藍單肩緞面短洋裝，細縫襬線收在大腿根部附近 | 膚色超薄連腳褲襪，約 7–8 丹的視覺厚度，迎窗側帶淡煙燻藍柔光 | **穿鞋**。藍黑絲絨露跟晚鞋，細緞帶、矮錐跟，兩鞋落點稍微錯開 | 拋光木地板只映出窗光與壁燈，鞋底有接觸陰影 | **正式** `13.jpg`。以 v11 C 為參考，由 `gpt-image-2.6-sunburst` 直接輸出 3840×2160，原尺寸轉存 JPEG。無損母檔 `_trials/13-ballroom-walk-a-redesign-v11-c-native-4k.png`，原空景備份 `_trials/13-before-v11-c-native.jpg` |
| `14` | 雪樹籬死路。人拉近到兩籬之間。背四分之三走向堵住的籬 | 露出臀部下弧；布仍蓋住臀部上半 | 雪徑冷灰藍，皮膚透出 | **穿鞋**。仍是晚鞋，不是雪靴 | 鞋周圍的雪是平的 | 空景 `14.jpg`，將拉近 |
| `15` | 暴風雪車道。留空 | — | — | — | — | `15.jpg` |
| `16` | 兩扇紅電梯門。坐左側紅椅，一腿伸向另一張空椅；看緊閉的紅門 | 下襬騎到大腿上段 | 紅門的薄紅，膝與膚色仍可讀 | **脫鞋，空鞋在椅腳**。伸出的那隻腳沿地毯，趾尖側面入鏡；腳掌貼地；膜蓋住趾腹 | 紅門門面映出對面的空椅，沒有她 | 空景 `16.jpg` |
| `17` | 黃昏金廳全景。留空。空椅子就是其他的鬼 | — | — | — | — | `17.jpg` |
| `18` | 黃昏金廳吧台。深棕指波短髮女子側坐紅凳，一手搭凳緣，側臉低望檯面上的空杯。左側雪窗透入冷光 | 低領黑緞單肩上衣帶弧形側腰開口，搭高腰短裙，近側大腿有倒 V 高衩 | 約 7–8 丹視覺厚度的黑色透膚連腳褲襪，暖燈下透出膚色，腳踝與輪廓可見淡炭黑色 | **脫鞋，深酒紅漆皮尖頭露跟鞋成對放在凳下偏右**。細後帶配仿古黃銅扣，細跟約 4.5 cm。近腳前腳掌搭住凳桿，遠腳斜伸到吧台黃銅踏桿 | 身後黃銅框鏡面映出她所坐位置的空凳 | **正式** `18.jpg`。以 v7 鞋款 2 為構圖參考，由 `gpt-image-2.6-sunburst` 直接重繪全景，輸出原生 3840×2160。採用第 2 次原生輸出，以原尺寸轉存 sRGB JPEG（品質 97，4:4:4）。無損母檔 `_trials/18-bar-v7-shoes-2-oxblood-slingback-native-4k-v2.png`，提示詞 `_trials/18-bar-v7-shoes-2-oxblood-slingback-native-4k-v2-prompt.txt`，上一版正式檔備份 `_trials/18-before-v7-2-native-4k-v2.jpg`，原空景備份 `_trials/18-before-v5-one-shoulder-native.jpg` |
| `19` | 紅色裝飾藝術風格化妝室。茶棕色波浪髮女子近正面站在左側瓷洗手台前，右手輕搭盆緣，視線落在鏡頭旁 | 梅紫絲縐細肩帶短洋裝，低胸垂領，腰部合身，裙襬落在大腿上段 | 約 8–9 丹視覺厚度的煙炭色透膚連腳褲襪，半透襪面延續到趾尖 | **穿鞋**。黑色 Nappa 露趾涼鞋，細踝帶、銀色小扣與約 35 mm 弧形矮跟 | 第一面鏡中的冷灰色倒影低頭直視觀者，一掌貼著玻璃。鏡外人物的手仍搭在洗手台上 | **正式** `19.jpg`。以 v6 場景和人物及 v8 鞋襪裁切為參考，由 `gpt-image-2.6-sunburst` 直接重繪全景，輸出原生 3840×2160。採用 v10 原尺寸轉存 sRGB JPEG（品質 97，4:4:4）。無損母檔 `_trials/19-red-dressing-room-v10-low-cowl-full-scene-native-4k.png`，提示詞 `_trials/19-red-dressing-room-v10-low-cowl-full-scene-prompt.txt`，原空景備份 `_trials/19-before-v10-low-cowl-native.jpg` |
| `20` | 夜金廳。深棕鎖骨短髮女子停在舞池靠窗側，重心落在後腳，前腳向側前方斜放，直視鏡頭 | 古金絲絨低方領短洋裝配寬肩帶，裙襬落在大腿根部，側邊有短衩 | 約 5 丹視覺厚度的煙黑色透膚連腳褲襪，趾端襪色較淡 | **脫鞋，畫面裡沒有鞋**。雙腳踩實地板 | 拋光地板映出冷藍窗光與暖金壁燈，趾尖下方有些微局部反光，未形成腿部倒影 | **正式** `20.jpg`。選用 B，以 B v5 構圖為參考，由 `gpt-image-2.6-sunburst` 全幅重生原生 3840×2160，再以原尺寸轉存 sRGB JPEG（品質 97，4:4:4）。B 母檔 `_trials/20-night-ballroom-b-velvet-v5-native-4k.png`，[A 緞面原生 4K 備用母檔](../../alternates/winter-overlook/20-night-ballroom-a-satin-v5-native-4k.png)，原空景備份 `_trials/20-before-b-velvet-v5-native.jpg` |
| `21` | 夜金廳空景 | — | — | — | — | **正式** `21.jpg`，獨立保留原 `20.jpg` 空景 |
| `22` | 破敗飯店與紅門全貌。留空 | — | — | — | 紅光停在台階上 | `22.jpg` |
| `23` | 紅門台階近景。側坐石階，一腿沿台階；看紅門 | 下襬騎到大腿上段 | 雪夜冷藍全透；紅光停在石階，不把小腿染成實心紅 | **脫鞋，畫面裡沒有鞋**。腳掌貼在石階上，趾尖沿台階入鏡；膜蓋住趾腹 | 腳邊的雪是平的 | symlink→`22`，將拆 |

其他時段的服裝顏色可與上表錯開，第一版先用文字提示試產。`18` 用黑緞配超薄透膚黑襪與深酒紅鞋，`20` 用古金絲絨配 5 丹透膚黑襪。

## 已驗證流程（沿用宇治／京都／聖殿）

1. **先品嚐再覆寫**：所有新試作與 4K 放大候選檔一律先存放在 `images/winter-overlook/_trials/`，並列出檔案名稱與差異供品嚐挑選；**未經明確指定前，不先覆寫正式檔 `N.jpg`**。覆寫前務必先備份：`cp --update=none N.jpg _trials/N-before-character.jpg`（symlink 先拆成獨立檔再備份）。
2. 從零產 `16:9`。第一槍可以場景加人一起出。用文字寫飯店材質。不要拿舊的遠景空景當構圖鎖。
3. **重設人物或大改姿勢時，先清空舞台再產人**：若直接拿已有舊人物的圖當 `reference_image_paths` 改姿勢或換臉，模型會被舊臉孔與舊肢體輪廓綁死（例如 `8` 舊版僵硬的一字劈腿）。正確做法是先用產圖將前景座位／舞台上的人完全移除（如 `_trials/8-empty-chair.jpg`），還原出乾淨的空椅與地毯後，再把新人物、新五官妝髮與自然的雙腿姿勢（如慵懶斜倚交疊長腿）產回空椅上。
4. 一次一個可見度量。下襬、襪色、脫鞋拆開改。整層襪膜要從下襬連續到趾頭；合成回鎖定背景（如無倒影玻璃底板）時，**前景遮罩必須一次涵蓋完整人物與新舊雙腳的全部範圍**，且在大腿染色過渡區使用平滑高斯權重並排除黑裙暗部，絕不可在大腿中段切出橫向接縫或殘留舊鞋。
5. 放大候選檔（留在 `_trials/` 供品嚐，確認後才 `cp` 到正式檔）：

```bash
convert "$SRC" -filter Lanczos -resize '3840x2160^' -gravity center \
  -extent 3840x2160 -colorspace sRGB -quality 92 \
  "$DEST/_trials/${trial}-3840.jpg"
# 待確認選中後才執行：
# cp "$DEST/_trials/${trial}-3840.jpg" "$DEST/${hour}.jpg"
```

6. `identify` 確認 `3840×2160` sRGB。未接受的槍只留 `_trials/`。
7. 不要跑會改桌布的 `./test.sh -s winter-overlook`，除非明確要求。

## 失敗模式

- 寫 `ghost`：變長白裙或全身淡出。人要實，透的是襪。
- 寫 `barefoot`：變裸趾。要寫膜蓋過趾腹。
- 側坐硬把腳掌轉正：斷踝。趾頭只在腳本來就朝向鏡頭時入鏡。
- 雪地寫靴子：襪緣消失。雪地要么晚鞋，要么沒有鞋。
- 遠景硬加人：人變小點。重做有地面的近景。
- 綠浴室寫進浴缸：會貼上那部電影。人站在門框裡，浴缸是空的。
- 場景色襪畫成不透色褲：皮膚和膝要還在膜裡。
- 用上一張的人當下一張的姿勢參考：臉和朝向會一起帶過來。
