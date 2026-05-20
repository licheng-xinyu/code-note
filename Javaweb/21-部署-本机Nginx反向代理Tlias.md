# 21-项目部署：本机 Nginx 反向代理 Tlias

## 一、部署目标

本篇记录如何把当前目录中的 Tlias 项目部署到本机：

```text
vue-tlias-management     前端 Vue 项目，打包后交给 Nginx 访问
tlias-web-management     后端 Spring Boot 项目，运行在 8080 端口
tlias.sql                MySQL 初始化脚本
```

最终访问方式：

```text
浏览器访问：http://localhost
前端端口：80，由 Nginx 提供静态资源
后端端口：8080，由 Spring Boot 提供接口
接口转发：http://localhost/api/**  ->  http://localhost:8080/**
数据库：MySQL，本机 tlias 库
```

整体结构：

```text
浏览器
  |
  | http://localhost
  v
Nginx :80
  |-- /                 -> 前端 dist 静态资源
  |-- /api/login        -> 反向代理到 http://127.0.0.1:8080/login
  |-- /api/emps         -> 反向代理到 http://127.0.0.1:8080/emps
  |-- /api/depts        -> 反向代理到 http://127.0.0.1:8080/depts
  |
  v
Spring Boot :8080
  |
  v
MySQL :3306 / tlias
```

## 二、准备环境

### 1. 必备软件

本机需要先安装：

| 软件 | 作用 | 建议版本 |
| --- | --- | --- |
| JDK | 运行和打包 Spring Boot | JDK 17 |
| Maven | 后端打包 | 3.8+ |
| Node.js | 前端依赖安装和打包 | 16+ 或 18+ |
| MySQL | 数据库 | 8.x |
| Nginx | 前端静态资源服务和反向代理 | 1.20+ |

检查命令：

```bash
java -version
mvn -v
node -v
npm -v
mysql --version
nginx -v
```

### 2. 进入项目根目录

当前项目根目录下应能看到这三个内容：

```bash
ls
```

```text
tlias-web-management
vue-tlias-management
tlias.sql
```

后续命令默认都在这个项目根目录执行。

## 三、初始化数据库

### 1. 确认后端数据库配置

后端配置文件：

```text
tlias-web-management/src/main/resources/application.yml
```

当前数据库连接配置为：

```yaml
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/tlias
    driver-class-name: com.mysql.cj.jdbc.Driver
    username: root
    password: 1234
```

也就是说：

| 配置项 | 当前值 |
| --- | --- |
| 数据库地址 | `localhost:3306` |
| 数据库名 | `tlias` |
| 用户名 | `root` |
| 密码 | `1234` |

如果你的本机 MySQL root 密码不是 `1234`，需要修改 `application.yml` 中的 `spring.datasource.password`。

### 2. 导入 SQL

`tlias.sql` 中已经包含：

```sql
CREATE DATABASE IF NOT EXISTS `tlias`;
USE `tlias`;
```

所以可以直接导入：

```bash
mysql -uroot -p < tlias.sql
```

输入 MySQL 密码后等待执行完成。

如果 MySQL root 密码就是项目配置里的 `1234`，也可以写成：

```bash
mysql -uroot -p1234 < tlias.sql
```

### 3. 验证数据库

进入 MySQL：

```bash
mysql -uroot -p
```

执行：

```sql
SHOW DATABASES;
USE tlias;
SHOW TABLES;
SELECT id, username, password, name FROM emp LIMIT 5;
```

能看到 `emp`、`dept`、`clazz`、`student` 等表，说明数据库导入成功。

SQL 中可用于登录的账号示例：

```text
用户名：songjiang
密码：123456
```

## 四、打包后端

### 1. 进入后端目录

```bash
cd tlias-web-management
```

### 2. Maven 打包

```bash
mvn clean package -DskipTests
```

打包成功后，会生成 jar 文件：

```text
tlias-web-management/target/tlias-web-management-0.0.1-SNAPSHOT.jar
```

### 3. 启动后端

