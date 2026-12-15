# Claude 進階應用：Skill × MCP × 團隊協作實戰

![Demo](/Claude%20進階應用簡報/Demo.png)

2026.12.15（二）內部教育訓練，60 分鐘。用 Skill 與 MCP，讓 Claude 直接動手讀 Notion 任務、改程式、改 Figma 設計，再進一步讓專案經理把任務交給 Claude 團隊（Subagent）分工完成。含三段現場操作。

## 檔案
- `index.html`：可直接用瀏覽器開啟播放（← → 換頁、空白鍵下一步、N 顯示講者備忘稿、F 全螢幕）
- `Claude 進階應用簡報.pdf`：PDF 版（37 頁）
- `講稿.md`：逐頁講稿、現場操作步驟、課前準備清單、Subagent 設定範本
- `source/`：原始簡報檔（`deck.json` 目錄、`deck.css` 共用樣式、`slides/` 每頁一個 HTML，`<aside>` 為講者備忘稿）
- `images/`：簡報內使用的截圖

## 色系
### 主要色系
- ![#D97757](https://via.placeholder.com/15/D97757/D97757.png) `#D97757`
- ![#221E2F](https://via.placeholder.com/15/221E2F/221E2F.png) `#221E2F`

### 輔色
- ![#EEE6DA](https://via.placeholder.com/15/EEE6DA/EEE6DA.png) `#EEE6DA`
- ![#F2C66D](https://via.placeholder.com/15/F2C66D/F2C66D.png) `#F2C66D`
- ![#1F7A74](https://via.placeholder.com/15/1F7A74/1F7A74.png) `#1F7A74`
- ![#B54A2A](https://via.placeholder.com/15/B54A2A/B54A2A.png) `#B54A2A`

### 字型
- [Noto Sans TC](https://fonts.google.com/noto/specimen/Noto+Sans+TC)
- [JetBrains Mono](https://fonts.google.com/specimen/JetBrains+Mono)

## 內文概略
- [x] 首頁
- [x] 演講者介紹
- [x] 今天的路線（60 分鐘、三段現場操作）
- [x] 01 從聊天到動手
  - [x] 網頁版 Claude vs. Claude Code
  - [x] 三個積木：CLAUDE.md、Skill、MCP
- [x] 02 Skill 技能包
  - [x] 一個資料夾 + 一份 SKILL.md
  - [x] 實際在用的兩個例子
- [x] 03 MCP × Notion
  - [x] MCP：AI 的 USB-C 接頭
  - [x] 兩行指令接上 Notion 和 Figma
  - [x] 一個任務，Claude 從頭跑到尾
  - [x] 🔴 現場操作 ①：撈一筆 Notion 任務並解析
  - [x] Notion × Figma × 前端
  - [x] 任務卡撰寫技巧
  - [x] 審核、復原與界線
- [x] 04 Figma × UI/UX
  - [x] 給 UI/UX 的一句話
  - [x] 課前作業：三步驟準備環境
  - [x] 動手前一定會先問你
  - [x] 終端機 8 個指令小抄
  - [x] 改 Figma 的三種方式
  - [x] 實際案例：HowTalent 首頁搬進 Figma
  - [x] 成果：一套設計系統
  - [x] 好指令＝目標＋範圍＋規格＋限制
  - [x] 🔴 現場操作 ②：把現有 Figma 改成浮世繪風格
- [x] 05 主管帶團隊
  - [x] 從「派工給員工」到「交給一個團隊」
  - [x] 🔴 現場操作 ③：把任務交給 PM（先開跑）
  - [x] 一個 PM，帶三位成員（Subagent）
  - [x] 團隊流程：派工 → 討論 → 實作 → 驗收 → 測試 → 回報，沒過就退回
  - [x] 成員怎麼來：`/agents` 與 `.claude/agents/`
  - [x] 長任務指令：`claude -c`、`/resume`、`--dangerously-skip-permissions`
  - [x] 🔴 現場操作 ③：回 Notion 驗收結果
- [x] 06 實作練習
- [x] Q&A：今天帶走四件事

共 37 頁


## 參考文獻

- [Claude Code 官方文件](https://docs.claude.com/en/docs/claude-code/overview)
- [Model Context Protocol](https://modelcontextprotocol.io/)
- [Notion MCP](https://developers.notion.com/docs/mcp)
- [Claude Code Subagents](https://docs.claude.com/en/docs/claude-code/sub-agents)
- [Figma MCP Server](https://developers.figma.com/docs/figma-mcp-server/)
