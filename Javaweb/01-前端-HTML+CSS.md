# 01-前端 Web 开发：HTML + CSS

## 一、Web 前端概览

前端开发的主要职责是把数据和内容以网页形式展示给用户，并通过浏览器解析、渲染为最终页面。

网页常见组成：

- 文本
- 图像
- 音频、视频
- 超链接
- 表格
- 表单

浏览器中负责解析和渲染网页代码的核心部分称为浏览器内核。不同浏览器内核可能不同，因此同一份前端代码在不同浏览器中的表现可能存在差异。为了降低差异，需要遵循 Web 标准。

## 二、Web 标准

Web 标准主要由三部分组成：

| 技术 | 职责 | 说明 |
| --- | --- | --- |
| HTML | 结构 | 定义页面元素和内容 |
| CSS | 表现 | 控制颜色、大小、位置、布局等样式 |
| JavaScript | 行为 | 实现交互效果 |

### 1. HTML

HTML：HyperText Markup Language，超文本标记语言。

- 超文本：不只包含普通文本，还可以定义图像、音频、视频、链接等内容
- 标记语言：由预定义标签组成，例如 `h1`、`a`、`img`、`video`
- HTML 代码由浏览器直接解析执行

### 2. CSS

CSS：Cascading Style Sheets，层叠样式表。

CSS 用于控制页面表现，例如文字颜色、大小、间距、边框、布局位置等。

## 三、HTML 快速入门

### 1. HTML 基本骨架

```html
<html>
  <head>
    <title>HTML 快速入门</title>
  </head>
  <body>
    <h1>Hello HTML</h1>
    <img src="img/1.png" alt="示例">
  </body>
</html>
```

| 标签 | 作用 |
| --- | --- |
| `html` | 根标签 |
| `head` | 页面头部，存放给浏览器看的信息，例如标题、CSS |
| `title` | 浏览器标签页标题 |
| `body` | 页面主体，存放给用户看的内容 |

### 2. HTML 标签特点

- HTML 标签不区分大小写，建议统一小写
- 属性值可以使用单引号或双引号，建议统一双引号
- HTML 语法相对宽松，但开发时应尽量写规范
- 标签都是预定义好的，不能随意自定义标签名

### 3. 更完整的页面骨架

实际开发中常见写法：

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>页面标题</title>
</head>
<body>
  页面内容
</body>
</html>
```

## 四、前端开发工具

VS Code 是常用前端代码编辑器，对 HTML、CSS、JavaScript 等语言支持较好。

官网：

```text
https://code.visualstudio.com
```

注意：

- 开发工具和项目路径尽量不要放在包含中文或特殊字符的目录下
- 课程中 VS Code 可能安装了 IDEA 快捷键插件，因此快捷键习惯与 IDEA 接近

## 五、HTML 常用标签

### 1. 标题标签

标题标签从 `h1` 到 `h6`，数字越小级别越高，默认字号越大。

```html
<h1>一级标题</h1>
<h2>二级标题</h2>
<h3>三级标题</h3>
<h4>四级标题</h4>
<h5>五级标题</h5>
<h6>六级标题</h6>
```

注意：标题标签只有 `h1` 到 `h6`，没有 `h7`。

### 2. 超链接标签

```html
<a href="https://news.cctv.com/" target="_blank">央视网</a>
```

| 属性 | 作用 |
| --- | --- |
| `href` | 指定跳转地址 |
| `target="_self"` | 在当前页面打开，默认值 |
| `target="_blank"` | 在新页面打开 |

### 3. 段落与换行

```html
<p>这是一个段落。</p>
<br>
```

| 标签 | 作用 |
| --- | --- |
| `p` | 段落 |
| `br` | 换行 |

### 4. 媒体标签

```html
<img src="img/1.gif" alt="说明文字" width="100%">

<video src="video/news.mp4" controls width="100%"></video>

