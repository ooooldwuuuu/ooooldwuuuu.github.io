# 婚禮網頁 v2 — GitHub Pages staging

> 這是已批准的 v2 layout 參考做成的實作 staging 檔，**還沒有推上 GitHub**。
> 推上 GitHub 之前，要再經過 Wu 確認。

- 婚禮：2027 年 1 月 30 日（星期六）17:30，南島餐桌
- 地址：高雄市左營區新上里至聖路 167 號
- 地圖連結：https://maps.app.goo.gl/QydRzLrho4HjHY6z8?g_st=ic
- Dress code：深咖啡色
- 新人：吳忠岳、黃雨婕
- 拍婚紗：2027 年 1 月 15 日（星期五）
- RSVP：用 Google 表單，截止 2027 年 1 月 20 日（表單還沒建立）

## 資料夾結構

```
wedding/
├── index.html                  # 主檔（CSS / JS 都在裡面，單檔 + 圖片）
├── images/
│   ├── invitation-cover.jpg    # 邀請函封面，900×1295，約 126 KB
│   └── invitation-inner.jpg    # 邀請函內頁，900×1295，約 88 KB
└── README.md                   # 這份說明
```

檔案大小（2026-12-11 實作時）：

| 檔案 | 大小 |
| --- | --- |
| `index.html` | 約 44 KB（2.8 MB 的 layout 參考已拆掉 base64 內嵌圖） |
| `images/invitation-cover.jpg` | 約 126 KB |
| `images/invitation-inner.jpg` | 約 88 KB |
| 整個 `wedding/` 資料夾 | 約 258 KB |

圖片是從 Wu 2026-12-11 提供的兩張邀請函原圖壓縮來的：

- 封面：`E9DB6400-…-photo-0B5F7572-…jpg`（1170×1684，404 KB）→ 900×1295，品質 82，漸進式 JPEG，已去掉 EXIF
- 內頁：`282AA7AD-…-photo-21B9EE73-…jpg`（1170×1684，238 KB）→ 900×1295，品質 82，漸進式 JPEG，已去掉 EXIF

900px 寬是刻意選的：Hero 照片在手機上顯示約 340px、放大檢視約 480px，900px 夠 2 倍 retina 用，又不會像原圖那麼重。原圖請保留在 `workspace/user/files/`，不要只留壓縮版。

## 風格（v2 已定，不要隨便改）

- 色票（嚴格）：`#FAF8F4`、`#F3EFE6`、`#232323`、`#6B6A65`、`#7A8E76`、`#4E614B`、`#EADBC8`、`#D9B97E`、`#B84A39`
- 字體：英文手寫 `Caveat`、中文 `Noto Serif TC`（Google Fonts 載入）
- 紙張噪點：內嵌 SVG noise，約 4% 透明度
- 手繪標記：Rough Notation（月曆 30 日紅圈、截止日底線）、Rough.js（月曆手繪外框），從 unpkg CDN 載入；CDN 不通時有備案（內嵌 SVG 手繪圈、CSS 邊線），頁面不會壞掉
- 信封 / 封蠟開場、拍立得 + 紙膠帶相簿、點按放大
- 禁止：`box-shadow`、漸層、毛玻璃、`rounded-xl` 套版感（實作時已檢查，全部為 0）

## 如何推上 GitHub Pages（等 Wu 說好再做）

目標 repo：`ooooldwuuuu/ooooldwuuuu.github.io`，在裡面開一個 `wedding` 資料夾。

1. 把整個 `wedding/` 資料夾複製到 repo 根目錄，變成 `ooooldwuuuu.github.io/wedding/`，裡面要有 `index.html` 和 `images/`。
2. 確認相對路徑沒被改掉：`index.html` 裡的圖片是 `images/invitation-cover.jpg`、`images/invitation-inner.jpg`，不要改成絕對路徑。
3. Commit、push 上去（這一步要 Wu 當下再確認一次，不要自己直接推）。
4. 等 GitHub Pages 部署完成後，網址會是 `https://ooooldwuuuu.github.io/wedding/`，用手機開一次檢查：信封能不能點開、月曆紅圈有沒有畫出來、照片能不能放大、地圖按鈕連不連得到。
5. 之後每次改內容（加照片、換表單連結、補流程），改完同樣步驟再推一次，幾分鐘後生效。

