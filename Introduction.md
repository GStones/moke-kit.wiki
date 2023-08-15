## server
Provides services that support `http` `tcp`  `websocket`  `grpc` injection mechanism
 * http: Based on [grpc-gateway](https://github.com/grpc-ecosystem/grpc-gateway) proxy implementation
 * grpc: Based on [grpc](https://github.com/grpc/grpc-go) implementation
 * tcp/websocket: Based on [zinx](https://github.com/aceld/zinx) implementation

## orm
### nosql orm framework
* mongodb: Provides basic adapter for mongodb
* mock: Provides mock implementation (TODO)
### sql orm
 * [gorm](https://github.com/go-gorm/gorm)
## mq
messageQueue basic adapter
* [nats](https://nats.io/): Provides basic adapter for nats
* kafka: Provides basic adapter for kafka (TODO)
* rabbitmq: Provides basic adapter for rabbitmq (TODO)
* mock: Provides mock implementation (TODO)
## fxmain
Manage the startup and shutdown of all modules
* Provide basic creation method of service
* Provide basic lifecycle management of services
* Provide basic dependency injection of services
## tracing(TODO)
Provide basic tracing support
## logging
Provide [uber/zap](https://github.com/uber-go/zap) basic logging support

## demo 
  An example for moke-kits





