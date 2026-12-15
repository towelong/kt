# 订阅开通接口对接说明

本文档描述订阅任务的提交、查询和结果回调。接口是异步的：`POST` 只负责受理，
实际开通结果通过 `callback_url` 回调和 `GET` 查询获取。

## 基本信息

| 项目 | 说明 |
| --- | --- |
| Base URL | `https://{host}`，默认 API 前缀为 `/api` |
| 请求格式 | `application/json` |
| 鉴权 | 请求头 `X-API-Key: <API_KEY>` |
| 时间格式 | ISO 8601 UTC，例如 `2026-12-13T12:00:00+00:00` |

API Key 和回调签名密钥由我方线下提供。API Key 缺失或无效返回 `401`，已禁用或过期返回 `403`。

## 创建订阅任务

```http
POST /api/subscriptions
Content-Type: application/json
X-API-Key: <API_KEY>
```

### 请求参数

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `plan` | string | 是 | 套餐标识：`plus`、`pro100`、`pro200`、`pro500` |
| `session` | object | 是 | 完整 Session 对象，不能为空。服务端加密落库，原样提交给上游订阅服务；不会出现在接口响应、回调和日志中 |
| `callback_url` | string | 否 | 结果回调地址，必须是 `http` 或 `https` URL，建议不超过 500 字符；不传则只能通过 `GET` 查询结果 |

`session` 的字段以实际业务 Session 为准。下面只是示例，不是固定 schema：

```json
{
  "plan": "plus",
  "session": {
    "accessToken": "xxxxx",
    "sessionToken": "xxxxx",
    "user": {
      "id": "u_123",
      "email": "user@example.com"
    },
    "account": {
      "id": "a_123"
    }
  },
  "callback_url": "https://partner.example.com/callback/subscription"
}
```

调用示例：

```bash
curl -X POST 'https://{host}/api/subscriptions' \
  -H 'X-API-Key: <API_KEY>' \
  -H 'Content-Type: application/json' \
  -d '{
    "plan": "plus",
    "session": {"accessToken": "xxxxx"},
    "callback_url": "https://partner.example.com/callback/subscription"
  }'
```

### 成功响应

`202 Accepted` 只表示任务已经受理，不代表订阅已经开通。

```json
{
  "task_id": 123,
  "request_id": "order-20261213120000-1a2b3c4d",
  "status": "pending",
  "message": "已受理，结果通过回调返回"
}
```

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `task_id` | integer | 任务 ID，后续查询使用 |
| `request_id` | string | 本次订阅请求号，同时作为上游订单请求号；对账和排查时使用 |
| `status` | string | 受理时的状态，固定为 `pending` |
| `message` | string | 提示信息 |

### 常见错误

| HTTP 状态 | 场景 | 响应示例 |
| --- | --- | --- |
| `401` | 缺少或无效的 API Key | `{"detail":"缺少或无效的 API Key"}` |
| `403` | API Key 已禁用或过期 | `{"detail":"API Key 已过期"}` |
| `422` | 套餐不支持 | `{"detail":"不支持的套餐：xxx"}` |
| `422` | `callback_url` 不是合法的 http/https 地址 | `{"detail":"callback_url 不合法"}` |
| `422` | `session` 为空对象 | `{"detail":"session 必须是非空对象"}` |
| `503` | 服务端未配置加密 key，暂时无法受理 | `{"detail":"未配置 TASK_PAYLOAD_KEY，无法安全保存 session"}` |

`POST /api/subscriptions` 没有幂等键，每次调用都会创建一条新任务。请求超时后不要直接自动重试，
应先确认上一次是否已经创建成功，避免重复下单。

## 查询订阅任务

```http
GET /api/subscriptions/{task_id}
X-API-Key: <API_KEY>
```

```bash
curl 'https://{host}/api/subscriptions/123' \
  -H 'X-API-Key: <API_KEY>'
```

只能查询当前 API Key 提交的任务；任务不存在或不属于当前 Key 时统一返回 `404`。

### 成功响应

```json
{
  "task_id": 123,
  "request_id": "order-20261213120000-1a2b3c4d",
  "plan": "plus",
  "status": "succeeded",
  "display_amount": "USD $20.00",
  "payment_status": "completed",
  "settlement": "PAID",
  "byoc_task_id": "BTASK0001",
  "last_error": null,
  "created_at": "2026-12-13T12:00:00+00:00",
  "updated_at": "2026-12-13T12:00:35+00:00"
}
```

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `plan` | string/null | 套餐标识 |
| `status` | string | 当前任务状态，见下方状态表 |
| `display_amount` | string/null | 展示金额，例如 `USD $20.00`，用于展示和对账 |
| `payment_status` | string/null | 上游支付状态：`queued`、`processing`、`requires_action`、`manual_review`、`completed`、`failed`、`cancelled` |
| `settlement` | string/null | 上游结算状态：`NONE`、`NO_CHARGE`、`UNKNOWN`、`PAID` |
| `byoc_task_id` | string/null | 上游订单 ID，未建单时为 `null` |
| `last_error` | string/null | 最近一次失败、未知原因或回调投递错误；没有错误时为 `null` |
| `created_at` | string | 创建时间 |
| `updated_at` | string | 最后更新时间 |

