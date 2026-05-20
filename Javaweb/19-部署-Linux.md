# 19-项目部署：Linux

## 一、主题概览

本章主线：

```text
Linux 概述 -> 常用命令 -> JDK 安装 -> MySQL 安装 -> Nginx 安装 -> 前端部署 -> 后端部署 -> 后台运行
```

核心目标：

- 了解 Linux 发行版和服务器目录结构。
- 掌握项目部署常用命令。
- 能在 Linux 上安装 JDK、MySQL、Nginx。
- 能部署前端静态资源和 Spring Boot 后端 jar。
- 能使用 `nohup` 后台运行服务并查看进程。

## 二、Linux 概述

Linux 是服务器端常用操作系统，JavaWeb 项目部署通常依赖 Linux 环境。

常见发行版：

| 类型 | 示例 |
| --- | --- |
| RedHat 系 | CentOS、Rocky Linux、AlmaLinux |
| Debian 系 | Debian、Ubuntu |

常见目录：

| 目录 | 说明 |
| --- | --- |
| `/` | 根目录 |
| `/root` | root 用户家目录 |
| `/home` | 普通用户家目录 |
| `/usr/local` | 常用于安装第三方软件 |
| `/etc` | 系统配置文件 |
| `/var` | 日志、缓存、运行数据 |
| `/tmp` | 临时文件 |

远程连接通常使用 SSH 工具，例如 FinalShell、Xshell、Termius 等。

## 三、目录操作命令

### 1. ls

`ls` 用于查看目录内容。

```text
ls [-a] [-l] [目录]
```

常用示例：

```text
[root@localhost ~]# ls
app  mysql  nginx

[root@localhost ~]# ls -a
.  ..  .bash_profile  app  mysql  nginx

[root@localhost ~]# ls -l
drwxr-xr-x. 2 root root 4096 May 19 10:00 app
drwxr-xr-x. 5 root root 4096 May 19 10:02 mysql
```

### 2. cd

`cd` 用于切换目录。

```text
cd [目录]
```

示例：

```text
[root@localhost ~]# cd /usr/local
[root@localhost local]# cd ..
[root@localhost usr]# cd ~
[root@localhost ~]#
```

### 3. mkdir

`mkdir` 用于创建目录。

```text
mkdir [-p] dirName
```

- `-p`：递归创建多级目录，父目录不存在时自动创建。

示例：

```text
[root@localhost ~]# mkdir app
[root@localhost ~]# mkdir -p /usr/local/app/logs
```

### 4. rm

`rm` 用于删除文件或目录。

```text
rm [-rf] name
```

- `-r`：递归删除目录。
- `-f`：强制删除，不提示确认。

示例：

```text
[root@localhost ~]# rm hello.txt
[root@localhost ~]# rm -r app
[root@localhost ~]# rm -rf /usr/local/app
```

注意：`rm -rf` 很危险，执行前必须确认路径。

## 四、文件查看命令

### 1. cat

`cat` 用于一次性查看文件内容。

```text
cat [-n] fileName
```

示例：

```text
[root@localhost ~]# cat /etc/profile
... profile content ...
...

[root@localhost ~]# cat -n app.log
     1  server start
     2  request success
```

### 2. more

`more` 用于分页查看大文件。

```text
more fileName
```

常用操作：

| 按键 | 作用 |
| --- | --- |
| 回车 | 向下滚动一行 |
| 空格 | 向下滚动一屏 |
| `b` | 返回上一屏 |
| `q` | 退出 |

### 3. head

`head` 用于查看文件开头内容。

```text
head [-n 行数] fileName
```

示例：

```text
[root@localhost ~]# head -n 5 app.log
line 1
line 2
line 3
line 4
line 5
```

### 4. tail

`tail` 用于查看文件末尾内容，常用于日志。

```text
tail [-f] fileName
```

示例：

```text
[root@localhost app]# tail -20 tlias.log
2026-05-19 10:00:01 INFO server started
2026-05-19 10:00:05 INFO request /emps

[root@localhost app]# tail -f tlias.log
2026-05-19 10:00:01 INFO server started
```

`tail -f` 会持续监听文件新增内容，适合看服务运行日志。

## 五、复制、移动、压缩

### 1. cp

`cp` 用于复制文件或目录。

```text
cp [-r] source dest
```

示例：

```text
[root@localhost demo]# cp hello.txt backup.txt
[root@localhost demo]# cp hello.txt /usr/local/app/
[root@localhost demo]# cp -r dist /usr/local/nginx/html
```

