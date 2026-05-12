### Well hello there!

This repository is meant to provide an example for *forking* a repository on GitHub.

Creating a *fork* is producing a personal copy of someone else's project. Forks act as a sort of bridge between the original repository and your personal copy. You can submit *Pull Requests* to help make other people's projects better by offering your changes up to the original project. Forking is at the core of social coding at GitHub.

After forking this repository, you can make some changes to the project, and submit [a Pull Request](https://github.com/octocat/Spoon-Knife/pulls) as practice.

For some more information on how to fork a repository, [check out our guide, "Forking Projects""](http://guides.github.com/overviews/forking/). Thanks! :sparkling_heart:

---

## 每日國際 AI 新知與科技巨頭動向彙整工作流（範例）

以下是一個可落地的每日彙整流程，目標是：

1. 彙整「國際 AI 近期新知、報告、新聞」。
2. 持續追蹤科技巨頭（如 OpenAI、Google、Microsoft、Meta、Amazon、NVIDIA、Apple）最新發表與動向。
3. 每日產出固定格式摘要報告。

### 1) 資訊來源分層

- **官方一手來源（最高優先）**：公司官方部落格、新聞室、研究頁、產品更新頁。
- **研究來源**：arXiv、頂會/期刊官方公告、研究機構網站。
- **新聞來源**：Reuters、Bloomberg、Financial Times、The Verge、TechCrunch 等。
- **監管與政策來源**：EU、US 政府機關、標準組織公告。

### 2) 每日執行節奏（建議 UTC+8 早上 8:30）

- **07:00–08:00**：自動抓取過去 24 小時新內容。
- **08:00–08:15**：去重、可信度評分、分類（技術/產品/商業/政策）。
- **08:15–08:25**：生成重點摘要與「你該關注什麼」。
- **08:30**：輸出最終日報（Markdown / Email / Notion）。

### 3) 報告結構（固定模板）

- **A. 今日三大重點（TL;DR）**
- **B. 國際 AI 新知（技術/研究）**
- **C. 報告與新聞（商業/市場/政策）**
- **D. 科技巨頭追蹤**
  - OpenAI
  - Google
  - Microsoft
  - Meta
  - Amazon
  - NVIDIA
  - Apple
- **E. 影響評估**（短期/中期、機會/風險）
- **F. 資料來源連結清單**（可追溯）

### 4) 品質控管規則

- 同一事件至少兩個來源交叉驗證（官方來源可單獨成立）。
- 清楚標註「事實」與「推測」。
- 對重大消息保留原始連結與時間戳記。
- 若有數據衝突，保留差異並註記原因。

### 5) 建議自動化工具組合

- **收集**：RSS + API + 網頁監控（如 changedetection）
- **處理**：Python（去重、分群、排序）
- **生成**：LLM 摘要 + 模板填充
- **投遞**：Email / Slack / Notion / Google Docs
- **排程**：GitHub Actions / cron / Zapier / Make

### 6) 每日輸出範例（你可以直接套用）

```markdown
# AI Daily Brief - YYYY-MM-DD

## A. 今日三大重點
1) ...
2) ...
3) ...

## B. 國際 AI 新知
- [技術] 標題 — 2~3 句摘要
- [研究] 標題 — 2~3 句摘要

## C. 報告與新聞
- [商業] 標題 — 重點 + 可能影響
- [政策] 標題 — 重點 + 可能影響

## D. 科技巨頭追蹤
- OpenAI: ...
- Google: ...
- Microsoft: ...
- Meta: ...
- Amazon: ...
- NVIDIA: ...
- Apple: ...

## E. 影響評估
- 短期：...
- 中期：...

## F. Sources
- https://...
- https://...
```

### 7) 你若要我每天協助彙整

你可以每天貼一句：

- 「請做今天的 AI 國際日報（涵蓋科技巨頭追蹤）」

我就能依這份模板產出可直接閱讀的日報。
