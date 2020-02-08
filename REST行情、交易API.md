适用于bttrade.co站

***本文档由 Rap2 (https://github.com/thx/rap2-delos) 生成***

***本项目仓库：[http://rap2.taobao.org/repository/editor?id=243900](http://rap2.taobao.org/repository/editor?id=243900) ***

***生成日期：2020-02-08 22:58:47***

### 接口：单个下单
* 地址：/api/v1/commitOrder
* 类型：POST
* 状态码：200
* 请求接口格式：

```
├─ symbol: String (币对名称，比如BTC/USDT)
├─ price: String (下单价格)
├─ totalAmount: String (下单数量)
├─ orderDirection: String (方向：卖传1，买传2)
├─ priceType: String (价格类型：限制传1，市价传2)
├─ accesskey: String 
└─ sign: String 

```

* 返回接口格式：

```
├─ msg: String 
├─ code: Number (错误编码，0表示成功；其他值参考错误编码说明)
└─ data: Object 
   └─ orderId: Number (订单编码)

```


### 接口：申请注册API Key
* 地址：/api/register/apiKey
* 类型：GET
* 状态码：200
* 请求接口格式：

```
└─ userId: Number (用户id)

```

* 返回接口格式：

```
├─ msg: String 
├─ code: Number (错误编码，0表示成功；其他值参考错误编码说明)
└─ data: Object 
   ├─ apiKeyId: String 
   └─ accessSecret: String 

```


### 接口：单个撤单
* 地址：/api/v1/cancelOrder
* 类型：POST
* 状态码：200
* 简介：示例接口描述
* Rap地址：[http://rap2.taobao.org/repository/editor?id=243900&mod=356233&itf=1457488](http://rap2.taobao.org/repository/editor?id=243900&mod=356233&itf=1457488)
* 请求接口格式：

```
├─ accesskey: String 
├─ sign: String 
└─ orderId: Number (订单编码)

```

* 返回接口格式：

```
├─ msg: String 
├─ code: Number (错误编码，0表示成功；其他值参考错误编码说明)
└─ data: Object : Object 

```
