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

## 运行方式

### 1. 构建镜像

docker build -t my-homepage .

### 2. 运行容器

docker run -d -p 8080:80 --name my-homepage-container my-homepage

参数说明：

- `-d` 后台运行
- `-p 8080:80` 将容器 80 端口映射到本机 8080 端口
- `--name` 指定容器名称

### 3. 访问页面

浏览器打开 http://localhost:8080

### 4. 停止并删除容器

docker stop my-homepage-container
docker rm my-homepage-container