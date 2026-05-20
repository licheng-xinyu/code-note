# 18-前端 Web 实战：Tlias 案例-员工管理

## 一、主题概览

本章主线：

```text
修改员工 -> 删除员工 -> 批量删除 -> 登录 -> 请求携带令牌 -> 401 跳转 -> 展示用户 -> 退出 -> 上传携带令牌 -> 前端打包部署
```

核心目标：

- 掌握员工编辑时的数据回显与保存修改。
- 掌握单个删除和批量删除。
- 掌握登录成功后保存用户信息与 token。
- 掌握 Axios 请求拦截器统一携带令牌。
- 掌握响应 401 后统一跳转登录页。
- 掌握前端项目打包并部署到 Nginx。

## 二、修改员工

修改员工通常分两步：

```text
点击编辑 -> 根据 id 查询员工详情并回显 -> 修改后提交保存
```

### 1. 员工 API

`src/api/emp.js`：

```javascript
import request from '@/utils/request'

export const queryPageApi = (name, gender, begin, end, page, pageSize) =>
  request.get('/emps', {
    params: { name, gender, begin, end, page, pageSize }
  })

export const addApi = (data) => request.post('/emps', data)
export const queryInfoApi = (id) => request.get(`/emps/${id}`)
export const updateApi = (data) => request.put('/emps', data)
export const deleteApi = (ids) => request.delete(`/emps?ids=${ids}`)
```

### 2. 查询回显

点击编辑按钮：

```html
<el-button size="small" type="primary" @click="handleEdit(scope.row.id)">
  编辑
</el-button>
```

回显逻辑：

```javascript
const handleEdit = async (id) => {
  dialogVisible.value = true
  dialogTitle.value = '修改员工'

  const result = await queryInfoApi(id)
  if (result.code) {
    employee.value = result.data
  }
}
```

注意：

- 编辑前打开弹窗，并设置标题为“修改员工”。
- 后端返回的员工对象要包含 `id`，保存时依靠 `id` 判断新增或修改。
- 如果工作经历中后端返回的是 `begin`、`end`，页面日期范围需要整理成 `exprDate` 数组后再回显。

### 3. 保存修改

新增和修改共用 `save()`：

```javascript
const save = async () => {
  employeeFormRef.value.validate(async (valid) => {
    if (!valid) {
      ElMessage.error('表单校验不通过')
      return
    }

    const result = employee.value.id
      ? await updateApi(employee.value)
      : await addApi(employee.value)

    if (result.code) {
      ElMessage.success('保存成功')
      dialogVisible.value = false
      search()
    } else {
      ElMessage.error(result.msg)
    }
  })
}
```

判断规则：

```text
employee.id 存在 -> 修改员工 -> PUT /emps
employee.id 不存在 -> 新增员工 -> POST /emps
```

## 三、删除员工

### 1. 删除单个员工

按钮：

```html
<el-button size="small" type="danger" @click="deleteById(scope.row.id)">
  删除
</el-button>
```

逻辑：

```javascript
import { ElMessage, ElMessageBox } from 'element-plus'
import { deleteApi } from '@/api/emp'

const deleteById = (id) => {
  ElMessageBox.confirm('您确认删除该员工吗?', '提示', {
    confirmButtonText: '确定',
    cancelButtonText: '取消',
    type: 'warning'
  }).then(async () => {
    const result = await deleteApi(id)
    if (result.code) {
      ElMessage.success('删除成功')
      search()
    } else {
      ElMessage.error(result.msg)
    }
  }).catch(() => {
    ElMessage.info('您已取消删除')
  })
}
```

删除流程：

```text
点击删除 -> 弹出确认框 -> 调用删除接口 -> 成功后刷新列表
```

### 2. 批量删除

表格开启多选：

```html
<el-table :data="empList" @selection-change="handleSelectionChange">
  <el-table-column type="selection" width="55" align="center" />
</el-table>
```

保存选中的员工 id：

```javascript
const selectedIds = ref([])

const handleSelectionChange = (selection) => {
  selectedIds.value = selection.map((item) => item.id)
}
```

批量删除：