复制目录时必须加 `-r`。

### 2. mv

`mv` 用于移动或重命名。

```text
mv source dest
```

示例：

```text
[root@localhost demo]# mv hello.txt hi.txt
[root@localhost demo]# mv hi.txt /usr/local/app/
[root@localhost demo]# mv mysql-8.0.30-linux-glibc2.12-x86_64 /usr/local/mysql
```

如果目标是已存在目录，表示移动；否则通常表示重命名。

### 3. tar

`tar` 用于打包、解包、压缩、解压。

```text
tar [-zcxvf] fileName [files]
```

参数：

| 参数 | 作用 |
| --- | --- |
| `-z` | 使用 gzip 压缩或解压 |
| `-c` | 创建包 |
| `-x` | 解包 |
| `-v` | 显示过程 |
| `-f` | 指定文件名 |

示例：

```text
[root@localhost demo]# tar -cvf hello.tar ./*
[root@localhost demo]# tar -zcvf hello.tar.gz ./*
[root@localhost demo]# tar -xvf hello.tar
[root@localhost demo]# tar -zxvf hello.tar.gz -C /usr/local
```

## 六、vim 编辑器

安装：

```bash
yum install vim
```

打开文件：

```bash
vim /etc/profile
```

三种模式：

| 模式 | 说明 |
| --- | --- |
| 命令模式 | 默认模式，可复制、删除、进入其他模式 |
| 插入模式 | 编辑文本，按 `i` 进入 |
| 底行模式 | 保存、退出、搜索等，按 `:` 进入 |

常用操作：

| 操作 | 说明 |
| --- | --- |
| `i` | 进入插入模式 |
| `Esc` | 回到命令模式 |
| `:wq` | 保存并退出 |
| `:q!` | 不保存强制退出 |
| `/关键字` | 搜索 |

## 七、查找命令

### 1. find

`find` 用于按条件查找文件。

```text
find dirName -option fileName
```

示例：

```text
[root@localhost app]# find . -name "*.java"
./src/main/java/com/itheima/App.java

[root@localhost /]# find /usr/local -name "*.jar"
/usr/local/app/tlias-web-management-0.0.1-SNAPSHOT.jar
```

### 2. grep

`grep` 用于从文件中查找文本。

```text
grep [选项] word fileName
```

常用选项：

| 选项 | 作用 |
| --- | --- |
| `-i` | 忽略大小写 |
| `-n` | 显示行号 |
| `-A5` | 显示匹配行及后 5 行 |
| `-B5` | 显示匹配行及前 5 行 |

示例：

```text
[root@localhost app]# grep -n "ERROR" tlias.log
18:ERROR database connection failed

[root@localhost app]# ps -ef | grep tlias
root  12345  1  0 10:00 ?  00:00:03 java -jar tlias.jar
```

## 八、安装 JDK

### 1. 解压 JDK

```bash
tar -zxvf jdk-21_linux-x64_bin.tar.gz -C /usr/local/
```

课程示例配置路径为：

```text
/usr/local/jdk-17.0.10
```

### 2. 配置环境变量

编辑 `/etc/profile`：

```bash
vim /etc/profile
```

追加：

```bash
export JAVA_HOME=/usr/local/jdk-17.0.10
export PATH=$JAVA_HOME/bin:$PATH
```

重新加载：

```bash
source /etc/profile
```

验证：

```bash
java -version
```

## 九、安装 MySQL

### 1. 检查并卸载旧依赖

```bash
rpm -qa | grep mysql
rpm -qa | grep mariadb
rpm -e --nodeps mariadb-libs-5.5.60-1.el7_5.x86_64
```

### 2. 解压并移动

```bash
tar -xvf mysql-8.0.30-linux-glibc2.12-x86_64.tar.xz
mv mysql-8.0.30-linux-glibc2.12-x86_64 /usr/local/mysql
cd /usr/local/mysql
```

### 3. 配置环境变量

`/etc/profile` 追加：

```bash
export MYSQL_HOME=/usr/local/mysql
export PATH=$MYSQL_HOME/bin:$PATH
```

生效：

```bash
source /etc/profile
```

### 4. 初始化服务

```bash
cp /usr/local/mysql/support-files/mysql.server /etc/init.d/mysql
chkconfig --add mysql

groupadd mysql
useradd -r -g mysql -s /bin/false mysql

mysqld --initialize --user=mysql --basedir=/usr/local/mysql --datadir=/usr/local/mysql/data
```

