## 概述
ID生成器提供了根据类型生成long类型的唯一id的服务。
## 获取一个ID
```
    /**
     * 获取一个ID
     * @param cls 该ID所属类型
     * @return id
     */
    public long acquireLong(Class<?> cls);
```
* ID是使用服务器的id作为前6位，后面的13位作为本服的id，以100000开始递增。