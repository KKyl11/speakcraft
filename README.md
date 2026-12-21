# SpeakCraft — AI 情境式英語口說教練

一款部署於 GitHub Pages 的純前端英語口說互動練習網頁，結合 5 大生活／職場情境、不限主題自由一問一答、雙語音辨識引擎（瀏覽器 Web Speech API × Groq Whisper）與道地句跟讀發音檢核（Shadowing）。

- 🌐 **線上體驗網址**：https://kkyl11.github.io/speakcraft/

## 主要功能
- **5+1 實戰模式**：自由一問一答暢聊（支援自訂主題與免手動連續對講）＋ 咖啡廳點餐、機場海關、台灣夜市美食、英文課堂討論、全英文面試（CEFR A2–B2）。
- **雙引擎運作**：支援填入個人免費 Groq API Key（`openai/gpt-oss-120b`、`gpt-oss-20b`、`qwen/qwen3.8-27b` 與 `whisper-large-v3-turbo`）；未填 Key 仍可使用完整的「離線體驗模式」。
- **道地改寫與跟讀檢核**：每輪即時產出三維度評分、*Better Way to Say It* 改寫句與台灣繁體中文建議，並支援逐字跟讀發音可懂度比對與 0.75x 慢速單字重播。
- **隱私與資安**：本公開儲存庫不含任何 API Key；使用者填入之金鑰僅儲存於本機瀏覽器 `localStorage`。
