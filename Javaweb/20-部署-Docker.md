# 20-项目部署：Docker

## 一、主题概览

本章主线：

```text
Docker 快速部署 MySQL -> 镜像与容器 -> 常用命令 -> 数据卷 -> Dockerfile -> 网络 -> 部署 Tlias -> Docker Compose
```

核心目标：

- 理解镜像、容器、镜像仓库的关系。
- 掌握 Docker 常用命令。
- 掌握数据卷和目录挂载。
- 能编写 Dockerfile 构建 Java 应用镜像。
- 能用 Docker 网络让容器互联。
- 能用 Docker Compose 一键部署 MySQL、后端、Nginx。

## 二、Docker 快速入门

传统部署软件需要下载安装包、安装依赖、修改配置、初始化服务。Docker 把应用及其运行环境一起打包成镜像，再由镜像创建容器运行。

核心概念：

| 概念 | 说明 |
| --- | --- |
| 镜像 `image` | 应用及运行环境的只读模板 |
| 容器 `container` | 镜像运行后的实例 |
| 镜像仓库 `registry` | 存储和分发镜像的服务 |
| DockerHub | Docker 官方公共镜像仓库 |

部署 MySQL 示例：

```bash
docker run -d \
  --name mysql \
  -p 3306:3306 \
  -e TZ=Asia/Shanghai \
  -e MYSQL_ROOT_PASSWORD=123 \
  mysql:8
```

参数说明：

| 参数 | 作用 |
| --- | --- |
| `docker run` | 创建并运行容器 |
| `-d` | 后台运行 |
| `--name mysql` | 指定容器名称 |
| `-p 3306:3306` | 宿主机端口映射到容器端口 |
| `-e` | 设置环境变量 |
| `mysql:8` | 使用的镜像名称和版本 |

## 三、Docker 常用命令

### 1. 镜像命令

| 命令 | 作用 |
| --- | --- |
| `docker pull 镜像名:版本` | 拉取镜像 |
| `docker images` | 查看本地镜像 |
| `docker rmi 镜像名或ID` | 删除镜像 |
| `docker save` | 保存镜像为压缩文件 |
| `docker load` | 从压缩文件加载镜像 |
| `docker build -t 镜像名 .` | 根据 Dockerfile 构建镜像 |

示例：

```text
[root@localhost ~]# docker pull nginx:1.20.2
1.20.2: Pulling from library/nginx
...
Status: Downloaded newer image for nginx:1.20.2

[root@localhost ~]# docker images
REPOSITORY   TAG      IMAGE ID       CREATED        SIZE
nginx        1.20.2   50fe74b50e0d   2 years ago    142MB
mysql        8        3218b38490ce   2 months ago   591MB
```

### 2. 容器命令

| 命令 | 作用 |
| --- | --- |
| `docker run` | 创建并运行容器 |
| `docker ps` | 查看运行中的容器 |
| `docker ps -a` | 查看所有容器 |
| `docker stop 容器` | 停止容器 |
| `docker start 容器` | 启动容器 |
| `docker restart 容器` | 重启容器 |
| `docker rm 容器` | 删除容器 |
| `docker rm -f 容器` | 强制删除运行中的容器 |
| `docker logs 容器` | 查看日志 |
| `docker exec -it 容器 bash` | 进入容器 |
| `docker inspect 容器` | 查看容器详情 |

示例：

```bash
docker run -d --name nginx -p 80:80 nginx:1.20.2
docker ps
docker logs nginx
docker exec -it nginx bash
docker stop nginx
docker start nginx
docker rm -f nginx
```

格式化查看容器：

```bash
docker ps --format "table {{.ID}}\t{{.Image}}\t{{.Ports}}\t{{.Status}}\t{{.Names}}"
```

### 3. 开机自启

Docker 服务开机自启：

```bash
systemctl enable docker
```

容器开机自启：

```bash
docker update --restart=always mysql
```

## 四、数据卷

### 1. 为什么需要数据卷

容器内部文件随容器生命周期变化，如果删除容器，容器内数据可能丢失。数据库数据、Nginx 配置和静态资源应与容器解耦。

数据卷 `volume` 是容器目录与宿主机目录之间的映射桥梁。

```text
容器内目录 <-> Docker 数据卷 <-> 宿主机目录
```

### 2. 数据卷命令

| 命令 | 作用 |
| --- | --- |
| `docker volume create 名称` | 创建数据卷 |
| `docker volume ls` | 查看数据卷 |
| `docker volume inspect 名称` | 查看数据卷详情 |
| `docker volume rm 名称` | 删除数据卷 |
| `docker volume prune` | 清理未使用数据卷 |

示例：

```bash
docker volume create html
docker volume ls
docker volume inspect html
```

数据卷默认目录类似：

```text
/var/lib/docker/volumes/html/_data
```

### 3. 挂载数据卷

将数据卷挂载到 Nginx 静态资源目录：

```bash
docker run -d \
  --name nginx \
  -p 80:80 \
  -v html:/usr/share/nginx/html \
  nginx:1.20.2
```

说明：

```text
html                       数据卷名称
/usr/share/nginx/html      容器内目录
```