初始化后会生成临时 root 密码，需要保存。

### 5. 启动并登录

```bash
systemctl start mysql
mysql -uroot -p
```

修改 root 密码示例：

```sql
ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY '1234';
```

### 6. 防火墙开放端口

开放 3306：

```bash
firewall-cmd --zone=public --add-port=3306/tcp --permanent
firewall-cmd --reload
firewall-cmd --zone=public --list-ports
```

或停止防火墙：

```bash
systemctl stop firewalld
```

## 十、安装 Nginx

### 1. 安装依赖

```bash
yum install -y pcre pcre-devel zlib zlib-devel openssl openssl-devel
yum install -y gcc-c++
```

### 2. 编译安装

```bash
tar -zxvf nginx-1.20.2.tar.gz
cd nginx-1.20.2
./configure --prefix=/usr/local/nginx
make
make install
```

### 3. 启动 Nginx

```bash
cd /usr/local/nginx/
sbin/nginx
```

常用命令：

```bash
sbin/nginx
sbin/nginx -s reload
sbin/nginx -s stop
```

查看进程：

```bash
ps -ef | grep nginx
```

## 十一、项目部署

### 1. 前端项目部署

步骤：

1. 打包前端项目得到静态资源。
2. 删除 Nginx `html` 目录中的默认文件。
3. 上传前端静态资源到 `/usr/local/nginx/html`。
4. 上传或修改 `nginx.conf`。
5. 重载 Nginx。

```bash
cd /usr/local/nginx
rm -rf html/*
sbin/nginx -s reload
```

### 2. 后端项目配置

部署到 Linux 后，后端 `application.yml` 要改为 Linux 环境的 MySQL 地址：

```yaml
spring:
  datasource:
    driver-class-name: com.mysql.cj.jdbc.Driver
    url: jdbc:mysql://192.168.100.128:3306/tlias
    username: root
    password: 1234
```

OSS 等外部服务配置也要确认生产环境可用。

### 3. 后端打包部署

本地或服务器执行 Maven 打包，生成 jar。

服务器创建目录：

```bash
mkdir -p /usr/local/app
```

上传 jar 后启动：

```bash
cd /usr/local/app
java -jar tlias-web-management-0.0.1-SNAPSHOT.jar
```

### 4. 配置 OSS 环境变量

如果程序从系统环境变量读取 OSS 密钥，可在 `/etc/profile` 中配置：

```bash
export OSS_ACCESS_KEY_ID=你的AccessKeyId
export OSS_ACCESS_KEY_SECRET=你的AccessKeySecret
```

生效：

```bash
source /etc/profile
```

注意：真实密钥不要写入公开笔记、代码仓库或镜像。

### 5. 后台运行

直接执行 `java -jar` 会占用当前终端，关闭终端后程序也可能退出。使用 `nohup` 后台运行：

```bash
nohup java -jar tlias-web-management-0.0.1-SNAPSHOT.jar &> tlias.log &
```

说明：

| 写法 | 作用 |
| --- | --- |
| `nohup` | 不挂断运行 |
| `&` | 后台运行 |
| `&> tlias.log` | 标准输出和错误输出都写入日志 |

查看日志：

```bash
tail -f tlias.log
```

查看进程：

```bash
ps -ef | grep tlias
```

停止进程：

```bash
kill -9 进程号
```

## 十二、部署检查清单

- JDK：`java -version` 能正常输出。
- MySQL：服务已启动，账号密码正确，数据库已导入。
- 防火墙：后端端口、MySQL 端口、Nginx 端口按需开放。
- Nginx：静态资源路径正确，配置重载成功。
- 后端配置：数据库地址、OSS 环境变量、端口正确。
- 后端进程：`ps -ef | grep tlias` 能看到 Java 进程。
- 日志：`tail -f tlias.log` 无启动失败异常。

## 十三、速记

- 第三方软件常安装到 `/usr/local`。
- 查看日志常用 `tail -f xxx.log`。
- 查进程常用 `ps -ef | grep 关键字`。
- 解压 `.tar.gz` 常用 `tar -zxvf 文件 -C 目录`。
- 配环境变量后必须 `source /etc/profile`。
- MySQL 远程连不上时先查账号权限、防火墙和 3306 端口。
- Nginx 静态资源放在 `html` 目录，配置改完用 `sbin/nginx -s reload`。
- Spring Boot 部署核心命令：`java -jar xxx.jar`。
- 后台运行核心命令：`nohup java -jar xxx.jar &> app.log &`。
