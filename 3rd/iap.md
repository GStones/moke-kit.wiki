本文档介绍了moke-kit提供的IAP组件的使用方法。

### [IAP](https://github.com/awa/go-iap)

go-iap verifies the purchase receipt via AppStore, GooglePlayStore or Amazon AppStore.

### 如何使用？

1. 在`Main`
   中初始化 [IAPModule ](https://github.com/GStones/moke-kit/blob/main/3rd/iap/pkg/module/module.go#L11C5-L11C15)

   ```go
     fxmain.Main(   
		        ...,
         module.IAPModule,
     )

   ```

2. 设置相关[环境变量参数](https://github.com/GStones/moke-kit/blob/main/3rd/README.md#iap)


3. 在需要的`ParamsObject`
   中注入[ClientsParams](https://github.com/GStones/moke-kit/blob/main/3rd/iap/pkg/iapfx/iap_clients.go#L13C6-L13C20)
   ,就可以使用下面的接口。

   ```go
       var MyService = fx.Provide(
        func(
            ...,
            iapParams iapfx.ClientsParams,
        ) (out sfx.GrpcServiceResult, err error) {
            if iapParams.AppleClient == nil {
                err = fmt.Errorf("apple client not found")
            }
            if iapParams.GoogleClient == nil {
                err = fmt.Errorf("google client not found")
            }
        })

   ```