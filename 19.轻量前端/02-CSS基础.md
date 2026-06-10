# CSS基础

HTML 描述页面内容，CSS 描述这些内容怎么显示。标题用多大的字、段落留多少间距、表格边框是什么颜色、按钮有没有背景色，这些都属于 CSS。

CSS 的工作方式是选中元素、给元素设置样式、处理多个样式之间的优先关系。基础内容集中在选择器、盒模型、颜色字体、间距、边框、按钮、表格和表单这些常用部分。

## 一、引入方式

CSS 可以写在标签上，也可以写在 HTML 文件内部，还可以单独放到 `.css` 文件里。

行内样式：

```html
<p style="color: #2563eb;">这是一段蓝色文字。</p>
```

行内样式只影响当前这个标签。临时验证样式时方便，但页面稍微变长就很难维护。

页面内部样式：

```html
<head>
  <meta charset="utf-8">
  <title>页面标题</title>
  <style>
    p {
      color: #2563eb;
    }
  </style>
</head>
```

内部样式写在 `<style>` 里，适合很小的单页示例。

外部样式文件：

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
    <h1>资料整理</h1>
    <p>页面样式来自 style.css。</p>
  </body>
</html>
```

文件：`style.css`

```css
h1 {
  color: #111827;
}

p {
  color: #4b5563;
}
```

外部样式文件最常用。HTML 负责结构，CSS 负责样式，文件拆开后更清楚。

## 二、选择器

选择器负责选中页面里的元素。选中之后，花括号里面写样式声明。

```css
p {
  color: #374151;
}
```

这段表示选中所有 `<p>` 标签，把文字颜色设置成深灰色。

常见选择器：

| 选择器 | 例子 | 含义 |
|---|---|---|
| 标签选择器 | `p` | 选中所有 `<p>` |
| 类选择器 | `.note` | 选中 `class="note"` 的元素 |
| ID 选择器 | `#title` | 选中 `id="title"` 的元素 |
| 后代选择器 | `.card p` | 选中 `.card` 里面的所有 `<p>` |
| 分组选择器 | `h1, h2` | 同时选中 `h1` 和 `h2` |

HTML：

```html
<h1 id="page-title">资料整理</h1>
<p class="note">这是一条普通说明。</p>
<p class="note warning">这是一条提醒。</p>
```

CSS：

```css
#page-title {
  color: #111827;
}

.note {
  color: #374151;
}

.warning {
  color: #b45309;
}
```

`class` 可以重复使用，也可以一个元素写多个 class。`id` 通常在一个页面里保持唯一。日常样式主要用 class，id 更常用于锚点、脚本定位或少量唯一元素。

## 三、层叠规则

CSS 的 C 是 Cascading，意思是层叠。同一个元素被多条规则命中时，浏览器要决定哪一条生效。

```html
<p class="note">这段文字是什么颜色。</p>
```

```css
p {
  color: #4b5563;
}

.note {
  color: #2563eb;
}
```

`p` 和 `.note` 都命中了这个元素，最终文字会是蓝色。类选择器比标签选择器更具体。

常见优先级大致是：

| 类型 | 例子 | 优先级 |
|---|---|---|
| 行内样式 | `style="color: red"` | 高 |
| ID 选择器 | `#title` | 较高 |
| 类选择器 | `.note` | 中 |
| 标签选择器 | `p` | 低 |

优先级相同的时候，后写的规则覆盖先写的规则：

```css
.note {
  color: #374151;
}

.note {
  color: #2563eb;
}
```

上面最终是蓝色。CSS 文件变长以后，重复选择器和后写覆盖很常见，排查样式时浏览器开发者工具会显示哪些规则被覆盖。

## 四、盒模型

浏览器里的元素都可以看成一个盒子。盒子从内到外分成内容、内边距、边框、外边距。

```css
.box {
  width: 240px;
  padding: 16px;
  border: 1px solid #d1d5db;
  margin: 24px;
}
```

| 属性 | 含义 |
|---|---|
| `width` | 内容区域宽度 |
| `padding` | 内容和边框之间的距离 |
| `border` | 边框 |
| `margin` | 元素和外部元素之间的距离 |

默认情况下，`width` 只表示内容区域宽度，`padding` 和 `border` 会额外撑大盒子。常见做法是把所有元素改成更直观的计算方式：

```css
* {
  box-sizing: border-box;
}
```

这样 `width` 会包含内容、内边距和边框。页面布局时更容易控制宽度。

