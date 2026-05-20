# 02-前端 Web 开发：JS + Vue + Ajax

## 一、JavaScript 概览

JavaScript（JS）是一门跨平台、面向对象的脚本语言，主要用于控制网页行为，实现页面交互。

JS 与 Java 是不同语言，只是部分基础语法相似。

JS 组成：

| 组成 | 作用 |
| --- | --- |
| ECMAScript | JS 基础语法标准：变量、数据类型、流程控制、函数、对象等 |
| BOM | 浏览器对象模型：操作浏览器窗口、地址栏、弹窗等 |
| DOM | 文档对象模型：操作 HTML 文档内容、样式、结构、事件等 |

## 二、JS 基础语法

### 1. JS 引入方式

#### 内部脚本

JS 写在 HTML 的 `<script>` 标签中。

```html
<script>
  alert('Hello JS')
</script>
```

建议放在 `<body>` 底部，减少阻塞页面渲染。

#### 外部脚本

JS 写在单独的 `.js` 文件中，再通过 `src` 引入。

```html
<script src="js/demo.js"></script>
```

注意：

- 外部 `.js` 文件中只写 JS 代码，不写 `<script>` 标签
- 引入外部 JS 的 `<script>` 必须成对出现，不能写成自闭合标签
- JS 行尾分号可写可不写，但同一项目应保持一致
- JS 注释与 Java 类似：`//`、`/* ... */`

### 2. 输出语句

| 写法 | 作用 |
| --- | --- |
| `document.write(...)` | 向页面 body 区域写内容 |
| `window.alert(...)` | 弹出提示框 |
| `console.log(...)` | 输出到浏览器控制台 |

```javascript
document.write('Hello JS')
window.alert('Hello JS')
console.log('Hello JS')
```

### 3. 变量与常量

#### 变量

推荐使用 `let` 声明变量。

```javascript
let a = 20
a = 'Hello'
```

JS 是弱类型语言，同一个变量可以存放不同类型的数据。

变量命名规则：

- 可由字母、数字、下划线 `_`、美元符号 `$` 组成
- 不能以数字开头
- 严格区分大小写
- 不能使用关键字

不推荐使用 `var`，因为它存在可重复声明等不严谨问题。

#### 常量

使用 `const` 声明，声明后不能重新赋值。

```javascript
const PI = 3.14
```

### 4. 数据类型

JS 数据类型分为原始数据类型和引用数据类型。这里重点掌握常见原始数据类型。

| 类型 | 示例 | `typeof` 结果 |
| --- | --- | --- |
| number | `3`、`3.14` | `number` |
| string | `'A'`、`"Hello"` | `string` |
| boolean | `true`、`false` | `boolean` |
| null | `null` | `object` |
| undefined | 未赋值变量 | `undefined` |

```javascript
console.log(typeof 3) // number
console.log(typeof 'Hello') // string
console.log(typeof true) // boolean
console.log(typeof null) // object

let a
console.log(typeof a) // undefined
```

#### 模板字符串

模板字符串使用反引号包裹，使用 `${变量}` 拼接变量。

```javascript
let name = 'Tom'
let age = 18

console.log(`大家好，我是${name}，今年${age}岁`)
```

### 5. 函数

函数用于封装可复用的代码块。

#### 普通函数

```javascript
function add(a, b) {
  return a + b
}

let result = add(10, 20)
```

注意：

- 形参不需要声明类型
- 返回值不需要声明类型
- 调用函数时，实参与形参数量可以不一致，但建议保持一致

#### 匿名函数

函数表达式：

```javascript
let add = function (a, b) {
  return a + b
}
```

箭头函数：

```javascript
let add = (a, b) => {
  return a + b
}
```

### 6. 自定义对象

JS 对象使用 `{}` 定义，包含属性和方法。

```javascript
let user = {
  name: 'Tom',
  age: 10,
  gender: '男',
  sing() {
    console.log('唱歌')
  }
}

console.log(user.name)
user.sing()
```

访问属性：`对象名.属性名`

调用方法：`对象名.方法名()`

### 7. JSON

