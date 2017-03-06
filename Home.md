Welcome to the light-rpc wiki!

## 已知问题

* 采用apache HttpClient，client第一次发送请求，由于需要建立连接，会比较慢，影响了soa调用的时间。

## Big Feature Todo

1. 添加日志 done
2. 重构代码 done
3. 异步方法 done
4. 支持pg序列化

## Q

java基本数据类型与类的区别？

HttpServerAggregator存在的意义，为什么不用自带的HttpObjectAggregator？