### 4. 挂载宿主机目录或文件

语法：

```text
-v 本地目录:容器内目录
-v 本地文件:容器内文件
```

注意：

- 本地目录或文件必须以 `/` 或 `./` 开头。
- `-v mysql:/var/lib/mysql` 会被识别为数据卷。
- `-v ./mysql:/var/lib/mysql` 会被识别为当前目录下的 `mysql` 目录。

MySQL 挂载示例：

```bash
docker run -d \
  --name mysql \
  -p 3306:3306 \
  -e TZ=Asia/Shanghai \
  -e MYSQL_ROOT_PASSWORD=123 \
  -v /root/mysql/data:/var/lib/mysql \
  -v /root/mysql/init:/docker-entrypoint-initdb.d \
  -v /root/mysql/conf:/etc/mysql/conf.d \
  mysql:8
```

挂载目录说明：

| 宿主机目录 | 容器目录 | 作用 |
| --- | --- | --- |
| `/root/mysql/data` | `/var/lib/mysql` | MySQL 数据 |
| `/root/mysql/init` | `/docker-entrypoint-initdb.d` | 初始化 SQL |
| `/root/mysql/conf` | `/etc/mysql/conf.d` | MySQL 配置 |

## 五、自定义镜像与 Dockerfile

### 1. 镜像分层

镜像由多层文件叠加构成，每一层称为 `Layer`。构建 Java 应用镜像通常包含：

```text
基础系统 -> JDK -> 环境变量 -> 应用 jar -> 启动命令
```

### 2. Dockerfile 常用指令

| 指令 | 作用 | 示例 |
| --- | --- | --- |
| `FROM` | 指定基础镜像 | `FROM centos:7` |
| `COPY` | 复制文件到镜像 | `COPY app.jar /app/app.jar` |
| `RUN` | 构建镜像时执行命令 | `RUN mkdir -p /app` |
| `WORKDIR` | 设置工作目录 | `WORKDIR /app` |
| `ENV` | 设置环境变量 | `ENV JAVA_HOME=/usr/local/jdk` |
| `EXPOSE` | 声明容器端口 | `EXPOSE 8080` |
| `ENTRYPOINT` | 容器启动命令 | `ENTRYPOINT ["java","-jar","app.jar"]` |

### 3. Java 应用 Dockerfile

```dockerfile
FROM centos:7

COPY jdk17.tar.gz /usr/local/
RUN tar -xzf /usr/local/jdk17.tar.gz -C /usr/local/ && rm /usr/local/jdk17.tar.gz

ENV JAVA_HOME=/usr/local/jdk-17.0.10
ENV PATH=$JAVA_HOME/bin:$PATH
ENV LANG=en_US.UTF-8
ENV LANGUAGE=en_US:en
ENV LC_ALL=en_US.UTF-8

RUN mkdir -p /tlias
WORKDIR /tlias

COPY tlias.jar tlias.jar

EXPOSE 8080

ENTRYPOINT ["java","-jar","/tlias/tlias.jar"]
```

构建镜像：

```bash
docker build -t tlias:1.0 .
```

注意：

- `.` 表示 Dockerfile 所在目录。
- 构建前要确保 `Dockerfile`、`tlias.jar`、`jdk17.tar.gz` 在构建上下文中。
- 密钥不建议直接写进 Dockerfile，可改用运行时环境变量或服务器安全配置。

## 六、Docker 网络

容器 IP 是动态的，不能在项目配置中写死容器 IP。推荐创建自定义网络，让容器用容器名互相访问。

常用命令：

| 命令 | 作用 |
| --- | --- |
| `docker network create 网络名` | 创建网络 |
| `docker network ls` | 查看网络 |
| `docker network inspect 网络名` | 查看网络详情 |
| `docker network connect 网络名 容器` | 容器加入网络 |
| `docker network disconnect 网络名 容器` | 容器离开网络 |
| `docker network rm 网络名` | 删除网络 |

示例：

```bash
docker network create itheima
docker network connect itheima mysql
docker network connect itheima tlias-server
```

加入同一网络后，后端连接 MySQL 可以使用容器名：

```yaml
spring:
  datasource:
    url: jdbc:mysql://mysql:3306/tlias
```

## 七、部署 Tlias 服务端

### 1. 准备文件

服务器目录示例：

```bash
mkdir -p /root/tlias
cd /root/tlias
```

放入：

```text
Dockerfile
tlias.jar
jdk17.tar.gz
```

### 2. 构建镜像

```bash
docker build -t tlias:1.0 .
```

### 3. 运行容器

```bash
docker run -d \
  --name tlias-server \
  --network itheima \
  -p 8080:8080 \
  tlias:1.0
```

查看日志：

```bash
docker logs -f tlias-server
```

## 八、部署前端 Nginx

准备目录：

```text
/usr/local/tlias-web/html
/usr/local/tlias-web/conf/nginx.conf
```

运行 Nginx 容器：

```bash
docker run -d \
  --name nginx-tlias \
  -p 80:80 \
  -v /usr/local/tlias-web/html:/usr/share/nginx/html \
  -v /usr/local/tlias-web/conf/nginx.conf:/etc/nginx/nginx.conf \
  --network itheima \
  nginx:1.20.2
```

