## 1.重构代码的MLgood相关部分完成<br>
以下的重构因为之前写好了框架，已经省略java+serlvet转为vue+spring boot的重构内容。
### 1.1.重构多个商品上传功能<br>
原本的需要集体上传的方式受制于@RequestParam不能接收不带name(value)值的MultipartFile[]输入，从而无法对多个文件同时传入后端时分辨属于各自哪个商品<br>
故转化为在前端调用检测重名接口和遍历调用单次上传接口优化重复代码<br>
实现和多次上传一致的效果,即:有重名现象不再继续上传，展示阶段不上传。<br>
![](https://raw.githubusercontent.com/Eci-ice/Market/master/image/71.png)<br>
![](https://raw.githubusercontent.com/Eci-ice/Market/master/image/72.png)<br>
![](https://raw.githubusercontent.com/Eci-ice/Market/master/image/73.png)<br>
### 1.2.重构展示单个商品功能<br>
将原本前端的前端数据搜索转换为调用后端数据库内容搜索<br>
![](https://raw.githubusercontent.com/Eci-ice/Market/master/image/74.png)<br>
### 1.3.完成重构搜索功能<br>
对前端接收的搜索功能进行完善<br>
### 1.4.重构修改商品价格功能<br>
## 2.整合已上传代码<br>

## 3.对大二测试bug部分的同步修改<br>
对于Bug:<br>
![](https://raw.githubusercontent.com/Eci-ice/Market/master/image/75.png)<br>
在原先的java+servlet框架下：<br>
![](https://raw.githubusercontent.com/Eci-ice/Market/master/image/76.png)<br>
在现在的vue框架下：<br>
![](https://raw.githubusercontent.com/Eci-ice/Market/master/image/77.png)<br>