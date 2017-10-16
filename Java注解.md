#### 注解的作用
注解仅仅是元数据，和业务逻辑无关
* 格式检查: 如@Override
* 减少配置: 运行时动态处理，得到注解信息，实现代替配置文件的功能
* 减少重复工作

#### 元注解:
它们的作用是负责注解其他注解，主要是描述注解的一些属性，任何注解都离不开元注解,元注解的用户是JDK    
@Target: 用于描述注解的使用范围，即被描述的注解可以用在什么地方    
```
 1. CONSTRUCTOR: 构造器 
 2. FIELD: 实例
 3. LOCAL_VERIABLE: 局部变量
 4. MEHTOD:方法
 5. PACKAGE: 包
 6. PARAMETER: 参数
 7. TYPE: 类，接口，或enum
```
@Retention: 表示需要在什么级别保存该注解信息，用于描述注解的生命周期，即被描述的注解在什么范围内有效
```
1. SOURCE:在源文件中有效
2. CLASS:在class文件中有效，
3. RUNTIME: 在运行时有效
```
@Documented: 用于描述其他类型的annotation

@Inherited: 用于描述某个被注解的类型是可以被继承的