# OrderCreated 事件與模組介面契約

更新日期：2026-11-29。共同維護：B／C；C 的訂單回傳介面需 E 配合，Consumer 與紀錄格式需 D／E 配合。

**狀態：OrderCreated v1 事件格式由 B 定稿，供 C 實作、D 相容性核對及 E 驗收。**第 2～4 節為本次固定的傳遞命名、必要欄位、資料型態及驗證規則；沿用原草案的事件格式，將驗證細節明確化，不因現有程式驗證較寬鬆而放寬契約。既有庫存不足保存業務拒絕結果後 ACK 的規則維持不變。

「B 定稿」表示 B 發布本次實作基準，不代表 C／D／E 已逐項審查或全部測試通過。第 6 節 create_order 輸入／回傳介面與發布例外分類、第 8 節商品與執行狀態細節仍需相關組員確認，詳見第 10 節。事件 JSON 格式與 Python 函式回傳 dict 是兩個不同介面，不可混為一談。

## 1. 核對範圍與責任

本次文件來源：B 分支 `feature/rabbitmq-b`、PR #3、提交 [03d4c36](https://github.com/1y0u1y0u/eda-rabbitmq-demo/commit/03d4c36d4219b492a71e0880a450cb98a6fa3f53)。此處是修改前來源 SHA；更新文件後，請在 PR 留言提供新的提交 SHA。

