# Week 2：工具描述與分派 觀察紀錄

模型只提出建議（`tool_calls`），執行與回填都是我的程式（`dispatch` → `http_get` → `requests.get`）。

## 兩次 API 呼叫的重點輸出

### 第一次呼叫（Request 帶 `tools`）

```
status: 200
tool_calls: [
  {
    "id": "call-ae1ba742-b07c-4c38-893b-bf747574edad",
    "type": "function",
    "function": {
      "name": "http_get",
      "arguments": "{\"url\":\"https://example.com\"}"
    }
  }
]
```

### 程式執行工具

```
模型建議: {"url":"https://example.com"}
程式執行: {"status_code": 200, "body_summary": "<!doctype html><html lang=en><head><meta charset=utf-8><link rel=icon href=data:,><meta name=viewport content=\"width=dev"}
```

### 第二次呼叫（messages 追加 assistant 與 `role: "tool"` 訊息，不帶 `tools`）

```
status: 200
reply: 抓取成功（HTTP 200），我看到一個標準的 HTML 頁面，包含 `<head>` 中的 UTF-8 編碼宣告與 viewport meta 設定，屬於 example.com 的預設示範頁面。
```

## 四列對照表

| 步驟 | 模型建議 | 程式實際執行 |
|---|---|---|
| 第一次 API 回應 | `name: http_get`，`arguments: {"url":"https://example.com"}` | 尚未執行；只收到建議 |
| 工具執行 | 無 | `status_code: 200`，`body_summary`：`<!doctype html><html lang=en><head><meta charset=utf-8>...`（前 120 字） |
| 第二次 API 請求 | 無 | `tool_call_id` = `call-ae1ba742-b07c-4c38-893b-bf747574edad`，與第一次的 `id` 相同 |
| 第二次 API 回應 | 無 | `choices[0].message.content`：「抓取成功（HTTP 200），我看到一個標準的 HTML 頁面……」 |

## 自我檢查

1. **模型建議的 URL 在哪？** 第一次回應的 `tool_calls[0].function.arguments`（是 JSON 字串，要 `json.loads`）。
2. **哪個函式真的發出請求？** 我的 `http_get`（`requests.get`），不是模型。
3. **`tool_call_id` 對不上會怎樣？** API 無法把結果對應到模型的建議，通常會回 4xx 錯誤。
4. **為什麼第二次不帶 `tools`？** 這次只需要模型根據 tool result 整理答案；不帶 `tools`，模型就不會再提出工具呼叫。