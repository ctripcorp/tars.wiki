# Tars
携程新一代的应用灰度发布控制系统，提供应用分批灰度，预发控制，快速回滚等功能

更多产品介绍参见

# Screenshots

![](https://raw.githubusercontent.com/ctripcorp/tars/master/doc/images/Demo-Screenshots-Deployment.png)

# Features

# Usage

发布相关的元数据定义及使用，请参考 [发布元数据准备](https://github.com/ctripcorp/tars/wiki/%E5%8F%91%E5%B8%83%E5%85%83%E6%95%B0%E6%8D%AE%E5%87%86%E5%A4%87)

# Design

# Development

[Docker Bootstrap](https://github.com/ctripcorp/tars/blob/master/README.md)

成功部署之后，项目会启动：
 * 1个tars服务实例
 * 1个mysql实例
 * 1个es实例
 * 1个redis实例
 * 3个测试用机实例

es 主要用于 tars 自身的 log；tars的异步任务通过 celery 实现，redis 为 celery 的 backend

# FAQ

# License

The project is licensed under the [Apache 2 license](https://github.com/ctripcorp/apollo/blob/master/LICENSE).