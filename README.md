# Digital Pathology

**中文名稱：** 數位系統病理學  
**建築學來源：** Building Pathology（建築病理）

## 核心問題

> 系統如何從局部缺陷、慢性漂移與隱藏耦合，逐步退化成事故？

## Problem statement

傳統 RCA 偏向單次事件，難以辨認跨月或跨版本累積的慢性退化與反覆病灶。

## Inputs

- Git/deploy history
- incident reports
- metrics and traces
- configuration drift
- dependency changes
- security findings


## Outputs

- Degradation Chain
- 復發病灶圖
- 潛伏期估計
- 結構性根因與修復驗證


## Primary metrics

| Metric ID | 初始用途 |
|---|---|
| `degradation_velocity` | 建立 baseline、趨勢與 review trigger；正式公式見後續 metric registry。 |
| `recurrence_rate` | 建立 baseline、趨勢與 review trigger；正式公式見後續 metric registry。 |
| `latent_defect_age` | 建立 baseline、趨勢與 review trigger；正式公式見後續 metric registry。 |
| `coupling_amplification` | 建立 baseline、趨勢與 review trigger；正式公式見後續 metric registry。 |
| `repair_effectiveness` | 建立 baseline、趨勢與 review trigger；正式公式見後續 metric registry。 |


## MVP scope

1. 匯入事件時間線
2. 建立症狀/缺陷/誘因關係
3. 偵測重複模式
4. 輸出 longitudinal case report


## Out of scope for MVP

- 自動執行高風險變更
- 以單一分數取代專業審查
- 未經授權蒐集個人、員工、病患或客戶敏感資料
- 宣稱已建立普遍適用的因果關係

## Repository contract

- `project.yaml`：machine-readable project manifest
- `api/openapi.yaml`：最小 ingestion / assessment API
- `schemas/event.schema.json`：事件資料契約
- `docs/architecture.md`：邊界、資料流與 implementation slices
- `docs/threat-model.md`：安全、隱私與濫用風險
- `examples/sample-event.json`：合成資料範例

## First implementation milestone

先完成 **single-tenant, synthetic-data, read-only analysis**。在證據追溯、權限、資料保留與人工覆核尚未建立前，不進入真實組織或個人資料環境。
