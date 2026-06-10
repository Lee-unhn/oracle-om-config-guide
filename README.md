# Oracle Order Management 配置工作簿 — 教學包

Oracle Fusion **Order Management（OM）配置工作簿**（`OM_036_Configuration_Workbook_PRECONFIG`）的完整學習與導入教學：從零概念、逐欄選項、表單標註、連動關係到互動架構圖。全程以虛擬公司 **FORESIGHT GROUP**（台灣智慧家居，幣別 TWD）貫穿示範。

> 🌐 **線上瀏覽（GitHub Pages）**：https://lee-unhn.github.io/oracle-om-config-guide/

---

## 這是什麼

對應 Oracle 標準 OM 配置工作簿的 **3 大群組 / 17 張設定表**：

| 群組 | 表 |
|---|---|
| 🟦 通用 General | ① Profile Options ② Drop Ship Financial Flows ③ Order Management Parameters ④ Sales Order Approval |
| 🟧 定價 Pricing | ⑤ Pricing Parameters ⑥ Customer Pricing Profile ⑦ Pricing Segment ⑧ Price Lists ⑨ Coverage Items ⑩ Discount List ⑪ Pricing Guidelines ⑫ Pricing Strategies ⑬ Strategy Assignment |
| 🟩 訂單承諾 GOP | ⑭ Collect Reference Data ⑮ ATP Rules ⑯ Sourcing Rules ⑰ Sourcing Assignment Set |

## 內容導覽

從 **[index.html](index.html)** 進入總入口。主要文件：

- **完整白話導覽** — 從零理解整本工作簿
- **新手零基礎填寫教學** — 系統長怎樣、5 種欄位怎麼點、逐欄問答
- **表單標註圖（群組一/二/三）** — 重現原表單格子、圈出哪格填什麼、下拉每個選項與意思
- **17 張逐欄完整選項確認頁** — 每個控制項的真實 Fusion 選項，✅ 官方文件確認 / ⚠️ 需上系統確認
- **連動關係與系統指向說明** — 每格指向什麼、關聯哪張表、為什麼這樣填、連動理由
- **互動架構圖** — `docs/diagrams/` 下，點節點高亮關聯（系統總圖 + 思維導圖）
- **延伸主題** — Prepayment 預收款／定金、出貨 → 開 AR 發票（Order-to-Cash Billing）

## 三大連動鏈（理解全表的鑰匙）

- **核准**：③ Start Approval=Yes → ④ 核准規則
- **定價**：⑥ 客戶檔 → ⑦ 分群 →（⑧⑩⑪ 綁入 ⑫ 策略）→ ⑬ 指派
- **GOP**：⑯ 來源規則 → ⑰ 指派集 → ① Profile MSP → ⑭ 收資料 → ⑮ ATP

口訣：**先建被指向的東西，再回來綁**。

## 範圍與聲明

- **教學用途**：供 Oracle OM 導入學習與 1Z0-1077 參考。
- **虛擬資料**：示範公司 FORESIGHT GROUP 與所有值皆為虛構，**無任何真實客戶／公司資料**。
- **版本差異**：Fusion 每季更新，部分下拉選項依你導入的版本／環境（pod）而異；標 ⚠️ 者請以系統實際下拉為準。
- 技術名詞保留英文，解釋為繁體中文。
- 本網站只發布**教學網頁與架構圖**；對應的 Excel 工作簿與 PDF 未隨此 repo 公開。

## 技術

純靜態 HTML，無需建置。互動架構圖使用 Mermaid 11 + svg-pan-zoom（CDN，首次開啟需連網）。

---

*整理自 Oracle 官方文件（Implementing Order Management、Administering Pricing、Using Order Promising）與配置工作簿內容。*
