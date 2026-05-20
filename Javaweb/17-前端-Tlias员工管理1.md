# 17-前端 Web 实战：Tlias 案例-员工管理

## 一、主题概览

本章主线：

```text
员工条件分页查询 -> 搜索表单 -> watch 处理日期 -> 表格与分页 -> 新增员工 -> 头像上传 -> 工作经历 -> 表单校验
```

核心目标：

- 掌握员工列表的条件分页查询。
- 掌握 `watch` 侦听日期范围并拆分为 `begin`、`end`。
- 掌握 ElementPlus 表格、分页、弹窗、表单、上传组件的组合使用。
- 能完成新增员工表单的数据绑定、动态工作经历、图片上传与表单校验。

## 二、员工管理页面结构

员工管理页面通常包含四部分：

| 区域 | 作用 |
| --- | --- |
| 搜索栏 | 按姓名、性别、入职日期查询 |
| 操作按钮 | 新增员工、批量删除 |
| 表格 | 展示员工列表 |
| 分页条 | 控制页码和每页条数 |

后续新增员工使用 `el-dialog` 弹窗，弹窗内部使用 `el-form` 组织员工基本信息、头像和工作经历。

## 三、条件查询表单

搜索表单模型：

```javascript
import { ref } from 'vue'

const searchEmp = ref({
  name: '',
  gender: '',
  date: [],
  begin: '',
  end: ''
})
```

搜索栏核心结构：

```html
<el-form :inline="true" :model="searchEmp">
  <el-form-item label="姓名">
    <el-input v-model="searchEmp.name" placeholder="请输入员工姓名" />
  </el-form-item>

  <el-form-item label="性别">
    <el-select v-model="searchEmp.gender" placeholder="请选择">
      <el-option label="男" value="1" />
      <el-option label="女" value="2" />
    </el-select>
  </el-form-item>

  <el-form-item label="入职日期">
    <el-date-picker
      v-model="searchEmp.date"
      type="daterange"
      range-separator="至"
      start-placeholder="开始日期"
      end-placeholder="结束日期"
      value-format="YYYY-MM-DD"
    />
  </el-form-item>

  <el-form-item>
    <el-button type="primary" @click="search">查询</el-button>
    <el-button @click="clear">清空</el-button>
  </el-form-item>
</el-form>
```

注意：

- `type="daterange"` 选中后得到数组。
- `value-format="YYYY-MM-DD"` 控制提交给后端的日期字符串格式。
- 后端接口一般接收 `begin` 和 `end` 两个参数，所以需要从 `date` 数组拆分。

## 四、watch 侦听日期范围

`watch` 用于侦听响应式数据变化。

```javascript
import { watch } from 'vue'

watch(
  () => searchEmp.value.date,
  (newValue) => {
    if (newValue.length === 2) {
      searchEmp.value.begin = newValue[0]
      searchEmp.value.end = newValue[1]
    } else {
      searchEmp.value.begin = ''
      searchEmp.value.end = ''
    }
  }
)
```

常见参数：

| 参数 | 作用 |
| --- | --- |
| `deep: true` | 深度侦听对象或数组内部变化 |
| `immediate: true` | 创建侦听器后立即执行一次 |

## 五、员工分页查询 API

`src/api/emp.js`：

```javascript
import request from '@/utils/request'

export const queryPageApi = (name, gender, begin, end, page, pageSize) =>
  request.get('/emps', {
    params: { name, gender, begin, end, page, pageSize }
  })

export const addApi = (data) => request.post('/emps', data)
```

查询方法：

```javascript
const empList = ref([])
const currentPage = ref(1)
const pageSize = ref(10)
const total = ref(0)

const search = async () => {
  const result = await queryPageApi(
    searchEmp.value.name,
    searchEmp.value.gender,
    searchEmp.value.begin,
    searchEmp.value.end,
    currentPage.value,
    pageSize.value
  )

  if (result.code) {
    empList.value = result.data.rows
    total.value = result.data.total
  }
}
```

清空查询条件：

```javascript
const clear = () => {
  searchEmp.value = {
    name: '',
    gender: '',
    date: [],
    begin: '',
    end: ''
  }
  search()
}
```

## 六、表格展示

表格核心结构：

