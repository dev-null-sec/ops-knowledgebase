# FastAPI基础

前端页面用 `fetch` 发请求时，另一头需要一个程序接收请求、读写数据、返回 JSON。FastAPI 就是写这一头的工具。浏览器、前端页面、脚本、CI 平台或其他服务发来 HTTP 请求，FastAPI 根据路径和方法把请求交给对应函数，再把函数返回值转换成 HTTP 响应。

一次请求里有几个固定对象：客户端发出 HTTP 请求，FastAPI 的路由根据路径和方法找到处理函数，函数返回字典、列表或模型对象，FastAPI 再把它编码成 JSON 响应。路由、函数、返回对象和状态码是后端接口最基础的几块。

```mermaid
flowchart LR
    client["客户端<br/>浏览器 / curl / 脚本"] --> request["HTTP 请求<br/>GET /healthz"]
    request --> route["路由匹配<br/>路径 + 方法"]
    route --> handler["Python 函数"]
    handler --> response["HTTP 响应<br/>JSON + 状态码"]
```

## 一、项目目录

最小目录：

```text
fastapi-basic/
├── app/
│   ├── __init__.py
│   └── main.py
├── pyproject.toml
└── uv.lock
```

初始化：

```bash
uv init fastapi-basic
cd fastapi-basic
uv add "fastapi[standard]"
mkdir -p app
touch app/__init__.py
```

`fastapi[standard]` 会安装 FastAPI 和常用运行依赖。开发阶段用 `fastapi dev`，它会启动本地开发服务并监听代码变化。发布运行时通常用 `fastapi run` 或专门的 ASGI 服务器。ASGI 是 Python Web 应用和服务器之间的接口，FastAPI 应用最终就是交给 ASGI 服务器运行。

## 二、最小服务

新增文件：`app/main.py`

```python
from fastapi import FastAPI


app = FastAPI()


@app.get("/healthz")
def healthz():
    return {"status": "ok"}
```

运行：

```bash
uv run fastapi dev app/main.py
```

访问：

```bash
curl http://127.0.0.1:8000/healthz
```

返回：

```json
{"status":"ok"}
```

`app = FastAPI()` 创建应用对象。`@app.get("/healthz")` 把 `GET /healthz` 绑定到 `healthz()` 函数。函数返回字典时，FastAPI 会把它编码成 JSON 响应。

## 三、路径操作

FastAPI 里，一个路径加一个 HTTP 方法，对应一个处理函数。官方文档里常叫 path operation。

```python
from fastapi import FastAPI


app = FastAPI()


@app.get("/articles")
def list_articles():
    return [
        {"id": 1, "title": "HTML 基础"},
        {"id": 2, "title": "FastAPI 基础"},
    ]


@app.get("/articles/{article_id}")
def get_article(article_id: int):
    return {"id": article_id, "title": "FastAPI 基础"}
```

常见方法：

| 方法 | 含义 |
|---|---|
| `GET` | 读取资源 |
| `POST` | 创建资源或提交动作 |
| `PUT` | 整体替换资源 |
| `PATCH` | 局部更新资源 |
| `DELETE` | 删除资源 |

`article_id: int` 表示路径里的值要转换成整数。请求 `/articles/abc` 时，FastAPI 会返回校验错误，而不是进入函数后再手动转换。

## 四、请求和响应

FastAPI 函数参数可以来自路径、查询字符串或请求体。最小示例先看路径和查询字符串：

```python
@app.get("/articles/{article_id}")
def get_article(article_id: int, preview: bool = False):
    return {
        "id": article_id,
        "preview": preview,
    }
```

请求：

```bash
curl "http://127.0.0.1:8000/articles/1?preview=true"
```

`article_id` 来自路径 `/articles/1`，`preview` 来自查询参数 `?preview=true`。类型标注会参与转换和校验。

指定状态码：

```python
from fastapi import status


@app.post("/articles", status_code=status.HTTP_201_CREATED)
def create_article():
    return {"id": 3, "title": "新文章"}
```

`status.HTTP_201_CREATED` 只是 `201` 的可读写法。创建资源时常用 `201`，普通读取通常是 `200`。

## 五、自动文档

服务启动后，FastAPI 会生成两类文档入口：

| 地址 | 内容 |
|---|---|
| `/docs` | Swagger UI，适合手动调试 |
| `/redoc` | ReDoc，适合阅读接口结构 |
| `/openapi.json` | OpenAPI 原始 JSON |

打开：

```text
http://127.0.0.1:8000/docs
```

自动文档来自路由、函数参数、Pydantic 模型、响应模型和状态码。接口越规范，文档越有用。反过来，如果函数参数都写成 `dict`，返回值也没有模型，文档只能显示很粗的结构。

## 六、应用信息

应用对象可以带标题、版本和说明。

修改文件：`app/main.py`

```python
from fastapi import FastAPI


app = FastAPI(
    title="FastAPI Basic",
    version="0.1.0",
    summary="基础 API 示例",
)
```

这些信息会出现在 `/docs` 和 `/openapi.json` 里。版本号不是代码自动生成的，需要发布时同步维护。

## 七、路由拆分

路由多起来后，所有代码都写在 `main.py` 会很乱。可以把文章相关接口放到单独文件。

目录：

```text
fastapi-basic/
└── app/
    ├── __init__.py
    ├── main.py
    └── routers/
        ├── __init__.py
        └── articles.py
```

新增文件：`app/routers/articles.py`

```python
from fastapi import APIRouter


router = APIRouter(prefix="/articles", tags=["articles"])


@router.get("")
def list_articles():
    return [{"id": 1, "title": "FastAPI 基础"}]


@router.get("/{article_id}")
def get_article(article_id: int):
    return {"id": article_id, "title": "FastAPI 基础"}
```

修改文件：`app/main.py`

```python
from fastapi import FastAPI

from app.routers import articles


app = FastAPI(title="FastAPI Basic", version="0.1.0")
app.include_router(articles.router)
```

`APIRouter` 像一个小路由表。`prefix="/articles"` 表示这个文件里的路径都带 `/articles` 前缀，`tags` 会影响文档里的分组。

## 八、依赖注入

FastAPI 的依赖注入用 `Depends`。它常用来复用数据库 Session、读取当前用户、解析公共参数。

简单示例：

修改文件：`app/main.py`

```python
from fastapi import Depends


def get_page_size(size: int = 20):
    if size > 100:
        return 100
    return size


@app.get("/articles")
def list_articles(size: int = Depends(get_page_size)):
    return {"size": size}
```

访问：

```bash
curl "http://127.0.0.1:8000/articles?size=200"
```

`get_page_size()` 先处理查询参数，再把结果传给 `list_articles()`。依赖函数可以写校验、默认值和复用逻辑。数据库 Session 也会用这种方式接入。

## 九、常见问题

| 现象 | 常见原因 | 排查入口 |
|---|---|---|
| 服务启动失败 | 模块路径写错、依赖没装、语法错误 | 终端日志 |
| `/docs` 没接口 | 路由文件没有 `include_router` | `app/main.py` |
| 返回 422 | 路径、查询参数或请求体校验失败 | 响应里的 `detail` |
| 返回 404 | 路径不匹配或方法写错 | URL、HTTP 方法 |
| 修改代码没生效 | 开发服务没重载或运行了另一个目录 | 启动日志、当前工作目录 |

FastAPI 排查先看终端启动日志，再看 `/docs` 和请求返回状态码。`422` 通常是校验问题，`404` 是路由没有匹配，`500` 才是函数内部异常。
