---
redirect_from: "server/guides/deploying/gcp"
layout: page
title: 部署到 Google Cloud Platform（GCP）
---

本指南介绍如何借助 [Google Cloud Build](https://cloud.google.com/build) 和 [Google Cloud Run](https://cloud.google.com/run)，在无服务器架构上构建和运行你的 Swift 服务器。我们将使用 [Artifact Registry](https://cloud.google.com/artifact-registry/docs/docker/quickstart) 来存储 Docker 镜像。

## Google Cloud Platform 设置 {#google-cloud-platform-setup}

你可以阅读 [GCP 入门](https://cloud.google.com/gcp/getting-started/)以了解更多详细信息。为了运行 Swift 服务端应用程序，我们需要：

- 启用[结算](https://console.cloud.google.com/billing)（需要信用卡）。请注意，创建新账户时，GCP 会为你提供 300 美元的免费额度，可在前 90 天内使用。对于新账户，你可以免费完成本指南。本指南中的所有内容都应属于 GCP 的“免费层级”范畴（每天 120 分钟构建时间，每月 200 万次 Cloud Run 请求，参见[免费层级使用限制](https://cloud.google.com/free/docs/gcp-free-tier#free-tier-usage-limits)）
- 启用 [Cloud Build API](https://console.cloud.google.com/apis/api/cloudbuild.googleapis.com/overview)
- 启用 [Cloud Run Admin API](https://console.cloud.google.com/apis/api/run.googleapis.com/overview)
- 启用 [Artifact Registry API](https://console.cloud.google.com/apis/api/artifactregistry.googleapis.com/overview)
- [在 Artifact Registry 中创建一个仓库](https://console.cloud.google.com/artifacts/create-repo)（格式：Docker，区域：自行选择）

## 项目要求 {#project-requirements}

请确认你的服务器监听的是 `0.0.0.0` 而不是 `127.0.0.1`，并且建议使用环境变量 `$PORT` 而不是硬编码的值。要让工作流顺利通过，有两个文件必不可少，它们都需要位于项目根目录中：

1. Dockerfile
2. cloudbuild.yaml

### `Dockerfile`

你应该使用 `docker build . -t test` 和 `docker run -p 8080:8080 test` 测试你的 Dockerfile，确保它能够在本地构建和运行。

这个 _Dockerfile_ 与[打包指南](/server/guides/packaging.html#docker)中的相同。将 `<executable-name>` 替换为你的 `executableTarget`（例如 “Server”）：

```Dockerfile
#------- build -------
FROM swift:centos as builder

# set up the workspace
RUN mkdir /workspace
WORKDIR /workspace

# copy the source to the docker image
COPY . /workspace

RUN swift build -c release --static-swift-stdlib

#------- package -------
FROM centos:8
# copy executable
COPY --from=builder /workspace/.build/release/<executable-name> /

# set the entry point (application name)
CMD ["<executable-name>"]
```

### `cloudbuild.yaml`

`cloudbuild.yaml` 文件包含一组步骤，用于直接在云端构建服务器镜像，并在构建成功后部署一个新的 Cloud Run 实例。`${_VAR}` 是[“替换变量”](https://cloud.google.com/cloud-build/docs/configuring-builds/substitute-variable-values)，它们在构建期间可用，并且可以在 “deploy” 阶段传入运行时环境。稍后我们在配置[构建触发器](#deployment)（第 5 步）时会设置这些变量。

```yaml
steps:
  - name: 'gcr.io/cloud-builders/docker'
    entrypoint: 'bash'
    args:
      - '-c'
      - |
        docker pull ${_REGION}-docker.pkg.dev/$PROJECT_ID/${_REPOSITORY_NAME}/${_SERVICE_NAME}:latest || exit 0
  - name: 'gcr.io/cloud-builders/docker'
    args:
      - build
      - -t
      - ${_REGION}-docker.pkg.dev/$PROJECT_ID/${_REPOSITORY_NAME}/${_SERVICE_NAME}:$SHORT_SHA
      - -t
      - ${_REGION}-docker.pkg.dev/$PROJECT_ID/${_REPOSITORY_NAME}/${_SERVICE_NAME}:latest
      - .
      - --cache-from
      - ${_REGION}-docker.pkg.dev/$PROJECT_ID/${_REPOSITORY_NAME}/${_SERVICE_NAME}:latest
  - name: 'gcr.io/cloud-builders/docker'
    args:
      [
        'push',
        '${_REGION}-docker.pkg.dev/$PROJECT_ID/${_REPOSITORY_NAME}/${_SERVICE_NAME}:$SHORT_SHA'
      ]
  - name: 'gcr.io/cloud-builders/gcloud'
    args:
      - run
      - deploy
      - swift-service
      - --image=${_REGION}-docker.pkg.dev/$PROJECT_ID/${_REPOSITORY_NAME}/${_SERVICE_NAME}:$SHORT_SHA
      - --port=8080
      - --region=${_REGION}
      - --memory=512Mi
      - --platform=managed
      - --allow-unauthenticated
      - --min-instances=0
      - --max-instances=5
images:
  - '${_REGION}-docker.pkg.dev/$PROJECT_ID/${_REPOSITORY_NAME}/${_SERVICE_NAME}:$SHORT_SHA'
  - '${_REGION}-docker.pkg.dev/$PROJECT_ID/${_REPOSITORY_NAME}/${_SERVICE_NAME}:latest'
timeout: 1800s
```

### 详细步骤 {#the-steps-in-detail}

1. 从 Artifact Registry 拉取最新镜像，以获取缓存的层
2. 使用 `$SHORT_SHA` 和 `latest` 标签构建镜像
3. 将镜像推送到 Artifact Registry
4. 将镜像部署到 Cloud Run

`images` 指定要存储在镜像仓库中的构建镜像。默认的 `timeout` 是 10 分钟，因此对于 Swift 构建，我们需要增大它。这里我们使用 `8080` 作为默认端口，不过建议删除这一行，让服务器监听 `$PORT`。

## 部署 {#deployment}

![Cloud Build 触发器设置以及如何连接代码仓库](/assets/images/server-guides/gcp-connect-repo.png)

将所有文件推送到远程仓库。Cloud Build 目前支持 GitHub、Bitbucket 和 GitLab。然后前往 [Cloud Build 触发器](https://console.cloud.google.com/cloud-build/triggers)，点击 “Create Trigger”：

1. 添加名称和描述
2. 事件：选中 “Push to a branch”
3. 来源：选择 “Connect New Repository” 并通过你的代码托管服务进行授权，然后添加托管 Swift 服务器代码的仓库。请注意，你需要先配置 [GitHub](https://cloud.google.com/build/docs/automating-builds/build-repos-from-github)、[GitLab](https://cloud.google.com/build/docs/automating-builds/build-repos-from-gitlab) 或 [Bitbucket](https://cloud.google.com/build/docs/automating-builds/build-repos-from-bitbucket-cloud)，以允许 GCP 访问。
4. 配置：“Cloud Build configuration file” / 位置：Repository
5. 高级：[替换变量](https://cloud.google.com/cloud-build/docs/configuring-builds/substitute-variable-values)：你需要在这里设置区域、仓库名称和服务名称这几个变量。你可以选择[任意区域](https://cloud.google.com/about/locations/)（例如 `us-central1`）。所有自定义变量都必须以下划线开头（`_REGION`）。`_REPOSITORY_NAME` 和 `_SERVICE_NAME` 由你决定。如果你使用环境变量，例如用于连接数据库或第三方服务，也可以在这里设置它们的值。
6. 点击 “Create”

在部署新服务之前的最后一步，请前往 [Cloud Build 设置](https://console.cloud.google.com/cloud-build/settings)，确保已启用 “Cloud Run”。这会为 Cloud Build 授予部署 Cloud Run 服务所需的 IAM 权限。

![Cloud Build 设置](/assets/images/server-guides/gcp-cloud-build-settings.png)

在触发器概览页面中，你应该会看到新的 “swift-service” 触发器。点击右侧的 “RUN”，从 `main` 分支手动启动触发器。对于一个简单的 Hummingbird 项目，构建大约需要 7 到 8 分钟。在标准/小型构建机器上，Vapor 大约需要 25 分钟，这些机器相当慢。Vapor Discord 社区的 “Jordane” [建议在 `cloudbuild.yaml` 中使用 `machineType: E2_HIGHCPU_8`](https://discord.com/channels/431917998102675485/447893851374616576/915819735738888222) 来加快部署速度：

```yaml
options:
  machineType: 'E2_HIGHCPU_8'
```

构建成功后，你应该会在构建日志中看到服务 URL：

![成功构建并部署到 Cloud Run](/assets/images/server-guides/gcp-cloud-build.png)

你可以前往 Cloud Run，查看正在运行的服务：

![Cloud Run 概览](/assets/images/server-guides/gcp-cloud-run.png)

触发器会部署 `main` 上的每一个新提交。你还可以为基于特性的工作流启用 Pull Request 触发器。Cloud Build 还支持蓝绿构建、自动扩缩容等更多功能。

现在，你可以将自定义域名连接到新服务并正式上线。

## 清理 {#cleanup}

- 删除 Cloud Run 服务
- 删除 Cloud Build 触发器
- 删除 Artifact Registry 仓库