建议每 30～60 秒查询一次，直到 `status` 变成 `succeeded` 或 `failed`。

## 结果回调

提交时传入 `callback_url` 后，任务状态变化会向该地址发起 `POST` 请求。

回调不是全程状态流：

- 进入成功/失败时会触发；
- 进入 `waiting_action`（需要用户完成 3DS 等操作）时会触发；
- 结果未知、转人工核对时会触发；
- `pending`、`processing`、`waiting_card`、`waiting_quote` 不保证单独回调。

> **当前版本每个任务最多成功投递一次回调。** 如果任务在 `waiting_action` 或 `unknown`
> 阶段已经成功回调，后续进入 `succeeded` / `failed` 时不会再发第二次回调。
> 因此回调用于触发处理，最终结果请继续用 `GET /api/subscriptions/{task_id}` 确认。

### 回调请求

```http
POST <callback_url>
Content-Type: application/json
Kt-Secret: <签名>
```

回调 body 中所有字段值都是字符串；没有值的字段会直接省略，不会返回 `null`。

| 字段 | 说明 |
| --- | --- |
| `task_id` | 任务 ID，字符串形式 |
| `request_id` | 本次订阅请求号 |
| `status` | 投递时的任务状态，可能是非终态 |
| `byoc_task_id` | 上游订单 ID，未建单时省略 |
| `payment_status` | 上游支付状态，未建单时省略 |
| `settlement` | 上游结算状态，未建单时省略 |
| `display_amount` | 展示金额，未报价时省略 |
| `error` | 最近一次错误信息，成功或没有错误时省略；回调重试时可能变化 |

成功示例：

```json
{
  "task_id": "123",
  "request_id": "order-20261213120000-1a2b3c4d",
  "status": "succeeded",
  "byoc_task_id": "BTASK0001",
  "payment_status": "completed",
  "settlement": "PAID",
  "display_amount": "USD $20.00"
}
```

失败示例：

```json
{
  "task_id": "124",
  "request_id": "order-20261213120500-5e6f7a8b",
  "status": "failed",
  "payment_status": "failed",
  "settlement": "NONE",
  "display_amount": "USD $20.00",
  "error": "BYOC 订单失败"
}
```

### 签名校验

配置了回调签名密钥时，请求会带 `Kt-Secret` 头。签名算法：

1. 取出回调 JSON 的所有字段；
2. 按字段名升序排序；
3. 拼成 `key1=value1&key2=value2...`；
4. 末尾直接拼接共享密钥（中间没有 `&`）；
5. 对结果做 UTF-8 编码，计算 MD5，得到小写十六进制字符串。

Python 校验示例：

```python
import hashlib
import hmac
import json


def verify_callback(raw_body: bytes, signature: str, secret: str) -> bool:
    body = json.loads(raw_body)
    message = "&".join(f"{key}={body[key]}" for key in sorted(body)) + secret
    expected = hashlib.md5(message.encode("utf-8")).hexdigest()
    return hmac.compare_digest(expected, signature)
```

请按上面的规则解析字段值后拼串，不要直接把 `json.dumps(...)` 的结果拿来拼签名。
回调中不包含 Session、完整卡号、有效期、CVV 或 3DS 验证码。

签名测试向量（`example-secret` 仅用于验证算法，不是实际密钥）：

```text
body: {"status": "succeeded", "task_id": "7", "request_id": "order-1"}
签名串: request_id=order-1&status=succeeded&task_id=7example-secret
Kt-Secret: 4c0d181de980c4ca54fec22deabbc6bf
```

### 回调响应与重试

- 回调方返回任意 `2xx` 即视为成功，响应 body 不参与业务判断；
- 单次回调超时时间为 10 秒，建议先落库再返回 `2xx`，不要在回调里做耗时操作；
- 非 `2xx`、网络异常或超时会重试；
- 默认最多尝试 5 次，失败后依次约 60 秒、5 分钟、15 分钟、1 小时重试；
- 同一任务可能收到多次回调，请按 `task_id` 做幂等处理。

## 任务状态

| 状态 | 是否终态 | 说明 |
| --- | --- | --- |
| `pending` | 否 | 已受理，等待执行或重试 |
| `waiting_card` | 否 | 等待可用卡库存 |
| `waiting_quote` | 否 | 报价失败或过期，等待重新报价 |
| `processing` | 否 | 已取报价/已建单，正在提交或轮询上游订单 |
| `waiting_action` | 否 | 上游要求用户完成 3DS 等操作 |
| `unknown` | 否 | 下单结果暂不确定，系统会按原请求号继续核对 |
| `succeeded` | 是 | 订阅开通成功 |
| `failed` | 是 | 订阅开通失败，原因见 `last_error` / 回调 `error` |

## 最小对接流程

1. 调用 `POST /api/subscriptions`，保存返回的 `task_id` 和 `request_id`；
2. 如果传了 `callback_url`，在回调中校验 `Kt-Secret`，按 `task_id` 幂等落库；
3. 无论是否收到回调，都继续 `GET /api/subscriptions/{task_id}` 查询；
4. 直到 `status` 为 `succeeded` 或 `failed` 后结束流程；
5. `failed` 时记录 `last_error`（或回调中的 `error`）用于排查和对账。
