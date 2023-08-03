# 请仔细阅读
**⚠️ 警告**: 您有责任确保您的系统免受入侵者/攻击。这些命令和权限只是用于启动和运行 Cloudlog 的示例，而不是有关如何实现安全系统的指南。安装后，应查看这些权限，如果确定需要更精细的访问控制，则应进行适当的更改。

# 说明

尽管不完全推荐此过程（因为映像是静态构建的，并且您不会获得其他安装方法中所述的自动更新），但在技术上可以使用 Cloudlog 创建和实例化 Docker 容器。
这些步骤是为 Linux 计算机编写的，但可以轻松移植到任何系统。

使用Portainer进行设置也是可能的，强烈建议使用（更容易维护，见下文）

- 如果您已经有一个可以通过网络访问的现有MySQL服务器，则可以直接跳到 `Execute Cloudlog` 。
- 如果您是初学者，只想通过几个步骤启动并运行Cloudlog软件，请阅读 [这里](https://github.com/magicbug/Cloudlog/wiki/Building-a-Docker-image-from-scratch#option-4-standalone-stack-recommended-for-beginners)


# 前置要求
## Docker 引擎
请参考官方 [文档](https://docs.docker.com/engine/install/)
## Docker compose
T这个插件通常包含在 Docker 安装中，如果需要手动设置请参考 [Docker 文档]。
## MySQL
- Cloudlog 容器实例必须可以访问 MySQL 服务器，数据库也可以是容器，根据  [Linux 设置要求](https://github.com/magicbug/Cloudlog/wiki/Installation) a 快速简便的解决方案是使用 [Docker hub](https://hub.docker.com/layers/library/mysql/5.7/images/sha256-c4c526804552f6b4e8e124e182f5df4b09bf4bc88cba8a94adbd0a2ccb81dce6?context=explore) 中的 `mysql:5.7`。
- 如果您的本地网络中已有MySQL服务器，请跳过下一章
### MySQL 和 PhpMyAdmin
如果网络上没有任何可用的MySQL服务器，则可以构建一个包含MySQL和PhpMyAdmin的容器。
1.  使用 `mkdir mysql`创建`mysql`文件夹
2. 使用`cd mysql`打开文件夹并且创建 `docker-compose.yml` 文件 ，使用你喜欢的编辑器，比如： `nano docker-compose.yml`
3. 粘贴以下代码
```yaml
version: '3'
 
services:
  db:
    image: mysql:5.7
    container_name: cloudlog-mysql
    environment:
      MYSQL_ROOT_PASSWORD: my_secret_password
      MYSQL_USER: db_user
      MYSQL_PASSWORD: db_user_pass
      MYSQL_DATABASE: app_db
    ports:
      - "3306:3306"
    volumes:
      - dbdata:/var/lib/mysql
    restart: unless-stopped
  phpmyadmin:
    image: phpmyadmin/phpmyadmin
    container_name: cloudlog-phpmyadmin
    links:
      - db
    environment:
      PMA_HOST: db
      PMA_PORT: 3306
      PMA_ARBITRARY: 1
      PMA_USER: db_user
      PMA_PASSWORD: db_user_pass
    restart: unless-stopped
    ports:
      - 8083:80
volumes:
  dbdata:
```

N注意：在某些架构（例如 Ampere A1）上，您可以将`:latest`用作每个图像的标签

4. 配置
    - `MYSQL_USER` 和 `PMA_USER` 设置一个用户名
    - `MYSQL_PASSWORD` 和 `PMA_PASSWORD` 设置一个强密码
    - `MYSQL_DATABASE` 设置一个数据库名称
5. 请记下您刚刚配置的参数，配置Cloudlog安装时需要此值
6. 保存文件（如果您使用nano作为编辑器，请输入`CTRL+O` 后继续输入 `CTRL+X`）
7. 使用 `sudo docker-compose up --build -d cloudlog-tools`命令运行容器
8. 等待确认消息，如果一切正常，您应该能够在`http://address:8083`访问PhpMyAdmin界面

# 执行 Cloudlog
Docker 容器可以通过多种方式进行配置，这里有三个不同的选项：
1. 构建本地映像
2. 使用Portainer
3. U使用预生成映像
4. 使用独立堆栈（建议初学者使用）
## 选项 1: 使用提供的脚本构建映像
### 构建Cloudlog镜像
1. 克隆 Cloudlog 存储库
2. 移动到克隆文件夹的根目录
3. 使用 `sudo docker build -f ./docker/Dockerfile -t cloudlog:latest .`构建映像

### 启动容器
1. 确保您在 `docker` 文件夹中
2. 使用`sudo docker-compose up --build -d cloudlog`命令运行容器
3. 等待确认，然后访问界面以完成设置`http://address:8086`

## 选项 2: 使用 Portainer
- F使用Portainer的完整过程也在这里描述 [IU2FRL/CloudlogDocker](https://www.iu2frl.it/cloudlog-su-docker-container/)

## 选项 3: 预生成映像
A一个预构建的镜像已经发布在 Docker Hub 上，地址为 [2m0sql/cloudlog](https://hub.docker.com/r/2m0sql/cloudlog) 可以在两个平台上拉取和执行： `arm64``amd64` 

## 选项 4: 独立堆栈（建议初学者使用）

此过程适用于任何设置，无论是普通的Linux，Windows还是Portainer，Docker撰写文件可以 [在这里](https://github.com/magicbug/Cloudlog/wiki/Executing-the-full-standalone-Cloudlog-stack)找到。

# 更新映像
要提取新更改，您需要停止现有实例，重建 Cloudlog 映像，然后再次执行它。