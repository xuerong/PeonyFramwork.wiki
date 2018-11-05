## 概述
Aop是指动态的对某个方法的进行改造，在其运行前后添加一定的功能逻辑，在PeonyFramwork中，Aop主要是针对`@Service`中的方法。一个Aop功能至少包括切面和切点两个部分构成。<br>
* 切面是指添加Aop的方法，其运行前后要进行的处理逻辑
* 切点指给哪些方法添加切面。即用于标识某个或某些方法的策略。
* 切面顺序：定义在切面上面，指对所有切面的执行优先级进行排序。
## Aop的使用 
切面的实现：通过对一个类继承抽象类AspectProxy，并声明@Aspect注解来将其定义为切面类。其中，实现两个方法：
```
public void before(Object object,Class<?> cls, Method method, Object[] params);
public void after(Object object,Class<?> cls, Method method, Object[] params, Object result);
```
**五个参数分别为：**
<br/>
1. object：对应的Service的实例。
2. cls：对应的Service类（注意，object一般会是Service的代理类的实例，即object.getClass获取的不是cls）。
3. method：所执行的方法。
4. params：方法的参数。
5. result：方法的返回值。
<br/>
**切面与切点的关系有三种对应方式，分别对应@Aspect中的三个参数：**
<br/>
```
public @interface Aspect {
    String[] mark() default {};
    Class<? extends Annotation>[] annotation() default  {};
    String[] pkg() default {};
}
```
1. mark对应后面切点注解`@AspectMark`中的mark，当添加AspectMark的方法，其mark数组中存在对应Aspect中的mark时，将执行该切面，添加该AspectMark的类，其所有的方法都将执行该切面
2. annotation表示所有添加该注解的方法都将执行该切面，添加该注解的类的所有的方法都将执行该切面
3. pkg表示，在pkg对应的包下的所有类的所有方法都将执行该切面。
<br/>
**注解@AspectMark提供一个参数可用来通过mark数组定义切点：**<br>
<br/>
```
public @interface AspectMark {
    String[] mark();
}
```
通过在切面类上面添加注解`@AspectOrder`类声明该切面的优先级，`AspectOrder`提供一个参数value来定义切面执行优先级：<br />
```
public @interface AspectOrder {
    int value();
}
```
其中value值越小，越优先执行。<br>

## Aop扩展 
BeanHelp提供一个实例化方法：<br>
```
public static <T>T newAopInstance(Class<T> cls);
```
通过该实例化方法实例化一个对象，其中的方法将拥有Aop功能。注意：该类必须要在配置文件定义的appPackage中。<br>