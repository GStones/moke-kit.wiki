本文档介绍了moke-kit提供的database组件的使用方法。

### DocumentStoreModule(推荐)

* 提供了一个通用的数据操作接口[ICollection](https://github.com/GStones/moke-kit/blob/main/orm/nosql/diface/idocument.go)
  ,目前只实现了mongodb。
* 提供了[ICache](https://github.com/GStones/moke-kit/blob/main/orm/nosql/diface/icache.go#L8)
  接口，用于提供[CacheAside](https://learn.microsoft.com/en-us/azure/architecture/patterns/cache-aside)
  的缓存策略,你可以根据需要实现自己的缓存策略，moke-kit
  提供了[redis的实现](https://github.com/GStones/moke-kit/blob/main/orm/pkg/ofx/redis_cache_module.go)
  ,你需要在指定的`ParamsObject`
  中注入[RedisCacheModule](https://github.com/GStones/moke-kit/blob/main/orm/pkg/ofx/redis_cache_module.go#L33)来使用。
  * TODO

### mongodb

* 注入[MongoPureModule](https://github.com/GStones/moke-kit/blob/main/orm/pkg/ofx/mongo_module.go#L60) 到`Main`中。
* 设置[相关环境变量](https://github.com/GStones/moke-kit/blob/main/orm/pkg/ofx/settings_module.go#L23-L25)。
* 在需要的`ParamsObject`
  中注入[MongoParams](https://github.com/GStones/moke-kit/blob/main/orm/pkg/ofx/mongo_module.go#L17)就可以使用。

### gorm

* 注入[GormModule](https://github.com/GStones/moke-kit/blob/main/orm/pkg/ofx/gorm_module.go#L66) 到你的`Main`中。
* 创建自己的`DriverModule`
  ```go
      // SqliteDriverModule  这里创建了一个sqlite的驱动例子
      var SqliteDriverModule = fx.Provide(
      func(l *zap.Logger,s SettingsParams) (out ofx.GormDriverResult, err error) {
          out.Dialector = sqlite.Open(s.GormDns)
          return out, nil
      },
      )
   ```
* 在需要的`ParamsObject`中注入上面创建的`DriverModule`就可以使用。
  ```go
   var Module = fx.Module("MyService",
       SqliteDriverModule,
   )
  ```

