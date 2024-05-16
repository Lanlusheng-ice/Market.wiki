### 1.统一修改已有前端界面<br>
因为新功能导致的新界面较多，因为分开加导致的界面和函数缺失，出现无法跳转、用户名不显示的现象<br>
统一左侧导航栏代码后现象得以解决<br>
![](https://raw.githubusercontent.com/Lanlusheng-ice/Market/master/image/89.png)<br>

### 2.完成（支付宝）订单支付前后端<br>
#### 2.1前端<br>
a.实现自动导入未删除且未完成的订单（完成和删除订单会进入“查看历史订单”）<br>
![](https://raw.githubusercontent.com/Lanlusheng-ice/Market/master/image/90.png)<br>
b.当订单状态处于“等待客户付款”时，新增“待付款”按钮<br>
（注：订单状态为：'-1': '交易取消','0': '等待客户下单','1': '等待商家确认','2': '等待客户付款','3': '等待备货确认','4': '等待发货确认','5': '商家已发货，等待交易确认','6': '交易成功',）
![](https://raw.githubusercontent.com/Lanlusheng-ice/Market/master/image/91.png)<br>
c.按钮点击后出现弹窗，显示订单编号以及总价，目前可以选择支付宝支付方式支付<br>
![](https://raw.githubusercontent.com/Lanlusheng-ice/Market/master/image/92.png)<br>
![](https://raw.githubusercontent.com/Lanlusheng-ice/Market/master/image/93.png)<br>
![](https://raw.githubusercontent.com/Lanlusheng-ice/Market/master/image/94.png)<br>
d.视是否支付成功输出结果不同<br>
![](https://raw.githubusercontent.com/Lanlusheng-ice/Market/master/image/95.png)<br>
![](https://raw.githubusercontent.com/Lanlusheng-ice/Market/master/image/96.png)<br>
#### 2.2后端<br>
a.实现支付宝沙箱模式的付款运行<br>
b.支持查询对应订单号支付情况<br>