# HTML基础

浏览器打开页面时最先读取的是 HTML。HTML 不负责好看、不负责交互，它只管一件事：**页面上有哪些内容，以及这些内容的大致结构**。CSS 管样式，JavaScript 管交互，HTML 负责搭出页面骨架。

HTML 文件本质是一份文本文件。浏览器读取后会按标签（tag）生成一棵页面结构树，然后显示在屏幕上。

## 一、最小页面

先看一个能直接打开的 HTML 文件长什么样。新建文件 `index.html`：

```html
<!doctype html>
<html lang="zh-CN">
  <head>
    <meta charset="utf-8">
    <title>资料整理</title>
  </head>
  <body>
    <h1>资料整理</h1>
    <p>阅读与课程记录一览。</p>
  </body>
</html>
```

双击这个文件，浏览器会显示一个白底黑字的页面——标题是"运维控制台"，下面一行文字。现在朴素到没有任何样式，但结构已经在了。

几个必须出现的标签：

| 标签 | 它是什么 | 不写会怎样 |
|---|---|---|
| `<!doctype html>` | 告诉浏览器按 HTML5 标准解析 | 浏览器可能进入怪异模式，某些 CSS 表现不一致 |
| `<html>` | 整个页面的根 | 浏览器仍然能渲染，但结构不规范 |
| `<head>` | 元信息：编码、标题、样式引用 | 标题变成文件名，中文可能乱码 |
| `<meta charset="utf-8">` | 字符编码声明 | 中文大概率乱码 |
| `<title>` | 浏览器标签页上的文字 | 标签页显示文件名或 URL |
| `<body>` | 页面上能看见的所有内容 | 页面空白 |

`head` 和 `body` 容易混。一个简单判断：**凡是在页面上能看见的，放 `body`；凡是给浏览器和搜索引擎看的说明信息，放 `head`**。

大多数标签成对出现，比如 `<p>内容</p>`。少数标签没有结束标签——`<meta>`、`<link>`、`<img>`、`<input>`——因为它们不"包裹"内容，只在自身位置生效。

## 二、文本结构

内容放进 `<body>` 后，还需要用标题、段落、列表把层次分出来：

```html
<h1>资料整理</h1>

<h2>阅读记录</h2>
<p>以下是近期阅读的书籍和笔记。</p>

<h2>课程列表</h2>
<ul>
  <li>HTML 基础</li>
  <li>CSS 布局</li>
  <li>JavaScript 入门</li>
</ul>
```

标题从 `h1` 到 `h6`，数字越大字越小。一个页面通常只有一个 `h1`，往下按层级用 `h2`、`h3`。具体字号交给 CSS 控制，HTML 里的标题标签表达的是内容层级关系——这对屏幕阅读器和搜索引擎都很重要。

几个在控制台里常用的文本标签：

| 标签 | 用来放什么 | 资料页里的例子 |
|---|---|---|
| `h1` ~ `h3` | 标题层级 | 页面标题、区块标题 |
| `<p>` | 段落 | 说明文字 |
| `<ul>` | 无序列表 | 书籍列表、课程清单 |
| `<li>` | 列表项 | 每一项 |
| `<strong>` | 需要强调的文本 | 重要说明 |
| `<code>` | 行内代码 | 文件名、状态值 |
| `<pre>` | 保留换行和空格的文本块 | 日志输出、配置片段 |

短内容用 `<code>`——比如 `状态：<code>已完成</code>`；多行原样文本用 `<pre>`——比如展示一段文本记录：

```html
<pre>
名称             状态       备注
HTML 基础        已完成     页面结构
CSS 基础         整理中     样式与布局
JavaScript 基础  待开始     交互与请求
</pre>
```

## 三、链接和资源引入

页面导航用 `<a>` 标签：

```html
<nav>
  <a href="notes.html">阅读笔记</a>
  <a href="courses.html">课程安排</a>
  <a href="messages.html">留言记录</a>
</nav>
```

`href` 的值决定跳转到哪里：

| 写法 | 什么时候用 |
|---|---|
| `targets.html` | 跳转到同目录下的另一个页面 |
| `../index.html` | 跳转到上一级目录 |
| `#tasks` | 跳到当前页面里 `id="tasks"` 的元素位置（锚点） |
| `https://api.example.com/health` | 跳转到外部地址 |

图片用 `<img>`。注意它没有结束标签，`alt` 写图片无法加载时的替代文本：

```html
<img src="img/cover.png" alt="封面图">
```

CSS 和 JavaScript 通过 `<link>` 和 `<script>` 引入页面：

```html
<head>
  <meta charset="utf-8">
  <title>资料整理</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <!-- 页面内容 -->
  <script src="app.js"></script>
</body>
```

