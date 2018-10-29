mmserver.properties为服务器配置文件，主要提供了服务器名称，服务器id，组件使用，网络接口，数据库相关，app包指定，缓存，测试服标志等配置服务，使用者也可以根据自身需求对配置项进行修改，增加和删除。
### 配置详情
| 配置名称 | 详情 |
| ---------------- | ----------- |
|serverName|服务器名称|
|serverId|服务器id，在服务器集群里面，每个服务器id不同，为集群中该服务器的编号|
|frameBean|组件配置，目前包括如下组件<br/> **dataSourceFactory**：数据源 <br/>**dataAccessor**：数据连接组件 <br/> **cacheCenter**：缓存组件|
|entrance|网络入口配置<br/>网络入口配置的结构为`entrance.入口名称.[port\|class]`，其中入口名称定义一个唯一的入口标识，port为入口端口号，class为入口处理类，该类必须继承自`com.peony.engine.framework.net.entrance.Entrance`<br/>系统已经定义的入口包括：<br/>**netEvent**：网络事件入口，即不同服务器之间远程调用的入口，tcp协议 <br/> **request**：客户端请求入口，自定义协议<br/> **gm**：gm系统入口，http协议 <br/>**stat**：统计入口，http协议 <br/> **api**：对外api入口，http协议 <br/> **deploy**：部署系统的入口，http协议|
|mainServer|主服务器信息，用于服务器集群 <br/> **use**：是否使用主服务器服务，如果为false，说明是单服务器服务<br/> **id**：主服务器的id <br/> **host**：主服务器的ip<br/> **port**：主服务器的端口号(一般为主服务器netEvent对应的端口号)|
|jdbc|服务器配置信息<br/>**type**：数据库类型<br/>**driver**数据库驱动类<br/>**url**数据库地址<br/>**username**：数据库账号名称<br/>**password**：数据库密码|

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
