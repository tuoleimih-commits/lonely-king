# 孤獨的屎王 · 聖誕特惠版

[English](#english) | [繁體中文](#繁體中文)

<p align="center"><a href="https://tuoleimih-commits.github.io/lonely-king/"><img src="assets/gameplay.png" alt="《孤獨的屎王》聖誕版實機遊戲畫面" width="100%"></a></p>

<p align="center"><a href="https://tuoleimih-commits.github.io/lonely-king/"><strong>🎮 直接開始玩，免安裝</strong></a></p>

## English

**Lonely King: Christmas Special** is a chaotic, single-file browser survival game. Hold to charge, release in the green zone, and keep both Mood and Urge above zero while surviving alien interruptions and seasonal surprises. No install needed: [play it on GitHub Pages](https://tuoleimih-commits.github.io/lonely-king/).

## 繁體中文

在外星草原的傳送門馬桶上抓準綠色讀條、及時鬆手，守住「心情」與「便意」兩條命脈；撐過干擾與聖誕奇遇，挑戰成為跨維度屎王。這是單檔網頁小遊戲，點上方畫面即可遊玩。

### 怎麼玩

- **醞釀／釋放**：桌面按住滑鼠或 Space，手機按住畫面；綠色區間內鬆手才算完美。
- **守住狀態**：心情或便意任一歸零就結束；各種隨機干擾與抉擇會改變局勢。
- **聖誕版內容**：雪景、限定道具與 1 折黑市、五種情境 BGM、59 種道具圖鑑、音樂盒／木偶事件；v5 另強化畫面清晰度、開始畫面標題可讀性與手機版排版。
- **排行榜說明**：內建 153 個梗名與預設高分，僅供遊戲展示，不是即時全球玩家數據；個人最佳紀錄存在目前瀏覽器。
- **手機支援**：使用觸控操作；遊戲開始畫面可切換簡體、繁體與英文介面。

### 檔案與執行

```
index.html             # 遊戲本體，HTML / CSS / JavaScript 與內嵌圖像
assets/gameplay.png    # v5 遊戲實際執行畫面擷取的 README 預覽
assets/social-preview.png # GitHub 社群預覽封面
```

遊戲不需安裝或建置，可直接開啟 `index.html`；GitHub Pages 以 `main` 分支根目錄發布。唯一外部依賴是 jsDelivr 上的 `qrcode-generator@1.4.4`，只用來產生戰績圖 QR code；離線仍可玩。

### 版本紀錄

- **聖誕特惠版 v5**（附件更新，2026-12-24）：提升場景清晰度、開始畫面標題可讀性與小螢幕排版；加入 153 個預置梗名／示例高分排行榜，分數加上千分位格式。檢查附件時發現遮罩層 DOM 在主腳本之後，開始遊戲會因空元素失敗；也移除了原有簡／繁／英文切換按鈕。本次將腳本放在全部遊戲 DOM 後，恢復切換按鈕與事件綁定，保留原玩法邏輯和檔案路徑。
- **聖誕特惠版 v4**：雪景、聖誕主題道具／事件、限時 1 折黑市、五種情境 BGM、音樂盒與木偶驚嚇、59 種道具圖鑑。
- **前一版 v9**（原倉庫 README 所載）：含馬桶堵塞消消樂、影怪與閒置懲罰等內容。此為歷史版本，沒有把 v5 冒稱為 v10。

### 授權與素材提醒

本倉庫沒有 `LICENSE`，不代表程式碼可自由再散布或商用。遊戲文字含 Rick and Morty 等作品的角色名稱、台詞與致敬梗；v5 預置排行榜梗名還引用多部第三方遊戲／影視作品的角色或商標。聖誕版另有內嵌角色風格圖像，素材來源與授權狀態無法僅從附件確認。相關商標、角色與第三方作品權利屬各自權利人；此為非官方作品，公開或商業使用前請先確認圖像與內容權利，必要時替換為原創素材。遊戲含排泄主題與粗俗幽默，建議 12+。
