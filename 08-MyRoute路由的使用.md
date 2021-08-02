# MyRoute的使用，比Aroute更简单：

```
//去登录、无参数  
goto("/app/login")
 
//去注册、有参数  
goto("/app/register","phone","13090909898")

//去订单详情页，传递Model
goto("/app/orderInfo","order",order)

//传递更多参数
goto("/app/other","key1",value1,"key2",value2,"key3",value3,"key4",value5，........)


```
goto(path ,values)方法第一个参数为path，第二个参数为可变参数，只是的类型有int，String，float，double，long，boolean，以及实现Serializable接口的Model

goto方法，同样适合fragment，goto方法，默认返回Fragment，

关于自定义路由MyRoute的原理讲解，请查看：
[https://blog.csdn.net/andyj2ee2008/article/details/119218052](https://blog.csdn.net/andyj2ee2008/article/details/119218052)