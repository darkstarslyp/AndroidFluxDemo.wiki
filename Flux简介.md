
1、Flux是什么？

  Flux不是框架，而是一种思想、一种模式。

2、Flux来自哪里？

   Flux是Facebook在14年提出的一种Web前端架构，主要用来处理复杂的UI逻辑的一致性问题（当时是为了解决Web页面的消息通知问题）。经过实践之后发现，这种架构可以很好的应用于Android平台，相对于其他的MVC/MVP/MVVM等模式，拥有良好的文档和更具体的设计，比较适合于快速开发实现。

3、Flux的特点
   1. 单向数据流 它的状态更新模式来源于MVC模式的设计思想
   
4、结构和数据流
   AndroidFlux主要包括四个部分 ：Action、Dispatcher、Store、ActionCreator
   
5、详细介绍移步：[AndroidFlux]('http://androidflux.github.io/docs/overview.html')