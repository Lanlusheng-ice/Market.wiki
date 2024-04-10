# 1.表更新
注释：<br>
a.建立特色功能新增数据表MLcat，对已经存在的MLgood表相关部分修改<br>
## 数据库总表：
|   |   |
|---|---|
|表名|功能说明|
|MLgood|记录商品的id，名称，描述，价格，图片地址，状态，数量,类别,子类别,拥有者,卡路里，适用猫咪种类,适用猫咪年龄,适用猫咪重量|
|MLorder|记录订单的id,商品id,订单状态，地址，手机号，购买人,拥有者|
|MLuser|记录用户的id，名字，密码，权限，忘记密码的问题，答案|
|MLprice|记录历史价格数据,商品id,历史价格，修改时间|
|MLhistorygood|记录历史商品的id，名称，描述，价格，图片地址，类别,子类别,修改时间,拥有者|
|MLinfo|记录买家的id，电话，地址|
|MLbuying|记录购买记录id,商品的id,购物车购买的数量,是否收藏,购买人的id|
|MLcat|猫咪id,名字,描述,重量,年龄,状态,品种,主人|

## 1.1 表MLgood

表格如下
|   |   |   |   |   |
|---|---|---|---|---|
|表名|MLgood|   |   |   |
|列名|数据类型|空/非空|主键|外键|
|goodid|INTEGER|NOT NULL|是||
|goodname|char(20)|NOT NULL|||
|description|varchar(100)|NOT NULL|||
|price|double|NOT NULL|||
|picture|char(100)|NOT NULL|||
|state|int|NOT NULL|||
|number|int|NOT NULL|||
|kind|varchar(20)|NOT NULL|||
|subkind|varchar(20)|NOT NULL|||
|owner|int|NOT NULL||MLuser.userid|
|calorie|double|NOT NULL|||
|catkind|varchar(100)|NOT NULL|||
|catage|varchar(20)|NOT NULL|||
|catweight|varchar(20)|NOT NULL|||
|补充说明|goodid 自动递增|   |   |   |

对应H2代码：
```sql
CREATE TABLE MLgood  (
goodid INTEGER PRIMARY KEY AUTO_INCREMENT,
goodname char(20) NOT NULL,
description varchar(100) NOT NULL,
 price double NOT NULL,
picture char(100) NOT NULL,
state int NOT NULL,
number int NOT NULL,
 kind varchar(20) NOT NULL,
subkind varchar(20) NOT NULL,
 owner INTEGER NOT NULL,
 calorie double NOT NULL,
catkind varchar(100) NOT NULL,
catage varchar(20)  NOT NULL,
catweight varchar(20)  NOT NULL,
 FOREIGN KEY (owner) REFERENCES MLuser (userid))
```
## 1.2 表MLorder

表格如下：

表6-2表MLorder结构

|   |   |   |   |   |
|---|---|---|---|---|
|表名|MLorder|   |   |   |
|列名|数据类型|空/非空|主键|外键|
|orderid|INTEGER|NOT NULL|是||
|address|varchar(99)|NULL|||
|telephone|varchar(11)|NULL|||
|buyername|varchar(10)|NULL|||
|goodid|int|NOT NULL||MLgood.goodid|
|orderstate|int|NOT NULL|||
|owner|int|NOT NULL||MLuser.userid|
|补充说明|orderid 自动递增|   |   |   |

对应H2代码：
```sql
CREATE TABLE MLorder  (
  orderid INTEGER PRIMARY KEY AUTO_INCREMENT,
  address varchar(99),
  telephone varchar(11),
  buyername varchar(10),
  goodid int NOT NULL,
  number int NOT NULL,
  orderstate int NOT NULL,
  owner INTEGER NOT NULL,
  FOREIGN KEY (owner) REFERENCES MLuser (userid),
  FOREIGN KEY (goodid) REFERENCES MLgood (goodid))
```
## 1.3 表MLuser

表格如下：


|   |   |   |   |   |
|---|---|---|---|---|
|表名|MLuser|   |   |   |
|列名|数据类型|空/非空|主键|外键|
|userid|INTEGER|NOT NULL|是||
|pwd|char(15)|NOT NULL|||
|username|char(10)|NOT NULL|||
|power|int|NOT NULL|||
|question|varchar(50)|NOT NULL|||
|answer|varchar(30)|NOT NULL|||
|补充说明|userid 自动递增|   |   |   |

对应H2代码：
```sql
CREATE TABLE MLuser  (
  userid INTEGER PRIMARY KEY AUTO_INCREMENT,
  username char(10) NOT NULL,
  pwd char(15) NOT NULL,
 power int NOT NULL,
 question varchar(50) NOT NULL,
answer varchar(30) NOT NULL )
```
## 1.4 表MLprice

表格如下：

