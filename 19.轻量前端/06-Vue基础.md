# Vue基础

原生 JavaScript 可以直接操作 DOM。页面状态多起来后，手动查元素、清空列表、创建元素、绑定事件会越来越散。Vue 把页面拆成组件，用数据驱动页面更新：数据变了，页面自动跟着变。

核心用法集中在 Vite 目录、组件、数据绑定、条件渲染、列表渲染、事件、表单绑定和生命周期。示例仍然使用中性数据。

## 一、Vite目录

Vite 是常见的前端开发工具。它提供开发服务器、模块加载和构建命令。创建示例工程：

```bash
npm create vite@latest vue-basic -- --template vue
cd vue-basic
npm install
npm run dev
```

目录大致是：

```text
vue-basic/
├── index.html
├── package.json
├── src/
│   ├── App.vue
│   └── main.js
└── vite.config.js
```

几个文件：

| 文件 | 作用 |
|---|---|
| `index.html` | 浏览器入口页面 |
| `src/main.js` | 创建 Vue 应用并挂载 |
| `src/App.vue` | 根组件 |
| `package.json` | 依赖和脚本命令 |
| `vite.config.js` | Vite 配置 |

`npm run dev` 启动开发服务，`npm run build` 生成静态构建产物。

## 二、入口挂载

`index.html` 里会有一个挂载点：

```html
<div id="app"></div>
<script type="module" src="/src/main.js"></script>
```

`src/main.js`：

```js
import { createApp } from "vue";
import App from "./App.vue";

createApp(App).mount("#app");
```

`mount("#app")` 表示把 Vue 应用挂到 `id="app"` 的元素上。挂载后，`App.vue` 里的内容会显示在这个位置。

## 三、单文件组件

`.vue` 文件通常分三块：`script`、`template`、`style`。

文件：`src/App.vue`

```vue
<script setup>
const title = "资料整理";
</script>

<template>
  <main>
    <h1>{{ title }}</h1>
    <p>这里是 Vue 组件内容。</p>
  </main>
</template>

<style scoped>
main {
  padding: 24px;
}
</style>
```

| 区块 | 作用 |
|---|---|
| `<script setup>` | 组件逻辑和数据 |
| `<template>` | 页面结构 |
| `<style scoped>` | 当前组件样式 |

`scoped` 表示样式只作用于当前组件，减少不同组件之间样式互相影响。

## 四、数据绑定

Vue 模板里用双大括号显示数据：

```vue
<script setup>
const title = "阅读记录";
const count = 3;
</script>

<template>
  <h1>{{ title }}</h1>
  <p>数量：{{ count }}</p>
</template>
```

属性绑定用 `:属性名`：

```vue
<script setup>
const link = "about.html";
const image = "cover.png";
</script>

<template>
  <a :href="link">关于页面</a>
  <img :src="image" alt="封面">
</template>
```

`:href="link"` 表示 href 的值来自 JavaScript 变量 `link`，不是固定字符串。

动态 class：

```vue
<script setup>
const active = true;
</script>

<template>
  <p :class="{ active: active }">一段文字</p>
</template>
```

当 `active` 为 true 时，元素会带上 `active` class。

## 五、响应式数据

普通 `const count = 0` 不是响应式数据。页面要跟着值变化，需要 `ref` 或 `reactive`。

```vue
<script setup>
import { ref } from "vue";

const count = ref(0);

function increase() {
  count.value++;
}
</script>

<template>
  <p>数量：{{ count }}</p>
  <button type="button" @click="increase">增加</button>
</template>
```

在 `<script setup>` 里访问 ref 的值要写 `.value`，模板里可以直接写 `{{ count }}`。

对象可以用 `reactive`：

```vue
<script setup>
import { reactive } from "vue";

const form = reactive({
  title: "",
  status: "待开始",
});
</script>
```

表单这类多个字段放在一个对象里时，`reactive` 比多个 `ref` 更整齐。

## 六、条件渲染

条件渲染用 `v-if`、`v-else-if`、`v-else`。

```vue
<script setup>
import { ref } from "vue";

const loading = ref(false);
const error = ref("");
</script>

<template>
  <p v-if="loading">加载中...</p>
  <p v-else-if="error">{{ error }}</p>
  <p v-else>内容已加载。</p>
</template>
```

`v-if` 为 false 时，元素不会出现在 DOM 里。只是控制显示隐藏时，也可以用 `v-show`：

