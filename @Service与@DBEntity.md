## 概述
从[[入门教程]]可以看到，注解@Service和@DBEntity是一个功能模块的最基本的构成要素，其中@Service是功能的载体，承担了功能的逻辑处理功能，@DBEntity对应数据库中的一张表，在功能模块需要进行数据存储时是必须的。
## Service容器
@Service是PeonyFramwork的功能载体，是一个功能逻辑模块的基本实现。系统在启动的时候，Service容器会根据配置加载所有Service服务，被加载的Service以单例的形式存在。通过方法级的注解实现的功能，必须放在Service中才能生效，包括：
* **@Tx**：事务，详见[[事务]]
* **@Request**：客户端消息处理，详见[[客户端请求]]
* **@EventListener**：事件监听，详见[[事件服务]]
* **@NetEventListener**：网络事件监听，详见[[网络事件与远程调用]]
* **@Updatable**：更新器，定时器，详见[[定时器Updatable]]
* **@Remotable**：远程调用，详见[[网络事件与远程调用]]
* **@Gm**：gm，详见[[gm服务]]
* **@Monitor**：监控，详见[[监控工具]]
* **@Statistics**：统计，详见[[统计工具]]
* **@AspectMark**：aop-mark标识，详见[[AOP]]
* **@Aspect**：aop切面类，详见[[AOP]]
* **@AspectOrder**：aop排队，详见[[AOP]]
## @Service注解
```
public @interface Service {
    String init() default ""; // 初始化方法，在系统启动的时候调用，用于初始化该Service
    int initPriority() default 10; // 初始化的优先级,越小越先初始化,
    String destroy() default ""; // 销毁方法，在系统关闭的时候调用
    int destroyPriority() default 10; // 销毁的优先级,越小越先销毁,
}
```
## Service相互调用
* 在Service中引用：在一个Service中如果要引用其它Service，只需要对被应用Service做一个变量声明，Service容器在启动时，会对该引用进行赋值。
* 在非Service中引用：可以通过`BeanHelper.getServiceBean`拿到想要使用的Service对象，比如`RequestService requestService = BeanHelper.getServiceBean(RequestService.class);`
## @DBEntity注解
```
public @interface DBEntity {
    String tableName(); // 表名
    String[] pks(); // 主键名，至少要有一个id作为主键
    int tableNum() default 1; // 分表时，表的数量
}
```
**对于分表的表，需要有如下限制：**
1. 必须有主键，且分表依据为第一个主键
2. 查询的条件，第一个条件必须是分表的主键

**一个DBEntity类对应数据库中的一个表，且具有以下特点：**
1. DBEntity类必须继承Serializable接口
2. 至少有一个主键
3. 在系统启动时，数据库中的表会根据DBEntity类自动创建或修改，具体规则可在配置文件中配置，详见[[配置文件mmserver.properties]]中的databasetable
4. 可对字段添加@Column注解，设置字段在表中的名字，如果字段是String类型，可通过@Column注解设置在表中的格式
## @Column注解
```
public @interface Column {
    String name() default ""; // 默认使用字段名
    StringTypeCollation stringColumnType() default StringTypeCollation.Varchar128; // 这个只有在列的类型是String时才生效，用于决定String在数据库中类型
}
```
其中StringTypeCollation的定义了五中格式，分别为 
* Varchar128
* Varchar128_Mb4
* Varchar255
* Text
* Text_Mb4
详见代码中`com.peony.engine.framework.data.persistence.orm.annotation.StringTypeCollation`