块级元素和行内元素也和盒模型有关：

| 类型 | 例子 | 特点 |
|---|---|---|
| 块级元素 | `div`、`p`、`section` | 通常独占一行，可以设置宽高 |
| 行内元素 | `a`、`span`、`strong` | 跟随文字流排列，宽高不按块级方式生效 |
| 行内块 | `inline-block` | 仍在一行内排列，但可以设置宽高 |

```css
.tag {
  display: inline-block;
  padding: 2px 8px;
  border: 1px solid #d1d5db;
}
```

`inline-block` 常用于小标签、状态文字、短按钮这类元素。

## 五、颜色字体

颜色常见写法有颜色名、十六进制、RGB、HSL。实际写页面时，十六进制最常见。

```css
body {
  color: #111827;
  background-color: #ffffff;
}

.muted {
  color: #6b7280;
}
```

字体相关属性：

```css
body {
  font-family: Arial, "Microsoft YaHei", sans-serif;
  font-size: 16px;
  line-height: 1.6;
}

h1 {
  font-size: 28px;
  font-weight: 700;
}
```

| 属性 | 含义 |
|---|---|
| `font-family` | 字体列表 |
| `font-size` | 字号 |
| `font-weight` | 字重 |
| `line-height` | 行高 |
| `text-align` | 文本对齐 |

`font-family` 可以写多个字体。浏览器从左到右尝试，前面的字体不可用时再使用后面的字体。最后的 `sans-serif` 是通用无衬线字体兜底。

行高对阅读影响很明显。正文行高通常比字号大一些，例如 `line-height: 1.5` 或 `1.6`。

## 六、间距边框

页面看起来挤，很多时候问题出在间距没有处理好。

```css
body {
  margin: 0;
  padding: 24px;
}

h1 {
  margin: 0 0 16px;
}

p {
  margin: 0 0 12px;
}
```

`margin` 和 `padding` 可以写一个、两个、三个或四个值：

| 写法 | 含义 |
|---|---|
| `margin: 16px` | 四个方向都是 16px |
| `margin: 8px 16px` | 上下 8px，左右 16px |
| `margin: 8px 16px 24px` | 上 8px，左右 16px，下 24px |
| `margin: 4px 8px 12px 16px` | 上、右、下、左 |

边框和圆角：

```css
.card {
  border: 1px solid #e5e7eb;
  border-radius: 8px;
  padding: 16px;
}
```

`border` 通常包含宽度、线型和颜色。`border-radius` 控制圆角。基础页面里圆角不宜过大，表格、表单、按钮保持克制会更清楚。

## 七、按钮链接

HTML 里 `<button>` 表示动作，`<a>` 表示跳转。CSS 可以让它们的视觉样式更接近，但语义不要混。

```html
<a class="link" href="about.html">查看说明</a>
<button class="button" type="button">保存</button>
```

```css
.link {
  color: #2563eb;
  text-decoration: none;
}

.link:hover {
  text-decoration: underline;
}

.button {
  padding: 8px 12px;
  border: 1px solid #2563eb;
  border-radius: 6px;
  color: #ffffff;
  background-color: #2563eb;
  cursor: pointer;
}
```

`:hover` 是伪类，表示鼠标悬停状态。常见伪类还有：

| 伪类 | 含义 |
|---|---|
| `:hover` | 鼠标悬停 |
| `:focus` | 元素获得焦点 |
| `:disabled` | 表单元素不可用 |

按钮禁用状态：

```css
.button:disabled {
  cursor: not-allowed;
  opacity: 0.5;
}
```

`cursor: pointer` 表示鼠标移上去出现手形。禁用时改成 `not-allowed`，视觉上能区分可操作和不可操作。

## 八、表格表单

表格基础样式：

```css
table {
  width: 100%;
  border-collapse: collapse;
}

th,
td {
  padding: 10px 12px;
  border-bottom: 1px solid #e5e7eb;
  text-align: left;
}

th {
  background-color: #f9fafb;
  font-weight: 600;
}
```

`border-collapse: collapse` 会把相邻边框合并。没有它时，单元格之间可能出现双边框效果。

表单基础样式：

```css
.form-field {
  margin-bottom: 12px;
}

.form-field label {
  display: block;
  margin-bottom: 6px;
  color: #374151;
}

.form-field input,
.form-field textarea,
.form-field select {
  width: 100%;
  padding: 8px 10px;
  border: 1px solid #d1d5db;
  border-radius: 6px;
}
```