前台启动：

```bash
java -jar target/tlias-web-management-0.0.1-SNAPSHOT.jar
```

看到类似日志说明后端启动成功：

```text
Tomcat started on port 8080
Started TliasWebManagementApplication
```

如果想指定端口，也可以加参数：

```bash
java -jar target/tlias-web-management-0.0.1-SNAPSHOT.jar --server.port=8080
```

### 4. 后台启动

macOS / Linux：

```bash
nohup java -jar target/tlias-web-management-0.0.1-SNAPSHOT.jar --server.port=8080 > tlias.log 2>&1 &
```

查看日志：

```bash
tail -f tlias.log
```

查看 8080 端口：

```bash
lsof -i :8080
```

停止后端：

```bash
kill -9 进程ID
```

Windows PowerShell 可以前台启动：

```powershell
java -jar target\tlias-web-management-0.0.1-SNAPSHOT.jar --server.port=8080
```

### 5. 验证后端接口

重新打开一个终端，执行：

```bash
curl -X POST http://localhost:8080/login \
  -H "Content-Type: application/json" \
  -d '{"username":"songjiang","password":"123456"}'
```

如果返回 JSON，并且包含 token，说明后端接口和数据库都正常。

## 五、打包前端

### 1. 确认前端请求路径

前端请求封装文件：

```text
vue-tlias-management/src/utils/request.js
```

当前配置为：

```js
const request = axios.create({
  baseURL: '/api',
  timeout: 600000
})
```

这表示前端生产环境会请求：

```text
/api/login
/api/emps
/api/depts
/api/clazzs
/api/students
```

因此前端代码不需要改成 `http://localhost:8080`，只需要让 Nginx 把 `/api/` 代理到后端即可。

注意：

```text
vue-tlias-management/vite.config.js 中的 server.proxy 只在 npm run dev 开发环境生效。
项目打包部署到 Nginx 后，真正负责反向代理的是 Nginx 配置。
```

### 2. 进入前端目录

从项目根目录执行：

```bash
cd vue-tlias-management
```

### 3. 安装依赖

如果是第一次打包：

```bash
npm install
```

如果已有 `package-lock.json`，也可以使用：

```bash
npm ci
```

### 4. 打包

```bash
npm run build
```

打包成功后，会生成：

```text
vue-tlias-management/dist
```

`dist` 目录就是要部署到 Nginx 的前端静态资源。

## 六、配置 Nginx

### 1. 找到 Nginx 配置文件

macOS Homebrew 常见路径：

```text
/opt/homebrew/etc/nginx/nginx.conf
```

Intel Mac Homebrew 常见路径：

```text
/usr/local/etc/nginx/nginx.conf
```

Linux 常见路径：

```text
/etc/nginx/nginx.conf
/etc/nginx/conf.d/default.conf
```

Windows 解压版常见路径：

```text
nginx安装目录/conf/nginx.conf
```

可以用下面命令查看 Nginx 实际加载的配置：

```bash
nginx -t
```

### 2. 准备前端部署目录

建议把前端 `dist` 复制到一个固定目录。

macOS / Linux 示例：

```bash
sudo mkdir -p /usr/local/nginx/html
sudo rm -rf /usr/local/nginx/html/*
sudo cp -R vue-tlias-management/dist/* /usr/local/nginx/html/
```

如果你不想复制，也可以直接把 Nginx 的 `root` 指向项目里的 `dist` 目录，例如：

```text
/Users/vermont/Downloads/资料/14. 后端Web进阶(SpringBoot原理&Maven高级)/代码/02. 完整的Tlias的代码/vue-tlias-management/dist
```

但路径里有中文和空格时，Nginx 配置和权限更容易出问题，所以更推荐复制到 Nginx 默认静态目录 `/usr/local/nginx/html`。

Windows 示例：

```text
D:/tlias/html
```

把 `vue-tlias-management/dist` 目录中的所有文件复制进去即可。

### 3. 配置 server

在 Nginx 配置文件的 `http { ... }` 内添加或修改一个 `server`：

