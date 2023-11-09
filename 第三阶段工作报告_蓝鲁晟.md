
## 1.表更新
见“[第三阶段-表更新](https://github.com/Eci-ice/Market/wiki/%E7%AC%AC%E4%B8%89%E9%98%B6%E6%AE%B5_%E8%A1%A8%E6%9B%B4%E6%96%B0)”<br>

## 2.实现商品的浏览和查询
* 新增了前端search_list.jsp展示搜索到的商品，后端searchgoodservlet.java用于搜索框即时显示名称列表的Ajax动态返回JSON响应,successsearchservlet.java用于搜索商品列表获得与界面的跳转。
* 修改了show_goods.jsp商品的展示界面，实现换页浏览
### a.换页<br>
原：<br>
![](https://raw.githubusercontent.com/Eci-ice/Market/master/image/37.png)<br>
现：<br>
![](https://raw.githubusercontent.com/Eci-ice/Market/master/image/38.png)<br>
![](https://raw.githubusercontent.com/Eci-ice/Market/master/image/39.png)<br>
### b.搜索<br>
原：<br>
![](https://raw.githubusercontent.com/Eci-ice/Market/master/image/37.png)<br>
现：<br>
![](https://raw.githubusercontent.com/Eci-ice/Market/master/image/40.png)<br>
![](https://raw.githubusercontent.com/Eci-ice/Market/master/image/41.png)<br>