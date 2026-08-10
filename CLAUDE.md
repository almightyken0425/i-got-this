# CLAUDE.md

- 本 repo 為 IGotThis 產品的頂層 Product git
- 本產品為多產品開發團隊的 web 工單系統，定位先自用後商品化
- spec 齊備
- design 已完成標準定案、元件庫與 MVP 三畫面工件
- impl 已完成地基層與多數引擎層，應用層局部完成

## 多層 git 結構

- **頂層 Product git：**
    - 即本 repo
    - 承載 `no1_product_initiation/`、`no2_product_planning/`
- **Module Spec git：**
    - `no3_product_specs/no1_issue_system/`
    - 承載工單系統的 Model、View、Logic 三層規格
    - 內容由 KnowledgeVault 四份內部設計定案 spec 化而來，定案原檔原地保留作歷史紀錄
    - 由頂層 `.gitignore` 排除，本 git 不追蹤其內容
- **Module Design git：**
    - `no4_product_designs/no1_issue_system/`
    - 承載 token、元件與畫面的視覺定案，經 layers_add 補開
    - 已完成設計標準定案、元件庫與 MVP 三畫面加應用外殼工件
    - 由頂層 `.gitignore` 排除
- **Module Impl git：**
    - `no5_product_development/no1_issue_system/`
    - 已完成地基層與多數引擎層
    - changelog_engine 與 workflow_engine 只有儲存與定義層，執行邏輯待補
    - 應用層局部完成
    - 技術棧決策：Node 加 TypeScript、PostgreSQL、單體伺服器、自帶帳密認證、全面 TDD
    - 由頂層 `.gitignore` 排除

## 當前 module 註冊

- `no1_issue_system`
    - Spec git：`no3_product_specs/no1_issue_system/`
    - Design git：`no4_product_designs/no1_issue_system/`
    - Impl git：`no5_product_development/no1_issue_system/`

完整權威配對表由 `decision_framework_router` skill 的 `products_registry.md` 維護。

---

## 目錄說明

- `no1_product_initiation/` — 提案層：心智模型、不可取代性、商業可行性
- `no2_product_planning/` — 需求與整合
    - `no1_requirements/no1_requirements.md` — 需求分析，Q-01 至 Q-07
    - `no2_product_map/no1_module_analysis.md` — 功能區塊分析，十四區塊
    - `no3_dev_roadmap/no1_development_roadmap.md` — 開發路線圖，四波次
- `no3_product_specs/` — Module Spec git 容器
- `no4_product_designs/` — Module Design git 容器
- `no5_product_development/` — Module Impl git 容器
- 專案管理位於 ai-company 根 git 的 `project/IGotThis/`

---

## 撰寫規範

所有 .md 文件依循 `universal_writing_linter` skill 的通用政策。任何改動前先 consult `decision_framework_router` skill 的上游 review 四問。