`<link>` 放在 `<head>` 里，页面渲染前就要知道样式。`<script>` 放在 `<body>` 末尾，等页面结构加载完再执行脚本——如果脚本放 `<head>` 里，执行时页面的 DOM 元素还没出来，`document.querySelector` 会返回 `null`。

## 四、表格——行列数据最常用的展示形式

阅读记录、课程安排这类数据本质上都是行列数据。HTML 表格就是为这个设计的：

```html
<table>
  <thead>
    <tr>
      <th>日期</th>
      <th>主题</th>
      <th>状态</th>
      <th>备注</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>周一</td>
      <td>HTML 基础</td>
      <td>已完成</td>
      <td>2026-01-15</td>
    </tr>
    <tr>
      <td>周二</td>
      <td>CSS 基础</td>
      <td>整理中</td>
      <td>2026-01-15</td>
    </tr>
  </tbody>
</table>
```

表格标签的职责分得很清楚：

| 标签 | 职责 |
|---|---|
| `<table>` | 整个表格的容器 |
| `<thead>` | 表头区域（列名那行） |
| `<tbody>` | 数据区域 |
| `<tr>` | 一行 |
| `<th>` | 表头单元格（默认加粗居中） |
| `<td>` | 普通数据单元格 |

`thead` 和 `tbody` 可以省略不写，浏览器会补上。但显式写出来有两个好处：后面用 CSS 分别控制表头和数据行样式时选择器更清楚；用 JavaScript 动态替换数据时只需要操作 `tbody` 的内容。

## 五、表单——新增和编辑的入口

页面不止看数据，还要能新增记录、编辑内容、筛选条件。表单就是用来收集输入的：

```html
<form action="/api/notes" method="post">
  <label for="name">标题</label>
  <input id="name" name="name" type="text" required>

  <label for="url">链接</label>
  <input id="url" name="url" type="url" placeholder="https://example.com">

  <label for="type">类型</label>
  <select id="type" name="type">
    <option value="book">图书</option>
    <option value="note">笔记</option>
    <option value="link">链接</option>
  </select>

  <button type="submit">提交</button>
</form>
```

几个关键属性——不写的时候行为可能不符合预期：

| 属性 | 含义 | 不写会怎样 |
|---|---|---|
| `action` | 表单数据提交到哪个地址 | 提交到当前页面地址，通常不是期望行为 |
| `method` | `get` 拼在 URL 后面，`post` 放在请求体里 | 默认 `get`，数据会暴露在地址栏 |
| `name` | 这个字段提交时用的键名 | 这个字段不会被包含在提交数据里 |
| `for` (label) | 对应哪个 `id` 的输入框 | 点击 label 文字不会聚焦输入框 |
| `type` (input) | 输入框类型：`text`/`password`/`number`/`url`/`email` | 默认 `text`，没有类型校验 |
| `required` | 浏览器提交前做必填检查 | 空值也能提交 |

除了 `text`，常见输入类型还有：

```html
<input type="text" name="name" placeholder="名称">
<input type="number" name="timeout" min="1" max="60" value="5">
<input type="checkbox" name="enabled" checked>
<input type="date" name="schedule_date">
<select name="status">
  <option value="ok">正常</option>
  <option value="pending">待处理</option>
</select>
<textarea name="description" rows="3"></textarea>
```

`<button>` 的 `type` 要注意。表单里的按钮如果没有明确指定 `type`，浏览器默认当作提交按钮处理——点了就会提交表单。普通操作按钮写 `type="button"`：

```html
<button type="button">预览</button>
<button type="submit">提交</button>
```

## 六、语义标签——给页面分区

HTML5 提供了一批标签专门用来表达页面区域。它们的外观和 `<div>` 没有区别，但名字本身表达了每个区域的职责：

```html
<header>
  <h2>资料整理</h2>
</header>

<nav>
  <a href="#notes">阅读笔记</a>
  <a href="#courses">课程安排</a>
</nav>

<main>
  <section id="notes">
    <h3>阅读笔记</h3>
    <!-- 笔记列表 -->
  </section>

  <section id="courses">
    <h3>课程安排</h3>
    <!-- 课程表格 -->
  </section>
</main>

<footer>
  <small>资料整理 v0.1</small>
</footer>
```

| 标签 | 适合放什么 |
|---|---|
| `<header>` | 页面顶部：标题、顶栏、用户信息 |
| `<nav>` | 导航链接组：侧栏或顶栏的链接 |
| `<main>` | 页面核心内容，一个页面只有一个 |
| `<section>` | 一个有标题的内容区块 |
| `<article>` | 可以独立分发的内容，比如一篇笔记详情 |
| `<aside>` | 辅助信息，比如侧栏里的统计面板 |
| `<footer>` | 页面底部：版本号、版权、辅助链接 |

