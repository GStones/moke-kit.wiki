# 基本概念

### ParamsObject

* `ParamsObject` 是`moke-kit`的一个基本单元，它由`fx.Provide`封装，可以是一个`Service`,`Settings`,`Client`,一般位于于服务的`./pkg/{name}fx`文件中。

* 每个`ParamsObject` 包含两个结构:
   * `XXXParams`用于其他`ParamsObject`注入使用
   * `XXXResult`用于当前`ParamsObject`对外暴露指定的对象或者字段配置
   * `XXXParams` 和`XXXResult`字段通过tag: `name`对应

* 你可以在任何的`ParamsObject`中注入其他的`ParamsObject` 的`XXXParams`就可以直接使用它们。前提是你需要在`Main`容器
  中初始化注入的`ParamsObject`.

* moke-kit 提供了一些内置的`ParamsObject`，启动时会自动注入到程序中，你可以通过设置相关环境变量来控制它们的行为,
  另外还提供了一些通用型的`ParamsObject`，你可以根据需求选择性的注入到你的程序中。

### Module

`Module` 是一组高内聚的`ParamsObject`的集合，它由`fx.Module`封装，例如: 一个`Service`的`Module` 它可能包含`Service`、`Settings`、`Client`等`ParamsObject`。

### Main(容器)

`Main` 是一个依赖注入的容器，它由`fxmain.Main`封装，你可以在这里注入你需要的`ParamsObject` 或者 `Module`
来初始化他们。当然你可以定义多个不同的`Main`容器来封装不同粒度的服务以适应不同的业务场景(适用于微服务开发)。比如:

* 封装一个注入所有服务的`Main`容器方便本地开发
* 按服务类型封装多个`Main`方便部署测试环境的单机多服务
* 每个服务封装单独一个`Main`只注入自己的`Module`从而实现微服务化

### 下一步

* 创建自己的[moke-kit项目](https://github.com/GStones/moke-kit/wiki/quickstart)