```vue
<p v-show="visible">这段文字可以隐藏。</p>
```

`v-show` 会保留 DOM，只切换 CSS 的显示状态。

## 七、列表渲染

数组渲染用 `v-for`。

```vue
<script setup>
const courses = [
  { id: 1, title: "HTML", status: "已完成" },
  { id: 2, title: "CSS", status: "整理中" },
];
</script>

<template>
  <ul>
    <li v-for="course in courses" :key="course.id">
      {{ course.title }} - {{ course.status }}
    </li>
  </ul>
</template>
```

`:key` 用来帮助 Vue 识别每一项。列表会新增、删除、排序时，稳定 key 很重要。对象里有 id 时优先用 id。

表格渲染：

```vue
<template>
  <table>
    <tbody>
      <tr v-for="course in courses" :key="course.id">
        <td>{{ course.title }}</td>
        <td>{{ course.status }}</td>
      </tr>
    </tbody>
  </table>
</template>
```

## 八、事件和表单

事件绑定用 `@事件名`：

```vue
<button type="button" @click="addCourse">添加</button>
```

表单双向绑定用 `v-model`：

```vue
<script setup>
import { reactive } from "vue";

const form = reactive({
  title: "",
  status: "待开始",
});
</script>

<template>
  <input v-model="form.title" type="text">
  <select v-model="form.status">
    <option value="待开始">待开始</option>
    <option value="整理中">整理中</option>
    <option value="已完成">已完成</option>
  </select>
</template>
```

提交表单：

```vue
<script setup>
import { reactive, ref } from "vue";

const courses = ref([]);
const form = reactive({
  title: "",
  status: "待开始",
});

function addCourse() {
  courses.value.push({
    id: Date.now(),
    title: form.title,
    status: form.status,
  });

  form.title = "";
  form.status = "待开始";
}
</script>

<template>
  <form @submit.prevent="addCourse">
    <input v-model="form.title" type="text" required>
    <button type="submit">添加</button>
  </form>
</template>
```

`@submit.prevent` 会阻止表单默认提交刷新页面。

## 九、生命周期

组件创建、挂载、更新、卸载都有对应时机。基础阶段最常用的是 `onMounted`，它在组件挂载到页面后执行。

```vue
<script setup>
import { onMounted, ref } from "vue";

const message = ref("加载中...");

onMounted(() => {
  message.value = "组件已挂载";
});
</script>

<template>
  <p>{{ message }}</p>
</template>
```

读取本地 JSON 可以放在 `onMounted` 里：

```vue
<script setup>
import { onMounted, ref } from "vue";

const courses = ref([]);

onMounted(async () => {
  const response = await fetch("/data/courses.json");
  courses.value = await response.json();
});
</script>
```

Vite 中 `public/data/courses.json` 可以通过 `/data/courses.json` 访问。

## 十、组件拆分

页面变长后，可以把列表项拆成组件。

文件：`src/components/CourseItem.vue`

```vue
<script setup>
defineProps({
  course: {
    type: Object,
    required: true,
  },
});
</script>

<template>
  <li>
    {{ course.title }} - {{ course.status }}
  </li>
</template>
```

在 `App.vue` 使用：

```vue
<script setup>
import CourseItem from "./components/CourseItem.vue";

const courses = [
  { id: 1, title: "HTML", status: "已完成" },
  { id: 2, title: "CSS", status: "整理中" },
];
</script>

<template>
  <ul>
    <CourseItem
      v-for="course in courses"
      :key="course.id"
      :course="course"
    />
  </ul>
</template>
```

`defineProps` 用来声明组件接收的属性。父组件通过 `:course="course"` 把数据传给子组件。

## 十一、常见问题

| 现象 | 常见原因 | 排查入口 |
|---|---|---|
| 页面不更新 | 普通变量不是响应式数据 | `ref`、`reactive` |
| ref 在脚本里取不到值 | 少写 `.value` | `<script setup>` |
| 列表渲染警告 | `v-for` 缺少 `key` | Console、模板 |
| 表单刷新页面 | 没写 `@submit.prevent` | form 事件 |
| 组件样式影响其他地方 | 没写 `scoped` 或选择器过宽 | 组件样式 |
| JSON 读取 404 | 文件没放到 `public` 或路径写错 | Network |

Vue 排查常用浏览器 Console、Network 和 Vue Devtools。基础阶段先看数据是否是响应式、模板是否绑定正确、事件是否触发。
