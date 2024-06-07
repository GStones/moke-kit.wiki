本文档介绍了如何实现Grpc服务，以及如何使用这些服务。

### 先决条件

需要[快速创建自己的moke-kit项目](https://github.com/GStones/moke-kit/wiki/quickstart)。

### 1. 实现对应Grpc的接口类`Service`.

在[service.go](https://github.com/GStones/moke-layout/blob/main/internal/services/demo/service.go#L66-L69)
中实现对应的接口,moke-kit会自动把相关接口注册到Grpc服务中。

```go
  func (s *Service) RegisterWithGrpcServer(server siface.IGrpcServer) error {   
          pb.RegisterDemoServiceServer(server.GrpcServer(), s)   
          return nil
  }
```

### 2. 封装Grpc服务为 `GrpcService`.

把Grpc服务封装为一个`ParamsObject`
类型的对象 [GrpcService](https://github.com/GStones/moke-layout/blob/main/internal/services/demo/service.go#L155-L179)。

```go
  var GrpcService = fx.Provide(
      func(
        // dependent other ParamsObjects
          ...,
      ) (out sfx.GrpcServiceResult, err error) {
          return NewGrpcService(service), nil
      },
  )
```

### 3. 模块化Grpc服务 `GrpcModule`.

组合`GrpcService` 和它内部依赖的`ParamsObject`
为一个[GrpcModule](https://github.com/GStones/moke-layout/blob/main/pkg/modules/demo_module.go#L12-L17)。

```go
    var GrpcModule = fx.Module("grpcService",
		// other modules
		    ...,
            demo.GrpcService,
    )

```

### 4. 使用`GrpcModule`.

实现一个[Main](https://github.com/GStones/moke-layout/blob/main/cmd/demo/service/main.go#L11-L21)函数,并注入`GrpcModule`
，然后运行,服务监听本机`:8081`端口。

```go
  fxmain.Main(
      module.GrpcModule,
  )
```


### 5. 访问 `GrpcService`

`moke-kit`自带交互式命令行测试工具，你可以通过编译`./cmd/demo/client/main.go` 来生成一个交互式客户端。

```shell
     go build -o client.exe ./cmd/demo/client/main.go 
     # 运行客户端,连接`localhost:8081`服务
     ./client.exe grpc --host localhost:8081
     # help 查看命令帮助
```

### 如何生成Proto文件?

* [Install buf](https://buf.build/docs/installation)
* 把相关proto文件放到 `./api` 目录下面
* 运`buf generate` 会在`./api/gen/` 目录下生成对应的go文件,如果有配置http
  tags, 会在 `./third_party` 目录下生成对应的`swagger.json`文件。
* 你可以通过配置 `buf` 的相关配置文件去控制如何生成`proto`文件。[详细文档](https://buf.build/docs/generate/tutorial)