注意：`index.html` 會連 Google Fonts 和 unpkg（Rough.js / Rough Notation），賓客手機要能上網才看得到完整手寫字體和手繪紅圈；沒網路時會退回系統字體和備案紅圈，內容本身還是看得到。

## 之後加婚紗照的流程

1. 2027-01-15 拍完婚紗後，把要放的照片傳給圓仔 / Nick。
2. 照片先壓縮：寬度建議 900–1200px、品質 80–85 的 JPEG，一張盡量控制在 200 KB 以內，手機載入才不會太慢。
3. 檔案放進 `images/`，檔名用英文加日期，例如 `images/wedding-20270115-01.jpg`，不要用中文或空白檔名。
4. 在 `index.html` 的 Gallery 區，把「婚紗照 2027 年 1 月 15 日拍攝，拍完就放上來 coming soon…」那張佔位卡換成真的照片：換 `src` 和 `data-full`，改 caption；同理，生活照、婚禮當天那幾張佔位卡也是這樣換。
5. 照片是 Wu 這邊陸續放上去、給賓客看的，不用資料庫、不用賓客上傳，靜態網頁就夠。

## 目前還缺的東西（上線前要補）

1. **Google 表單連結（最重要）**：RSVP 區現在只是版型預覽。點「送出回覆」不會真的送出，只會顯示「正式版會直接連到 Google 表單送出」的說明。表單建立後，要把 `index.html` 裡 RSVP 區換成表單連結或內嵌表單，截止日是 2027 年 1 月 20 日。
2. **17:30 之後的當天流程**：v2 版面裡沒有列 17:30 之後的流程（也沒有假裝有），只有「建議提前 20–30 分鐘到場簽到、入座」。流程時間確定後再補進婚禮資訊區。
3. **停車與大眾運輸資訊**：版面上有寫「停車與大眾運輸資訊，確認後補上。」資訊確定後把這句換成實際內容。
4. **婚紗照、生活照、婚禮當天照片**：相簿裡目前只有邀請函封面和內頁是真的照片，其他三張是佔位卡，見上面「加婚紗照的流程」。
5. **賓客人數 / 預算 / 座位等**：如果之後要寫進網頁或 RSVP 表單問題裡，要再跟 Wu 確認。

## 實作時已做的驗證（2026-12-11）

- 地圖連結逐字正確，出現 1 次：`https://maps.app.goo.gl/QydRzLrho4HjHY6z8?g_st=ic`
- 日期星期正確（`date` 指令核對）：2027-01-30 星期六、2027-01-15 星期五、2027-01-20 星期三
- 禁止元素為 0：`box-shadow`、`linear-gradient`、`backdrop-filter`、`rounded-xl` 都沒有
- 沒有 base64 內嵌照片：`data:image/jpeg` 為 0（只剩 1 個紙紋用的 `data:image/svg+xml`，是刻意的）
- RSVP 不假裝送出：表單 `submit` 有 `preventDefault()`，只顯示版型預覽說明
- 停車資訊有標「確認後補上」；17:30 後流程沒有假內容
- 手機 375–430px：靜態檢查通過（`viewport` 設好、內容最大寬 640px、圖片 `max-width:100%`、`body` 有 `overflow-x:hidden`、大於 430px 的寬度只出現在桌機 `@media` 斷點）。**沒有用真機 / 瀏覽器截圖驗證**，推上 GitHub Pages 後要用手機實際開一次再確認。
- 本地測試：用本機 HTTP 伺服器開過，`index.html`、兩張圖都回 200，圖片引用共 6 處（封面 4、內頁 2）都對得上。