JSON：JavaScript Object Notation，JS 对象标记法，常用于网络数据传输。

```json
{
  "name": "Tom",
  "age": 18,
  "gender": "男"
}
```

注意：

- JSON 的 key 必须使用双引号
- value 可以是字符串、数字、布尔值、数组、对象等

常用 API：

```javascript
let person = {
  name: 'itcast',
  age: 18
}

let jsonStr = JSON.stringify(person) // JS 对象 -> JSON 字符串
let obj = JSON.parse('{"name":"heima","age":18}') // JSON 字符串 -> JS 对象
```

### 8. 流程控制

JS 常见流程控制与 Java 类似：

- `if ... else if ... else`
- `switch`
- `for`
- `while`
- `do ... while`

## 三、DOM 操作

### 1. DOM 是什么

DOM：Document Object Model，文档对象模型。

浏览器会把 HTML 文档解析成对象树，JS 可以通过 DOM 操作页面。

常见对象：

| 对象 | 含义 |
| --- | --- |
| Document | 整个文档对象 |
| Element | 元素对象 |
| Attribute | 属性对象 |
| Text | 文本对象 |
| Comment | 注释对象 |

DOM 常见用途：

- 修改 HTML 内容
- 修改 CSS 样式
- 响应事件
- 添加或删除 HTML 元素

### 2. DOM 操作步骤

1. 获取 DOM 元素对象
2. 操作元素对象的属性或方法

常用获取方式：

```javascript
document.querySelector('CSS选择器') // 获取匹配到的第一个元素
document.querySelectorAll('CSS选择器') // 获取匹配到的所有元素
```

`querySelectorAll` 返回 `NodeList`，它是伪数组：有长度、有索引，但没有 `push`、`pop` 等数组方法。

示例：

```html
<h1 id="title">原文本</h1>

<script>
  let title = document.querySelector('#title')
  title.innerHTML = '修改后的文本'
</script>
```

早期获取方式了解即可：

- `document.getElementById(...)`
- `document.getElementsByTagName(...)`
- `document.getElementsByName(...)`
- `document.getElementsByClassName(...)`

## 四、JS 事件监听

### 1. 事件概念

事件是发生在 HTML 元素上的行为，例如：

- 点击按钮
- 鼠标移入元素
- 输入框失去焦点
- 键盘按键按下
- 表单提交

事件监听：给事件绑定函数，事件触发时自动执行对应逻辑。

### 2. 推荐语法

```javascript
事件源.addEventListener('事件类型', 要执行的函数)
```

三个要素：

| 要素 | 含义 |
| --- | --- |
| 事件源 | 哪个 DOM 元素触发事件 |
| 事件类型 | 如何触发，例如 `click`、`mouseover` |
| 执行函数 | 触发后要执行的逻辑 |

示例：

```html
<button id="btn">点击</button>

<script>
  document.querySelector('#btn').addEventListener('click', () => {
    alert('按钮被点击了')
  })
</script>
```

### 3. 早期绑定方式

HTML 属性绑定：

```html
<button onclick="handle()">点击</button>

<script>
  function handle() {
    alert('点击了')
  }
</script>
```

DOM 属性绑定：

```javascript
document.querySelector('#btn').onclick = function () {
  alert('点击了')
}
```

推荐使用 `addEventListener`：

- `onclick` 多次绑定会被覆盖
- `addEventListener` 可以绑定多次，功能更完整

### 4. 常见事件

| 事件 | 触发时机 |
| --- | --- |
| `click` | 鼠标点击 |
| `mouseenter` | 鼠标移入 |
| `mouseleave` | 鼠标移出 |
| `keydown` | 键盘按下 |
| `keyup` | 键盘抬起 |
| `blur` | 元素失去焦点 |
| `focus` | 元素获得焦点 |
| `input` | 用户输入时 |
| `submit` | 表单提交 |

### 5. 表格行悬停变色

核心逻辑：

```javascript
const trs = document.querySelectorAll('tr')

for (let i = 1; i < trs.length; i++) {
  trs[i].addEventListener('mouseenter', function () {
    this.style.backgroundColor = '#f2e2e2'
  })

  trs[i].addEventListener('mouseleave', function () {
    this.style.backgroundColor = '#fff'
  })
}
```

