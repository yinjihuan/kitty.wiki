如果需要使用Spring Data Redis的话，直接集成kitty-spring-cloud-starter-redis就可以，kitty-spring-cloud-starter-redis中对Redis的命令进行了埋点，可以在Cat上直观的查看对应的命令和消耗的时间。

添加对应的Maven依赖：

```
 <dependency>
     <groupId>com.cxytiandi</groupId>
     <artifactId>kitty-spring-cloud-starter-redis</artifactId>
     <version>Kitty Version</version>
 </dependency>
```

直接使用StringRedisTemplate：

```
@Autowired
private StringRedisTemplate stringRedisTemplate;

stringRedisTemplate.opsForValue().set("name", "yinjihuan");
```

Cat中可以看到Redis信息。

![](https://raw.githubusercontent.com/wiki/yinjihuan/kitty/cat_console_redis.png)

点击Redis进去可以看到有哪些命令。

![](https://raw.githubusercontent.com/wiki/yinjihuan/kitty/cat_console_redis_detail.png)

再进去可以看到命令的详细信息，比如操作的key和消耗的时间。

![](https://raw.githubusercontent.com/wiki/yinjihuan/kitty/cat_console_redis_etime.png)