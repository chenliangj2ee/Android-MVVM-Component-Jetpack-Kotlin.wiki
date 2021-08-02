# 一、假如后台接口定义形式【当code，message，data定义的不一样时，自行修改别名】：
```
//当data为对象时：
{
	"code": 0,
	"message": "异常"
	"data": {}
}
 //当data为数组时：
{
	"code": 0,
	"message": "异常"
	"data": {}
}
```
# 二、接口定义

```
typealias Data<T> = Call<BaseResponse<T>>
typealias Datas<T> = Call<BaseResponse<ArrayList<T>>>
interface ApiService {
    @MyRetrofitGo(myTag = "登录", myLoading = true,myFailToast = true，myCache =true，myHasCacheLoading=false)
    @POST("home/login")
    fun login(
        @Query("account") account: String,
        @Query("password") password: String
    ): Data<BeanUser>

   @MyRetrofitGo(myTag = "获取订单", myLoading = true,myFailToast = true，myCache =true，myHasCacheLoading=false)
    @POST("home/register")
    fun getOrders(
        @Query("account") account: String
    ): Data<BeanOrder>

}

```
# 二、 @MyRetrofitGo(myTag = "登录", myLoading = true,myFailToast = true，myCache =true，myHasCacheLoading=false)
* **myTag ：**
接口调试时使用，长按当前Activity可弹出dialog显示当前界面的所有网络请求数据参数以及返回数据；myTag 可以醒目标记当前接口是哪个接口，默认显示当前path
* **myLoading ：**
发起网络请求时，是否全局弹出一个【正在加载...】的弹框，默认为false，不显示
* **myFailToast ：**
当网络请求失败后，是否自动弹toast显示message信息；默认false，不显示；省的还得自己在失败的时候再写一个toast显示message
* **myCache ：**
是否启用缓存，默认为false
* **myHasCacheLoading：**
 缓存数据存在的情况下，是否还显示loading弹框
* **myTag ：使用效果**

![https://img-blog.csdnimg.cn/img_convert/1c736b49ee610ef002cd7784eb3b8167.gif](https://img-blog.csdnimg.cn/img_convert/1c736b49ee610ef002cd7784eb3b8167.gif)

# 三、当data为对象数据时，数据接收的声明：
声明接口返回类型为 Data<BeanUser>即可；
# 四、当data为数组时，数据接收的声明：
声明接口返回类型为 Datas<BeanUser>即可；单数为Data，数组为Datas，多了一个s