`label` 改成 `display: block` 后会独占一行，输入框自然排到下一行。表单字段多时，这种结构比标签和输入框挤在一行更容易阅读。

获得焦点时可以加边框变化：

```css
.form-field input:focus,
.form-field textarea:focus,
.form-field select:focus {
  outline: none;
  border-color: #2563eb;
}
```

浏览器默认 `outline` 对键盘操作很有用。去掉默认 outline 时，需要补一个明显的焦点样式。

## 九、静态页面

CSS 基础可以用一个中性静态页面串起来。HTML 仍然只写结构，样式放在 `style.css`。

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
    <main class="page">
      <header class="page-header">
        <h1>资料整理</h1>
        <p class="muted">一页简单的静态资料。</p>
      </header>

      <section class="card">
        <h2>阅读安排</h2>
        <table>
          <thead>
            <tr>
              <th>日期</th>
              <th>主题</th>
              <th>状态</th>
            </tr>
          </thead>
          <tbody>
            <tr>
              <td>周一</td>
              <td>HTML</td>
              <td><span class="tag">已完成</span></td>
            </tr>
            <tr>
              <td>周二</td>
              <td>CSS</td>
              <td><span class="tag">整理中</span></td>
            </tr>
          </tbody>
        </table>
      </section>

      <section class="card">
        <h2>留言</h2>
        <form action="submit.html" method="get">
          <div class="form-field">
            <label for="name">姓名</label>
            <input id="name" name="name" type="text" required>
          </div>

          <div class="form-field">
            <label for="content">内容</label>
            <textarea id="content" name="content"></textarea>
          </div>

          <button class="button" type="submit">提交</button>
        </form>
      </section>
    </main>
  </body>
</html>
```

文件：`style.css`

```css
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  padding: 24px;
  color: #111827;
  background-color: #f3f4f6;
  font-family: Arial, "Microsoft YaHei", sans-serif;
  line-height: 1.6;
}

.page {
  max-width: 760px;
  margin: 0 auto;
}

.page-header {
  margin-bottom: 20px;
}

.page-header h1 {
  margin: 0 0 8px;
  font-size: 28px;
}

.muted {
  margin: 0;
  color: #6b7280;
}

.card {
  margin-bottom: 16px;
  padding: 16px;
  border: 1px solid #e5e7eb;
  border-radius: 8px;
  background-color: #ffffff;
}

.card h2 {
  margin: 0 0 12px;
  font-size: 18px;
}

table {
  width: 100%;
  border-collapse: collapse;
}

th,
td {
  padding: 10px 12px;
  border-bottom: 1px solid #e5e7eb;
  text-align: left;
}

th {
  background-color: #f9fafb;
  font-weight: 600;
}

.tag {
  display: inline-block;
  padding: 2px 8px;
  border: 1px solid #bfdbfe;
  border-radius: 999px;
  color: #1d4ed8;
  background-color: #eff6ff;
}

.form-field {
  margin-bottom: 12px;
}

.form-field label {
  display: block;
  margin-bottom: 6px;
  color: #374151;
}

.form-field input,
.form-field textarea {
  width: 100%;
  padding: 8px 10px;
  border: 1px solid #d1d5db;
  border-radius: 6px;
}

.form-field input:focus,
.form-field textarea:focus {
  outline: none;
  border-color: #2563eb;
}

.button {
  padding: 8px 12px;
  border: 1px solid #2563eb;
  border-radius: 6px;
  color: #ffffff;
  background-color: #2563eb;
  cursor: pointer;
}
```

这个页面仍然是静态页面。CSS 只负责让结构更容易阅读，不处理数据，也不处理交互。

## 十、常见问题

| 现象 | 常见原因 | 排查入口 |
|---|---|---|
| CSS 没生效 | `<link>` 路径写错、文件名不一致 | 浏览器 Network、页面源代码 |
| 样式被覆盖 | 后写规则覆盖、选择器优先级更高 | 开发者工具 Styles |
| 盒子宽度超出 | `width`、`padding`、`border` 叠加 | `box-sizing`、元素尺寸 |
| 页面太挤 | `margin`、`padding` 太少 | 元素间距 |
| 表格双边框 | 没写 `border-collapse: collapse` | 表格样式 |
| 焦点样式消失 | 去掉 `outline` 后没补焦点样式 | `:focus` |

浏览器开发者工具里，Elements 面板可以选中元素，Styles 区域能看到命中的 CSS 规则、被覆盖的规则和最终生效的属性。CSS 排查主要从这里开始。