本次程式核對版本：C [f8d58b9](https://github.com/1y0u1y0u/eda-rabbitmq-demo/commit/f8d58b9067d9bb20dc233f705c70e6384db0c43e)、E [3dace33](https://github.com/1y0u1y0u/eda-rabbitmq-demo/commit/3dace3347892cd78718cce2476b2e6d5d03545ff)、main `d3b771b`（已包含 D 的 PR #6）。這些分支不代表已全部合併至 main。

搭配 [project_spec.docx](project_spec.docx)、[team_handoff.md](team_handoff.md)、[rabbitmq_setup.md](rabbitmq_setup.md)。較早文件若仍把第 4 節列為待確認，請以本次第 2～4 節作為事件格式基準；其他介面不得藉此視為已定稿。

| 項目 | 現況與責任 |
|---|---|
| common/config.py、common/messaging.py | B 已實作；名稱、參數及目前行為見第 2、5 節，本次不修改程式 |
| scripts/publish_sample.py | B 的有效事件範例；C 的驗證器須維持相容性 |
| common/event_schema.py | C 第一版已存在；C 依第 4 節補強驗證，D／E 重跑相容性測試 |
| schemas/order_created.example.json | C 第二階段新增，依第 3 節合法範例及第 4 節規則 |
| services/order_service.py、services/inventory_service.py、data/products.json | C 第一版已存在；f8d58b9 修正庫存不足保存拒絕與去重紀錄後正常返回 |
| services/payment_service.py、services/notification_service.py | D 主責，PR #6 已合併至 main；共用驗證規則更新後仍須重跑測試 |
| app.py、整合驗收 | E 主責；E 自行負責操作頁出單、三服務重送與最終整合驗收 |
| services/analytics_service.py | 暫緩；B／E 視簡報展示需求再決定是否啟用，目前不新增 Analytics Queue |

本次只更新文件；未修改程式，也未由文件維護者重新執行整合測試。E 的驗收紀錄與本次待執行項目分開記錄，避免將舊版本結果當成第二階段驗收完成。

## 2. 傳遞命名與路由

| 設定 | 第一版值 |
|---|---|
| event_type | OrderCreated |
| event_version | 1 |
| 發布 Exchange／type | ecommerce.events／topic |
| 發布 routing key | order.created |
| producer | order_service |
| 死信 Exchange／type | ecommerce.dlx／direct |
| 訊息格式 | UTF-8 JSON object |
| 持久化 | Exchange、Queue durable；訊息 delivery_mode=2 |
| 接收方式 | manual ACK、prefetch_count=1 |

| 服務 | 主 Queue | DLQ |
|---|---|---|
| Inventory | inventory.order-created | inventory.order-created.dlq |
| Payment | payment.order-created | payment.order-created.dlq |
| Notification | notification.order-created | notification.order-created.dlq |

三個主 Queue 都以 order.created 綁定；同一事件各有一份，各服務獨立處理。同一 Queue 內的多個 Consumer 會競爭訊息，不是每個都收到一份。各主 Queue 的死信 routing key 為該主 Queue 名稱，路由到自己的 DLQ。

Analytics 暫緩，視簡報展示需求再決定是否實作。目前只使用上表三組主 Queue／DLQ，不要求 B 先新增 analytics.order-created。未來若啟用，先確認接收端與統計範圍，再由 B 擴充 Queue、Binding、DLQ；新綁定不自動補收歷史事件。

## 3. 第一版事件核心格式

以下是可解析的有效範例；固定 ID 僅供文件展示，不可每筆新訂單重複使用。

```json
{
  "event_id": "EVT-4d0e45850fd3446483ce78b887ca7d06",
  "event_type": "OrderCreated",
  "event_version": 1,
  "occurred_at": "2026-11-25T14:00:00+08:00",
  "producer": "order_service",
  "correlation_id": "ORD-3d8d2b9d9985474f80d74920c3dfc275",
  "data": {
    "order_id": "ORD-3d8d2b9d9985474f80d74920c3dfc275",
    "product_id": "P001",
    "quantity": 2,
    "unit_price": "500.00",
    "total_amount": "1000.00",
    "currency": "TWD"
  }
}
```

| 欄位 | JSON 型態 | 核心約定 |
|---|---|---|
| event_id | string | 非空白、每個新事件唯一；重送同一事件保留原值 |
| event_type | string | 固定 OrderCreated |
| event_version | integer | 嚴格限定整數 1；拒絕字串 "1"、浮點數 1.0、布林值 true |
| occurred_at | string | ISO 8601、含時區，表示事件建立時間 |
| producer | string | 正式發布者為 order_service |
| correlation_id | string | 必須等於 data.order_id，讀取 JSON 本體欄位 |
| data | object | 訂單資料容器 |
| data.order_id | string | 非空白訂單識別碼 |
| data.product_id | string | 非空白商品識別碼 |
| data.quantity | integer | 大於 0；拒絕 bool、浮點數及數字字串 |
| data.unit_price | string | 非負、固定兩位小數的十進位字串，例如 "500.00" |
| data.total_amount | string | 非負、固定兩位小數字串，以 Decimal 驗證等於單價乘數量 |
| data.currency | string | 固定 TWD |

第一版是一筆事件含一項商品及數量，未規劃購物車 items 陣列、付款完成事件或跨服務交易流程。C 若需擴充，先與 B、D、E 協調，不在自己的分支直接改掉全組依賴的格式。

現有 sample 與 C 第一版的 ID 前綴、長度不同。本版只要求識別碼非空白、無頭尾空白，以及新事件／訂單產生新的唯一識別碼；不強制 ORD-/EVT- 前綴、UUID 格式或固定字數。event_id 識別事件，order_id 識別訂單，correlation_id 在 v1 等於 order_id；不要求 event_id 等於 order_id。單筆格式驗證無法證明跨事件唯一性，唯一性由發布端產生機制與服務端去重共同維護。重送應保留原 event_id、order_id、occurred_at 及原業務資料；修正內容的事件如何重送需另行協調，不能偷偷改內容卻沿用已處理的 ID。

## 4. C 的驗證模組

### 4.1 沿用的介面規劃

```python
validate_order_created(event)
```

位置：common/event_schema.py。有效事件正常回傳 None；無效事件拋出 ValueError，訊息指出欄位路徑與原因，例如 `data.quantity must be a positive integer`。不得用回傳 False 代表驗證失敗，否則 Consumer 外層會當作正常完成並 ACK。

此函式的 C 第一版已存在；第二階段須依下列定稿規則補強。它是純資料驗證：不連 RabbitMQ、不扣庫存、不付款、不查可變動的庫存餘額，也不默默修改原事件。

正式發布前由 C 呼叫；正式 Consumer 在 handler 中呼叫相同驗證函式，再進行業務。B 的共用 consume_events 只解析 JSON object，不自動執行完整 schema 驗證。

### 4.2 v1 驗證規則（本次 B 定稿）

第 3 節表格中的所有欄位均為必填，不能缺漏或以 null 取代。JSON 解碼後 event 與 data 均須為物件。

| 細節 | 必須遵守的第一版規則 |
|---|---|
| event_version | 嚴格限定整數 1；Python 應同時檢查 `type(value) is int` 與 `value == 1`，不能只比較數值相等 |
| quantity | 嚴格正整數；Python `type(value) is int and value > 0`。不接受 true、false、2.0 或 "2" |
| 必要字串 | 必須為 string；空字串、全空白拒絕。event_id、correlation_id、order_id、product_id 不得有頭尾空白；驗證器不靜默修剪 |
| 固定字串 | event_type 為 OrderCreated、producer 為 order_service、currency 為 TWD；區分大小寫 |
| 金額型態與字面格式 | unit_price、total_amount 必須是 string，完整匹配 ASCII 數字規則 `[0-9]+\.[0-9]{2}`（使用 fullmatch）。允許 "0.00" 與 "500.00"；不接受正負號、空白、逗號、貨幣符號、科學記號、NaN、Infinity |
| 金額計算 | 先通過字串格式檢查，再用 Decimal 計算／比較；total_amount 必須等於 unit_price × quantity。不先轉 float，不在驗證器中四捨五入 |
| occurred_at | 可解析且含有效日期／時間與明確時區的 ISO 8601 字串；接受 Z 或明確的 ±HH:MM 時區及可選小數秒，例如 2026-11-29T10:00:00+08:00、2026-11-29T02:00:00Z。拒絕無時區、只有日期或無效日期；不限定只能 +08:00 |
| correlation_id | 必須與 data.order_id 完全相等；不得用 event_id 取代 |
| 額外欄位 | 頂層與 data 中的未知欄位可保留並忽略，不拒絕或刪除；必填欄位、既有語意不變，未知欄位不得啟動未約定業務 |
| 成功與失敗 | 成功返回 None；任何格式驗證失敗均拋 ValueError，訊息指出欄位與原因。不得以 False 代表失敗 |

`event_version` 的要求以 Python JSON 解碼後型態判斷。即使其他驗證工具將數值 1.0 視為整數，本專案仍須拒絕 JSON 浮點數 1.0 與 1e0；C 的測試須覆蓋此差異。

以下是事件內容的驗證案例，不是操作頁輸入規則：

| 欄位 | 合法例 | 非法例 |
|---|---|---|
| event_version | 1 | "1"、1.0、true、2、null |
| data.quantity | 2 | 0、-1、2.0、"2"、true |
| data.unit_price | "500.00"、"0.00" | 500、500.0、"500"、"500.0"、"500.001"、"5e2"、"-1.00"、"NaN" |
| data.total_amount（單價 "500.00"、數量 2） | "1000.00" | "999.99"、1000、"1000.0" |
| correlation_id（order_id 為 "ORD123"） | "ORD123" | "EVT123"、"ORD124"、" ORD123" |
| occurred_at | "2026-11-29T10:00:00+08:00" | "2026-11-29T10:00:00"、"not-a-date" |

### 4.3 格式定稿與既有程式的差異

C `f8d58b9` 的第一版驗證器尚未完整限制版本型態、金額字串與兩位小數、時間、producer、correlation_id 關係及 ID 頭尾空白。這些是 C 第二階段要補齊的驗證，不是將契約放寬以配合現有程式。

C 的 Order Service 已產生整數 event_version=1、兩位小數金額字串及 correlation_id=order_id；請維持這些輸出。schemas/order_created.example.json 由 C 新增，可採第 3 節範例並通過上述驗證。固定範例 ID 只供文件與隔離測試，每筆新訂單不得重複使用。

本次不改 B 的 common/messaging.py；完整 schema 驗證由 C 的共用驗證器負責，正式發布端與各服務 handler 應呼叫它。D／E 的既有測試資料也必須符合定稿格式，不可為了讓舊測資通過而放寬驗證。

### 4.4 與操作頁輸入的界線（仍待 C／E 確認）

事件內一律使用兩位小數字串；操作頁的單價輸入是否允許 "500" 或 "500.0"，以及 create_order 如何正規化，屬第 6 節介面議題。本次建議：允許這類十進位文字輸入正規化為 "500.00"，超過兩位小數的輸入直接拒絕，不自動四捨五入。C 現有程式會四捨五入，此差異須 C／E 明確決議；在確認前，不宣稱輸入介面或相關測試已定稿。

## 5. B 已實作的共用傳遞介面

### 5.1 初始化與連線

`declare_topology()` 建立第 2 節的 Exchange、Queue、Binding 與 DLQ；一般由 `python -m scripts.setup_rabbitmq` 呼叫。`publish_event` 不自行宣告拓樸；`consume_events` 只被動檢查指定 Queue 存在。先 setup，再發布及接收。

`get_connection()` 讀取 .env。現有設定為 heartbeat=60、blocked_connection_timeout=30、connection_attempts=3、retry_delay=2、socket_timeout=10。這不是執行中自動重連或自動業務重試。

### 5.2 publish_event(event)

```python
from common.messaging import publish_event

publish_event(event)
```

目前實作會：

1. 檢查 event 是 dict、event_id 是非空白字串、event_type 等於 OrderCreated。
2. 使用 json.dumps(..., ensure_ascii=False, allow_nan=False) 編碼 UTF-8 JSON；不可序列化資料會失敗。
3. 啟用 Publisher Confirm，以 mandatory=True 發布到指定 Exchange／routing key。
4. 設定 content_type=application/json、content_encoding=utf-8、delivery_mode=2、message_id=event_id、type=event_type。
5. 正常完成回傳 None；錯誤以例外傳出。不要寫 `if publish_event(event)` 判定成功。

AMQP correlation_id property 目前未設定；請從 JSON 本體的 correlation_id 讀取。完整欄位驗證、ID 產生、金額計算、訂單結果保存與重送控制仍由 C 實作。

正常返回表示這次 Broker 確認且未回報無法路由，不表示每個預期 Queue 均存在，也不表示 Consumer／付款已完成。連線在確認回來前中斷時，可能已送達但發布端不知道；例外不能一律解讀為「完全沒有送出」。現有 finally 中關閉連線的錯誤也可能在已送出後傳出，因此結果不明應保守處理。

### 5.3 consume_events(queue_name, handler, *, ack_delay=0, once=False)

```python
from common.config import QUEUES
from common.messaging import consume_events

# 各服務在自己的模組中提供 handle_event。
consume_events(QUEUES["inventory"], handle_event)
```

queue_name 必須是 QUEUES 中的主 Queue 值，不是 "inventory" 短名稱，也不接受 DLQ 名稱。ack_delay 為測試參數，範圍 0～120 秒；once=True 在處置一筆後結束，包含 ACK 或 NACK，不是無訊息時立即退出。

| handler 或解析結果 | 共用外層行為 | 業務端責任 |
|---|---|---|
| 成功正常返回 | ACK | 先保存業務結果及去重狀態 |
| 重複事件，正常返回 | ACK | 確認本服務已完成，不再重複副作用 |
| 庫存不足／模擬付款拒絕，保存結果後返回 | ACK | 可預期業務結果不是重試同一筆就會修好的技術錯誤 |
| 解析或 handler 拋 Exception | NACK，requeue=False | 記錄原因，由既有 DLX 路由到對應 DLQ |
| 斷線或程序結束時仍未 ACK | Broker 在連線關閉後可重新投遞 | 業務端應能處理重複投遞 |

**return False 也會 ACK。**handler 不自行 ACK／NACK，不需要拿到 Pika channel。若技術失敗被 handler 捕捉，應記錄後重新拋出，不可吞掉例外正常返回。Broker／連線失效時 ACK／NACK 本身可能未送達，不能因本機業務執行過就推論 Broker 已收到確認。

目前使用 classic Queue 的 DLX 設定，不宣稱所有故障條件下死信轉送都絕不遺失；需在既定測試環境核對 DLQ 實際內容。

## 6. C 對 E 的訂單建立介面（仍待確認）

### 6.0 現有實作與原提案的差異

截至本次核對，C 與 E 已使用 confirmed／failed／unknown；原草案使用 confirmed／not_published／unknown，且建議 message 欄位，而目前成功回傳沒有 message、錯誤時使用 error。這是函式回傳介面，並非 OrderCreated 事件欄位。下列原提案仍保留為討論依據，**尚未要求 C 或 E 直接改成原提案，也未把目前實作逕自認定為最終規格**。

建議 C／E 優先保留已整合的狀態名稱，另與 B 核對例外分類與顯示語意，再一次更新此節。特別是 failed 不得被解讀成「所有 Queue 都一定沒收到、可直接建立新 ID 重送」；Publisher NACK 也不能一概證明完全沒有投遞。無法可靠判定投遞結果時採 unknown，不自動重新下單。

### 6.1 函式名稱維持原規劃

```python
create_order(product_id, quantity, unit_price)
```

位置：services/order_service.py。C 建立訂單與事件，呼叫 validate_order_created，再呼叫 publish_event；不直接呼叫庫存、付款、通知 handler。

**以下是供 C／E 確認的具體提案，不是已實作介面：**product_id 用 str、quantity 用 int（排除 bool）、unit_price 用十進位 str 或 Decimal，避免二進位 float。單價來源與是否允許使用者輸入，依第 8 節協調。

### 6.2 回傳結構提案

輸入無效時先拋 ValueError，不發布；E 顯示欄位錯誤。通過驗證並建立識別碼後，建議回傳下列 dict，統一由 publish_status 表示「發布狀態」：

```json
{
  "order_id": "ORD-3d8d2b9d9985474f80d74920c3dfc275",
  "event_id": "EVT-4d0e45850fd3446483ce78b887ca7d06",
  "publish_status": "confirmed",
  "message": "事件發布已確認，後續處理中"
}
```

| publish_status 提案 | 使用條件 | E 顯示意義 |
|---|---|---|
| confirmed | publish_event 正常返回 | Broker 已確認；不等於庫存、付款或通知成功 |
| not_published | C／B 能證明本次沒有送出或無任何路由投遞 | 尚未發布，不表示訂單已完成 |
| unknown | 送出／確認過程中斷或其他無法證明投遞結果的例外 | 發布結果不明，需要查核，不能提示直接重新下單 |

C 應提出實際例外分類給 B 核對；不能只用 `except Exception: not_published`。若目前無法可靠辨識階段，對無法判定的例外採 unknown，而不是猜測失敗。message 不放連線密碼、完整敏感設定或原始追蹤堆疊。

是否採用上述 dict、錯誤例外方式及狀態拼字，須 C／E 確認後才成為正式契約；若已有實作，先比對，不直接覆寫。

### 6.3 發布與重送的邊界

同一事件重送必須保留原事件資料與識別碼。現有 create_order 規劃只有三個業務參數，不能透過再次呼叫它建立新 ID，再宣稱這是安全重送。

C 需與 B／E 確認如何在 runtime/ 保存待發布事件及狀態、如何找到原事件再重送；可先採人工控制的測試流程，不新增未約定的自動重試。E 在 confirmed／unknown 後不可無提示地自動重複送單。若使用者確實建立另一筆新訂單，才產生新的 order_id 與 event_id。

保存事件與 Broker 發布不是同一個交易，本版未實作 transactional outbox 或端到端 exactly-once，不宣稱上述提案已消除所有失敗窗口。

## 7. Consumer 業務、去重與紀錄

**庫存不足 ACK 規則沿用原契約，沒有改成 NACK。**C f8d58b9 已將拒絕結果與 event_id 去重狀態保存後正常返回，交由共用 Consumer ACK；保存失敗仍拋例外，不得吞掉錯誤返回成功。

C 第二階段規劃把可變庫存、拒絕／成功結果與去重狀態移至 runtime/。data/products.json 保留種子資料；runtime 只在首次缺少狀態時初始化，正常重啟保留目前庫存與去重結果。實際檔名、初始化、既有狀態搬移及重置方式仍待 C 提供，並由 E 驗收。不能只把狀態拆成多個獨立檔案而破壞一致性。

- Inventory、Payment、Notification 各自驗證並保存 event_id 的處理狀態。不能全組共用一個「已處理」旗標，否則一個服務做完會讓其他服務跳過。
- 建議使用 SQLite，將本服務狀態更新與完成標記放在同一個交易，提交成功才返回。若多個相同服務實例共用資料庫，需有唯一鍵／交易保護，不能只做查詢再寫入而沒有競爭控制。
- 重複事件只跳過已確認完成的本服務結果；不能先標記成功、再扣庫存或寫業務資料。
- 可預期庫存不足或模擬付款拒絕，保存該次結果及去重狀態後 ACK。相同事件重送不得在之後庫存補足時悄悄重新變成成功，除非另行定義新的業務操作。
- 技術例外或格式錯誤拋出，由外層送 DLQ；未完成的交易需回滾。沒有目前的自動業務重試流程。
- JSONL 可作展示紀錄，但單獨寫 JSONL 並不等於業務更新與去重的原子交易。實際檔案、schema、重啟續接與重置方式由各業務主責記錄。
- Notification 只記錄「訂單已建立」，不得收到 OrderCreated 就宣稱付款成功。庫存與付款無保證先後，且沒有跨服務回滾／補償。

D 主責 docs/event_processing_log.md；C／E 配合。建議共用紀錄至少含 service、event_id、order_id、處理時間（含時區）、業務狀態、原因／錯誤類別。精確欄位與狀態字串由 D 與 C／E 確認，不在本草案代為定案。執行狀態放 runtime/；可提交去識別的說明範例，實際資料庫與執行紀錄不提交。

## 8. 初始商品與庫存提案，待 C 確認

C 維護 data/products.json，作為可版本控制的種子資料；本文件不新增或替 C 實作這個檔案。

建議第一個可重現案例：商品 P001、單價 "500.00"、初始庫存 10、數量 2，首次成功後庫存為 8；同一事件重送後仍為 8。C 的 f8d58b9 版本中，data/products.json 已設定 P001 的 initial_stock 為 10。本節以初始庫存 10 作為測試基準；單價「500.00」仍是測試案例提案，商品價格來源及 runtime 初始化方式待 C／E 確認。具體 JSON 結構、商品名稱與其他商品由 C 決定後寫回此節。

C 需明確定義：

1. products.json 欄位與商品 ID；至少支援現有 sample 的 P001。
2. 單價來自商品資料還是允許輸入；建議由商品資料決定，若保留 unit_price 參數則核對與商品價一致，避免介面輸入任意金額。
3. 查無商品的處理位置與狀態。建議正式 create_order 發布前拒絕未知商品；若 Consumer 收到格式有效但未知的商品，與 D／E 協調業務失敗紀錄方式，不自行當成重試條件。
4. 初始庫存何時載入、服務重啟是否保留目前庫存；不能每次啟動都覆寫成初始值。
5. 測試重置如何同時處理業務狀態、去重紀錄與 Queue 中舊訊息；在停止服務、確認資料用途後才重置，不在一般啟動流程清空資料。

庫存可用性由 Inventory 判斷並記錄；事件 schema 驗證器只驗資料形狀與數值，不因當下庫存不足而改變事件是否合法。

## 9. C 實作後的整合驗收

### 9.1 已有紀錄的範圍

[E 的 integration_test.md（3dace33）](https://github.com/1y0u1y0u/eda-rabbitmq-demo/blob/3dace3347892cd78718cce2476b2e6d5d03545ff/docs/integration_test.md) 記錄：使用 C f8d58b9 等版本的整合副本，19 項 unittest 通過；實際 RabbitMQ 測試中庫存不足保持庫存、ACK、DLQ 為空，補貨後原事件重送仍去重。這是 E 提供的測試紀錄，文件維護者本次未重跑；不代表 C 第二階段補強已驗收。

### 9.2 第二階段重跑清單

E 自行負責操作頁出單、三服務重送與最終整合驗收。C 提供新的提交 SHA、模組入口、初始化／重置方式與單元測試結果；B 核對傳遞相容性與契約，D 配合其服務及測試資料。

以下為第二階段待執行清單，沒有預填「通過」：

| 測試 | 應驗證的結果 |
|---|---|
| 現有 sample 相容性 | validate_order_created 接受 build_sample_event() 產生的有效事件；金額與時間規則一致 |
| 無效事件 | 必須覆蓋第 4 節：缺欄位／null、版本 true／1.0／字串、非正整數數量、非字串／非兩位金額、錯誤 producer、無時區、correlation_id 不相等；驗證失敗拋 ValueError |
| 金額一致性 | Decimal 計算正確；total_amount 與單價乘數量不符時拒絕 |
| 正常建立訂單 | E 透過操作頁出單，同一 event_id 送到庫存、付款、通知三個服務；confirmed 只表示發布狀態 |
| 發布異常 | 模擬無法路由／連線失效等情況；確認不把所有例外標成 not_published，也不產生新的 ID 自動重送 |
| 庫存與去重 | 按確認的初始資料扣一次；原事件重送、服務重啟後仍不重複扣除；E 驗證三服務各自去重 |
| 業務失敗 | 庫存不足或模擬付款拒絕保存結果並 ACK、對應 DLQ 不增加；補貨後重送原拒絕事件仍不扣庫存 |
| 技術失敗 | handler 拋錯進對應 DLQ，未完成業務交易不留下成功標記 |
| 處理後未 ACK 中斷 | 已提交的業務在重投遞時不再執行；需實際測試，不能僅以 sample 中斷測試替代 |
| 通知暫停與恢復 | 其他服務處理同一事件，通知 Queue 保留；恢復後記錄訂單建立通知 |
| runtime 遷移 | 種子資料不因執行被改寫；首次初始化與重啟續接正確，庫存／結果／去重保持一致，重置方式可重現 |
| 操作頁輸入與回傳 | E 依 C／E 最終約定驗證單價輸入、錯誤提示及發布狀態；不得把發布成功顯示為付款成功 |

測試證據記錄提交、event_id、原始狀態、實際結果。依教師要求，說明事件契約本身仍是一種依賴；EDA 降低直接呼叫及時間耦合，不等於完全無依賴。

## 10. 決議與待確認清單

本次由 B 發布 v1 事件格式基準，供 C 開始第二階段；不把 PR 開立、提交或合併視為其他組員已審查或實作已完成。

| 編號 | 確認事項 | 需參與者 | 2026-11-29 狀態 |
|---|---|---|---|
| C1 | 第 2～4 節：必要欄位／型態、嚴格整數 1、兩位小數金額字串、correlation_id=order_id、時間／ID／固定字串驗證、額外欄位與驗證回傳 | B 定稿；C 實作，D／E 核對與驗收 | 本次 B 已定稿；C 第二階段實作與共同驗收待完成 |
| C2 | create_order 輸入型態、單價正規化／超位拒絕、回傳 dict、狀態名稱／例外分類及錯誤欄位 | C、E、B | 待確認；現有 confirmed／failed／unknown 與原提案不同，未擅自替換 |
| C3 | 商品資料結構、P001 種子庫存與單價來源、未知商品處置 | C、E | 待正式確認／補文件；不因原草案建議就宣稱已共同定稿 |
| C4 | 待發布事件保存、發布結果不明處理與原 event_id 重送 | C、B、E | 待確認；不增加未約定的自動重試 |
| C5a | 庫存不足保存業務拒絕結果及去重後 ACK | B、C；E 驗收 | 沿用原規則；C f8d58b9 已修正，E 已記錄該版驗收；第二階段後重跑 |
| C5b | runtime 路徑、持久化一致性、重啟續接、狀態搬移與重置方式 | C 實作、E 驗收；B 更新文件 | C 第二階段進行；具體檔名及操作方式待提供 |
| C6 | 各模組入口、共用紀錄欄位與完整整合案例 | C、D、E；B 配合 | E 主責操作頁出單、三服務重送與最終整合驗收；新版本結果待提供 |
| A1 | Analytics 展示與拓樸 | B、E | 暫緩，視簡報展示需求再啟用；目前維持三組 Queue |

後續若要修改已定稿的事件欄位、型態或語意，須提出具體差異與影響，由 B／C／D／E 協調後再修改契約與程式，不能因某支程式不同就反向放寬契約。不相容變動須討論版本策略，本次未升版。

更新文件後，B 在 PR #3 留言附新的提交 SHA，明確列出 C1 已定稿、C2／C3／C4／C5b／C6 仍待確認或驗收，以及 Analytics 暫緩。C／E 回覆對應提交與差異後，再補齊本節與相關文件。原分工與正式檔名不變。

## 11. 來源與維護

- [目前共用設定](../common/config.py)、[傳遞介面](../common/messaging.py)、[有效 sample](../scripts/publish_sample.py)、[sample Consumer](../scripts/consume_sample.py)。
- [RabbitMQ ACK 與 Publisher Confirm](https://www.rabbitmq.com/docs/confirms)。
- [RabbitMQ Dead Letter Exchanges](https://www.rabbitmq.com/docs/dlx)。

來源說明機制。第 2～4 節是本次事件格式的實作基準；第 1 節提交用來描述已核對的程式現況，若程式與基準不同，應列為待修正或待協調，不能自動覆蓋契約。保留實作限制與待確認狀態，不以文件描述替代可執行程式。