删除当前行：

```javascript
const deleteButtons = document.querySelectorAll('.delete')

for (let i = 0; i < deleteButtons.length; i++) {
  deleteButtons[i].addEventListener('click', function () {
    if (confirm('您是否要删除这条记录？')) {
      this.parentNode.parentNode.remove()
    }
  })
}
```

## 五、Vue 基础

### 1. Vue 是什么

Vue 是用于构建用户界面的渐进式 JavaScript 框架。

关键词：

| 概念 | 含义 |
| --- | --- |
| 构建用户界面 | 基于数据渲染用户可见页面 |
| 渐进式 | 学一点用一点，可逐步引入生态能力 |
| 框架 | 提供完整规则和解决方案，提高开发效率 |

Vue 常见使用方式：

- 引入 Vue 核心包，改造页面局部模块
- 结合 Vue Router、Pinia、Vite 等进行工程化整站开发

### 2. Vue 入门程序

步骤：

1. 引入 Vue 模块
2. 创建 Vue 应用实例
3. 准备被 Vue 接管的元素
4. 在 `data()` 中准备数据
5. 使用插值表达式 `{{ }}` 渲染数据

```html
<div id="app">
  {{ message }}
</div>

<script type="module">
  import { createApp } from 'https://unpkg.com/vue@3/dist/vue.esm-browser.js'

  createApp({
    data() {
      return {
        message: 'Hello Vue'
      }
    }
  }).mount('#app')
</script>
```

注意：

- Vue 数据必须定义在 `data()` 返回的对象中
- 插值表达式中的变量必须已在 Vue 中定义
- Vue 只控制 `mount` 指定的区域
- 模块化脚本需要写 `type="module"`

## 六、Vue 指令

指令是 HTML 标签上带 `v-` 前缀的特殊属性，用于实现 Vue 提供的功能。

```html
<p v-xxx="表达式">内容</p>
```

### 1. `v-for`：列表渲染

作用：遍历数组或对象，重复渲染元素。

```html
<tr v-for="(emp, index) in empList" :key="emp.id">
  <td>{{ emp.name }}</td>
</tr>
```

说明：

- `empList`：要遍历的数组
- `emp`：每次遍历出的元素
- `index`：索引，从 0 开始，可省略
- `key`：唯一标识，帮助 Vue 正确复用和排序节点

注意：

- 被遍历的数据必须在 `data()` 中定义
- 哪个标签需要重复展示，就在哪个标签上写 `v-for`
- `key` 推荐使用唯一 `id`，不推荐使用 `index`

### 2. `v-bind`：属性绑定

作用：动态绑定 HTML 属性，例如 `src`、`href`、`style`。

完整写法：

```html
<img v-bind:src="emp.image">
```

简写：

```html
<img :src="emp.image">
```

注意：绑定的数据必须来自 `data()` 或由 `data()` 中的数据计算而来。

### 3. `v-if`、`v-show`：显示隐藏

#### `v-if`

根据条件创建或移除元素节点。

```html
<span v-if="emp.job === '1'">班主任</span>
<span v-else-if="emp.job === '2'">讲师</span>
<span v-else>其他</span>
```

特点：

- 条件为 `true` 才渲染元素
- 适合不频繁切换的场景
- 可搭配 `v-else-if`、`v-else`

注意：

- `v-else-if` 必须紧跟在 `v-if` 后
- `v-else` 必须紧跟在 `v-if` 或 `v-else-if` 后

#### `v-show`

通过 CSS 的 `display` 控制显示隐藏。

```html
<span v-show="emp.job === '1'">班主任</span>
```

特点：

- 元素始终会渲染到 DOM 中
- 适合频繁切换显示隐藏的场景

#### 对比

| 指令 | 控制方式 | 适用场景 |
| --- | --- | --- |
| `v-if` | 创建 / 移除 DOM | 不频繁切换 |
| `v-show` | 修改 `display` 样式 | 频繁切换 |

### 4. `v-model`：双向数据绑定

