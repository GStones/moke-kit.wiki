本文档介绍了moke-kit提供的gorm组件的使用方法。

### gorm (可选的)
* 创建自己的`DriverModule`
  ```go
      // SqliteDriverModule  这里创建了一个sqlite的驱动例子
      var SqliteDriverModule = fx.Provide(
      func(l *zap.Logger,host string) (out ofx.GormDriverResult, err error) {
          out.Dialector = sqlite.Open(host)
          return out, nil
      },
      )
   ```
* 在需要的`Module`/`Main`中初始化上面创建的`DriverModule`。
  ```go
       var Module = fx.Module("MyService",
             SqliteDriverModule,
       )

  ```
* 在需要的`ParamsObject`中注入[GormParams](https://github.com/GStones/moke-kit/blob/main/orm/pkg/ofx/gorm_module.go#L11) 使用.
  ```go
     var MyService = fx.Provide(
	   func(
		     gParams ofx.GormParams,
	    ) (out sfx.GrpcServiceResult, err error) {
		   err := gParams.GormDB.AutoMigrate(&HelloData{})
		   if err != nil {
		     	 return out, err
		   }
		  gParams.GormDB.FirstOrCreate(&HelloData{Id: id, Message: message})
	 })

  ```