```html
<el-table :data="empList" border>
  <el-table-column type="selection" width="55" align="center" />
  <el-table-column prop="name" label="姓名" align="center" />

  <el-table-column label="性别" align="center">
    <template #default="scope">
      {{ scope.row.gender == 1 ? '男' : '女' }}
    </template>
  </el-table-column>

  <el-table-column label="头像" align="center">
    <template #default="scope">
      <img :src="scope.row.image" class="avatar" />
    </template>
  </el-table-column>

  <el-table-column prop="deptName" label="部门名称" align="center" />
  <el-table-column prop="entryDate" label="入职日期" align="center" />
  <el-table-column prop="updateTime" label="最后操作时间" align="center" />

  <el-table-column label="操作" fixed="right" align="center">
    <template #default="scope">
      <el-button size="small" type="primary">编辑</el-button>
      <el-button size="small" type="danger">删除</el-button>
    </template>
  </el-table-column>
</el-table>
```

职位转换示例：

```html
<template #default="scope">
  <span v-if="scope.row.job == 1">班主任</span>
  <span v-else-if="scope.row.job == 2">讲师</span>
  <span v-else-if="scope.row.job == 3">学工主管</span>
  <span v-else-if="scope.row.job == 4">教研主管</span>
  <span v-else-if="scope.row.job == 5">咨询师</span>
  <span v-else>其他</span>
</template>
```

## 七、分页条

分页状态：

```javascript
const currentPage = ref(1)
const pageSize = ref(10)
const total = ref(0)

const handleSizeChange = () => {
  search()
}

const handleCurrentChange = () => {
  search()
}
```

分页组件：

```html
<el-pagination
  v-model:current-page="currentPage"
  v-model:page-size="pageSize"
  :page-sizes="[5, 10, 20, 30, 50, 75, 100]"
  layout="total, sizes, prev, pager, next, jumper"
  :total="total"
  @size-change="handleSizeChange"
  @current-change="handleCurrentChange"
/>
```

要点：

- `v-model:current-page` 双向绑定当前页。
- `v-model:page-size` 双向绑定每页条数。
- 页码或每页条数变化后重新调用查询。

## 八、新增员工弹窗

### 1. 下拉列表数据

职位、性别可以定义为数组，页面通过 `v-for` 渲染。

```javascript
const jobs = ref([
  { name: '班主任', value: 1 },
  { name: '讲师', value: 2 },
  { name: '学工主管', value: 3 },
  { name: '教研主管', value: 4 },
  { name: '咨询师', value: 5 },
  { name: '其他', value: 6 }
])

const genders = ref([
  { name: '男', value: 1 },
  { name: '女', value: 2 }
])

const deptList = ref([])
```

部门数据来自后端：

```javascript
import { queryAllApi as queryAllDeptApi } from '@/api/dept'

onMounted(async () => {
  search()
  const result = await queryAllDeptApi()
  if (result.code) {
    deptList.value = result.data
  }
})
```

### 2. 员工表单模型

```javascript
const dialogVisible = ref(false)
const dialogTitle = ref('新增员工')
const employeeFormRef = ref(null)

const employee = ref({
  username: '',
  name: '',
  gender: '',
  phone: '',
  job: '',
  salary: '',
  deptId: '',
  entryDate: '',
  image: '',
  exprList: []
})
```

打开新增弹窗时重置表单：

```javascript
const addEmp = () => {
  dialogVisible.value = true
  dialogTitle.value = '新增员工'
  employee.value = {
    username: '',
    name: '',
    gender: '',
    phone: '',
    job: '',
    salary: '',
    deptId: '',
    entryDate: '',
    image: '',
    exprList: []
  }
  if (employeeFormRef.value) {
    employeeFormRef.value.resetFields()
  }
}
```

## 九、头像上传

ElementPlus 上传组件：

```html
<el-upload
  class="avatar-uploader"
  action="/api/upload"
  :show-file-list="false"
  :on-success="handleAvatarSuccess"
  :before-upload="beforeAvatarUpload"
>
  <img v-if="employee.image" :src="employee.image" class="avatar" />
  <el-icon v-else class="avatar-uploader-icon"><Plus /></el-icon>
</el-upload>
```

上传成功后，把后端返回的图片地址保存到员工对象：

```javascript
const handleAvatarSuccess = (response) => {
  employee.value.image = response.data
}
```

上传前校验：

