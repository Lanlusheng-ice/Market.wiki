### 1.完成（银行卡）订单支付前后端<br>
相较于支付宝，虽然两个都属于支付功能，但是后端实现所需要的代码完全不同。<br>
该功能的实现更为困难，重点在于需要验证银联传来的签名与本地的签名的正确性，对导入包的正确性以及对应调用代码的理解要求程度较高。<br>
导入错误签名会出现如图所示输出(使用了默认签名而不是银联提供的测试签名)：<br>
![](https://raw.githubusercontent.com/Lanlusheng-ice/Market/master/image/97.png)<br>
最终实现功能如下：<br>
1.点击“银行卡支付”后跳转银联界面<br>
![](https://raw.githubusercontent.com/Lanlusheng-ice/Market/master/image/98.png)<br>
2.填写对应银行卡预留手机号收到的验证码<br>
![](https://raw.githubusercontent.com/Lanlusheng-ice/Market/master/image/99.png)<br>
3.支付成功自动检测是否成功，若无，订单维持未支付状态，若有，订单进入下一状态（已支付）<br>
![](https://raw.githubusercontent.com/Lanlusheng-ice/Market/master/image/100.png)<br>
其中后端运行正确验签图如下<br>
![](https://raw.githubusercontent.com/Lanlusheng-ice/Market/master/image/101.png)<br>
其中实现订单状态变化的代码如下<br>
![](https://raw.githubusercontent.com/Lanlusheng-ice/Market/master/image/107.png)<br>
4.返回“我的订单”界面<br>
![](https://raw.githubusercontent.com/Lanlusheng-ice/Market/master/image/102.png)<br>

### 2.完成前端商品展示、单个商品购买界面修改<br>
##### 商品展示界面：<br>
a.完善缺少显示的商品名称<br>
b.增加特色功能的新增词条<br>
原：<br>
![](https://raw.githubusercontent.com/Lanlusheng-ice/Market/master/image/103.png)<br>
现：<br>
![](https://raw.githubusercontent.com/Lanlusheng-ice/Market/master/image/104.png)<br>
##### 商品购买界面：<br>
a.增加买家统一使用的左侧导航栏<br>
b.调整左右布局，增加左右标题<br>
原：<br>
![](https://raw.githubusercontent.com/Lanlusheng-ice/Market/master/image/105.png)<br>
现：<br>
![](https://raw.githubusercontent.com/Lanlusheng-ice/Market/master/image/106.png)<br>