|   |   |   |   |   |
|---|---|---|---|---|
|表名|MLprice|   |   |   |
|列名|数据类型|空/非空|主键|外键|
|id|INTEGER|NOT NULL|是||
|goodid|int|NOT NULL||MLgood.goodid|
|price|double|NOT NULL|||
|change_time|datetime|NOT NULL|||
|补充说明|id 自动递增|   |   |   |

对应H2代码：
```sql
CREATE TABLE MLprice  (
 id INTEGER PRIMARY KEY AUTO_INCREMENT,
 goodid int NOT NULL,
  price double NOT NULL,
  change_time datetime NOT NULL,
  FOREIGN KEY (goodid) REFERENCES MLgood (goodid))
```

## 1.5 表MLhistorygood

表格如下
|   |   |   |   |   |
|---|---|---|---|---|
|表名|MLhistorygood|   |   |   |
|列名|数据类型|空/非空|主键|外键|
|goodid|INTEGER|NOT NULL|||
|goodname|char(20)|NOT NULL|||
|description|varchar(100)|NOT NULL|||
|price|double|NOT NULL|||
|picture|char(100)|NOT NULL|||
|number|int|NOT NULL|||
|kind|varchar(20)|NOT NULL|||
|subkind|varchar(20)|NOT NULL|||
|createdate|DATETIME|NOT NULL|||
|owner|int|NOT NULL||MLuser.userid|
|补充说明||   |   |   |

对应H2代码：
```sql
CREATE TABLE MLhistorygood  (
 goodid INTEGER NOT NULL,
  goodname char(20) NOT NULL,
  description varchar(100) NOT NULL,
  price double NOT NULL,
 picture char(100) NOT NULL,
 number int NOT NULL,
  kind varchar(20) NOT NULL,
 subkind varchar(20) NOT NULL,
  createdate DATETIME NOT NULL,
  owner INTEGER NOT NULL,
  calorie double NOT NULL,
  catkind varchar(100) NOT NULL,
  catage varchar(20) NOT NULL,
  catweight varchar(20) NOT NULL,
  FOREIGN KEY (owner) REFERENCES MLuser (userid))
```

## 1.6 表MLinfo

表格如下
|   |   |   |   |   |
|---|---|---|---|---|
|表名|MLinfo|   |   |   |
|列名|数据类型|空/非空|主键|外键|
|userid|INTEGER|NOT NULL||MLuser.userid|
|phone|char(11)|NOT NULL|||
|address|varchar(99)|NOT NULL|||
|补充说明||   |   |   |

对应H2代码：
```sql
CREATE TABLE MLinfo  (
  userid INTEGER NOT NULL,
  phone char(11) NOT NULL,
  address varchar(99) NOT NULL,
  FOREIGN KEY (userid) REFERENCES MLuser (userid))"
```


## 1.7 表MLbuying

表格如下
|   |   |   |   |   |
|---|---|---|---|---|
|表名|MLbuying|   |   |   |
|列名|数据类型|空/非空|主键|外键|
|buyingid|INTEGER|NOT NULL|||
|goodid|INTEGER|NOT NULL|||
|number|int|NOT NULL|||
|islike|int|NOT NULL|||
|buyer|INTEGER|NOT NULL||MLuser.userid|
|补充说明|buyingid 自动递增|   |   |   |

对应H2代码：
```sql
CREATE TABLE MLbuying  (
 buyingid INTEGER PRIMARY KEY AUTO_INCREMENT,
goodid INTEGER NOT NULL,
 number int NOT NULL,
islike int NOT NULL,
 buyer INTEGER NOT NULL,
 FOREIGN KEY (buyer) REFERENCES MLuser (userid))
```

## 1.8 表MLcat

表格如下
|   |   |   |   |   |
|---|---|---|---|---|
|表名|MLcat|   |   |   |
|列名|数据类型|空/非空|主键|外键|
|catid|INTEGER|NOT NULL|||
|catname|char(20)|NOT NULL|||
|description|varchar(100)|NOT NULL|||
|catweight|int|NOT NULL|||
|catstate|int|NOT NULL|||
|catage|int|NOT NULL|||
|catkind|varchar(20)|NOT NULL|||
|owner|INTEGER|NOT NULL||MLuser.userid|
|补充说明|catid 自动递增|   |   |   |

对应H2代码：
```sql
CREATE TABLE MLcat  (
 catid INTEGER PRIMARY KEY AUTO_INCREMENT,
catname char(20) NOT NULL,
description varchar(100) NOT NULL,
catweight double NOT NULL,
 catstate int NOT NULL,
 catage int NOT NULL,
 catkind varchar(20) NOT NULL,
owner INTEGER NOT NULL,
FOREIGN KEY (owner) REFERENCES MLuser (userid))
```