```javascript
const deleteByIds = () => {
  if (selectedIds.value.length === 0) {
    ElMessage.info('您没有选择任何要删除的数据')
    return
  }

  ElMessageBox.confirm('您确认删除选中的员工吗?', '提示', {
    confirmButtonText: '确定',
    cancelButtonText: '取消',
    type: 'warning'
  }).then(async () => {
    const result = await deleteApi(selectedIds.value)
    if (result.code) {
      ElMessage.success('删除成功')
      search()
    } else {
      ElMessage.error(result.msg)
    }
  }).catch(() => {
    ElMessage.info('您已取消删除')
  })
}
```

如果 `selectedIds.value` 是数组，模板字符串或请求参数中会自动转为类似：

```text
1,2,3
```

接口路径：

```text
DELETE /emps?ids=1,2,3
```

## 四、登录

### 1. 登录 API

`src/api/login.js`：

```javascript
import request from '@/utils/request'

export const loginApi = (data) => request.post('/login', data)
```

### 2. 登录页逻辑

```javascript
import { ref } from 'vue'
import { loginApi } from '@/api/login'
import { ElMessage } from 'element-plus'
import { useRouter } from 'vue-router'

const loginForm = ref({
  username: '',
  password: ''
})

const router = useRouter()

const login = async () => {
  const result = await loginApi(loginForm.value)
  if (result.code) {
    ElMessage.success('登录成功')
    localStorage.setItem('loginUser', JSON.stringify(result.data))
    router.push('/')
  } else {
    ElMessage.error(result.msg)
  }
}

const clear = () => {
  loginForm.value = {
    username: '',
    password: ''
  }
}
```

`localStorage` 要点：

| API | 作用 |
| --- | --- |
| `localStorage.setItem(key, value)` | 保存字符串 |
| `localStorage.getItem(key)` | 读取字符串 |
| `localStorage.removeItem(key)` | 删除指定键 |
| `localStorage.clear()` | 清空所有本地存储 |

由于 `localStorage` 只能存字符串，所以对象需要：

```javascript
localStorage.setItem('loginUser', JSON.stringify(result.data))
JSON.parse(localStorage.getItem('loginUser'))
```

## 五、请求携带令牌

登录成功后，后端通常返回用户信息和 `token`。后续请求需要在请求头中携带 token。

不推荐在每个 API 中手动加 token，应该用 Axios 请求拦截器统一处理。

`src/utils/request.js`：

```javascript
import axios from 'axios'

const request = axios.create({
  baseURL: '/api',
  timeout: 600000
})

request.interceptors.request.use((config) => {
  const loginUser = JSON.parse(localStorage.getItem('loginUser'))
  if (loginUser) {
    config.headers.token = loginUser.token
  }
  return config
})

request.interceptors.response.use(
  (response) => response.data,
  (error) => Promise.reject(error)
)

export default request
```

请求链路：

```text
业务 API -> request 实例 -> 请求拦截器追加 token -> 后端鉴权
```

## 六、响应 401 跳转登录页

如果服务端返回 401，说明未登录或登录失效。可在响应拦截器中统一跳转登录页。

```javascript
import axios from 'axios'
import { ElMessage } from 'element-plus'
import router from '../router'

const request = axios.create({
  baseURL: '/api',
  timeout: 600000
})

request.interceptors.request.use((config) => {
  const loginUser = JSON.parse(localStorage.getItem('loginUser'))
  if (loginUser) {
    config.headers.token = loginUser.token
  }
  return config
})

request.interceptors.response.use(
  (response) => response.data,
  (error) => {
    if (error.response && error.response.status === 401) {
      ElMessage.error('登录失效, 请重新登录')
      router.push('/login')
    } else {
      ElMessage.error('接口访问异常')
    }
    return Promise.reject(error)
  }
)

export default request
```

注意：

- 使用 `router.push('/login')` 前需要导入路由实例。
- 错误回调中建议判断 `error.response` 是否存在，避免网络异常时报错。

## 七、展示登录用户

在后台布局组件中读取登录用户：

```javascript
import { ref, onMounted } from 'vue'

const loginName = ref('')

onMounted(() => {
  const loginUser = JSON.parse(localStorage.getItem('loginUser'))
  if (loginUser) {
    loginName.value = loginUser.name
  }
})
```

