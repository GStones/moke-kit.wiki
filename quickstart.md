# Getting Started

快速创建一个moke-kit 的项目。

## 准备

* 安装 gonew

```bash
go install golang.org/x/tools/cmd/gonew@latest
```

## 创建项目

```bash
# 修改 your.domain/myprog 为你的项目名
gonew github.com/gstones/moke-layout your.domain/myprog
```

## 目录规范

moke-kit目录遵循 https://github.com/golang-standards/project-layout 的规范。


## 下一步
* [创建Grpc Services](services/grpc_service.md)
* [创建Http Services](services/http_service.md)
* [创建TCP_Services](services/tcp_service.md)