<audio src="audio/demo.mp3" controls></audio>
```

| 标签 | 作用 | 常用属性 |
| --- | --- | --- |
| `img` | 展示图像 | `src`、`alt`、`width`、`height` |
| `video` | 展示视频 | `src`、`controls`、`width`、`height` |
| `audio` | 展示音频 | `src`、`controls` |

### 5. 文本强调

```html
<strong>重要内容</strong>
```

`strong` 表示强调内容，默认效果通常为加粗。

### 6. 常见字符实体

当需要在页面中显示特殊符号时，可以使用字符实体。

| 字符实体 | 显示效果 |
| --- | --- |
| `&nbsp;` | 空格 |
| `&lt;` | `<` |
| `&gt;` | `>` |
| `&amp;` | `&` |

## 六、路径表示

引入 CSS、图像、音视频等资源时，需要写资源路径。

### 1. 绝对路径

```html
<img src="C:\Users\Administrator\Desktop\HTML\img\logo.png" alt="logo">

<img src="https://example.com/logo.png" alt="logo">
```

绝对路径可以是本机磁盘路径，也可以是网络地址。

### 2. 相对路径

| 写法 | 含义 |
| --- | --- |
| `./` | 当前目录，可以省略 |
| `../` | 上一级目录 |

```html
<img src="./img/logo.png" alt="logo">
<img src="../img/logo.png" alt="logo">
```

## 七、CSS 基础

### 1. CSS 引入方式

#### 行内样式

直接写在标签的 `style` 属性中。

```html
<span style="color: #b2b2b2;">2024年05月15日 20:07</span>
```

特点：写法直观，但代码冗余、维护困难，企业开发中不常用，常配合 JS 临时控制样式。

#### 内部样式

写在当前 HTML 页面中的 `style` 标签内，通常放在 `head` 中。

```html
<style>
  .publish-date {
    color: #b2b2b2;
  }
</style>
```

特点：适合当前页面的局部样式。

#### 外部样式

CSS 写在独立 `.css` 文件中，再通过 `link` 引入。

```html
<link rel="stylesheet" href="css/news.css">
```

特点：HTML 与 CSS 分离，企业开发常用。

### 2. 颜色表示方式

| 写法 | 示例 |
| --- | --- |
| 颜色关键字 | `red`、`gray`、`black` |
| RGB | `rgb(255, 0, 0)` |
| 十六进制 | `#ff0000`、`#b2b2b2` |

### 3. CSS 选择器

选择器用于选中需要设置样式的元素。

通用语法：

```css
选择器 {
  样式名: 样式值;
  样式名: 样式值;
}
```

常见选择器：

| 选择器 | 写法 | 作用 |
| --- | --- | --- |
| 元素选择器 | `a {}` | 选中所有指定标签 |
| 类选择器 | `.publish-date {}` | 选中指定 class 的元素 |
| ID 选择器 | `#title {}` | 选中指定 id 的元素 |
| 后代选择器 | `.header a {}` | 选中指定父元素内部的后代元素 |
| 并集选择器 | `td, th {}` | 同时选中多类元素 |
| 属性选择器 | `input[type="text"] {}` | 选中带指定属性的元素 |

示例：

```css
.publish-date {
  color: #b2b2b2;
}

a {
  text-decoration: none;
}
```

### 4. 常见文本样式

```css
p {
  text-indent: 2em;
  line-height: 2;
}
```

| 属性 | 作用 |
| --- | --- |
| `color` | 文本颜色 |
| `font-size` | 字号 |
| `font-weight` | 字重 |
| `text-decoration` | 文本装饰，例如取消下划线 |
| `text-indent` | 首行缩进 |
| `line-height` | 行高 |
| `text-align` | 文本对齐方式 |

## 八、新闻页面案例

### 1. 标题区域

核心结构：

```html
<h1 id="title">【新思想引领新征程】推进长江十年禁渔 谱写长江大保护新篇章</h1>

<a href="https://news.cctv.com/" target="_blank">央视网</a>
<span class="publish-date">2024年05月15日 20:07</span>
```

核心样式：

```css
.publish-date {
  color: #b2b2b2;
}

a {
  text-decoration: none;
}
```

### 2. 正文区域

正文中常见内容包括视频、段落、图像等。页面从上往下解析和渲染，因此通常按视觉顺序编写 HTML。

