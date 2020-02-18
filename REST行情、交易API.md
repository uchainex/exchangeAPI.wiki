**特别注意：所有POST请求参数均是JSON格式**

### 接口：单个下单
* 地址：/api/v1/commitOrder
* 类型：POST
* 状态码：200
* 请求接口格式：

```
├─ assetId: Number (币对id，通过 获取交易对列表 接口获得)
├─ price: String (下单价格，如果是市价，不传)
├─ totalAmount: String (下单数量，如果是市价，买单时，该值为交易区的数量，比如 BTC/USDT交易对中，是委托 多少个USDT)
├─ orderDirection: Number (方向：卖传1，买传2)
├─ priceType: Number (价格类型：限制传1，市价传2)
├─ accesskey: String 
├─ sign: String 
└─ reqTime: Number (请求时间，毫秒)

```

* 返回接口格式：

```
├─ msg: String 
├─ code: Number (错误编码，0表示成功；其他值参考错误编码说明)
└─ data: Object 
   └─ orderId: Number (订单id，用户委托详情查询)


```


### 接口：单个撤单
* 地址：/api/v1/cancelOrder
* 类型：POST
* 状态码：200
* 请求接口格式：

```
├─ accesskey: String 
├─ sign: String 
├─ orderId: Number (订单id)
└─ reqTime: String (请求时间，毫秒)

```

* 返回接口格式：

```
├─ msg: String 
├─ code: Number (错误编码，0表示成功；其他值参考错误编码说明)
└─ data: Object : Object 

```


### 接口：获取委托详情
* 地址：/api/v1/getEntrustDeatil
* 类型：POST
* 状态码：200
* 请求接口格式：

```
├─ accesskey: String 
├─ sign: String 
├─ orderId: Number (订单id)
└─ reqTime: Number (请求时间，毫秒)

```

* 返回接口格式：

```
├─ msg: String 
├─ code: Number (错误编码，0表示成功；其他值参考错误编码说明)
└─ data: Object 
   └─ order: Object 
      ├─ totalPriceAmount: String (成交额)
      ├─ totalAmount: String (委托量)
      ├─ orderDirection: String (方向：1卖2买)
      ├─ entrustTime: String (委托时间)
      ├─ orderType: String (1限价；2市价)
      ├─ price: String (委托价格)
      ├─ assetName: String (币对名称，比如BTC/USDT)
      ├─ status: String (订单状态：3部分撤单；4已撤单；8下单成功；9部分成交；10完全成交)
      ├─ purchasePrice: String (成交均价)
      └─ filledAmount: String (成交量)

```


### 接口：获取当前委托列表
* 地址：/api/v1/getCurEntrustList
* 类型：POST
* 状态码：200
* 请求接口格式：

```
├─ accesskey: String 
├─ sign: String 
├─ pageNo: Number (当前页数)
├─ pageSize: Number (每页条数)
├─ assetId: Number (币对id)
├─ orderDirection: Number (方向，1卖2买)
├─ startTime: Number (委托开始时间，毫秒)
├─ endTime: Number (委托结束时间，毫秒)
└─ reqTime: String (请求时间，毫秒)

```

* 返回接口格式：

```
├─ msg: String 
├─ code: Number (错误编码，0表示成功；其他值参考错误编码说明)
└─ data: Object 
   ├─ id: String (订单id)
   ├─ assetId: String (币对id)
   ├─ orderDirection: String (1卖2买)
   ├─ entrustTime: String (委托时间)
   ├─ orderType: String (1-限价单，2-市价)
   ├─ price: String (委托价格)
   ├─ assetName: String (币对名称)
   ├─ status: String (订单状态：3部撤；4已撤；8已报；9部成；10成交)
   ├─ purchasePrice: String (成交均价)
   ├─ filledAmount: String (成交量)
   ├─ feeAssetUnit: String (手续费单位)
   ├─ unfilledAmount: String (未成交量)
   ├─ feeAssetId: String 
   ├─ totalPriceAmount: String (成交额)
   └─ totalAmount: String (委托量)

```


### 接口：获取历史委托列表
* 地址：/api/v1/getHisEntrustList
* 类型：POST
* 状态码：200
* 请求接口格式：

```
├─ accesskey: String 
├─ sign: String 
├─ pageNo: Number (当前页数)
├─ pageSize: Number (每页条数)
├─ assetId: Number (币对id)
├─ orderDirection: Number (方向，1卖2买)
├─ startTime: Number (委托开始时间，毫秒)
├─ endTime: Number (委托结束时间，毫秒)
└─ reqTime: Number (请求时间，毫秒)

```

* 返回接口格式：

