## server
Provides services that support `http` `tcp` `grpc` injection mechanism
 * http: Based on grpc-gateway proxy implementation
 * grpc: Based on `grpc` implementation
 * tcp/websocket: Based on `zinx` implementation

## orm
### nosql orm framework
* mongodb: Provides basic adapter for mongodb
* mock: Provides mock implementation (TODO)
### sql orm
 * [gorm](https://github.com/go-gorm/gorm)
## mq
messageQueue basic adapter
* nats: Provides basic adapter for nats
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
Provide `uber/zap` basic logging support

## demo 
  An example for moke-kits