```html
<video src="video/news.mp4" controls width="100%"></video>

<p>
  <strong>央视网消息</strong>（新闻联播）：这里是新闻正文内容。
</p>

<img src="img/1.gif" alt="" width="100%">

<p>这里是后续段落内容。</p>
```

段落样式：

```css
p {
  text-indent: 2em;
  line-height: 2;
}
```

### 3. 版心居中

将页面主体内容包裹在一个容器中，通过宽度和外边距实现横向居中。

```html
<div class="news-content">
  <!-- 新闻主体内容 -->
</div>
```

```css
.news-content {
  width: 70%;
  margin: 0 auto;
}
```

`margin: 0 auto` 表示上下外边距为 `0`，左右外边距自动分配，从而实现横向居中。

## 九、盒子模型

页面中的元素都可以看作一个矩形盒子。盒子模型由四部分组成：

| 组成 | 说明 |
| --- | --- |
| content | 内容区域 |
| padding | 内边距，内容与边框之间的距离 |
| border | 边框 |
| margin | 外边距，元素与其他元素之间的距离 |

注意：默认情况下，`width` 和 `height` 设置的是内容区域大小，不包含 `padding` 和 `border`。

### 1. 盒子模型示例

```css
div {
  width: 200px;
  height: 200px;
  background-color: aquamarine;

  padding: 20px;
  border: 10px solid red;
  margin: 30px;
}
```

### 2. `box-sizing`

```css
div {
  box-sizing: border-box;
}
```

`box-sizing: border-box` 表示 `width` 和 `height` 包含 content、padding、border，更便于控制盒子最终尺寸。

### 3. padding 与 margin 简写

| 写法 | 含义 |
| --- | --- |
| `padding: 20px;` | 上、右、下、左都是 `20px` |
| `padding: 20px 10px;` | 上下 `20px`，左右 `10px` |
| `padding: 20px 10px 30px 40px;` | 上、右、下、左，顺时针 |

`margin` 的简写规则与 `padding` 相同。

## 十、布局标签：div 与 span

`div` 和 `span` 是常用的无语义布局标签。

| 标签 | 显示特点 | 宽高特点 |
| --- | --- | --- |
| `div` | 独占一行 | 默认宽度为父元素宽度，高度由内容撑开，可设置宽高 |
| `span` | 一行可显示多个 | 默认宽高由内容撑开，通常不能直接设置宽高 |

示例：

```html
<div>第一个 div</div>
<div>第二个 div</div>

<span>第一个 span</span>
<span>第二个 span</span>
```

## 十一、flex 布局

flex 是 flexible box 的缩写，表示弹性布局。

- 设置了 `display: flex` 的元素称为 flex 容器
- 容器中的直接子元素称为 flex 项目
- flex 通过父容器控制子元素的排列方向、对齐方式和空间分配

### 1. 基本写法

```css
.header {
  display: flex;
  justify-content: space-between;
  align-items: center;
}
```

### 2. 常用属性

| 属性 | 常见值 | 作用 |
| --- | --- | --- |
| `display` | `flex` | 启用弹性布局 |
| `flex-direction` | `row`、`column` | 设置主轴方向 |
| `justify-content` | `flex-start`、`flex-end`、`center`、`space-between`、`space-around` | 控制主轴方向对齐 |
| `align-items` | `flex-start`、`flex-end`、`center`、`stretch` | 控制交叉轴方向对齐 |

当 `flex-direction: row` 时，主轴为水平方向；当 `flex-direction: column` 时，主轴为垂直方向。

### 3. 顶部导航示例

```html
<div class="header">
  <h1>Tlias智能学习辅助系统</h1>
  <a href="#">退出登录</a>
</div>
```

```css
body {
  margin: 0;
}

.header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  background-color: #f1f1f1;
  padding: 10px 20px;
  box-shadow: 0 2px 5px rgba(0, 0, 0, 0.1);
}

.header h1 {
  margin: 0;
  font-size: 24px;
  font-weight: bold;
}

.header a {
  text-decoration: none;
  color: #333;
}
```

## 十二、表单

