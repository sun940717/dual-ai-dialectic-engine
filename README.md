# dual-ai-dialectic-engine
A dual-AI debate system with fact-checking, user interjection, and multi-mode discussion
## Dual AI Dialectic Engine — Idea Record
**日期：** 2026-03-29

### 核心概念
兩個 AI 扮演不同角色，針對使用者輸入的主題進行辯論、腦力激盪、
論文審查等多種模式的對話。使用者可以插話影響辯論方向，
第四方事實查核員自動偵測詭辯與邏輯謬誤。

### 功能列表
- 6 種討論情境（辯論/腦力激盪/論文強化/架構設計/答辯演練/正確性查核）
- 3 種 AI 立場模式（手動指定/自由辯論/AI 引導確認立場）
- 8 種角色（批判者/生物學家/CS 研究員/遊戲設計師/擁護者/CoG 審稿委員/指導教授/哲學家）
- 使用者可隨時插話影響下一輪辯論方向
- 第四方事實查核員：偵測詭辯、邏輯謬誤、事實錯誤
- 進度條 + 生成計時器
- 無限輪數模式
- 隨時匯出完整 Markdown 記錄（含插話、事實查核、Synthesis）

### 技術實作
- 前端：純 HTML/CSS/JS
- 後端：Flask（本地運行）
- AI：Anthropic Claude API（claude-sonnet-4-5）
- 每輪約 3 次 API 呼叫，費用約 $0.038/輪

### 潛在應用
- 學術研究輔助（論文強化、答辯準備）
- 通用研究工具（可替換 context 為任何領域）
- 商業化潛力：SaaS 訂閱制或按次收費
