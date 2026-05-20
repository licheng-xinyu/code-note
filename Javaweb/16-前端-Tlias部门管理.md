# 16-前端 Web 实战：Tlias 案例-部门管理

## 一、主题概览

本章主线：

```text
前后端分离 -> 后台布局 -> VueRouter -> Axios 封装 -> 部门列表 -> 新增 -> 修改 -> 删除
```

核心目标：

- 理解前后端分离开发中前端与后端的职责边界。
- 掌握 Vue Router 的基础配置、嵌套路由和重定向。
- 掌握后台管理系统常见布局：头部、侧边菜单、主内容区。
- 掌握 Axios 请求工具类与模块化 API 封装。
- 能用 ElementPlus 完成部门管理 CRUD 页面。

## 二、前后端分离开发

前后端分离开发中：

| 角色 | 主要职责 |
| --- | --- |
| 前端 | 页面展示、用户交互、发送 Ajax 请求、处理响应数据 |
| 后端 | 业务处理、数据库操作、接口响应 |
| 接口文档 | 约定请求路径、请求方式、参数、响应格式 |

常见开发流程：

1. 根据原型图拆分页面结构。
2. 根据接口文档确定请求路径和参数。
3. 前端先用 Mock 或后端接口调试页面。
4. 联调时关注请求路径、跨域、响应格式、鉴权。

## 三、后台页面布局

Tlias 后台页面一般采用三段式结构：

```text
Header 顶部区域
Aside  左侧菜单
Main   右侧内容区
```

ElementPlus 常用组件：

| 组件 | 作用 |
| --- | --- |
| `el-container` | 页面整体容器 |
| `el-header` | 顶部区域 |
| `el-aside` | 侧边栏 |
| `el-main` | 主内容区域 |
| `el-menu` | 菜单 |
| `el-sub-menu` | 子菜单 |
| `el-menu-item` | 菜单项 |

菜单项的 `index` 通常配置为路由路径，例如 `/dept`、`/emp`。给 `el-menu` 添加 `router` 属性后，点击菜单项会自动按 `index` 跳转。

## 四、VueRouter

### 1. 基本概念

Vue Router 是 Vue 官方路由库，用于建立“路径”和“组件”的对应关系。

核心组成：

| 组成 | 作用 |
| --- | --- |
| `createRouter` | 创建路由器 |
| `createWebHistory` | 创建 history 路由模式 |
| `router-view` | 渲染当前路径匹配到的组件 |
| `router-link` | 声明式跳转链接 |

### 2. 基础路由配置

`src/router/index.js`：

```javascript
import { createRouter, createWebHistory } from 'vue-router'

import IndexView from '@/views/index/index.vue'
import DeptView from '@/views/dept/index.vue'
import EmpView from '@/views/emp/index.vue'
import LoginView from '@/views/login/index.vue'

const routes = [
  { path: '/index', component: IndexView },
  { path: '/dept', component: DeptView },
  { path: '/emp', component: EmpView },
  { path: '/login', component: LoginView }
]

const router = createRouter({
  history: createWebHistory(),
  routes
})

export default router
```

页面布局中放置路由出口：

```html
<el-main>
  <router-view></router-view>
</el-main>
```

### 3. 嵌套路由与登录页分离

后台首页、部门管理、员工管理等页面应该展示在 `LayoutView` 内；登录页不应该嵌套在后台布局中。

推荐配置：

```javascript
import { createRouter, createWebHistory } from 'vue-router'

import LayoutView from '@/views/layout/index.vue'
import LoginView from '@/views/login/index.vue'
import IndexView from '@/views/index/index.vue'
import DeptView from '@/views/dept/index.vue'
import EmpView from '@/views/emp/index.vue'

const router = createRouter({
  history: createWebHistory(import.meta.env.BASE_URL),
  routes: [
    {
      path: '/',
      component: LayoutView,
      redirect: '/index',
      children: [
        { path: 'index', component: IndexView },
        { path: 'dept', component: DeptView },
        { path: 'emp', component: EmpView }
      ]
    },
    { path: '/login', component: LoginView }
  ]
})

export default router
```

注意：

- 子路由 `path: 'dept'` 不写开头 `/`，访问路径仍是 `/dept`。
- 父路由 `redirect: '/index'` 可让访问 `/` 时自动进入首页。
- 登录页单独配置，避免出现在后台布局内部。

## 五、Axios 请求封装

### 1. 直接在组件中写请求的问题

如果在 `.vue` 组件中直接写完整请求地址：

```javascript
const result = await axios.get('http://localhost:8080/depts')
```

问题：

- 请求地址散落在多个组件中，后期难维护。
- 每次都要手动处理 `response.data`。
- 请求超时、错误处理、鉴权令牌等逻辑无法统一。

### 2. 封装请求工具

`src/utils/request.js`：

```javascript
import axios from 'axios'

const request = axios.create({
  baseURL: '/api',
  timeout: 600000
})

request.interceptors.response.use(
  (response) => response.data,
  (error) => Promise.reject(error)
)

export default request
```

### 3. 按模块封装 API

`src/api/dept.js`：

```javascript
import request from '@/utils/request'

export const queryAllApi = () => request.get('/depts')
export const addDeptApi = (data) => request.post('/depts', data)
export const queryInfoApi = (id) => request.get(`/depts/${id}`)
export const updateDeptApi = (data) => request.put('/depts', data)
export const deleteDeptApi = (id) => request.delete(`/depts?id=${id}`)
```

