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
在自定义Application的onCreate方法里，必须对ApiService接口进行声明，对MyRoute【自定义路由】进行初始化，其中MyRoutePath为module编译自动生成的类，
 