```
├─ msg: String 
├─ code: Number (错误编码，0表示成功；其他值参考错误编码说明)
└─ data: Object 
   ├─ id: String (订单id)
   ├─ assetId: String (币对id)
   ├─ orderDirection: String (1卖2买)
   ├─ entrustTime: String (委托时间)
   ├─ orderType: String (1-限价单，2-市价)
   ├─ price: String (委托价格)
   ├─ assetName: String (币对名称)
   ├─ status: String (订单状态：3部撤；4已撤；8已报；9部成；10成交)
   ├─ purchasePrice: String (成交均价)
   ├─ filledAmount: String (成交量)
   ├─ unfilledAmount: String (未成交量)
   ├─ totalPriceAmount: String (成交额)
   └─ totalAmount: String (委托量)

```


### 接口：获取用户资产
* 地址：/api/v1/getUserCapital
* 类型：POST
* 状态码：200
* 请求接口格式：

```
├─ accesskey: String 
├─ sign: String 
└─ reqTime: String (请求时间，毫秒)

```

* 返回接口格式：

```
├─ msg: String 
├─ code: Number (错误编码，0表示成功；其他值参考错误编码说明)
└─ data: Object 
   └─ item: Array 
      ├─ assetId: Number (资产id)
      ├─ assetName: String (资产名称)
      ├─ amount: String (可用数量)
      └─ lockedAmount: String (锁定数量)

```


### 接口：获取交易对列表
* 地址：/api/v1/getUsdkList
* 类型：POST
* 状态码：200
* 请求接口格式：

```
├─ accesskey: String 
├─ sign: String 
└─ reqTime: Number (请求时间，毫秒)

```

* 返回接口格式：

```
├─ msg: String 
├─ code: Number (错误编码，0表示成功；其他值参考错误编码说明)
└─ data: Object 
   ├─ id: Number (币对id，用于下单等)
   ├─ name: String (币对名称，比如BTC/USDT)
   ├─ tradingPricePrecision: Number (交易价格小数点)
   └─ tradingAmountPrecision: Number (交易数量小数点)

```

### 接口：获取最新行情
* 地址：/api/v1/getMarketList
* 类型：POST
* 状态码：200
* 请求接口格式：

```
├─ accesskey: String 
├─ sign: String 
├─ reqTime: String (请求时间，毫秒)
└─ id: Number (币对id，不传，查询所有)

```

* 返回接口格式：

```
├─ msg: String 
├─ code: Number (错误编码，0表示成功；其他值参考错误编码说明)
└─ data: Object 
   ├─ id: Number (币对id)
   ├─ name: String (币对名称)
   ├─ lastPrice: String (最新价)
   ├─ gain: String (涨跌幅，+表示涨)
   ├─ lowStr: String (24H最低价)
   ├─ highStr: String (24H最高价)
   ├─ totalVolume: String (24H成交量)
   └─ totalAmount: String (24H成交额)

```


### 接口：获取K线
* 地址：/api/v1/getHisKilne
* 类型：POST
* 状态码：200
* 请求接口格式：

```
├─ accesskey: String 
├─ sign: String 
├─ reqTime: String (请求时间，毫秒)
├─ id: Number (币对id)
├─ startTime: Number (K线开始时间，毫秒)
├─ endTime: Number (K线结束时间，毫秒)
└─ resolution: Number (K线单位：
1一分钟；
2十五分钟；
3一小时；
4一天；
5五分钟；
6三十分钟；
7四小时；
8六小时；
9一周)

```

* 返回接口格式：

```
├─ msg: String 
├─ code: Number (错误编码，0表示成功；其他值参考错误编码说明)
└─ data: Object 
   ├─ id: Number (币对id)
   └─ lines: Array 
      ├─ close: String (收盘价)
      ├─ open: String (开盘价)
      ├─ high: String (最高)
      ├─ low: String (最低价)
      ├─ time: String (时间)
      └─ volume: String (交易量)

```


### 接口：获取全部委托（深度）
* 地址：/api/v1/getAllEntrust
* 类型：POST
* 状态码：200
* 请求接口格式：

```
├─ accesskey: String 
├─ sign: String 
├─ reqTime: String (请求时间，毫秒)
├─ id: Number (币对id)
└─ precision: String (价格精度，0表示保留整数，1表示保留1位小数，首次调用传空，响应数据将返回币对支持的精度)

```

* 返回接口格式：

```
├─ msg: String 
├─ code: Number (错误编码，0表示成功；其他值参考错误编码说明)
└─ data: Object 
   ├─ id: Number (币对id)
   ├─ pricision: String (币对支持的精度)
   ├─ asks: Array (卖单列表)
   │  ├─ price: String (价格)
   │  ├─ amount: String (数量)
   │  └─ totalAmount: String (深度累计数量)
   └─ bids: Array (买单列表)
      ├─ price: String (价格)
      ├─ amount: String (数量)
      └─ totalAmount: String (深度累计数量)

```