组件只关心业务调用：

```javascript
const result = await queryAllApi()
deptList.value = result.data
```

### 4. Vite 代理配置

`vite.config.js`：

```javascript
export default defineConfig({
  server: {
    proxy: {
      '/api': {
        target: 'http://localhost:8080',
        secure: false,
        changeOrigin: true,
        rewrite: (path) => path.replace(/^\/api/, '')
      }
    }
  }
})
```

请求流程：

```text
前端请求 /api/depts
Vite 代理转发到 http://localhost:8080/depts
后端响应数据
Axios 响应拦截器返回 response.data
```

## 六、部门列表

页面文件：`src/views/dept/index.vue`

核心数据：

```javascript
import { ref, onMounted } from 'vue'
import { queryAllApi } from '@/api/dept'

const deptList = ref([])

const queryAll = async () => {
  const result = await queryAllApi()
  if (result.code) {
    deptList.value = result.data
  }
}

onMounted(() => {
  queryAll()
})
```

表格核心结构：

```html
<el-table :data="deptList" border>
  <el-table-column type="index" label="序号" width="100" align="center" />
  <el-table-column prop="name" label="部门名称" align="center" />
  <el-table-column prop="updateTime" label="最后修改时间" align="center" />
  <el-table-column label="操作" align="center">
    <template #default="scope">
      <el-button size="small" @click="handleEdit(scope.row.id)">修改</el-button>
      <el-button size="small" type="danger" @click="handleDelete(scope.row.id)">删除</el-button>
    </template>
  </el-table-column>
</el-table>
```

## 七、新增部门

新增与修改可以共用同一个 `el-dialog`。

核心状态：

```javascript
const showDialog = ref(false)
const formTitle = ref('')
const deptForm = ref({ name: '' })
const deptFormRef = ref(null)

const formRules = ref({
  name: [
    { required: true, message: '请输入部门名称', trigger: 'blur' },
    { min: 2, max: 10, message: '长度在 2 到 10 个字符', trigger: 'blur' }
  ]
})
```

打开新增弹窗：

```javascript
const add = () => {
  formTitle.value = '新增部门'
  showDialog.value = true
  deptForm.value = { name: '' }
}
```

弹窗表单：

```html
<el-dialog v-model="showDialog" :title="formTitle" width="30%">
  <el-form :model="deptForm" :rules="formRules" ref="deptFormRef">
    <el-form-item label="部门名称" prop="name" label-width="80px">
      <el-input v-model="deptForm.name" />
    </el-form-item>
  </el-form>

  <template #footer>
    <el-button @click="showDialog = false">取消</el-button>
    <el-button type="primary" @click="save">确定</el-button>
  </template>
</el-dialog>
```

表单校验要点：

- `el-form` 绑定 `:rules` 和 `ref`。
- `el-form-item` 通过 `prop` 指明校验字段。
- 提交前调用 `deptFormRef.value.validate()`。

## 八、修改部门

修改分两步：

```text
点击修改 -> 根据 id 查询详情并回显 -> 点击确定 -> 保存修改
```

查询回显：

```javascript
const handleEdit = async (id) => {
  formTitle.value = '修改部门'
  showDialog.value = true
  deptForm.value = { name: '' }

  const result = await queryInfoApi(id)
  if (result.code) {
    deptForm.value = result.data
  }
}
```

保存时通过 `deptForm.value.id` 判断新增还是修改：

```javascript
const save = async () => {
  await deptFormRef.value.validate(async (valid) => {
    if (!valid) return

    const result = deptForm.value.id
      ? await updateDeptApi(deptForm.value)
      : await addDeptApi(deptForm.value)

    if (result.code) {
      ElMessage.success('操作成功')
      showDialog.value = false
      queryAll()
    } else {
      ElMessage.error(result.msg)
    }
  })
}
```

## 九、删除部门

删除前应弹出确认框，避免误删。

```javascript
import { ElMessage, ElMessageBox } from 'element-plus'
import { deleteDeptApi } from '@/api/dept'

const handleDelete = (id) => {
  ElMessageBox.confirm('此操作将永久删除该部门, 是否继续?', '提示', {
    confirmButtonText: '确定',
    cancelButtonText: '取消',
    type: 'warning'
  }).then(async () => {
    const result = await deleteDeptApi(id)
    if (result.code) {
      ElMessage.success('删除成功')
      queryAll()
    } else {
      ElMessage.error(result.msg)
    }
  })
}
```

删除流程：

```text
点击删除 -> 确认框 -> 调用 deleteDeptApi -> 成功提示 -> 重新查询列表
```

## 十、速记

- `el-menu router`：菜单项按 `index` 进行路由跳转。
- `router-view`：当前路由组件渲染出口。
- 登录页要单独配置，不嵌套在后台 `LayoutView` 中。
- 请求封装分两层：`utils/request.js` 封装 Axios，`api/*.js` 封装业务接口。
- Vite 代理常用 `/api` 转发到后端，转发时用 `rewrite` 去掉 `/api` 前缀。
- 部门新增和修改共用弹窗，靠表单对象是否有 `id` 区分。
- `el-form` 校验三要素：`rules`、`prop`、`validate()`。
- 删除类操作先用 `ElMessageBox.confirm()` 确认，成功后刷新列表。
