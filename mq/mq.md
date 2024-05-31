本文档介绍了moke-kit提供的message queue组件的使用方法。

### [nats](https://nats.io/)

* 注入[NatsModule](https://github.com/GStones/moke-kit/blob/main/mq/pkg/mfx/nats_mq.go#L26) 到你的`Main`中。
* 设置环境变量[NATS_URL](https://github.com/GStones/moke-kit/blob/main/mq/pkg/mfx/setting.go#L32)
  来指定Nats的连接地址,默认值为`nats://localhost:4222`。
* 使用`common.NatsHeader.CreateTopic(topic)` 来创建主题,并使用`d.mq.Publish` 来发布消息。
  ```go
   //tips: must use common.NatsHeader to create topic
   natsTopic := common.NatsHeader.CreateTopic(topic)
   if err := d.mq.Publish(natsTopic,miface.WithBytes([]byte(message))); err != nil {
        return err
   }

  ```

### local

* 注入[LocalModule](https://github.com/GStones/moke-kit/blob/main/mq/pkg/mfx/channel_mq.go#L21) 到你的`Main`中。
* 使用`common.LocalHeader.CreateTopic(topic)` 来创建主题,并使用`d.mq.Publish` 来发布消息。
  ```go
  //tips: must use common.LocalHeader to create topic   
  localTopic := common.LocalHeader.CreateTopic(topic)
  if err := d.mq.Publish(alTopic,ace.WithBytes([]byte(message));err != nil {
	  return err
  }
  ```
    
### others
* if you need other mq, you can create an issue, I will add it in the future.