# 一、继承MyBaseActivity说明
```
@MyRoute(path="/app/main")
@MyClass(myToolbarTitle = "主页" , myFullScreen =false , myRefresh =true )
class MainActivity : MyBaseActivity<ActivityMainBinding, DefaultViewModel>() {
    
    @MyField
    lateinit var value: String

    override fun initCreate() {
        //该方法在Activity的OnCreate中调用
    }
}
```
# 二、@MyRoute(path="/app/main")说明：
**为Activity指定路由，在该Activity所在的Module中自动创建MyRoutePath类，可通过MyRoutePath.appMain引用该路由对应的值**

# 三、@MyClass(myToolbarTitle = "主页" , myFullScreen =false , myRefresh =true )
* **myToolbarTitle：**
指定该Activity的Toolbar标题，当设置该该参数时，Activity则会显示Toolbar，否则不显示，默认不显示；同时，可调用setToolbarTitle方法，动态来设置Activity的Toolbar标题；
同时，可以通过mToolBar变量直接操作
* **myFullScreen：**
设置Activity是否全屏，通常在Splash类使用，默认false
* **myRefresh：**
是否启用下拉刷新，如果Activity是包含ScrollView的Layout，需要使用下拉刷新，则配置该值为true，当下拉刷新时，会调用Activity的refresh()方法，用户重载该方法即可；调用stopRefresh()可停止下拉刷新，也可以直接操作mRefresh变量，该变量为SmartRefreshLayout类型
# 四、class MainActivity : MyBaseActivity<ActivityMainBinding, DefaultViewModel>() 
* **ActivityMainBinding：**
为Activity第一个泛型参数指定具体类型，当指定该类型时，Activity会自动解析到所对应的layout布局id，同时，创建一个名为mBinding的实例；
* **DefaultViewModel：**
如果当前Activity不含有ViewModule，则传递DefaultViewModel，否则传递用户自定义的ViewModel子类，在Activity内会自动创建一个名为mViewModel实例；

# 五、通过 @MyField注解来接收Intent参数
```
    @MyField
    lateinit var value: String
    @MyField( myKey = "username" )
    lateinit var name: String

```
默认以变量名称为key接收参数，可通过myKey指定Intent接收key

# 五、延迟操作postDelayed方法
当需要做延迟任务时，可直接调用postDelayed(2000){  log("延迟2秒打印log")  }
# 六、Fragment添加到当前Activity布局中，并且向fragment传递参数
直接调用replace(R.id.content,goto("app/testFragment","value","12"))
