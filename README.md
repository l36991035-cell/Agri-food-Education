# 正益碾米食農教育場域網站

## 新增日記的方法

1. 複製 `diary-hello.html`，重新命名為 `diary-YYYY-MM-DD-標題.html`（例如：`diary-2025-06-15-牆壁完工.html`）
2. 修改檔案內的標題、日期、分類標籤（`tag-build` / `tag-design` / `tag-brand` / `tag-visitor`）、文字、照片
3. 在 `diary.html` 的日記列表中，複製貼上一個 `.diary-card` 區塊，更新 `data-category`、日期、標題、節錄、連結
4. 在 `index.html` 的 `.recent-grid` 中更新最新 3 篇

## 分類對照

| data-category | class | 顏色 |
|---|---|---|
| `build` | `tag-build` | 綠 — 施工進度 |
| `design` | `tag-design` | 橙 — 設計理念 |
| `brand` | `tag-brand` | 藍 — 品牌理念 |
| `visitor` | `tag-visitor` | 粉 — 旅客紀錄 |

## 部署

本站使用 GitHub Pages 免費托管，推送到 `main` branch 後自動更新。

網址：`https://[你的帳號].github.io/zhengyi-rice/`
