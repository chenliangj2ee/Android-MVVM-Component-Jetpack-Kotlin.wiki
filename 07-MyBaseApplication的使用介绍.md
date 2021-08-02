# 所有想独立运行的Module需要自定义Application继承MyBaseApplication

```
class AccountApplication : MyBaseApplication() {

    override fun onCreate() {
        super.onCreate()
        log("AccountApplication onCreate ....")
        BaseInit.registerApi(ApiService::class.java)
        BaseInit.initMyRoute(MyRoutePath)
    }

}
```
1、在自定义Application的onCreate方法里，必须对ApiService接口进行声明，对MyRoute【自定义路由】进行初始化，其中MyRoutePath为module编译自动生成的类，
其他需要在app启动就初始化的方法，都可以在Module的Application的onCrate方法中初始化，同时在Androidminifast.xml的application标签中声明android:name指定到自定义的Application上去；
2、在Androidminifast.xml中声明该自定义Application，形式如下：
```
<meta-data
    android:name="com.chenliang.account.AccountApplication"
    android:value="com.chenliang.account.AccountApplication" />
```
android:name和 android:value指定自定义application全包名路径
关于项目的组件化配置，可以详细查看项目；不懂的可以留言询问。
 