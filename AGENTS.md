# IGotThis 產品規則

- 本 repo 是 IGotThis 的 Product git
- 產品是 web 工單系統
- 定位為先穩定自用，再交付他人免費自架
- Spec 已齊備
- Design 已完成 MVP 工件
- Impl 已完成多數基礎能力

## 多層 git 結構

- Product git 承載提案與規劃層
- Spec git 位於 `no3_product_specs/no1_issue_system/`
- Design git 位於 `no4_product_designs/no1_issue_system/`
- Impl git 位於 `no5_product_development/no1_issue_system/`
- Module 配對以 `product-scope` 的註冊表為準

---

## 目錄責任

- `no1_product_initiation/`
  - 承載產品心智模型
  - 承載不可取代性
  - 承載商業可行性
- `no2_product_planning/`
  - 承載需求 Q-01 至 Q-07
  - 承載功能區塊與依賴
  - 承載四波次路線圖
- `no3_product_specs/`
  - 承載獨立 Module Spec git
- `no4_product_designs/`
  - 承載獨立 Module Design git
- `no5_product_development/`
  - 承載獨立 Module Impl git
- 專案管理位於工作區根層

---

## 實作狀態

- 技術棧為 Node 與 TypeScript
- 資料庫為 PostgreSQL
- 架構為單體伺服器
- 認證為自帶帳密
- 開發方法為全面 TDD
- changelog 的寫入與查閱已接上，歷史時點重建留待自用深化
- workflow 的後端轉換驗證與管理畫面已接上
- 應用層目前局部完成

---

## 原生工作規則

- 任何改動先使用 `product-scope`
- Markdown 改動使用 `doc-markdown`
- Spec 文件改動先使用 `code-spec`
- 跨層改動使用同名 feat branch
- 配對 commit 使用相同 subject 與 body
- Design 仲裁視覺與互動標準
- Spec 仲裁資料與邏輯行為

---

## 相容與漂移控制

- `AGENTS.md` 是本目錄的規則真相
- `CLAUDE.md` 只保留 Claude Code 入口
- 產品規則不得複製回相容入口
- 漂移檢查確認相容入口只含導向規則
