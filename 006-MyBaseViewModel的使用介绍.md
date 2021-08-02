# 一、自定义ViewModel继承MyBaseViewModel
```
class AccountViewModel : MyBaseViewModel() {
    fun login(account: String, pass: String) = go { API.login(account, pass) }
    fun register(account: String, pass: String) = go { API.register(account, pass) }
}
```
不需要再自定义ViewModel中再次声明MutableLiveData<*>数据类型来处理数据了

# 二、为接口定义扩展属性
```
var Any.API: ApiService
    set(value) {}
    get() = MyApiFactory.api!!

object MyApiFactory {
    var base = "http://api.alpha.xiaoliuyisheng.cn/app/doctor/"
    var api: ApiService? = null

    init {
        api = initAPI(base, ApiService::class.java)
    }

}

```
则可以直接通过API.XXX的形式来调用retrofit2声明的接口了

# 三、自定义ViewModel调用接口的统一形式：
```
 fun AAA(value1: String, value2: String) = go { API.AAA(value1, value2) }
 fun BBB(value1: String, value2: String) = go { API.BBB(value1, value2) }
 fun CCC(value1: String, value2: String) = go { API.CCC(value1, value2) }
 fun ***(value1: String, value2: String) = go { API.***(value1, value2) }
```
go { }是对网络层的一种封装，里面使用协程来访问网络；

# 四、自定义ViewModel的使用，以登录为例：
```
       //登录接口
        mViewModel.login(user.name, user.password).obs(this@LoginActivity) {
            it.c {  }//存在缓存数据时，回调，当然，登录接口，是不需要启用缓存的；所以可以删除该行
            it.y {  }//登录接口回调成功
            it.n { toast(toast) }//myFailToast=true时，可以删除该行
        }
```
  it.c { }:存在缓存数据，会调用该方法快，it为data数据
  it.y { }:接口返回成功，会调用该方法快，it为data数据
  it.n { }:接口返回失败，会调用该方法快，it为String类型数据，通常拿来toast提示给用户，可以在接口声明时，指定myFailToast=true来统一提示用户，则这个地方可以生了不写

# 五、关于网络层的介绍，可查看一下链接介绍：
[https://github.com/chenliangj2ee/MyRetrofitGo](https://github.com/chenliangj2ee/MyRetrofitGo)
