# 組員 E 整合驗收

## 驗收版本與範圍

2026 年 11 月 29 日台灣時間，以 `main@d3b771b`、C `f8d58b9`、D `49e4282`、B 文件 `03d4c36` 與 E `e07e546` 的整合副本，使用 Python 3.12、Flask 3.1.2、Pika 1.3.2、python-dotenv 1.2.1 與獨立 RabbitMQ 4.4.1 容器驗收。操作流程透過 Flask 測試用戶端執行。資料與佇列均位於測試環境。

`python -B -m unittest discover -s tests -v` 共 19 項通過。程式測試涵蓋表單驗證、重整不重發、發布狀態、唯讀查詢、三個服務用同一事件 ID 處理及去重。跨服務單元測試使用模擬連線及暫存狀態。

## 真實 RabbitMQ 結果

| 情境 | 本機實測事件 | 觀察結果 |
|---|---|---|
| E01 正常出單及 E02 通知延後處理 | `EVTD9794B3ACFC7` | Broker 確認發布，三個 Queue 各收到一筆。P001 庫存由 10 降至 8，付款成功。通知啟動前 Ready 為 1，處理同一事件並 ACK 後為 0。 |
| E03 付款拒絕 | `EVT0AB5583C691D` | App 查到付款遭拒，服務 ACK，付款 DLQ 為 0。 |
| E04 付款技術例外 | `EVTB57F00D3B7DD` | 付款 NACK，付款 DLQ 中的事件 ID 與原單相同。 |
| E05 錯誤事件欄位 | `EVTA098E48601A3` | 收到 quantity 為 0 的事件，庫存不變，Inventory NACK 並送到對應 DLQ。操作頁非法輸入另由 unittest 涵蓋。 |
| E06 重送及 E07 庫存不足 | `EVT50B7550046D7` | P001 庫存 10、要求 11 件。庫存維持 10，服務 ACK，DLQ 為空。補貨後重送原事件仍去重。三服務同 ID 重送已由模擬連線測試涵蓋。 |
| E07 補貨後的新事件 | `EVTC85057DD5203` | 新事件購買 11 件，庫存從 14 降至 3，服務 ACK。 |

舊版 C `80d886c` 的庫存不足會造成 NACK。上表使用 C `f8d58b9`，業務拒絕會保存結果並 ACK。

- [GitHub Actions 正常出單、通知、付款](https://github.com/1y0u1y0u/eda-rabbitmq-demo/actions/runs/46157421987) 使用 E `ca617c3`、C `80d886c` 和 D `49e4282`。
- [GitHub Actions 庫存 ACK、去重、DLQ](https://github.com/1y0u1y0u/eda-rabbitmq-demo/actions/runs/46166401618) 使用 E `e07e546`、C `f8d58b9` 和 D `49e4282`。

## 最終整合與展示

從含 C、D 的最終合併版依 [README](../README.md) 啟動，記下合併 SHA、Queue 基準與本次使用的庫存。停止 sample Consumer，依 [展示腳本](demo_script.md) 彩排。每筆驗收保留 order_id、event_id、發布結果、三服務的處理紀錄及 Queue 前後值。遇到重複事件或發布結果不明，先核對原 ID 的紀錄。

通知暫停測試支持「通知離線期間，Broker 可保留待處理事件，庫存及付款仍可處理」。系統依賴 Broker、事件契約與路由，業務結果分開保存，可能暫時不一致。
