# 15-前端 Web 实战：Vue 工程化 + ElementPlus

## 一、主题概览

本章主线：

```text
Vue 工程化 -> Node/npm -> create-vue -> 单文件组件 -> 组合式 API -> Axios 案例 -> ElementPlus 组件 -> 员工列表案例
```

核心目标：

- 理解前端工程化的意义。
- 掌握使用 `create-vue` 创建 Vue3 工程。
- 掌握 `.vue` 单文件组件结构。
- 掌握 Vue3 组合式 API 的基本写法。
- 能使用 ElementPlus 快速搭建后台管理页面。
- 能结合 Axios 异步请求渲染员工列表。

## 二、Vue 工程化

传统前端开发通常直接引入 `vue.js`、`axios.js` 等文件，存在问题：

- 不规范：每个页面从零组织资源。
- 难复用：多个页面间组件共用性差。
- 难维护：JS、CSS、静态资源缺少统一目录和标准。

前端工程化的特点：

| 特点 | 含义 |
| --- | --- |
| 模块化 | JS、CSS 等拆成可复用模块 |
| 组件化 | UI、样式、行为封装为组件 |
| 规范化 | 统一目录结构和编码规范 |
| 自动化 | 构建、测试、打包、部署自动完成 |

一句话：前端工程化就是把前端开发所需的工具、技术、流程和经验标准化。

## 三、环境准备

### 1. NodeJS 与 npm

`create-vue` 是 Vue 官方脚手架，用于快速创建工程化 Vue 项目。使用前需要安装 NodeJS。

验证安装：

```bash
node -v
npm -v
```

`npm` 是 Node Package Manager，用于安装前端依赖。

配置 npm 全局安装路径示例：

```bash
npm config set prefix "D:\develop\NodeJS"
```

配置镜像：

```bash
npm config set registry https://registry.npmmirror.com
```

## 四、创建 Vue 项目

创建 Vue3 工程：

```bash
npm create vue@3.3.4
```

常见交互选项：

| 选项 | 说明 |
| --- | --- |
| Project name | 项目名称 |
| Add TypeScript | 是否使用 TypeScript |
| Add JSX Support | 是否支持 JSX |
| Add Vue Router | 是否添加路由 |
| Add Pinia | 是否添加状态管理 |
| Add Vitest | 是否添加单元测试 |
| Add End-to-End Testing | 是否添加端到端测试 |
| Add ESLint | 是否添加代码质量检查 |

进入项目并安装依赖：

```bash
cd vue-project
npm install
```

启动项目：

```bash
npm run dev
```

默认访问地址通常是：

```text
http://localhost:5173
```

## 五、Vue 项目结构

工程化项目中最常写代码的是 `src` 目录。

常见结构：

```text
vue-project
├── index.html
├── package.json
├── vite.config.js
└── src
    ├── main.js
    ├── App.vue
    ├── assets
    └── views / components
```

`.vue` 文件称为单文件组件 SFC，通常由三部分组成：

```html
<script setup>
// 逻辑
</script>

<template>
  <!-- 页面结构 -->
</template>

<style scoped>
/* 当前组件样式 */
</style>
```

`scoped` 表示样式只作用于当前组件。

## 六、Vue API 风格

Vue 组件有两种 API 风格：

| 风格 | 说明 |
| --- | --- |
| 组合式 API | Vue3 推荐，基于函数组织逻辑 |
| 选项式 API | 通过 `data`、`methods`、`mounted` 等选项组织逻辑 |

### 1. 组合式 API

```html
<script setup>
import { ref, onMounted } from 'vue'

const count = ref(0)

function increment() {
  count.value++
}

onMounted(() => {
  console.log('Vue mounted')
})
</script>

<template>
  <input type="button" value="+" @click="increment">
  Count: {{ count }}
</template>
```

要点：

- `script setup` 让组合式 API 写法更简洁。
- `ref()` 创建响应式数据。
- 在 JS 中访问或修改 `ref` 数据要用 `.value`。
- 模板中使用 `ref` 不需要写 `.value`。
- `onMounted()` 是挂载完成后的生命周期钩子。
- 组合式 API 中没有 `this`。

### 2. 选项式 API

```html
<script>
export default {
  data() {
    return {
      count: 0
    }
  },
  methods: {
    increment() {
      this.count++
    }
  },
  mounted() {
    console.log('Vue mounted')
  }
}
</script>

<template>
  <input type="button" value="+" @click="increment">
  Count: {{ count }}
</template>
```

## 七、Vue 工程化案例：用户列表

需求：页面加载后发送异步请求，查询用户列表，并渲染表格。

安装 Axios：

```bash
npm install axios
```

`views/UserList.vue` 核心写法：

