# Webhook基础

Webhook 是外部系统主动向后端发送事件。普通 API 是客户端按需调用；Webhook 是 GitLab、Alertmanager、支付系统、监控系统等在事件发生时把 HTTP 请求推过来。

Webhook 接入要处理几件事：事件入口、事件模型、签名校验、重放防护、幂等处理和失败响应。外部系统通常会重试，接收端要能承受重复事件。

## 一、事件入口

新增文件：`app/routers/webhooks.py`

```python
from fastapi import APIRouter, Request


router = APIRouter(prefix="/webhooks", tags=["webhooks"])


@router.post("/generic")
async def receive_generic_webhook(request: Request):
    payload = await request.json()
    return {"received": True, "payload": payload}
```

修改文件：`app/main.py`

```python
from app.routers import webhooks


app.include_router(webhooks.router)
```

Webhook 入口通常直接读取原始请求。签名校验需要原始 body，不能只依赖已经解析过的 Pydantic 模型。

## 二、事件模型

内部处理可以统一成事件对象。

新增文件：`app/schemas/webhook.py`

```python
from pydantic import BaseModel


class WebhookEvent(BaseModel):
    source: str
    event_type: str
    event_id: str
    payload: dict
```

字段含义：

| 字段 | 含义 |
|---|---|
| `source` | 来源系统，比如 `gitlab`、`alertmanager` |
| `event_type` | 事件类型，比如 `push`、`alert` |
| `event_id` | 外部事件 ID 或内部生成 ID |
| `payload` | 原始事件内容 |

外部系统的 payload 千差万别，内部统一事件模型能让过滤、通知、入库逻辑更容易复用。

## 三、签名校验

签名校验用来确认请求确实来自约定系统，并且 body 没被篡改。常见方式是 HMAC。

新增文件：`app/webhook_security.py`

```python
import hmac
import hashlib


def build_signature(secret: str, body: bytes) -> str:
    digest = hmac.new(
        secret.encode("utf-8"),
        body,
        hashlib.sha256,
    ).hexdigest()
    return f"sha256={digest}"


def verify_signature(secret: str, body: bytes, signature: str) -> bool:
    expected = build_signature(secret, body)
    return hmac.compare_digest(expected, signature)
```

`hmac.compare_digest()` 用于安全比较，避免普通字符串比较带来的时间差异。

接口里使用：

```python
from fastapi import Header, HTTPException


WEBHOOK_SECRET = "dev-secret"


@router.post("/generic")
async def receive_generic_webhook(
    request: Request,
    x_signature: str = Header(alias="X-Signature"),
):
    body = await request.body()
    if not verify_signature(WEBHOOK_SECRET, body, x_signature):
        raise HTTPException(status_code=401, detail="invalid signature")

    payload = await request.json()
    return {"received": True, "payload": payload}
```

签名要基于原始 body 计算。body 解析、格式化、字段重排后，签名结果都会变。

## 四、重放防护

攻击者如果拿到一次合法请求，再重复发送，签名仍然可能正确。重放防护通常依赖时间戳和事件 ID。

Header 示例：

```text
X-Timestamp: 1760000000
X-Event-ID: abc-123
X-Signature: sha256=...
```

校验时间戳：

```python
import time


def verify_timestamp(timestamp: int, window_seconds: int = 300) -> bool:
    now = int(time.time())
    return abs(now - timestamp) <= window_seconds
```

事件 ID 要保存一段时间，重复 ID 直接忽略或返回成功：

```python
processed_event_ids = set()


def is_duplicate(event_id: str) -> bool:
    if event_id in processed_event_ids:
        return True

    processed_event_ids.add(event_id)
    return False
```

内存集合只适合示例。真实服务要用数据库或 Redis 保存已处理事件 ID，并设置过期时间。

## 五、幂等处理

外部系统遇到超时或 5xx 可能会重试。接收端要允许同一个事件重复到达。

```python
def handle_event(event: WebhookEvent):
    if event_already_processed(event.event_id):
        return {"status": "duplicate"}

    save_event(event)
    dispatch_event(event)
    mark_event_processed(event.event_id)
    return {"status": "accepted"}
```

重复事件未必返回错误。很多 Webhook 接收端会对重复事件返回 `200`，避免外部系统继续重试。

## 六、响应策略

Webhook 响应通常分三类：

| 状态码 | 含义 |
|---|---|
| `200` | 已接收或重复事件已忽略 |
| `400` | 请求格式错误 |
| `401` | 签名或认证失败 |
| `500` | 接收端内部错误，外部系统可能重试 |

如果事件处理很耗时，接收接口先保存事件并返回 `200`，再由后台任务处理。这样能减少外部系统等待时间。

## 七、常见问题

| 现象 | 常见原因 | 排查入口 |
|---|---|---|
| 签名一直不通过 | 用解析后的 JSON 算签名，或 secret 不一致 | 原始 body、Header |
| 重复收到事件 | 外部系统重试，接收端超时或返回 5xx | 响应时间、状态码 |
| 事件丢失 | 接口直接处理耗时逻辑，中途失败未入库 | 事件表、后台任务 |
| 无法区分事件 | 没有 event_id 或 source/type | 事件模型 |
| 外部一直重试 | 接收端返回非 2xx | Webhook 日志 |

Webhook 的第一层先保证可靠接收。接收、校验、入库、分发分开后，处理失败也不会让原始事件消失。