说明：

- `html` 目录放前端打包后的静态资源。
- `nginx.conf` 配置静态资源访问和 `/api` 反向代理。
- Nginx 和后端加入同一网络后，也可以代理到 `http://tlias-server:8080`。

## 九、Docker Compose

Docker Compose 用一个 `docker-compose.yml` 定义多个相关容器，实现一键部署。

### 1. docker run 与 compose 对应关系

| docker run 参数 | compose 配置 | 说明 |
| --- | --- | --- |
| `--name` | `container_name` | 容器名称 |
| `-p` | `ports` | 端口映射 |
| `-e` | `environment` | 环境变量 |
| `-v` | `volumes` | 数据卷或目录挂载 |
| `--network` | `networks` | 网络 |

### 2. Compose 示例

```yaml
services:
  mysql:
    image: mysql:8
    container_name: mysql
    ports:
      - "3307:3306"
    environment:
      TZ: Asia/Shanghai
      MYSQL_ROOT_PASSWORD: 123
    volumes:
      - "/usr/local/app/mysql/conf:/etc/mysql/conf.d"
      - "/usr/local/app/mysql/data:/var/lib/mysql"
      - "/usr/local/app/mysql/init:/docker-entrypoint-initdb.d"
    networks:
      - tlias-net

  tlias:
    build:
      context: .
      dockerfile: Dockerfile
    container_name: tlias-server
    ports:
      - "8080:8080"
    networks:
      - tlias-net
    depends_on:
      - mysql

  nginx:
    image: nginx:1.20.2
    container_name: nginx
    ports:
      - "80:80"
    volumes:
      - "/usr/local/app/nginx/conf/nginx.conf:/etc/nginx/nginx.conf"
      - "/usr/local/app/nginx/html:/usr/share/nginx/html"
    depends_on:
      - tlias
    networks:
      - tlias-net

networks:
  tlias-net:
    name: itheima
```

### 3. Compose 常用命令

语法：

```bash
docker compose [OPTIONS] [COMMAND]
```

常用选项和命令：

| 命令 | 作用 |
| --- | --- |
| `docker compose up -d` | 后台创建并启动所有服务 |
| `docker compose down` | 停止并移除容器、网络 |
| `docker compose ps` | 查看服务容器 |
| `docker compose logs` | 查看日志 |
| `docker compose logs -f 服务名` | 持续查看指定服务日志 |
| `docker compose stop` | 停止服务 |
| `docker compose start` | 启动服务 |
| `docker compose restart` | 重启服务 |
| `docker compose exec 服务名 bash` | 进入指定服务容器 |
| `docker compose -f 文件名.yml up -d` | 指定 compose 文件启动 |

部署步骤：

```bash
mkdir -p /usr/local/app
cd /usr/local/app
docker compose up -d
docker compose ps
docker compose logs -f tlias
```

## 十、Docker 安装速查

卸载旧版本：

```bash
yum remove docker \
  docker-client \
  docker-client-latest \
  docker-common \
  docker-latest \
  docker-latest-logrotate \
  docker-logrotate \
  docker-engine \
  docker-selinux
```

配置 yum 源：

```bash
yum install -y yum-utils
yum-config-manager --add-repo https://mirrors.aliyun.com/docker-ce/linux/centos/docker-ce.repo
sed -i 's+download.docker.com+mirrors.aliyun.com/docker-ce+' /etc/yum.repos.d/docker-ce.repo
```

安装 Docker：

```bash
yum install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

启动与校验：

```bash
systemctl start docker
systemctl enable docker
docker ps
```

配置镜像加速后重启：

```bash
systemctl daemon-reload
systemctl restart docker
```

## 十一、部署检查清单

- Docker 服务：`docker ps` 不报错。
- MySQL 容器：端口映射、密码、初始化 SQL、数据目录挂载正确。
- 网络：MySQL、后端、Nginx 在同一自定义网络。
- 后端镜像：`docker build` 成功，`docker logs -f tlias-server` 无启动异常。
- Nginx 容器：静态资源目录和配置文件挂载正确。
- Compose：`docker compose ps` 中各服务状态正常。
- 接口联通：前端 `/api` 能代理到后端，后端能通过 `mysql` 容器名连接数据库。

## 十二、速记

- 镜像是模板，容器是运行实例。
- `docker run` 创建容器，已创建的容器再次启动用 `docker start`。
- 删除运行中的容器用 `docker rm -f 容器名`。
- 数据库数据必须挂载到宿主机目录或数据卷。
- `-v mysql:/var/lib/mysql` 是数据卷；`-v ./mysql:/var/lib/mysql` 是本地目录。
- 容器 IP 不可靠，容器互联优先使用自定义网络和容器名。
- Java 项目镜像核心：基础镜像、JDK、jar、`ENTRYPOINT`。
- 多容器项目优先用 Docker Compose 管理。
- `depends_on` 控制启动顺序，但不等于服务已完全就绪。
- 密钥不要硬编码进公开 Dockerfile 或仓库。
