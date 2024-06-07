本文档介绍了如何实现一个TCP服务,以及如何使用这个服务。

### 先决条件

需要[快速创建自己的moke-kit项目](https://github.com/GStones/moke-kit/wiki/quickstart)。

### 1. 实现对应TCP的接口类`Service`.

在[service.go](https://github.com/GStones/moke-layout/blob/main/internal/services/demo/service.go#L128-L131)
中实现对应`Zinx`的接口,`moke-kit`会自动把相关接口注册到TCP服务中。
你需要在这里注册相关的`Zinx`的`Routers`，这样`Zinx`才能正确的处理请求。

```go
   func (s *Service) RegisterWithServer(server siface.IZinxServer) {
        server.ZinxServer().AddRouter(1, s)
        server.ZinxServer().AddRouter(2, s)
    }
```

[什么是zinx?](https://github.com/aceld/zinx)

### 2. 封装TCP服务 `TcpService`.

封装TCP服务为一个`ParamsObject`
类型的对象[TcpService](https://github.com/GStones/moke-layout/blob/main/internal/services/demo/service.go#L207-L231)。

### 3. 模块化TCP服务 `TcpModule`.

组合`TcpService` 和它内部依赖的`ParamsObject`
对象为一个[TcpModule](https://github.com/GStones/moke-layout/blob/main/pkg/modules/demo_module.go#L31-L35)。

### 4. 使用`TcpModule`.

实现一个[Main](https://github.com/GStones/moke-layout/blob/main/cmd/demo/service/main.go#L11-L21)函数,并注入`TcpModule`
，然后运行,Tcp默认监听 `:8888`端口。

### 5. 访问 `TcpService`
`moke-kit`自带交互式命令行测试工具，你可以通过编译`./cmd/demo/client/main.go` 来生成一个交互式客户端。

```shell
     go build -o client.exe ./cmd/demo/client/main.go 
     # 运行客户端,连接`localhost:8888`服务
     ./client.exe tcp --host localhost:8888
     # help 查看命令帮助
```