```html
<script setup>
import { ref, onMounted } from 'vue'
import axios from 'axios'

const userList = ref([])
const name = ref('')
const gender = ref('')
const job = ref('')

const search = () => {
  axios.get(`https://web-server.itheima.net/emps/list?name=${name.value}&gender=${gender.value}&job=${job.value}`)
    .then(res => {
      userList.value = res.data.data
    })
}

onMounted(() => {
  search()
})
</script>

<template>
  <div>
    姓名: <input type="text" v-model="name">

    性别:
    <select v-model="gender">
      <option value="1">男</option>
      <option value="2">女</option>
    </select>

    职位:
    <select v-model="job">
      <option value="1">班主任</option>
      <option value="2">讲师</option>
      <option value="3">其他</option>
    </select>

    <input type="button" value="查询" @click="search">
  </div>

  <table>
    <tr>
      <th>序号</th>
      <th>姓名</th>
      <th>头像</th>
      <th>性别</th>
      <th>职位</th>
    </tr>
    <tr v-for="(user, index) in userList" :key="user.id">
      <td>{{ index + 1 }}</td>
      <td>{{ user.name }}</td>
      <td><img :src="user.image" width="50"></td>
      <td>{{ user.gender == 1 ? '男' : '女' }}</td>
      <td>
        <span v-if="user.job == 1">班主任</span>
        <span v-else-if="user.job == 2">讲师</span>
        <span v-else>其他</span>
      </td>
    </tr>
  </table>
</template>
```

在 `App.vue` 中引入：

```html
<script setup>
import UserList from './views/UserList.vue'
</script>

<template>
  <UserList />
</template>
```

## 八、ElementPlus 入门

ElementPlus 是基于 Vue3 的组件库，适合快速开发后台管理页面。

安装：

```bash
npm install element-plus@2.4.4 --save
```

在 `main.js` 中引入：

```javascript
import { createApp } from 'vue'
import App from './App.vue'

import ElementPlus from 'element-plus'
import 'element-plus/dist/index.css'

const app = createApp(App)
app.use(ElementPlus)
app.mount('#app')
```

配置中文：

```javascript
import zhCn from 'element-plus/dist/locale/zh-cn.mjs'

app.use(ElementPlus, { locale: zhCn })
```

学习 ElementPlus 的基本方式：

```text
查官方组件
-> 复制 template / script / style
-> 改数据、属性、事件
-> 嵌入自己的页面
```

## 九、ElementPlus 常见组件

### 1. Button 按钮

```html
<el-row>
  <el-button>Default</el-button>
  <el-button type="primary">Primary</el-button>
  <el-button type="success">Success</el-button>
  <el-button type="info">Info</el-button>
  <el-button type="warning">Warning</el-button>
  <el-button type="danger">Danger</el-button>
</el-row>
```

### 2. Table 表格

```html
<script setup>
const tableData = [
  { date: '2016-05-03', name: 'Tom', address: 'No. 189, Grove St' },
  { date: '2016-05-02', name: 'Tom', address: 'No. 189, Grove St' }
]
</script>

<template>
  <el-table :data="tableData" border style="width: 100%">
    <el-table-column prop="date" label="Date" width="180" />
    <el-table-column prop="name" label="Name" width="180" />
    <el-table-column prop="address" label="Address" />
  </el-table>
</template>
```

常用属性：

| 属性 | 说明 |
| --- | --- |
| `data` | 表格数据 |
| `prop` | 当前列绑定的数据字段 |
| `label` | 列标题 |
| `width` | 列宽 |
| `align` | 对齐方式 |

自定义列内容使用插槽：

```html
<el-table-column label="头像" width="120" align="center">
  <template #default="scope">
    <img :src="scope.row.image" width="50">
  </template>
</el-table-column>
```

### 3. Pagination 分页

```html
<script setup>
import { ref } from 'vue'

const currentPage = ref(1)
const pageSize = ref(10)

const handleSizeChange = (val) => {
  console.log('pageSize:', val)
}

const handleCurrentChange = (val) => {
  console.log('currentPage:', val)
}
</script>

<template>
  <el-pagination
    v-model:current-page="currentPage"
    v-model:page-size="pageSize"
    :page-sizes="[10, 20, 30, 40]"
    layout="total, sizes, prev, pager, next, jumper"
    :total="400"
    @size-change="handleSizeChange"
    @current-change="handleCurrentChange"
  />
</template>
```

常用属性和事件：

| 名称 | 说明 |
| --- | --- |
| `background` | 是否显示背景色 |
| `layout` | 分页条布局 |
| `total` | 数据总条数 |
| `v-model:current-page` | 当前页 |
| `v-model:page-size` | 每页条数 |
| `size-change` | 每页条数变化触发 |
| `current-change` | 当前页变化触发 |

### 4. Dialog 对话框

Dialog 的关键是用布尔值控制显示和隐藏。

```html
<script setup>
import { ref } from 'vue'

const dialogVisible = ref(false)
</script>