页面展示：

```html
<a href="javascript:void(0)">
  退出登录 【{{ loginName }}】
</a>
```

## 八、退出登录

退出逻辑：

```javascript
import { ElMessage, ElMessageBox } from 'element-plus'
import { useRouter } from 'vue-router'

const router = useRouter()

const logout = () => {
  ElMessageBox.confirm('确认退出登录吗?', '提示', {
    confirmButtonText: '确定',
    cancelButtonText: '取消',
    type: 'warning'
  }).then(() => {
    ElMessage.success('退出登录成功')
    localStorage.removeItem('loginUser')
    router.push('/login')
  })
}
```

绑定事件：

```html
<a href="javascript:void(0)" @click="logout">
  退出登录 【{{ loginName }}】
</a>
```

## 九、图片上传 401 问题

问题原因：

```text
el-upload 组件直接发请求
没有经过 Axios request 实例
Axios 请求拦截器不会生效
上传请求没有携带 token
后端返回 401
```

解决：给 `el-upload` 单独设置请求头。

```javascript
const token = ref('')

const getToken = () => {
  const loginUser = JSON.parse(localStorage.getItem('loginUser'))
  if (loginUser && loginUser.token) {
    token.value = loginUser.token
  }
}

onMounted(() => {
  search()
  queryAllDepts()
  getToken()
})
```

上传组件：

```html
<el-upload
  action="/api/upload"
  :headers="{ token: token }"
  :show-file-list="false"
  :on-success="handleAvatarSuccess"
  :before-upload="beforeAvatarUpload"
>
  <img v-if="employee.image" :src="employee.image" class="avatar" />
  <el-icon v-else class="avatar-uploader-icon"><Plus /></el-icon>
</el-upload>
```

## 十、前端打包部署

### 1. 打包

执行构建命令：

```bash
npm run build
```

打包结果默认生成在：

```text
dist/
```

### 2. Nginx 部署

部署方式：

1. 删除 Nginx `html` 目录中原有默认文件。
2. 将 `dist` 目录中的内容复制到 Nginx `html` 目录。
3. 配置 Nginx 支持前端路由和后端接口代理。
4. 启动或重载 Nginx。

核心配置：

```nginx
server {
    listen       80;
    server_name  localhost;
    client_max_body_size 10m;

    location / {
        root   html;
        index  index.html index.htm;
        try_files $uri $uri/ /index.html;
    }

    location ^~ /api/ {
        rewrite ^/api/(.*)$ /$1 break;
        proxy_pass http://localhost:8080;
    }

    error_page   500 502 503 504  /50x.html;
    location = /50x.html {
        root   html;
    }
}
```

配置说明：

| 配置 | 作用 |
| --- | --- |
| `try_files $uri $uri/ /index.html` | 支持 Vue 前端路由刷新不 404 |
| `client_max_body_size 10m` | 允许上传 10MB 文件 |
| `location ^~ /api/` | 匹配接口请求 |
| `rewrite ^/api/(.*)$ /$1 break` | 去掉 `/api` 前缀 |
| `proxy_pass http://localhost:8080` | 转发到后端服务 |

Nginx 常用命令：

```bash
nginx.exe
nginx.exe -s reload
nginx.exe -s stop
```

如果 80 端口被占用，可以修改 `listen` 端口。

## 十一、速记

- 员工编辑：先 `GET /emps/{id}` 回显，再 `PUT /emps` 保存。
- 新增和修改共用表单，可用 `employee.id` 判断操作类型。
- 单删和批删可以共用 `DELETE /emps?ids=...`。
- 登录成功后把用户信息序列化存入 `localStorage`。
- Axios 请求拦截器统一给请求头加 `token`。
- Axios 响应拦截器统一处理 401 并跳转 `/login`。
- `el-upload` 不走 Axios 拦截器，上传 token 要用 `:headers` 单独设置。
- 前端部署到 Nginx 时，Vue 路由刷新依赖 `try_files ... /index.html`。
- `/api` 代理要和前端 Axios 的 `baseURL` 保持一致。
