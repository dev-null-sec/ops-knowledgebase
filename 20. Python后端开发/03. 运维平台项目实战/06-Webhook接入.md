# Webhook接入

`ops-console` 的 Webhook 接入处理两类事件：GitLab 事件和 Alertmanager 告警。接收端负责校验请求、转换成统一事件、保存到事件表。

`webhooks.py` 和 `events.py` 目前只落库；通知、自动触发任务和复杂过滤还没有对应服务函数。

## 一、目录落点

新增文件：

```text
backend/app/
├── api/v1/endpoints/webhooks.py
├── schemas/event.py
└── services/events.py
```

`webhooks.py` 负责 HTTP 接收，`events.py` 负责解析和保存，`schemas/event.py` 放响应模型。

## 二、事件响应

新增文件：`backend/app/schemas/event.py`

```python
from datetime import datetime

from pydantic import BaseModel


class EventRead(BaseModel):
    id: int
    source: str
    event_type: str
    event_id: str
    title: str
    severity: str | None = None
    received_at: datetime
```

事件列表不直接返回完整 `payload`，避免页面加载大量原始数据。详情接口需要时再返回。

## 三、事件服务

新增文件：`backend/app/services/events.py`

```python
from datetime import datetime

from sqlalchemy.orm import Session

from app.models import EventRecord


def save_event(
    db: Session,
    *,
    source: str,
    event_type: str,
    event_id: str,
    title: str,
    payload: dict,
    severity: str | None = None,
) -> EventRecord:
    event = EventRecord(
        source=source,
        event_type=event_type,
        event_id=event_id,
        title=title,
        severity=severity,
        payload=payload,
        received_at=datetime.utcnow(),
    )
    db.add(event)
    db.commit()
    db.refresh(event)
    return event
```

`event_id` 在表里有唯一约束。这个版本先保留唯一约束入口，重复事件冲突的捕获可以接在这里；没有处理冲突时，重复事件会在数据库层报错。

## 四、GitLab接收

新增文件：`backend/app/api/v1/endpoints/webhooks.py`

```python
from fastapi import APIRouter, Depends, Header, HTTPException, Request
from sqlalchemy.orm import Session

from app.deps import get_db
from app.services.events import save_event
from app.settings import settings


router = APIRouter(prefix="/webhooks", tags=["webhooks"])


@router.post("/gitlab")
async def receive_gitlab(
    request: Request,
    db: Session = Depends(get_db),
    x_gitlab_event: str = Header(alias="X-Gitlab-Event"),
    x_gitlab_token: str = Header(alias="X-Gitlab-Token"),
):
    if x_gitlab_token != settings.gitlab_webhook_token:
        raise HTTPException(status_code=401, detail="invalid gitlab token")

    payload = await request.json()
    project = payload.get("project") or {}
    project_name = project.get("path_with_namespace") or "unknown"
    checkout_sha = payload.get("checkout_sha") or "unknown"

    event = save_event(
        db,
        source="gitlab",
        event_type=x_gitlab_event,
        event_id=f"gitlab:{project_name}:{checkout_sha}",
        title=f"{project_name} {payload.get('ref', '')}",
        payload=payload,
    )
    return {"received": True, "event_id": event.event_id}
```

`settings.gitlab_webhook_token` 来自项目配置对象。Webhook token 不写死在代码里。

## 五、Alertmanager接收

继续修改文件：`backend/app/api/v1/endpoints/webhooks.py`

```python
@router.post("/alertmanager")
async def receive_alertmanager(request: Request, db: Session = Depends(get_db)):
    payload = await request.json()
    alerts = payload.get("alerts") or []
    saved = []

    for alert in alerts:
        labels = alert.get("labels") or {}
        annotations = alert.get("annotations") or {}
        fingerprint = alert.get("fingerprint") or labels.get("alertname", "unknown")
        status = alert.get("status", payload.get("status", "unknown"))

        event = save_event(
            db,
            source="alertmanager",
            event_type=status,
            event_id=f"alertmanager:{fingerprint}:{status}",
            title=annotations.get("summary") or labels.get("alertname", "alert"),
            severity=labels.get("severity"),
            payload=alert,
        )
        saved.append(event.event_id)

    return {"received": True, "count": len(saved), "event_ids": saved}
```

Alertmanager 一次请求可能包含多个 alert，所以要循环保存。`firing` 和 `resolved` 都要保存。

## 六、事件列表

新增文件：`backend/app/api/v1/endpoints/events.py`

```python
from fastapi import APIRouter, Depends
from sqlalchemy import select
from sqlalchemy.orm import Session

from app.deps import get_current_user, get_db
from app.models import EventRecord
from app.schemas.event import EventRead


router = APIRouter(prefix="/events", tags=["events"])


@router.get("", response_model=list[EventRead])
def list_events(
    db: Session = Depends(get_db),
    current_user=Depends(get_current_user),
    source: str | None = None,
):
    statement = select(EventRecord)
    if source:
        statement = statement.where(EventRecord.source == source)

    statement = statement.order_by(EventRecord.id.desc()).limit(100)
    return db.scalars(statement).all()
```

事件列表给前端展示最近事件。原始 payload 可以单独做详情接口。

## 七、总路由

修改文件：`backend/app/api/v1/router.py`

这里只展示新增导入和路由接入，原有 `api_router`、认证路由、目标路由、任务路由和 `healthz` 保留。

```python
from app.api.v1.endpoints import auth, events, targets, tasks, webhooks


api_router.include_router(webhooks.router)
api_router.include_router(events.router)
```

验证 GitLab：

```bash
curl -X POST http://127.0.0.1:8000/api/v1/webhooks/gitlab \
  -H "X-Gitlab-Event: Push Hook" \
  -H "X-Gitlab-Token: dev-token" \
  -H "Content-Type: application/json" \
  -d '{"project":{"path_with_namespace":"demo/app"},"checkout_sha":"abc","ref":"refs/heads/main"}'
```

Webhook 接收成功后，通过 `/api/v1/events` 能看到事件记录。

## 八、常见问题

| 现象 | 常见原因 | 排查入口 |
|---|---|---|
| GitLab 返回 401 | token 不一致 | Header、settings |
| Alertmanager 只保存一条 | 没循环 `alerts` | payload |
| 重复事件报 500 | event_id 唯一约束冲突没处理 | 数据库错误 |
| 事件列表为空 | Webhook 没接入总路由 | `router.py` |
| payload 太大 | 列表接口返回了完整 payload | response_model |

Webhook 先保证可靠接收和入库。事件处理和通知可以挂到事件表之后。