作用：用于表单元素，实现视图和数据的双向同步。

```html
<input type="text" v-model="searchEmp.name">

<select v-model="searchEmp.gender">
  <option value="">性别</option>
  <option value="1">男</option>
  <option value="2">女</option>
</select>
```

```javascript
data() {
  return {
    searchEmp: {
      name: '',
      gender: '',
      job: ''
    }
  }
}
```

注意：`v-model` 绑定的变量必须在 `data()` 中定义。

### 5. `v-on`：事件绑定

作用：给 HTML 标签绑定事件。

完整写法：

```html
<button v-on:click="search">查询</button>
```

简写：

```html
<button @click="search">查询</button>
```

事件处理函数定义在 `methods` 中。

```javascript
createApp({
  data() {
    return {
      searchEmp: {
        name: '',
        gender: '',
        job: ''
      }
    }
  },
  methods: {
    search() {
      console.log(this.searchEmp)
    },
    clear() {
      this.searchEmp = {
        name: '',
        gender: '',
        job: ''
      }
    }
  }
}).mount('#container')
```

注意：`methods` 中的 `this` 指向 Vue 实例，可通过 `this` 访问 `data()` 中的数据。

## 七、Vue 员工列表案例核心逻辑

### 1. 数据渲染

```html
<tr v-for="emp in empList" :key="emp.id">
  <td>{{ emp.name }}</td>
  <td>{{ emp.gender === 1 ? '男' : '女' }}</td>
  <td><img :src="emp.image" class="avatar"></td>
  <td>
    <span v-if="emp.job === '1'">班主任</span>
    <span v-else-if="emp.job === '2'">讲师</span>
    <span v-else-if="emp.job === '3'">学工主管</span>
    <span v-else-if="emp.job === '4'">教研主管</span>
    <span v-else-if="emp.job === '5'">咨询师</span>
    <span v-else>其他</span>
  </td>
  <td>{{ emp.entrydate }}</td>
  <td>{{ emp.updatetime }}</td>
</tr>
```

### 2. 搜索表单

```html
<input type="text" placeholder="姓名" v-model="searchForm.name">

<select v-model="searchForm.gender">
  <option value="">性别</option>
  <option value="1">男</option>
  <option value="2">女</option>
</select>

<select v-model="searchForm.job">
  <option value="">职位</option>
  <option value="1">班主任</option>
  <option value="2">讲师</option>
  <option value="3">学工主管</option>
  <option value="4">教研主管</option>
  <option value="5">咨询师</option>
</select>

<button type="button" @click="search">查询</button>
<button type="button" @click="clear">清空</button>
```

## 八、Ajax

### 1. Ajax 是什么

Ajax：Asynchronous JavaScript And XML，异步的 JavaScript 和 XML。

主要作用：

- 与服务器进行数据交换
- 不刷新整个页面，只更新局部内容

常见场景：

- 搜索联想
- 用户名是否可用校验
- 列表数据异步加载
- 局部页面刷新

### 2. 同步与异步

| 类型 | 特点 |
| --- | --- |
| 同步请求 | 请求发出后，页面需要等待服务器响应，期间不能继续做其他操作 |
| 异步请求 | 请求发出后，页面仍可继续操作，服务器响应后再更新局部内容 |

Ajax 的核心价值就是异步交互。

## 九、Axios

### 1. Axios 是什么

Axios 是对原生 Ajax 的封装，用于更简洁地发送 HTTP 请求。

引入方式：

```html
<script src="https://unpkg.com/axios/dist/axios.min.js"></script>
```

### 2. 基础写法

```javascript
axios({
  url: 'https://mock.apifox.cn/m1/3083103-0-default/emps/list',
  method: 'get'
}).then(function (res) {
  console.log(res.data)
}).catch(function (err) {
  console.log(err)
})
```

### 3. 请求方法别名

GET：

```javascript
axios.get('https://mock.apifox.cn/m1/3083103-0-default/emps/list')
  .then(result => {
    console.log(result.data)
  })
```

POST：

```javascript
axios.post('https://mock.apifox.cn/m1/3083103-0-default/emps/update', 'id=1')
  .then(result => {
    console.log(result.data)
  })
```

