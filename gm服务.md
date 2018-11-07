## 概述
PeonyFramwork提供了简单方便的GM服务，用于对运行中的玩家状态进行设置。<br/>
目前系统只提供的单服务器级别的监控。
## 实现方式
添加一个GM服务项，是通过给Service的方法添加注解`@Gm`实现的。`@Gm`的定义如下：
```
public @interface Gm {
    String id(); // GM的id，唯一的。同时也是GM的名称。
    String describe() default ""; // GM的描述
    String[] paramsName() default {}; // 参数的名字,会显示在gm界面的参数之前,不配置则显示param
}
```
添加注解`@Gm`的方法需要满足如下条件：
* 参数必须是基本数据类型或者String类型
* 参数数量无限制
* 返回值有三种选择：void、Map<String,String>、String
举个例子，为玩家添加道具的GM：
```
    @Gm(id = "添加背包道具",describe = "给一个玩家添加一种道具",paramsName = {"玩家id","道具id","道具数量"})
    public String addItemGm(String uid,int itemId,int num){
        this.addItem(uid,itemId,num);
        return "success";
    }
```
## GM的展示和使用
GM服务通过网页的方式展示，系统默认有一个GM服务的http入口entrance，参考配置文件mmserver.properties中的entrance的gm。在服务器启动后，可以通过浏览器来查看统计数据：http://localhost:8101/gm。<br/>
如图所示：
[[images/gm.jpg]]

