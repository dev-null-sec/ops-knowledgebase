# JavaScript基础

JavaScript 负责页面里的逻辑。HTML 提供结构，CSS 提供样式，JavaScript 处理数据、判断条件、循环列表、响应点击、读写页面内容。

先看语言本身：变量、类型、条件、循环、函数、数组、对象、JSON 和异常。

## 一、运行位置

JavaScript 可以写在 HTML 的 `<script>` 标签里，也可以放到单独的 `.js` 文件中。

文件：`index.html`

```html
<!doctype html>
<html lang="zh-CN">
  <head>
    <meta charset="utf-8">
    <title>JavaScript 示例</title>
  </head>
  <body>
    <h1>JavaScript 示例</h1>

    <script src="app.js"></script>
  </body>
</html>
```

文件：`app.js`

```js
console.log("hello");
```

浏览器开发者工具的 Console 面板能看到 `console.log` 输出。基础语法示例可以直接在 Console 里试，也可以写到 `app.js` 里刷新页面。

## 二、变量

JavaScript 常用 `const` 和 `let` 声明变量。

```js
const title = "阅读记录";
let count = 3;

count = count + 1;
```

`const` 表示变量绑定不再重新赋值，`let` 表示后面还会重新赋值。能用 `const` 的地方优先用 `const`，需要变化再用 `let`。

```js
const name = "HTML";
const days = 2;
const done = true;
```

变量名常用小驼峰，例如 `courseName`、`totalCount`。名字要表达内容，不靠注释猜含义。

## 三、类型

常见基础类型：

| 类型 | 示例 |
|---|---|
| string | `"hello"` |
| number | `42`、`3.14` |
| boolean | `true`、`false` |
| null | `null` |
| undefined | `undefined` |
| object | `{ name: "HTML" }` |
| array | `["HTML", "CSS"]` |

```js
const name = "CSS";
const progress = 60;
const finished = false;
const note = null;
const tags = ["html", "css"];
const item = {
  title: "CSS 基础",
  status: "整理中",
};
```

`null` 通常表示主动设置为空，`undefined` 常见于变量没有赋值、对象属性不存在。数据从外部传入时，这两个值都要留意。

查看类型：

```js
console.log(typeof name);
console.log(Array.isArray(tags));
```

`typeof []` 会返回 `"object"`，判断数组通常用 `Array.isArray`。

## 四、条件判断

条件判断用 `if`、`else if`、`else`。

```js
const score = 82;

if (score >= 90) {
  console.log("优秀");
} else if (score >= 60) {
  console.log("通过");
} else {
  console.log("未通过");
}
```

比较运算：

| 写法 | 含义 |
|---|---|
| `===` | 严格相等 |
| `!==` | 严格不相等 |
| `>` / `<` | 大于 / 小于 |
| `>=` / `<=` | 大于等于 / 小于等于 |

JavaScript 里建议使用 `===` 和 `!==`，少用 `==`。`==` 会做隐式类型转换，某些结果不直观。

逻辑运算：

```js
const hasName = true;
const hasEmail = false;

if (hasName && hasEmail) {
  console.log("信息完整");
}

if (hasName || hasEmail) {
  console.log("至少填了一项");
}
```

`&&` 表示并且，`||` 表示或者，`!` 表示取反。

## 五、循环

数组遍历常用 `for...of`：

```js
const names = ["HTML", "CSS", "JavaScript"];

for (const name of names) {
  console.log(name);
}
```

需要索引时用普通 `for`：

```js
for (let i = 0; i < names.length; i++) {
  console.log(i, names[i]);
}
```

数组方法也很常用：

```js
const courses = [
  { title: "HTML", done: true },
  { title: "CSS", done: false },
];

const titles = courses.map((course) => course.title);
const finished = courses.filter((course) => course.done);
const first = courses.find((course) => course.title === "CSS");
```

| 方法 | 用途 |
|---|---|
| `map` | 把每一项转换成新数组 |
| `filter` | 过滤出符合条件的项 |
| `find` | 找到第一项 |
| `forEach` | 遍历执行操作 |

`map` 和 `filter` 会返回新数组，`forEach` 主要用于执行操作，不返回有用结果。

## 六、函数

函数把一段逻辑封装起来，方便重复调用。

```js
function formatTitle(title) {
  return `《${title}》`;
}

const result = formatTitle("HTML 基础");
console.log(result);
```

箭头函数写法：

```js
const formatTitle = (title) => {
  return `《${title}》`;
};
```

简单返回可以写短一点：

```js
const formatTitle = (title) => `《${title}》`;
```

函数参数可以设置默认值：

```js
function createMessage(name = "匿名") {
  return `Hello, ${name}`;
}
```

默认值适合处理可选参数。数据来源不稳定时，默认值能减少空值判断。

## 七、对象

对象用来表示一组相关字段。

```js
const book = {
  title: "HTML 基础",
  author: "unknown",
  pages: 120,
};

console.log(book.title);
console.log(book["author"]);
```

修改字段：

```js
book.pages = 128;
book.status = "reading";
```

对象解构：

```js
const { title, pages } = book;
console.log(title, pages);
```

对象数组是页面里最常见的数据形态：

```js
const rows = [
  { date: "周一", title: "HTML", status: "已完成" },
  { date: "周二", title: "CSS", status: "整理中" },
];
```

后面渲染表格、列表、卡片时，基本都是从对象数组生成 HTML。

## 八、JSON

JSON 是一种数据格式，写法接近 JavaScript 对象，但要求更严格：属性名和字符串都用双引号。

```json
{
  "title": "HTML 基础",
  "done": true,
  "tags": ["html", "css"]
}
```

JavaScript 对象转 JSON 字符串：

```js
const item = {
  title: "HTML 基础",
  done: true,
};

const text = JSON.stringify(item);
console.log(text);
```

JSON 字符串转对象：

```js
const raw = '{"title":"HTML 基础","done":true}';
const parsed = JSON.parse(raw);

console.log(parsed.title);
```

`JSON.parse` 解析失败会抛异常。读取外部数据时，要考虑 JSON 格式不正确的情况。

## 九、异常处理

异常处理用 `try...catch`。

```js
const raw = "{bad json}";

try {
  const data = JSON.parse(raw);
  console.log(data);
} catch (error) {
  console.log("JSON 解析失败", error.message);
}
```

`try` 里放可能失败的代码，`catch` 里处理失败结果。浏览器页面里，如果异常没有处理，脚本可能中断，剩下的逻辑不再执行。

主动抛出异常：

```js
function requireTitle(title) {
  if (!title) {
    throw new Error("title is required");
  }

  return title;
}
```

表单校验、数据转换、请求处理里都可能用到异常。不过页面交互里，很多时候会把错误转成提示文字，而不是让异常直接暴露在 Console 里。

## 十、常见问题

| 现象 | 常见原因 | 排查入口 |
|---|---|---|
| `xxx is not defined` | 变量没有声明或作用域不对 | Console、变量名 |
| `Cannot read properties of undefined` | 对空值继续取属性 | 数据结构、空值判断 |
| JSON 解析失败 | 字符串不是合法 JSON | `JSON.parse` 输入 |
| 数组结果不对 | `map`、`filter`、`forEach` 用法混了 | 数组方法返回值 |
| 条件判断异常 | 使用 `==` 触发隐式转换 | 比较运算符 |

JavaScript 排查先看 Console。错误信息里通常有文件名和行号，点进去能定位到具体代码位置。
