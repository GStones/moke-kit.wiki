本文档介绍了moke-kit 提供的两种安全机制：基于服务的MTls认证和基于用户的token认证机制

### 先决条件

需要[快速创建自己的moke-kit项目](https://github.com/GStones/moke-kit/wiki/quickstart)。

### 基于TLS/mTLS的认证

* 把相关的证书放到`./configs`
  目录下面,当然也可以通过环境变量指定证书的路径。[具体参考](https://github.com/GStones/moke-kit/blob/main/server/pkg/sfx/tls_settings.go)
* 设置环境变量`TLS_ENABLED=true`来启用Grpc的TLS认证。
* 设置环境变量`MTLS_ENABLE=true`来启用Grpc的mTLS认证,注意:`TLS_ENABLED=true`也需要设置。
* 设置环境变量`TCP_TLS_ENABLE=true`来启用Zinx的TLS认证。
* 证书文件如果发生变化, moke-kit
  会自动重新加载证书文件，推荐用[cert-manager](https://cert-manager.io/docs/usage/csi-driver/)管理证书。

### [基于Token的认证](https://juejin.cn/post/7384419675072888871)(Grpc)

* 可以自定义实现[IAuthMiddleware](https://github.com/GStones/moke-kit/blob/main/server/siface/iauth.go#L5-L9)
  注入到对应的`Module`
  中,moke-kit会自动为每个rpc或者stream添加认证中间件。[实现参考](https://github.com/GStones/moke-layout/blob/main/pkg/dfx/auth.go)
* 当然你可以为指定`Service`忽略认证,在`Service struct`
  中匿名嵌入[utility.WithoutAuth](https://github.com/GStones/moke-kit/blob/main/utility/auth.go#L16)即可。
   ```go
      type Service struct {
          utility.WithoutAuth
      }

  ```
* 如果你只想忽略`Service`中指定的`Handler`,只需要在`Service`
  中注入[sfx.AuthMiddlewareParams](https://github.com/GStones/moke-kit/blob/main/server/pkg/sfx/auth_middleware.go#L12-L16)
  ,使用`siface.IAuthMiddleware` 中的`AddUnAuthMethod` 方法添加对应的`Handler FullMethodName` 即可。
  ```go
   s.authMiddleware.AddUnAuthMethod(pb.ProfileService_GetProfileBasics_FullMethodName)
  ```