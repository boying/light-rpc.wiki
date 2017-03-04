Welcome to the light-rpc wiki!

## 已知问题

* 采用apache HttpClient，client第一次发送请求，由于需要建立连接，会比较慢，影响了soa调用的时间。

## Big Feature Todo

1. 添加日志
2. 重构代码
3. 异步方法
4. 支持pg序列化

## TODO

* 第一次soa调用会很慢，cost 491 mills，怀疑是HttpClientProvider.genHttpClient慢
* netty 参数调优化，HttpServerCodec等，http://blog.csdn.net/suifeng3051/article/details/22800171 理解这篇文章

## Q

java基本数据类型与类的区别？

HttpServerAggregator存在的意义，为什么不用自带的HttpObjectAggregator？