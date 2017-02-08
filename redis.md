# Redis 引入
## 缓存权限及用户信息，解决websocket无法直接在spring security中获取用户信息的情况
**2月9号计划：**
1.redis引入，spring-data-redis
2.修改数据增加标识符标识在线用户，用户在线的时候信息直接发送，不在线的时候缓存在redis里面等到在线的时候在进行是发送。
3.缓存用户信息
