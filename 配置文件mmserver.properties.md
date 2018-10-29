mmserver.properties为服务器配置文件，主要提供了服务器名称，服务器id，组件使用，网络接口，数据库相关，app包指定，缓存，测试服标志等配置服务，使用者也可以根据自身需求对配置项进行修改，增加和删除。
### 配置详情
| 配置名称 | 详情 |
| ---------------- | ----------- |
|serverName|服务器名称|
|serverId|服务器id，在服务器集群里面，每个服务器id不同，为集群中该服务器的编号|
|frameBean|组件配置，目前包括如下组件<br/> * dataSourceFactory：数据源 <br/>* dataAccessor：数据连接组件 <br/> * cacheCenter：缓存组件|



frameBean.dataSourceFactory=com.peony.engine.framework.data.persistence.ds.impl.DefaultDataSourceFactory
frameBean.dataAccessor=com.peony.engine.framework.data.persistence.dao.impl.DefaultDataAccessor

frameBean.cacheCenter=com.peony.engine.framework.data.cache.LRUMapCacheCenter

#################################### entrance #######################################
#入口entrance网络事件netEvent客户端请求request
#netEvent:8011|request:8013|mainRequest:8090|gm:8091
#netEvent
entrance.netEvent.port = 8001
entrance.netEvent.class = com.peony.engine.framework.control.netEvent.NetEventNettyEntrance
#request
entrance.request.port = 8002
entrance.request.class = com.peony.requestEntrances.websocket_json.WebSocketEntrance
#mainRequest
entrance.mainRequest.port = 8003
entrance.mainRequest.class = com.peony.requestEntrances.jetty_protobuf.RequestJettyPBEntrance
# gm
entrance.gm.port = 8101
entrance.gm.class = com.peony.engine.framework.net.entrance.http.JettyEntrance
# stat
entrance.stat.port = 8102
entrance.stat.class = com.peony.engine.framework.net.entrance.http.JettyEntrance
# api
entrance.api.port = 8103
entrance.api.class = com.peony.engine.framework.net.entrance.http.JettyEntrance
# deploy
entrance.deploy.port = 8104
entrance.deploy.class = com.peony.engine.framework.net.entrance.http.JettyEntrance

############################# mainserver #################################
mainServer.use = false;
mainServer.id = 1
mainServer.host = 127.0.0.1
mainServer.port = 8001
############################# database #################################
jdbc.type=mysql
jdbc.driver=com.mysql.jdbc.Driver
jdbc.url=jdbc:mysql://localhost:3306/peony?autoReconnect=true&charset=utf8mb4&characterEncoding=utf-8
jdbc.username=root
#123456
jdbc.password=admin

## 数据库表自动创建的一些配置
#没有则创建
create_if_not_exist = true
#缺少字段则添加
add_if_absent = true
#类型不同则修改：包括编码格式
modify_if_type_different = true
#多出字段则删除：不建议
delete_if_more = true


############################ system ######################################
# appPackage 应用的包
appPackage = com.myFruit
# 同步update的周期
syncUpdate.cycle = 1000
############################# lru map ################################
maximumWeightedCapacity=3000000


server.is.test=true