表单用于采集用户输入，并提交给服务端，常见于登录、注册、查询、信息录入等页面。

### 1. form 标签

```html
<form action="/save" method="post">
  用户名：<input type="text" name="username">
  年龄：<input type="text" name="age">

  <input type="submit" value="提交">
</form>
```

| 属性 | 作用 |
| --- | --- |
| `action` | 表单提交地址，不写时默认提交到当前页面 |
| `method` | 表单提交方式，常见值为 `get`、`post` |

### 2. GET 与 POST

| 提交方式 | 特点 |
| --- | --- |
| `get` | 参数拼接在 URL 后，例如 `?username=Tom&age=12`，大小有限制，默认方式 |
| `post` | 参数放在请求体中，大小限制更小，适合提交较多或相对敏感的数据 |

注意：表单项如果要提交到服务端，必须设置 `name` 属性。

```html
<input type="text" name="username">
```

### 3. 常见表单项

#### input

`input` 通过 `type` 属性控制输入形式。

| type | 作用 |
| --- | --- |
| `text` | 普通文本框 |
| `password` | 密码框 |
| `radio` | 单选框 |
| `checkbox` | 复选框 |
| `file` | 文件选择 |
| `date` | 日期 |
| `time` | 时间 |
| `datetime-local` | 日期时间 |
| `hidden` | 隐藏域 |
| `button` | 普通按钮 |
| `reset` | 重置按钮 |
| `submit` | 提交按钮 |

#### select 与 option

```html
<select name="degree">
  <option value="">请选择</option>
  <option value="1">大专</option>
  <option value="2">本科</option>
  <option value="3">硕士</option>
  <option value="4">博士</option>
</select>
```

#### textarea

```html
<textarea name="description" cols="30" rows="10"></textarea>
```

### 4. 表单项综合示例

```html
<form action="/save" method="post">
  姓名：<input type="text" name="name">

  密码：<input type="password" name="password">

  性别：
  <label><input type="radio" name="gender" value="1"> 男</label>
  <label><input type="radio" name="gender" value="2"> 女</label>

  爱好：
  <label><input type="checkbox" name="hobby" value="java"> Java</label>
  <label><input type="checkbox" name="hobby" value="game"> Game</label>

  生日：<input type="date" name="birthday">

  学历：
  <select name="degree">
    <option value="">请选择</option>
    <option value="1">大专</option>
    <option value="2">本科</option>
  </select>

  描述：<textarea name="description"></textarea>

  <input type="hidden" name="id" value="1">
  <input type="reset" value="重置">
  <input type="submit" value="提交">
</form>
```

`label` 可以扩大表单项的可点击范围，提升用户体验。

## 十三、表格

表格用于展示结构化数据，例如员工列表。

### 1. 常见标签

| 标签 | 作用 |
| --- | --- |
| `table` | 表格 |
| `thead` | 表头区域 |
| `tbody` | 表格主体区域 |
| `tr` | 表格行 |
| `th` | 表头单元格，默认加粗居中 |
| `td` | 普通单元格 |

### 2. 表格示例

```html
<table class="table">
  <thead>
    <tr>
      <th>姓名</th>
      <th>性别</th>
      <th>职位</th>
      <th>入职日期</th>
      <th>操作</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>令狐冲</td>
      <td>男</td>
      <td>讲师</td>
      <td>2021-03-15</td>
      <td>
        <button>编辑</button>
        <button>删除</button>
      </td>
    </tr>
  </tbody>
</table>
```

### 3. 表格样式

```css
.table {
  width: 100%;
  border-collapse: collapse;
}

.table td,
.table th {
  border: 1px solid #ddd;
  padding: 8px;
  text-align: center;
}
```

`border-collapse: collapse` 用于合并相邻单元格边框，让表格线条更整洁。

## 十四、Tlias 员工管理页面案例

页面结构：

1. 顶部导航栏
2. 搜索表单区域
3. 表格展示区
4. 底部版权区域
5. 外层容器实现版心居中

### 1. 搜索表单区域