```javascript
const beforeAvatarUpload = (rawFile) => {
  if (rawFile.type !== 'image/jpeg' && rawFile.type !== 'image/png') {
    ElMessage.error('只支持上传图片')
    return false
  }
  if (rawFile.size / 1024 / 1024 > 10) {
    ElMessage.error('只能上传10M以内图片')
    return false
  }
  return true
}
```

## 十、动态工作经历

工作经历是数组，每条经历包含日期范围、公司、职位等字段。

添加经历：

```javascript
const addExprItem = () => {
  employee.value.exprList.push({
    exprDate: [],
    begin: '',
    end: '',
    company: '',
    job: ''
  })
}
```

删除经历：

```javascript
const delExprItem = (index) => {
  employee.value.exprList.splice(index, 1)
}
```

将日期范围拆成 `begin` 和 `end`：

```javascript
watch(
  () => employee.value.exprList,
  () => {
    if (employee.value.exprList && employee.value.exprList.length > 0) {
      employee.value.exprList.forEach((expr) => {
        expr.begin = expr.exprDate[0]
        expr.end = expr.exprDate[1]
      })
    }
  },
  { deep: true }
)
```

页面渲染：

```html
<el-row v-for="(expr, index) in employee.exprList" :key="index">
  <el-date-picker
    v-model="expr.exprDate"
    type="daterange"
    value-format="YYYY-MM-DD"
  />
  <el-input v-model="expr.company" placeholder="请输入公司名称" />
  <el-input v-model="expr.job" placeholder="请输入职位" />
  <el-button type="danger" @click="delExprItem(index)">删除</el-button>
</el-row>
```

## 十一、保存员工信息

`src/api/emp.js`：

```javascript
export const addApi = (data) => request.post('/emps', data)
```

保存逻辑：

```javascript
const save = async () => {
  const result = await addApi(employee.value)
  if (result.code) {
    ElMessage.success('新增员工成功')
    dialogVisible.value = false
    search()
  } else {
    ElMessage.error(result.msg)
  }
}
```

流程：

```text
点击保存 -> 提交 employee 对象 -> 成功关闭弹窗 -> 刷新员工列表
```

## 十二、表单校验

需求规则：

| 字段 | 规则 |
| --- | --- |
| 用户名 | 必填，长度 2-20 |
| 姓名 | 必填，长度 2-10 |
| 性别 | 必选 |
| 手机号 | 必填，符合手机号格式 |

规则定义：

```javascript
const rules = ref({
  username: [
    { required: true, message: '请输入用户名', trigger: 'blur' },
    { min: 2, max: 20, message: '用户名长度应在2到20个字符之间', trigger: 'blur' }
  ],
  name: [
    { required: true, message: '请输入姓名', trigger: 'blur' },
    { min: 2, max: 10, message: '姓名长度应在2到10个字符之间', trigger: 'blur' }
  ],
  gender: [
    { required: true, message: '请选择性别', trigger: 'change' }
  ],
  phone: [
    { required: true, message: '请输入手机号', trigger: 'blur' },
    { pattern: /^1\d{10}$/g, message: '请输入有效的手机号', trigger: 'blur' }
  ]
})
```

表单绑定：

```html
<el-form ref="employeeFormRef" :model="employee" :rules="rules" label-width="80px">
  <el-form-item label="用户名" prop="username">
    <el-input v-model="employee.username" />
  </el-form-item>
</el-form>
```

提交前校验：

```javascript
const save = async () => {
  employeeFormRef.value.validate(async (valid) => {
    if (!valid) return

    const result = await addApi(employee.value)
    if (result.code) {
      ElMessage.success('新增员工成功')
      dialogVisible.value = false
      search()
    } else {
      ElMessage.error(result.msg)
    }
  })
}
```

## 十三、速记

- 日期范围组件返回数组，后端常需要拆成 `begin` 和 `end`。
- `watch(() => obj.value.xxx, callback)` 可侦听对象中的某个属性。
- 表格中的枚举值可用插槽转换为中文显示。
- 分页变化后要重新查询列表。
- 员工新增弹窗的数据模型要先设计完整，再绑定表单。
- 部门下拉框数据来自部门接口，不要写死在页面中。
- `el-upload` 上传成功后，应把返回的图片地址写入表单对象。
- 动态工作经历用数组维护，新增用 `push`，删除用 `splice`。
- ElementPlus 表单校验：`rules`、`prop`、`validate()` 缺一不可。