页面通常按 `header + nav + main + footer` 分区。不写语义标签用 `<div>` 也能用，但 Elements 面板里全是 `<div>` 嵌套 `<div>`，排查结构时很难一眼看出每个区域是干什么的。

## 七、可访问性——不是可选项

页面的使用者包含键盘用户、屏幕缩放用户和屏幕阅读器用户。键盘操作、屏幕缩放、屏幕阅读器都依赖正确的 HTML 结构。几个低成本的写法：

| 做法 | 为什么 |
|---|---|
| 表单输入配 `<label>` | 点击文字就能聚焦输入框，屏幕阅读器能读出"标题"而非"输入框" |
| 图片写 `alt` | 图片加载失败时替代文字出现，而不是空白 |
| 按钮用 `<button>` 而非 `<div>` | 获得键盘焦点、Enter/Space 触发等浏览器行为无需额外代码 |
| 链接文字写清楚 | 全页都是"查看""详情"时，屏幕阅读器使用者无法判断跳转去向 |
| 标题按层级顺序 | `h1`→`h2`→`h3`，不跳级 |

按钮和链接语义不要混淆：跳转页面用 `<a>`，执行操作用 `<button>`。"打开笔记详情"是链接，"提交新增笔记"是按钮。

## 八、第一个页面——资料整理骨架

把前面讲的标签合成一个静态页面骨架。这个页面现在没有任何样式和数据交互，只负责把结构搭对。

文件：`index.html`

```html
<!doctype html>
<html lang="zh-CN">
  <head>
    <meta charset="utf-8">
    <title>资料整理</title>
    <link rel="stylesheet" href="style.css">
  </head>
  <body>
    <header>
      <h1>资料整理</h1>
      <p>阅读记录与课程安排。</p>
    </header>

    <nav aria-label="主导航">
      <a href="#notes">阅读笔记</a>
      <a href="#courses">课程安排</a>
      <a href="#messages">留言记录</a>
    </nav>

    <main>
      <section id="notes">
        <h2>阅读笔记</h2>

        <form action="/api/notes" method="post">
          <label for="note-title">标题</label>
          <input id="note-title" name="title" type="text" required>

          <label for="note-url">链接</label>
          <input id="note-url" name="url" type="url" required>

          <label for="note-type">类型</label>
          <select id="note-type" name="type">
            <option value="book">图书</option>
            <option value="note">笔记</option>
          </select>

          <button type="submit">新增</button>
        </form>

        <table>
          <thead>
            <tr>
              <th>标题</th>
              <th>类型</th>
              <th>链接</th>
              <th>状态</th>
            </tr>
          </thead>
          <tbody>
            <tr>
              <td>HTML 基础</td>
              <td>笔记</td>
              <td>https://example.com/html</td>
              <td>已完成</td>
            </tr>
            <tr>
              <td>CSS 布局</td>
              <td>笔记</td>
              <td>https://example.com/css</td>
              <td>整理中</td>
            </tr>
          </tbody>
        </table>
      </section>

      <section id="courses">
        <h2>课程安排</h2>
        <table>
          <thead>
            <tr>
              <th>日期</th>
              <th>主题</th>
              <th>进度</th>
              <th>备注</th>
            </tr>
          </thead>
          <tbody>
            <tr>
              <td>周一</td>
              <td>HTML</td>
              <td>已完成</td>
              <td>页面结构</td>
            </tr>
          </tbody>
        </table>
      </section>
    </main>

    <footer>
      <small>资料整理 v0.1</small>
    </footer>

    <script src="app.js"></script>
  </body>
</html>
```

现在打开这个页面会很朴素：白底黑字、没有间距、表格没有边框、表单字段挤在一起。HTML 文件负责把内容和结构放清楚，样式和交互还没有进入页面。

## 九、常见问题

| 现象 | 常见原因 | 检查入口 |
|---|---|---|
| 中文乱码 | 没写 `<meta charset="utf-8">` 或文件实际编码不是 UTF-8 | 编辑器右下角编码显示、浏览器页面编码 |
| 表单字段提交不上去 | 输入框缺少 `name` 属性 | 开发者工具 Network → Request Payload |
| 点击 label 文字没反应 | `label for` 和 `input id` 没对上 | Elements 面板 |
| 按钮点了页面刷新 | 表单里的 `<button>` 没写 `type="button"` 或 `type="submit"` | 按钮属性 |
| 图片不显示 | `src` 路径相对于当前页面位置算错了 | Network 面板看请求路径 |
| 页面空白 | `<body>` 是空的、JavaScript 报错阻塞了渲染 | Console、Elements |

浏览器开发者工具按 F12 打开。Elements 面板看 HTML 结构，Console 看 JS 报错，Network 看资源和请求。HTML 阶段主要用 Elements：看标签是否按预期嵌套、属性是否写对、浏览器实际解析出来的结构和源码是不是一回事。