格式：

```javascript
axios.请求方式(url[, data[, config]])
```

### 4. Vue 中异步加载员工列表

```javascript
createApp({
  data() {
    return {
      searchForm: {
        name: '',
        gender: '',
        job: ''
      },
      empList: []
    }
  },
  methods: {
    search() {
      axios.get(
        `https://web-server.itheima.net/emps/list?name=${this.searchForm.name}&gender=${this.searchForm.gender}&job=${this.searchForm.job}`
      ).then(res => {
        this.empList = res.data.data
      })
    },
    clear() {
      this.searchForm = {
        name: '',
        gender: '',
        job: ''
      }
    }
  }
}).mount('#container')
```

### 5. `async` 与 `await`

`then` 回调写多了会影响可读性，可以使用 `async`、`await` 简化异步代码。

```javascript
async search() {
  const result = await axios.get(
    `https://web-server.itheima.net/emps/list?name=${this.searchForm.name}&gender=${this.searchForm.gender}&job=${this.searchForm.job}`
  )

  this.empList = result.data.data
}
```

含义：

- `async`：声明异步方法
- `await`：等待异步任务完成

优势：让异步代码看起来像同步流程，更易读、更易维护。

## 十、Vue 生命周期

### 1. 生命周期概念

Vue 生命周期：Vue 对象从创建到销毁的过程。

Vue 生命周期包含多个阶段，每个阶段会自动触发对应的生命周期方法，也叫钩子函数。

本阶段重点关注：`mounted`。

### 2. `mounted`

`mounted` 表示挂载完成：

- Vue 初始化成功
- HTML 页面渲染完成
- 常用于页面初始化后自动发送 Ajax 请求

示例：

```javascript
createApp({
  data() {
    return {
      searchForm: {
        name: '',
        gender: '',
        job: ''
      },
      empList: []
    }
  },
  methods: {
    async search() {
      const result = await axios.get(
        `https://web-server.itheima.net/emps/list?name=${this.searchForm.name}&gender=${this.searchForm.gender}&job=${this.searchForm.job}`
      )

      this.empList = result.data.data
    },
    clear() {
      this.searchForm = {
        name: '',
        gender: '',
        job: ''
      }

      this.search()
    }
  },
  mounted() {
    this.search()
  }
}).mount('#container')
```

## 十一、常用地址

Ajax 演示：

- GET：`https://mock.apifox.cn/m1/3083103-0-default/emps/list`
- POST：`https://mock.apifox.cn/m1/3083103-0-default/emps/update`

员工列表案例：

- `https://web-server.itheima.net/emps/list`
- `https://web-server.itheima.net/emps/list?name=xxx&gender=xxx&job=xxx`

Axios 官网：

- `https://www.axios-http.cn`

Vue 中文官网：

- `https://cn.vuejs.org`

## 十二、速记

### JS

- JS 控制页面行为，HTML 管结构，CSS 管表现
- `let` 声明变量，`const` 声明常量，少用 `var`
- `typeof` 可查看数据类型
- 模板字符串使用反引号和 `${}`
- JSON 常用于网络传输：`JSON.stringify()`、`JSON.parse()`

### DOM 与事件

- DOM 把 HTML 文档封装为对象
- 获取元素优先用 `querySelector`、`querySelectorAll`
- 事件监听推荐 `addEventListener`
- `onclick` 会覆盖，`addEventListener` 可绑定多个监听器

### Vue

- `data()` 定义数据
- `{{ }}` 做插值渲染
- `v-for` 遍历
- `v-bind` 绑定属性，简写 `:`
- `v-if` 创建 / 移除 DOM，`v-show` 切换 `display`
- `v-model` 双向绑定表单
- `v-on` 绑定事件，简写 `@`
- `methods` 中通过 `this` 访问数据

### Ajax 与 Axios

- Ajax 用于异步请求和局部刷新
- Axios 简化 Ajax 请求
- `axios.get()`、`axios.post()` 是常用别名
- `async` + `await` 能提升异步代码可读性
- `mounted()` 常用于页面加载后自动请求数据
