本文档介绍了如何实现Http服务,以及如何使用服务

### 先决条件

需要[快速创建自己的moke-kit项目](https://github.com/GStones/moke-kit/wiki/quickstart)。

### 1. 实现对应Http的接口类`Service`.

在[service.go](https://github.com/GStones/moke-layout/blob/main/internal/services/demo/service.go#L73-L80)
中实现对应Http的接口,moke-kit会自动添加`grpc-gateway`服务,以中转Http请求到Grpc服务中。

```go
func (s *Service) RegisterWithGatewayServer(server siface.IGatewayServer) error {
    return pb.RegisterDemoServiceHandlerFromEndpoint(
                context.Background(),
                server.GatewayRuntimeMux(),
                server.Endpoint(),
                server.GatewayOption(),
            )
}
```

[如何在proto文件中定义Http ?](https://github.com/grpc-ecosystem/grpc-gateway?tab=readme-ov-file#usage)

快速使用可以参考[协议](https://github.com/GStones/moke-layout/blob/main/api/demo/demo.proto#L9-L4),执行`buf generate`
生成对应的代码。前提需要[安装buf](https://buf.build/docs/installation)。

### 2. 封装Http服务 `HttpService`.

封装Http服务为一个`ParamsObject`
类型的对象 [HttpService](https://github.com/GStones/moke-layout/blob/main/internal/services/demo/service.go#L181-L205)

### 3. 模块化Http服务 `HttpModule`.

组合`HttpService` 和它内部依赖的`ParamsObject`
对象为一个[HttpModule]((https://github.com/GStones/moke-layout/blob/main/pkg/modules/demo_module.go#L19-L27))。
> 注意：`HttpModule` 依赖于`GrpcService`，所以在`HttpModule`
> 中需要注入`GrpcService`。[为什么依赖?](https://grpc-ecosystem.github.io/grpc-gateway/)

### 4. 使用`HttpModule`.

实现一个[Main](https://github.com/GStones/moke-layout/blob/main/cmd/demo/service/main.go#L11-L21)函数,并注入`HttpModule`
，然后运行,Http服务跟Grpc服务同时监听本机`:8081`端口。

### 5. 访问 `HttpService`

当运行`buf generate` 后, 会在`./third_party`中生成`*.swagger.json`文件,可以通过插件或者在线编辑器去测试指定的http接口协议。


