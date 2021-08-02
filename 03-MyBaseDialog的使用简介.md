# 一、继承MyBaseDialog说明
```
@MyClass(myDialogGravity = Gravity.BOTTOM,myDialogTransparent = true,myDialogAnimation = true,myDialogAnimationTime = 200)
class DialogDemo : MyBaseDialog<DialogLayoutBinding>() {
    override fun initCreate() {
       
    }
}
```
 

# 二、@MyClass(myDialogGravity = Gravity.BOTTOM,myDialogTransparent = true,myDialogAnimation = true,myDialogAnimationTime = 200)
* **myDialogGravity ：**
指定Dialog的位置，取值：左：Gravity.LEFT，右：Gravity.RIGHT，上：Gravity.TOP，下：Gravity.BOTTOM
* **myDialogTransparent ：**
设置Dialog背景是否透明
* **myDialogAnimation ：**
指定dialog是否启用弹出动画：当为Gravity.BOTTOM位置时，从下到上动画：其他，默认，放大透明度动画；
* **myDialogAnimationTime ：**
指定dialog动画时长，默认400毫秒
# 三、class DialogDemo : MyBaseDialog<DialogLayoutBinding>(){}
* **DialogLayoutBinding：**
为Dialog绑定一个布局layout，Dialog会自动解析到所对应的layout布局id，同时，创建一个名为mBinding的实例；
 

# 四、在initCreate()方法内，做view初始化操作；
```
  可以通过mRootView拿到当前dialog的根layout

```
 