```nginx
server {
    listen 80;
    server_name localhost;

    client_max_body_size 100m;

    root /usr/local/nginx/html;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }

    location /api/ {
        proxy_pass http://127.0.0.1:8080/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_connect_timeout 60s;
        proxy_read_timeout 600s;
        proxy_send_timeout 600s;
    }
}
```

关键点说明：

| 配置 | 作用 |
| --- | --- |
| `listen 80` | Nginx 监听本机 80 端口 |
| `root /usr/local/nginx/html` | 指向前端打包后的静态资源 |
| `try_files $uri $uri/ /index.html` | 支持 Vue history 路由刷新，例如 `/login`、`/emp` |
| `location /api/` | 匹配前端所有接口请求 |
| `proxy_pass http://127.0.0.1:8080/` | 把 `/api/login` 转发成后端 `/login` |
| `client_max_body_size 100m` | 配合后端上传大小限制，避免上传文件被 Nginx 拦截 |

特别注意 `proxy_pass` 最后的 `/`：

```nginx
location /api/ {
    proxy_pass http://127.0.0.1:8080/;
}
```

这样：

```text
前端请求：http://localhost/api/login
后端收到：http://127.0.0.1:8080/login
```

如果写成：

```nginx
proxy_pass http://127.0.0.1:8080;
```

后端可能收到 `/api/login`，而当前后端实际接口是 `/login`，会导致 404。

### 4. Windows 的 root 示例

Windows 路径建议使用 `/`：

```nginx
server {
    listen 80;
    server_name localhost;

    client_max_body_size 100m;

    root D:/tlias/html;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }

    location /api/ {
        proxy_pass http://127.0.0.1:8080/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

## 七、启动和重载 Nginx

### 1. 检查配置

```bash
nginx -t
```

如果看到：

```text
syntax is ok
test is successful
```

说明配置语法正确。

### 2. 启动 Nginx

macOS Homebrew：

```bash
brew services start nginx
```

或者：

```bash
sudo nginx
```

Linux：

```bash
sudo systemctl start nginx
```

Windows：

```powershell
cd nginx安装目录
start nginx
```

### 3. 重载 Nginx

修改配置后不要直接反复启动，应该重载：

macOS / Linux：

```bash
sudo nginx -s reload
```

Linux systemd：

```bash
sudo systemctl reload nginx
```

Windows：

```powershell
nginx -s reload
```

### 4. 查看 80 端口占用

macOS / Linux：

```bash
sudo lsof -i :80
```

Windows：

```powershell
netstat -ano | findstr :80
```

如果 80 端口已经被其他程序占用，需要先停止占用程序，或者临时把 Nginx 改成其他端口，例如 `listen 8081;`。

## 八、完整启动顺序

推荐按这个顺序启动：

```text
1. 启动 MySQL
2. 导入 tlias.sql
3. 打包并启动后端 Spring Boot，确认 8080 正常
4. 打包前端，复制 dist 到 Nginx root 目录
5. 配置并启动 Nginx，确认 80 正常
6. 浏览器访问 http://localhost
```

对应命令汇总：

```bash
# 1. 导入数据库
mysql -uroot -p < tlias.sql

# 2. 打包后端
cd tlias-web-management
mvn clean package -DskipTests

# 3. 启动后端
java -jar target/tlias-web-management-0.0.1-SNAPSHOT.jar --server.port=8080

# 4. 新开终端，回到项目根目录，打包前端
cd vue-tlias-management
npm install
npm run build