```html
<form class="search-form" action="#" method="post">
  <input type="text" name="name" placeholder="姓名">

  <select name="gender">
    <option value="">性别</option>
    <option value="male">男</option>
    <option value="female">女</option>
  </select>

  <select name="position">
    <option value="">职位</option>
    <option value="班主任">班主任</option>
    <option value="讲师">讲师</option>
    <option value="学工主管">学工主管</option>
    <option value="教研主管">教研主管</option>
    <option value="咨询师">咨询师</option>
  </select>

  <button type="submit">查询</button>
  <button type="reset" class="clear">清空</button>
</form>
```

```css
.search-form {
  display: flex;
  align-items: center;
  padding: 20px;
  background-color: #f9f9f9;
}

.search-form input[type="text"],
.search-form select {
  margin-right: 10px;
  padding: 5px 10px;
  border: 1px solid #ccc;
  border-radius: 4px;
  width: 200px;
}

.search-form button {
  padding: 5px 15px;
  margin-left: 10px;
  background-color: #007bff;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}

.search-form button.clear {
  background-color: #6c757d;
}
```

### 2. 员工表格区域

```html
<table class="table">
  <thead>
    <tr>
      <th>姓名</th>
      <th>性别</th>
      <th>头像</th>
      <th>职位</th>
      <th>入职日期</th>
      <th>最后操作时间</th>
      <th>操作</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>令狐冲</td>
      <td>男</td>
      <td><img src="https://web-framework.oss-cn-hangzhou.aliyuncs.com/2023/1.jpg" alt="令狐冲" class="avatar"></td>
      <td>讲师</td>
      <td>2021-03-15</td>
      <td>2023-07-30T12:00:00Z</td>
      <td>
        <button>编辑</button>
        <button>删除</button>
      </td>
    </tr>
  </tbody>
</table>
```

```css
.avatar {
  width: 30px;
  height: 30px;
  object-fit: cover;
  border-radius: 50%;
}
```

### 3. 页脚版权区域

```html
<footer class="footer">
  <p class="company-name">江苏传智播客教育科技股份有限公司</p>
  <p class="copyright">版权所有 Copyright 2006-2024 All Rights Reserved</p>
</footer>
```

```css
.footer {
  background-color: #c2c0c0;
  color: white;
  text-align: center;
  padding: 10px 0;
  margin-top: 30px;
}

.footer .company-name {
  font-size: 1.1em;
  font-weight: bold;
}

.footer .copyright {
  font-size: 0.9em;
}
```

### 4. 版心居中

```html
<div id="container">
  <!-- 顶栏、表单、表格、页脚 -->
</div>
```

```css
#container {
  width: 80%;
  margin: 0 auto;
}
```

## 十五、常用地址

```text
VS Code 官网：https://code.visualstudio.com

央视新闻案例地址：
https://news.cctv.com/2024/05/15/ARTIflTnFvNMx9nUVc4PA7T2240515.shtml
```

## 十六、速记

- HTML 负责结构，CSS 负责表现，JavaScript 负责行为
- HTML 主体内容写在 `body` 中，浏览器标题写在 `title` 中
- `a` 通过 `href` 指定链接，`target="_blank"` 表示新页面打开
- `img`、`video`、`audio` 都依赖 `src` 指定资源路径
- 相对路径中 `./` 表示当前目录，`../` 表示上一级目录
- CSS 推荐外部样式，页面局部样式可用内部样式，行内样式不利于维护
- 选择器常见有元素选择器、类选择器、ID 选择器、后代选择器、属性选择器
- 盒子模型包含 content、padding、border、margin
- `box-sizing: border-box` 让宽高包含 padding 和 border
- `div` 独占一行，可设宽高；`span` 一行可多个，默认由内容撑开
- `display: flex` 写在父容器上，用于控制子元素排列
- `justify-content` 控制主轴对齐，`align-items` 控制交叉轴对齐
- 表单项要提交数据，必须设置 `name`
- `get` 参数拼接在 URL 后，`post` 参数放在请求体中
- 表格核心结构：`table`、`thead`、`tbody`、`tr`、`th`、`td`
- 版心居中常用 `width` 配合 `margin: 0 auto`
