# my-homepage

个人主页项目，使用 Nginx 容器化部署。

## 项目说明

一个简单的个人主页，通过 Docker 打包成 Nginx 镜像运行，实现环境隔离和快速部署。

## 文件结构

| 文件 | 说明 |
|---|---|
| index.html | 个人主页页面 |
| Dockerfile | 容器构建文件 |
| README.md | 项目说明文档 |
| docker-compose.yml | Compose 编排文件 |
| proxy.conf | Nginx 反向代理配置 |

## 运行方式

### 1. 构建镜像

docker build -t my-homepage .

### 2. 运行容器

docker run -d -p 12312:80 --name my-homepage-container my-homepage

参数说明：

- `-d` 后台运行
- `-p 12312:80` 将容器 80 端口映射到本机 12312 端口
- `--name` 指定容器名称

### 3. 访问页面

浏览器打开 http://localhost:12312

### 4. 停止并删除容器

docker stop my-homepage-container
docker rm my-homepage-container

## 作业问题回答

### 任务三：镜像构建与运行

**1. Dockerfile 里需要哪些指令？每一行分别做什么？**

- `FROM nginx:1.27-alpine`：指定基础镜像，声明我的镜像是在这个 nginx 官方镜像之上构建的。
- `COPY index.html /usr/share/nginx/html/`：把本地的 index.html 拷贝进镜像里的这个目录。
- `EXPOSE 80`：声明这个容器运行时打算用 80 端口（起说明作用）。

**2. 为什么选 nginx 作为基础镜像？页面文件应该放进容器里的哪个目录？**

选 nginx 是因为它是最常用的 Web 服务器镜像，天生就能托管静态网页，我只需要展示一个 HTML 页面，用它最省事。页面文件应该放进容器里的 `/usr/share/nginx/html/` 目录，因为这是 nginx 默认的网站根目录，它启动后会自动去这个目录找页面，放别的地方它访问不到。

**3. `EXPOSE` 声明的端口，和运行时把端口映射到宿主机，有什么区别？**

`EXPOSE 80` 只是在镜像里"声明"我会用 80 端口，起文档/提示作用，并不会真的把端口开放出去，光有 EXPOSE 浏览器是访问不到的。运行时 `-p 12312:80` 才是真正做端口映射，把宿主机的 12312 端口转发到容器的 80 端口，这样才能通过 `http://localhost:12312` 访问到页面。

**4. 修改页面后为什么要重新构建镜像？只重启容器行不行？**

因为 index.html 是被 `COPY` 打包进镜像的，镜像构建完就是当时的快照。在外面改了文件，镜像里那份还是旧的、不会自动同步，所以必须重新 `docker build` 让新页面重新打进镜像。只重启容器不行——重启用的还是旧镜像里的旧快照，页面不会变；必须重新 build 出新镜像，再用新镜像起容器才能看到改动。

**5. Dockerfile 里的 `ENV` 是什么？如何指定环境变量？什么情况下需要设置环境变量？**

`ENV` 用来在镜像里设置环境变量（键=值的键值对），容器运行时和 Dockerfile 后续指令都能读取到这个变量的值。指定方式就是在 Dockerfile 里写 `ENV 变量名=值`（例如 `ENV PORT=80`），也可以一行写多个 `ENV A=1 B=2`；运行时还可以用 `docker run -e 变量名=值` 临时指定。当镜像里的程序需要读取配置（比如端口、开关调试模式、指定语言环境）时就需要设置环境变量。


### 任务四：固定镜像版本

**1. `nginx:1.27-alpine` 和 `nginx:latest` 有什么区别？`alpine`、`slim`、`bookworm` 这些后缀代表什么？**

`latest` 是浮动标签，官方发布新版本后它指向的版本就会跟着变，今天构建和以后构建可能得到不同的结果；写死 `1.27` 之后每次构建用的都是同一个版本，结果可复现、行为可预期。`alpine`、`slim`、`bookworm` 这些后缀是同一个 nginx 配的**不同基础系统**：alpine 体积最小（十几 MB，用 musl 库），slim 是 Debian 精简版、体积居中、兼容性更好，bookworm 是 Debian 12 完整版、功能最全但体积最大。我只托管一个静态页面，选 alpine，拉取快、体积小。

**2. `library/nginx` 和 `bitnami/nginx` 不同命名空间下的镜像有什么区别？**

`library/nginx` 是 Docker 官方维护的镜像，权威、文档齐全、最通用，写 `nginx` 时默认指的就是它；`bitnami/nginx` 是第三方 Bitnami 按自己的规范打包的（有自己的加固策略、非 root 运行等习惯）。我选官方的 `library`。

### 任务五：Compose 多容器

**1. docker-compose 是什么？和手动起单个容器相比有什么好处？**

Compose 用一个 YAML 文件声明式地定义和运行多容器应用，把镜像、端口、挂载、依赖、网络都写进一个文件。好处是一条 `docker compose up` 全部启动、一条 `down` 全部停止，可复现、可版本管理，不用记一长串 `docker run` 参数。

**2. Compose 文件里怎么定义两个服务？哪个服务需要发布端口？**

在 `services:` 下面各写一个键，分别是 `web` 和 `proxy`。只有 proxy 需要发布端口，因为它是浏览器访问的唯一入口，web 只在内网被 proxy 访问。

**3. proxy 如何用服务名访问 web？为什么 web 不需要发布端口？**

在代理配置里直接写 `proxy_pass http://web:80;`，用服务名 `web` 就行。web 不需要发布端口，因为 `ports` 管的是"宿主机<->容器"的映射，而 proxy 访问 web 是"容器<->容器"的通信，走 Compose 内部网络就够了，不必暴露到宿主机，也更安全。

**4. 两个容器默认在什么网络里？服务名是怎么解析成 IP 的？**

默认在 Compose 自动创建的项目专属 bridge 网络里。Compose 内置了 DNS 服务发现，会把每个服务名注册成该网络内的域名并解析到对应容器的内网 IP；容器重建后 IP 变了，DNS 记录也会自动更新，所以用服务名比写死 IP 可靠。

**5. `depends_on` 能保证 web 已经准备好接收请求吗？**

不能。`depends_on` 只保证启动顺序（web 先于 proxy 被创建/启动），并不保证 web 里的 nginx 进程已经启动完成、能接受连接。要真正等它就绪，需要在 web 上加 `healthcheck`，proxy 端用 `condition: service_healthy` 判断。不过 nginx 启动极快，这个场景基本不会出问题。
