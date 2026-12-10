# 個人履歷

[![HTML](https://img.shields.io/badge/HTML-5-E34F26)](https://developer.mozilla.org/docs/Web/HTML)
[![CSS](https://img.shields.io/badge/CSS-3-1572B6)](https://developer.mozilla.org/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES5-F7DF1E)](https://developer.mozilla.org/docs/Web/JavaScript)

以 HTML、CSS 與少量 JavaScript（輪播、折疊面板、圖片放大）製作的個人履歷網頁。

🔗 網站：<https://gaeunhome.github.io/Resume/>

## 網站內容

單一頁面，由上方固定選單以錨點跳到各區塊：

| 區塊 | 內容與互動 |
|------|------------|
| **個人簡介** | 自我介紹與 Instagram、Facebook 連結 |
| **專業技能** | 以技能條呈現程式語言與專業技能的熟悉程度 |
| **攝影作品集** | 作品輪播，點下方圓點切換到指定張 |
| **個人經歷** | 折疊面板，依學期展開課程專題經歷（含[信實宿舍](https://gaeunhome.github.io/Hsinshih/)網站連結）；「大一上 — 企業概論」的作品照片點擊可放大檢視 |

右下角的「回到頂端」按鈕可快速回到選單。互動功能都以原生 JavaScript 撰寫，不使用框架。

## 技術資訊

| 項目 | 說明 |
|------|------|
| **前端** | HTML、CSS、JavaScript |
| **課程** | 多媒體程式設計 (MI234D) |
| **學期** | 110學年度第1學期 |

## 專案結構

```
Resume/
├── index.html              # 履歷主頁（含輪播、折疊面板等 JavaScript）
├── assets/
│   ├── css/                # 樣式表
│   │   ├── text.css        # 版面與文字
│   │   ├── slide-text.css  # 滑入文字效果
│   │   ├── slideshow.css   # 作品輪播
│   │   ├── button.css      # 按鈕
│   │   └── panel.css       # 折疊面板、圖片放大
│   └── images/             # 圖片素材
└── README.md
```
