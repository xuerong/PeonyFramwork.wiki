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
|databasetable|数据库表自动创建的一些配置，针对添加`@DBEntity`注解的数据库实体类<br/>**createIfNotExist**：没有则创建<br/>**addIfAbsent**：缺少字段则添加<br/>**modifyIfTypeDifferent**：类型不同则修改：包括编码格式<br/>**deleteIfMore**：多出字段则删除|
|appPackage|应用的包，配置于此的包，会被系统容器检测并加载，除此之外，系统容器默认会加载`com.peony`包下的所有内容|
|syncUpdate.cycle|同步update的周期，即注解`@Updatable`的`isAsynchronous`参数设置为false时，对应方法的执行周期|
|maximumWeightedCapacity|系统默认使用的缓存是`com.peony.engine.framework.data.cache.LRUMapCacheCenter`，maximumWeightedCapacity配置了该缓存的容量（对象个数，而不是缓存大小）|
|server.is.test|是否是测试服【待优化】|

### 配置的读取
通过com.peony.engine.framework.tool.helper.ConfigHelper读取mmserver.properties下的配置
* 读取单个配置
`ConfigHelper.getxxx(String key);`
* 读取多个配置
`Map<String, String> mainServerMap = ConfigHelper.getMap(String key);`
