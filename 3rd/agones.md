本文档介绍了moke-kit提供的agones组件的使用方法。

### agones (可选的)

* 什么是[agones](https://agones.dev/site/docs/overview/)?

### 如何使用？

#### agones allocator client module:

1. 在`Main`
   中初始化 [AgonesAllocateClientModule](https://github.com/GStones/moke-kit/blob/main/3rd/agones/pkg/module/module.go#L16)

   ```go
     fxmain.Main(
		 ...,
         module.AgonesAllocateClientModule,
     )
    ```
2. 设置相关[环境变量](https://github.com/GStones/moke-kit/blob/main/3rd/README.md#environment-variables)
3. 在需要的`ParamsObject`
   中注入[AllocateParams ](https://github.com/GStones/moke-kit/blob/main/3rd/agones/pkg/agonesfx/allocate_client.go#L15)
   ,就可以使用下面的接口。

   ```go
       var MyService = fx.Provide(
        func(
            ...,
            allocateParams agonesfx.AllocateParams,
        ) (out sfx.GrpcServiceResult, err error) {
            if allocateParams.AllocateClient == nil {
                err = fmt.Errorf("allocate client not found")
            }
        })

   ```

#### agones sdk module:

1. 在`Main`
   中初始化 [AgonesSdkModule](https://github.com/GStones/moke-kit/blob/main/3rd/agones/pkg/module/module.go#L11)

   ```go
     fxmain.Main(
                  ...,
            module.AgonesSdkModule,
        )
    ```


2. 在需要的`ParamsObject`
   中注入[SdkParams](https://github.com/GStones/moke-kit/blob/main/3rd/agones/pkg/agonesfx/sdk_module.go#L15C6-L15C16)
   ,就可以使用下面的接口。

    ```go
         var MyService = fx.Provide(
          func(
                ...,
                sdkParams agonesfx.SdkParams,
          ) (out sfx.GrpcServiceResult, err error) {
                if sdkParams.Sdk == nil {
                 err = fmt.Errorf("sdk not found")
                }
          })
    
    ```