Tars是携程新一代的应用灰度发布控制系统，提供应用分批灰度，预发控制，快速回滚等功能

更多产品介绍参见

本地快速部署请参见 [Docker Bootstrap](https://github.com/ctripcorp/tars/blob/master/README.md)

部署之后，项目会启动一个tars服务实例，一个mysql实例，一个es实例，一个redis实例，以及3个测试用机实例

es主要用户tars自身的log，redis用于支持tars使用的异步任务支持