<template>
  <el-button @click="dialogVisible = true">打开对话框</el-button>

  <el-dialog v-model="dialogVisible" title="提示">
    <span>这里是对话框内容</span>
  </el-dialog>
</template>
```

### 5. Form 表单

```html
<script setup>
import { ref } from 'vue'

const formInline = ref({
  user: '',
  region: '',
  date: ''
})

const onSubmit = () => {
  console.log(formInline.value)
}
</script>

<template>
  <el-form :inline="true" :model="formInline">
    <el-form-item label="姓名">
      <el-input v-model="formInline.user" placeholder="请输入姓名" clearable />
    </el-form-item>

    <el-form-item label="地区">
      <el-select v-model="formInline.region" placeholder="请选择" clearable>
        <el-option label="上海" value="shanghai" />
        <el-option label="北京" value="beijing" />
      </el-select>
    </el-form-item>

    <el-form-item label="日期">
      <el-date-picker v-model="formInline.date" type="date" placeholder="选择日期" clearable />
    </el-form-item>

    <el-form-item>
      <el-button type="primary" @click="onSubmit">查询</el-button>
    </el-form-item>
  </el-form>
</template>
```

## 十、ElementPlus 案例：员工列表

需求：使用 ElementPlus 制作员工查询页面，并用 Axios 异步加载数据。

核心状态：

```javascript
const searchEmp = ref({
  name: '',
  gender: '',
  job: ''
})

const tableData = ref([])
```

查询与清空：

```javascript
import { ref, onMounted } from 'vue'
import axios from 'axios'

const searchEmp = ref({
  name: '',
  gender: '',
  job: ''
})

const tableData = ref([])

const search = async () => {
  const url = `https://web-server.itheima.net/emps/list?name=${searchEmp.value.name}&gender=${searchEmp.value.gender}&job=${searchEmp.value.job}`
  const result = await axios.get(url)
  tableData.value = result.data.data
}

const clear = () => {
  searchEmp.value = { name: '', gender: '', job: '' }
  search()
}

onMounted(() => {
  search()
})
```

查询表单：

```html
<el-form :inline="true" :model="searchEmp">
  <el-form-item label="姓名">
    <el-input v-model="searchEmp.name" placeholder="请输入姓名" clearable />
  </el-form-item>

  <el-form-item label="性别">
    <el-select v-model="searchEmp.gender" placeholder="请选择" clearable>
      <el-option label="男" value="1" />
      <el-option label="女" value="2" />
    </el-select>
  </el-form-item>

  <el-form-item label="职位">
    <el-select v-model="searchEmp.job" placeholder="请选择" clearable>
      <el-option label="班主任" value="1" />
      <el-option label="讲师" value="2" />
      <el-option label="咨询师" value="3" />
    </el-select>
  </el-form-item>

  <el-form-item>
    <el-button type="primary" @click="search">查询</el-button>
    <el-button @click="clear">清空</el-button>
  </el-form-item>
</el-form>
```

员工表格：

```html
<el-table :data="tableData" border style="width: 100%">
  <el-table-column prop="id" label="ID" width="80" align="center" />
  <el-table-column prop="name" label="姓名" width="100" align="center" />

  <el-table-column label="头像" width="120" align="center">
    <template #default="scope">
      <img :src="scope.row.image" width="50">
    </template>
  </el-table-column>

  <el-table-column label="性别" width="120" align="center">
    <template #default="scope">
      {{ scope.row.gender == 1 ? '男' : '女' }}
    </template>
  </el-table-column>

  <el-table-column label="职位" width="180" align="center">
    <template #default="scope">
      <span v-if="scope.row.job == 1">班主任</span>
      <span v-else-if="scope.row.job == 2">讲师</span>
      <span v-else-if="scope.row.job == 3">咨询师</span>
      <span v-else>其他</span>
    </template>
  </el-table-column>

  <el-table-column prop="entrydate" label="入职日期" width="180" align="center" />
  <el-table-column prop="updatetime" label="更新时间" align="center" />
</el-table>
```

在 `App.vue` 中使用：

```html
<script setup>
import EmpList from './views/EmpList.vue'
</script>

<template>
  <EmpList />
</template>
```

## 速记

- 前端工程化重点是模块化、组件化、规范化、自动化。
- `create-vue` 是 Vue 官方脚手架。
- 启动 Vue 项目用 `npm run dev`。
- `.vue` 单文件组件由 `script`、`template`、`style` 组成。
- 组合式 API 中，JS 里读写 `ref` 要用 `.value`，模板中不用。
- `onMounted` 适合页面加载后发请求。
- ElementPlus 使用前要在 `main.js` 中 `app.use(ElementPlus)`。
- 表格数据绑定用 `:data`，列字段用 `prop`。
- 表格复杂列内容用 `template #default="scope"`。
- Dialog 显示隐藏由 `v-model` 绑定的布尔值控制。
- 查询表单常用 `el-form` + `el-input` + `el-select` + `el-button`。