# 5. 复制前端资源
cd ..
sudo mkdir -p /usr/local/nginx/html
sudo rm -rf /usr/local/nginx/html/*
sudo cp -R vue-tlias-management/dist/* /usr/local/nginx/html/

# 6. 检查并重载 Nginx
sudo nginx -t
sudo nginx -s reload
```

## 九、访问验证

### 1. 验证前端页面

浏览器访问：

```text
http://localhost
```

如果能看到 Tlias 登录页，说明 Nginx 静态资源部署成功。

也可以直接访问：

```text
http://localhost/login
http://localhost/emp
```

如果刷新页面不 404，说明 `try_files` 配置正确。

### 2. 验证 Nginx 反向代理

执行：

```bash
curl -X POST http://localhost/api/login \
  -H "Content-Type: application/json" \
  -d '{"username":"songjiang","password":"123456"}'
```

如果能返回登录结果，说明：

```text
浏览器/Nginx -> /api/login -> Spring Boot /login -> MySQL
```

这条链路已经打通。

### 3. 登录系统

浏览器访问：

```text
http://localhost
```

登录：

```text
用户名：songjiang
密码：123456
```

登录成功后，可以测试：

```text
部门管理
员工管理
班级管理
学员管理
数据统计
```

## 十、常见问题

### 1. 访问 http://localhost 显示 404

排查：

```bash
nginx -t
sudo lsof -i :80
ls /usr/local/nginx/html
```

确认：

```text
1. Nginx 是否启动
2. 80 端口是否被 Nginx 占用
3. root 目录是否真的有 index.html
4. root 路径是否写错
```

### 2. 刷新 /login 或 /emp 页面 404

原因：

```text
前端使用 createWebHistory()，浏览器刷新时会直接请求 /login 或 /emp。
Nginx 如果不回退到 index.html，就会当成真实文件路径查找，最终 404。
```

解决：

```nginx
location / {
    try_files $uri $uri/ /index.html;
}
```

### 3. 页面能打开，但登录请求 404

重点检查 Nginx 反向代理：

```nginx
location /api/ {
    proxy_pass http://127.0.0.1:8080/;
}
```

确认后端真实登录接口是：

```text
POST http://localhost:8080/login
```

前端请求是：

```text
POST http://localhost/api/login
```

Nginx 应该把 `/api/login` 转成 `/login`。

### 4. 页面能打开，但登录请求 502

502 通常表示 Nginx 找不到后端服务。

排查：

```bash
lsof -i :8080
curl http://localhost:8080/depts
```

确认：

```text
1. Spring Boot 是否已启动
2. 后端是否运行在 8080
3. Nginx proxy_pass 是否写成了 http://127.0.0.1:8080/
```

### 5. 后端启动失败，提示数据库连接失败

排查：

```bash
mysql -uroot -p
```

进入 MySQL 后：

```sql
SHOW DATABASES;
USE tlias;
SHOW TABLES;
```

确认：

```text
1. MySQL 是否启动
2. tlias.sql 是否导入
3. application.yml 中的 username/password 是否和本机 MySQL 一致
4. MySQL 端口是否为 3306
```

### 6. 80 端口启动失败

macOS / Linux 中，监听 80 端口通常需要管理员权限：

```bash
sudo nginx
sudo nginx -s reload
```

如果仍然失败，查看端口占用：

```bash
sudo lsof -i :80
```

### 7. 上传文件失败

后端配置中允许：

```yaml
spring:
  servlet:
    multipart:
      max-file-size: 10MB
      max-request-size: 100MB
```

Nginx 也需要配置：

```nginx
client_max_body_size 100m;
```

如果不配置，较大的上传请求可能会被 Nginx 拦截。

## 十一、部署后的目录建议

本机可以按下面方式整理：

```text
/usr/local/tlias
  |-- html/       前端 dist 静态资源
  |-- app/        后端 jar
  |-- logs/       后端日志
```

示例：

```bash
sudo mkdir -p /usr/local/tlias/app /usr/local/tlias/logs
sudo cp tlias-web-management/target/tlias-web-management-0.0.1-SNAPSHOT.jar /usr/local/tlias/app/
```

后台运行：

```bash
cd /usr/local/tlias/app
nohup java -jar tlias-web-management-0.0.1-SNAPSHOT.jar --server.port=8080 > /usr/local/tlias/logs/tlias.log 2>&1 &
```

查看日志：

```bash
tail -f /usr/local/tlias/logs/tlias.log
```

## 十二、最终检查清单

部署完成后，逐项确认：

```text
[ ] MySQL 已启动
[ ] tlias.sql 已导入
[ ] application.yml 数据库账号密码正确
[ ] 后端 jar 已打包
[ ] 后端 8080 已启动
[ ] 前端 npm run build 成功
[ ] dist 已复制到 Nginx root 目录
[ ] Nginx listen 80
[ ] Nginx location / 使用 try_files 回退 index.html
[ ] Nginx location /api/ 代理到 http://127.0.0.1:8080/
[ ] nginx -t 检查通过
[ ] http://localhost 能打开登录页
[ ] http://localhost/api/login 能通过 Nginx 调到后端
[ ] 使用 songjiang / 123456 能登录系统
```

## 十三、执行步骤

下面是一套可以直接照着执行的本机部署步骤，默认以 macOS / Linux 环境为例，项目根目录为：

```bash
/Users/vermont/Downloads/资料/14. 后端Web进阶(SpringBoot原理&Maven高级)/代码/02. 完整的Tlias的代码
```

如果你的项目目录不同，先切换到自己的项目根目录即可。

### 第 1 步：检查基础环境

进入项目根目录：

```bash
cd "/Users/vermont/Downloads/资料/14. 后端Web进阶(SpringBoot原理&Maven高级)/代码/02. 完整的Tlias的代码"
```

检查必备软件：

```bash
java -version
mvn -v
node -v
npm -v
mysql --version
nginx -v
```

再确认项目目录完整：

```bash
ls
```

应能看到：

```text
tlias-web-management
vue-tlias-management
tlias.sql
```

### 第 2 步：初始化 MySQL 数据库

先确认 MySQL 已启动，然后在项目根目录执行：

```bash
mysql -uroot -p < tlias.sql
```

如果本机 MySQL 的 root 密码就是 `1234`，也可以执行：

```bash
mysql -uroot -p1234 < tlias.sql
```

验证数据库：

```bash
mysql -uroot -p
```

进入 MySQL 后执行：

```sql
SHOW DATABASES;
USE tlias;
SHOW TABLES;
SELECT id, username, password, name FROM emp LIMIT 5;
```

如果能看到 `emp`、`dept`、`clazz`、`student` 等表，说明数据库准备完成。

### 第 3 步：确认后端数据库密码

打开后端配置文件：

```text
tlias-web-management/src/main/resources/application.yml
```

确认数据库配置：

```yaml
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/tlias
    username: root
    password: 1234
```

如果你的 MySQL 密码不是 `1234`，把 `password` 改成本机真实密码。

### 第 4 步：打包后端项目

在项目根目录执行：

```bash
cd tlias-web-management
mvn clean package -DskipTests
```

打包成功后应生成：

```text
tlias-web-management/target/tlias-web-management-0.0.1-SNAPSHOT.jar
```

### 第 5 步：启动后端服务

继续在 `tlias-web-management` 目录中执行：

```bash
java -jar target/tlias-web-management-0.0.1-SNAPSHOT.jar --server.port=8080
```

看到类似日志表示启动成功：

```text
Tomcat started on port 8080
Started TliasWebManagementApplication
```

此终端需要保持运行，不要关闭。

### 第 6 步：验证后端接口

新开一个终端，回到项目根目录：

```bash
cd "/Users/vermont/Downloads/资料/14. 后端Web进阶(SpringBoot原理&Maven高级)/代码/02. 完整的Tlias的代码"
```

执行登录接口测试：

```bash
curl -X POST http://localhost:8080/login \
  -H "Content-Type: application/json" \
  -d '{"username":"songjiang","password":"123456"}'
```

如果返回 JSON，并且包含登录 token，说明后端、数据库已经连通。

### 第 7 步：打包前端项目

在新终端中继续执行：

```bash
cd vue-tlias-management
npm install
npm run build
```

打包成功后应生成：

```text
vue-tlias-management/dist
```

### 第 8 步：复制前端文件到 Nginx 目录

回到项目根目录：

```bash
cd ..
```

创建 Nginx 静态资源目录，并复制前端打包结果：

```bash
sudo mkdir -p /usr/local/nginx/html
sudo rm -rf /usr/local/nginx/html/*
sudo cp -R vue-tlias-management/dist/* /usr/local/nginx/html/
```

验证复制结果：

```bash
ls /usr/local/nginx/html
```

应能看到：

```text
index.html
assets
favicon.ico
```

### 第 9 步：修改 Nginx 配置

先找到 Nginx 实际配置文件：

```bash
nginx -t
```

macOS Homebrew 常见配置路径是：

```text
/opt/homebrew/etc/nginx/nginx.conf
```

在 `http { ... }` 中添加或修改下面的 `server`：

```nginx
server {
    listen 80;
    server_name localhost;

    client_max_body_size 100m;

    root /usr/local/nginx/html;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }

    location /api/ {
        proxy_pass http://127.0.0.1:8080/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_connect_timeout 60s;
        proxy_read_timeout 600s;
        proxy_send_timeout 600s;
    }
}
```

保存后检查配置：

```bash
sudo nginx -t
```

如果看到 `syntax is ok` 和 `test is successful`，说明配置正确。

### 第 10 步：启动或重载 Nginx

如果 Nginx 还没有启动：

```bash
sudo nginx
```

如果 Nginx 已经启动，只需要重载配置：

```bash
sudo nginx -s reload
```

查看 80 端口：

```bash
sudo lsof -i :80
```

能看到 Nginx 进程，说明 Nginx 已经监听本机 80 端口。

### 第 11 步：验证完整访问链路

验证前端页面：

```bash
curl -I http://localhost
```

如果返回 `HTTP/1.1 200 OK`，说明 Nginx 静态资源访问正常。

验证 Nginx 反向代理：

```bash
curl -X POST http://localhost/api/login \
  -H "Content-Type: application/json" \
  -d '{"username":"songjiang","password":"123456"}'
```

如果返回登录结果，说明下面这条链路已经打通：

```text
浏览器 -> Nginx :80 -> /api/login -> Spring Boot :8080 -> MySQL :3306
```

最后打开浏览器访问：

```text
http://localhost
```

使用下面账号登录：

```text
用户名：songjiang
密码：123456
```

### 第 12 步：后台方式运行后端

如果不想让后端一直占用前台终端，可以先停止前台运行的 Spring Boot，然后改为后台启动。

进入后端目录：

```bash
cd "/Users/vermont/Downloads/资料/14. 后端Web进阶(SpringBoot原理&Maven高级)/代码/02. 完整的Tlias的代码/tlias-web-management"
```

后台启动：

```bash
nohup java -jar target/tlias-web-management-0.0.1-SNAPSHOT.jar --server.port=8080 > tlias.log 2>&1 &
```

查看日志：

```bash
tail -f tlias.log
```

查看后端进程：

```bash
lsof -i :8080
```

停止后端：

```bash
kill -9 进程ID
```

### 第 13 步：日常重新部署

后续如果前端代码有变化，只需要重新打包并复制 `dist`：

```bash
cd "/Users/vermont/Downloads/资料/14. 后端Web进阶(SpringBoot原理&Maven高级)/代码/02. 完整的Tlias的代码/vue-tlias-management"
npm run build
cd ..
sudo rm -rf /usr/local/nginx/html/*
sudo cp -R vue-tlias-management/dist/* /usr/local/nginx/html/
sudo nginx -s reload
```

如果后端代码有变化，只需要重新打包并重启后端：

```bash
cd "/Users/vermont/Downloads/资料/14. 后端Web进阶(SpringBoot原理&Maven高级)/代码/02. 完整的Tlias的代码/tlias-web-management"
mvn clean package -DskipTests
lsof -i :8080
kill -9 进程ID
nohup java -jar target/tlias-web-management-0.0.1-SNAPSHOT.jar --server.port=8080 > tlias.log 2>&1 &
```
