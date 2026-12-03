# 萌萌畫室：統一風格圖像產生的 Agent

以 **Claude 專案（Projects）** 建立的插畫 Agent，用 SVG 產生風格統一的海報、學習圖卡與簡報封面。

## 結構
- `project/instructions.md`：專案指示（風格設定：色調、筆觸、角色、構圖、工作流程）
- `project/mascot.svg`：固定角色「小萌」的標準造型（上傳到專案檔案）
- `outputs/`：三件作品（SVG 原檔 + PNG）

## 生成指令
| 作品 | 尺寸 | 指令 |
|---|---|---|
| 海報 | 1200×1700 | 做一張海報，宣傳第 12 週課程「聊天機器人也會畫圖？」，列出 Tokenizer、VQ-VAE、VQ-GAN、預測 token 四個重點，小萌拿著鉛筆在畫圖。 |
| 學習圖卡 | 1080×1080 | 做一張學習圖卡解釋 VQ-VAE：圖片 → encoder → 編號表 → decoder → 圖片，小萌當解說員，重點是「一張圖 = 一串編號」。 |
| 簡報封面 | 1920×1080 | 做一張簡報封面，標題「12 為什麼聊天機器人也會畫圖？」，小萌拿刷子在畫架前作畫。 |

## 作品
![poster](outputs/poster.png)
![card](outputs/card.png)
![cover](outputs/cover.png)
