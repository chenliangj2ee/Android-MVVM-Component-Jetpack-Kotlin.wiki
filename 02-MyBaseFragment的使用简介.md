# 一、继承MyBaseFragment说明
```
@MyRoute(path="/app/my")
@MyClass(myToolbarTitle = "我的" ,myRefresh = true  )
@MyRoute(path = "/account/my")
class MyFragment : MyBaseFragment<AccountFgMyBinding, DefaultViewModel>() {
    
    @MyField
    lateinit var value: String

    override fun initOnCreateView() {
        //该方法在Activity的OnCreate中调用
        //可以通过mRootView拿到当前fragment对应的跟layout
    }
}
```
# 二、@MyRoute(path="/app/main")说明：
**为Fragment指定路由，在该Fragment所在的Module中自动创建MyRoutePath类，可通过MyRoutePath.appMain引用该路由对应的值**

# 三、@MyClass(myToolbarTitle = "主页"  )
* **myToolbarTitle：**
指定该Fragment的Toolbar标题，当设置该该参数时，Fragment则会显示Toolbar，否则不显示，默认不显示；同时，可调用setToolbarTitle方法，动态来设置Fragment的Toolbar标题；
同时，可以通过mToolBar变量直接操作
* **myRefresh：**
是否启用下拉刷新，如果Fragment是包含ScrollView的Layout，需要使用下拉刷新，则配置该值为true，当下拉刷新时，会调用Fragment的refresh()方法，用户重载该方法即可；调用stopRefresh()可停止下拉刷新，也可以直接操作mRefresh变量，该变量为SmartRefreshLayout类型
# 四、class MyFragment : MyBaseFragment<AccountFgMyBinding, DefaultViewModel>() 
* **ActivityMainBinding：**
为Fragment第一个泛型参数指定具体类型，当指定该类型时，Fragment会自动解析到所对应的layout布局id，同时，创建一个名为mBinding的实例；
* **DefaultViewModel：**
如果当前Fragment不含有ViewModule，则传递DefaultViewModel，否则传递用户自定义的ViewModel子类，在Activity内会自动创建一个名为mViewModel实例；

# 五、通过 @MyField注解来接收Intent参数
```
    @MyField
    lateinit var value: String
    @MyField(myKey="orderId"
    lateinit var value2: String

```
接收通过arguments的传参，以"value"为key接收,或者指定key为orderId

# 五、延迟操作postDelayed方法
当需要做延迟任务时，可直接调用postDelayed(2000){  log("延迟2秒打印log")  }
# 六、其他Fragment添加到当前Fragment布局中，并且传递参数
直接调用replace(R.id.content,goto("app/testFragment","value","12"))
