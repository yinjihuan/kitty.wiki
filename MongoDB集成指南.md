Kitty中对Spring Data Mongodb做了封装，只对MongoTemplate做了埋点。使用时需要依赖kitty-spring-cloud-starter-mongodb。

```
<dependency>
    <groupId>com.cxytiandi</groupId>
    <artifactId>kitty-spring-cloud-starter-mongodb</artifactId>
    <version>Kitty Version</version>
</dependency>
```

在发生Mongo的操作后，Cat上就可以看到相关的数据了。

![](https://raw.githubusercontent.com/wiki/yinjihuan/kitty/cat_console_mongo.png)

点进去就可以看到是MongoTemplate的哪个方法发生了调用。

![](https://raw.githubusercontent.com/wiki/yinjihuan/kitty/cat_console_mongo_detail.png)

再进一步就可以看到具体的Mongo参数和消耗的时间。

![](https://raw.githubusercontent.com/wiki/yinjihuan/kitty/cat_console_mongo_etime.png)