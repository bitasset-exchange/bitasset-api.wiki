## # ``English Documents [click here](https://github.com/bitasset-exchange/bitasset-api/blob/master/rest-api_EN.md)
# BitAsset API说明

* 错误码：请移驾errors.md文档
* 基本返回格式：{"code":0,"msg":"success","data": null} code为错误码，0时为正确，其余非法，msg为错误信息，data为返回数据
* 验签方式：
验签内容都为下列接口中的URL参数，以下单为例，将所需的URL参数根据URL串的拼接规则(不包含apiSign参数)，按照升序排列成字符串
限制：需要验签的时间为2s每次

格式：apiAccessKey=您的apiAccessKey&apiTimeStamp=当前时间戳

先用sha加密方式加密您的secretkey，将加密后的secretkey与上面URL升序排列的字符串进行HmacSHA256加密得到apiSign

最后请求URL中的格式为

domin(api域名)/apiAccessKey=您的apiAccessKey&apiTimeStamp=当前时间戳&apiSign=上面签名得到的字符串apiSign

如果是Body数据则放RequestBody中传输(字符串的json格式)

* apiAccessKey：您的accessKey
* apiTimeStamp：当前时间戳(确保与服务器时间不超过30S)

# BitAsset API接口 （2018-07-18）

## 1.1 Rest接口，不需认证

### 1.1.1 获取交易对信息

#### 请求

GET /v1/cash/public/symbols

#### 响应

{
    "code": 0,
    "data": [
        {
            "amountDecimal": 6,
            "baseCurrency": "BTC",
            "id": 1,
            "makerFeeRatio": 0.001,
            "name": "ETH-BTC",
            "priceDecimal": 3,
            "quoteCurrency": "ETH",
            "takerFeeRatio": 0.002
        },
        {
            "amountDecimal": 6,
            "baseCurrency": "BTC",
            "id": 2,
            "makerFeeRatio": 0.001,
            "name": "EOS-BTC",
            "priceDecimal": 3,
            "quoteCurrency": "EOS",
            "takerFeeRatio": 0.002
        },
        {
            "amountDecimal": 6,
            "baseCurrency": "BTC",
            "id": 3,
            "makerFeeRatio": 0.001,
            "name": "NEO-BTC",
            "priceDecimal": 3,
            "quoteCurrency": "NEO",
            "takerFeeRatio": 0.002
        }
    ],
    "msg": "success"
}

* amountDecimal:数量精度控制
* priceDecimal：价格精度控制
* baseCurrency：基础货币名称
* quoteCurrency：商品货币名称
* id：交易对ID
* name：交易对名称
* takerFeeRatio：Taker手续费率
* makerFeeRatio：Maker手续费率

### 1.1.2 获取币种信息

#### 请求

GET /v1/cash/public/currencies

#### 响应

{
    "code": 0,
    "data": [
        {
            "id": 1,
            "name": "ETH"
        },
        {
            "id": 2,
            "name": "BTC"
        },
        {
            "id": 3,
            "name": "EOS"
        },
        {
            "id": 4,
            "name": "NEO"
        },
        {
            "id": 5,
            "name": "ETC"
        },
        {
            "id": 6,
            "name": "BCH"
        }
    ],
    "msg": "success"
}

* id：货币ID
* name：货币名称

### 1.1.3 获取系统时间

#### 请求

GET /v1/cash/public/server-time

#### 响应

{"code":0,"msg":"success","data":1531897504513}

### 1.1.4 获取买卖深度

#### 请求

GET /v1/cash/public/query-depth?contractId=1

* contractId:交易对id

#### 响应

{
    "code": 0,
    "data": {
        "asks": [
            {
                "price": "1.2",
                "quantity": "0.1"
            },
            {
                "price": "1.3",
                "quantity": "0.1"
            }
        ],
        "bids": [
            {
                "price": "1",
                "quantity": "0.06"
            },
            {
                "price": "0.9",
                "quantity": "0.5"
            },
            {
                "price": "0.8",
                "quantity": "0.3"
            },
            {
                "price": "0.7",
                "quantity": "0.1"
            }
        ],
        "contractId": 1,
        "lastPrice": "1",
        "timestamp": 1531986746968
    },
    "msg": "success"
}

* contractId：交易对ID
* timestamp：时间戳
* lastPrice：最新价
* bids：最多10个，price：价格，quantity：数量；买1到买10的价格和数量
* asks：最多10个，price：价格，quantity：数量；卖1到卖10的价格和数量

## 1.2 Rest接口，需要认证

### 1.2.1 合法签名

* 方法请求地址
* API 访问密钥【apiAccessKey】：您申请的 APIKEY 中的AccessKey。
* 时间戳【apiTimeStamp】：用户当前时间戳，确保请求与服务器的时间在30s内
* 签名【apiSign】：签名计算得出的值，用于确保签名有效和未被篡改。

### 1.2.1 获取用户资产钱包

#### 请求

GET /v1/cash/accounts/balance

##### URL参数

* API 访问密钥【apiAccessKey】：您申请的 APIKEY 中的AccessKey。
* 时间戳【apiTimeStamp】：用户当前时间戳，确保请求与服务器的时间在30s内
* 签名【apiSign】：签名计算得出的值，用于确保签名有效和未被篡改。

#### 响应

{
    "code": 0,
    "data": [
        {
            "available": "10000000000",
            "balance": "10000000000",
            "currency": "ETH",
            "frozen": "0"
        },
        {
            "available": "9999961151.90906",
            "balance": "9999999883.92238",
            "currency": "BTC",
            "frozen": "38732.01332"
        }
    ],
    "msg": "success"
}

* available：可用资金
* balance：总资金
* currency：币种名称
* frozen：冻结金额

### 1.2.2 获取当前委托

#### 请求

GET /v1/cash/accounts/order/active

##### URL参数

* API 访问密钥【apiAccessKey】：您申请的 APIKEY 中的AccessKey。
* 时间戳【apiTimeStamp】：用户当前时间戳，确保请求与服务器的时间在30s内。
* 交易对id【contractId】: 交易对id。
* 签名【apiSign】：签名计算得出的值，用于确保签名有效和未被篡改。

#### 响应

{
    "code": 0,
    "data": [
        {
            "clientOrderId": "f75302fc-58d1-400f-ba63-dc84bd9f1b8c",
            "contractId": 1,
            "filled": false,
            "leftQuantity": "0.1",
            "orderId": "1531965808308622",
            "orderType": "1",
            "placeTimestamp": 1531972801851103,
            "price": "0.8",
            "quantity": "0.1",
            "side": "1",
            "timeInForce": "1"
        },
        {
            "clientOrderId": "b2f07cf2-af6c-4b08-a5f7-410c28d8f28f",
            "contractId": 1,
            "filled": false,
            "leftQuantity": "0.1",
            "orderId": "1531965808308621",
            "orderType": "1",
            "placeTimestamp": 1531972746623,
            "price": "0.8",
            "quantity": "0.1",
            "side": "1",
            "timeInForce": "1"
        }
    ],
    "msg": "success"
}

* contractId：交易对id
* filled:是否完全成交
* leftQuantity：剩余成交数量
* orderId：订单id
* timeInForce：1(GTC成交),2(IOC成交)，默认前者
* orderType：1(限价)3(市价)
* placeTimestamp：时间戳
* price：下单价格
* quantity：下单数量
* side：buy:1 sell:-1

### 1.2.3 下单

#### 请求

POST /v1/cash/trade/order

##### URL参数

* API 访问密钥【apiAccessKey】：您申请的 APIKEY 中的AccessKey。
* 时间戳【apiTimeStamp】：用户当前时间戳，确保请求与服务器的时间在30s内。
* 签名【apiSign】：签名计算得出的值，用于确保签名有效和未被篡改。

##### Body参数 PlaceOrderVo placeOrderVo

* contractId：交易对id
* side：buy:1 sell:-1
* price：价格
* quantity：数量
* orderType：1(限价)3(市价)

#### 响应

{"code":0,"msg":"success","data":"1531899974669469"}

* data：委托单id

### 1.2.4 撤单

#### 请求

POST /v1/cash/trade/order/cancel

##### URL参数

* API 访问密钥【apiAccessKey】：您申请的 APIKEY 中的AccessKey。
* 时间戳【apiTimeStamp】：用户当前时间戳，确保请求与服务器的时间在30s内
* 委托单id 【orderId】：需要撤销的委托单id
* 签名【apiSign】：签名计算得出的值，用于确保签名有效和未被篡改。

##### Body参数 CancelOrderVo cancelOrderVo

* contractId：交易对id
* originalOrderId：委托单id(就是上面的orderId)

#### 响应

{"code":0,"msg":"success","data": null}

#### 1.2.5 获取订单信息

#### 请求

GET /v1/cash/accounts/order/get

##### URL参数

* API 访问密钥【apiAccessKey】：您申请的 APIKEY 中的AccessKey。
* 时间戳【apiTimeStamp】：用户当前时间戳，确保请求与服务器的时间在30s内
* 委托单id【orderId】：委托单id
* 签名【apiSign】：签名计算得出的值，用于确保签名有效和未被篡改。

#### 响应

{
    "code": 0,
    "data": {
        "canceledQuantity": 0.200000000000000000,
        "clientOrderId": "e5cd3ed5-d711-4104-8e6f-035b0d2548da",
        "contractId": 1,
        "filledCurrency": 0E-18,
        "filledQuantity": 0E-18,
        "makerFeeRatio": 0.001000000000000000,
        "minimalQuantity": 0E-18,
        "orderType": 1,
        "price": 0.780000000000000000,
        "quantity": 0.200000000000000000,
        "side": 1,
        "status": 3,
        "stopCondition": 0,
        "stopPrice": 0E-18,
        "takerFeeRatio": 0.002000000000000000,
        "timeInForce": 1,
        "timestamp": 1531979000752,
        "userId": 6,
        "uuid": "1531965808308623"
    },
    "msg": "success"
}

* filledCurrency：已成交金额
* filledQuantity：已成交数量
* canceledQuantity：撤单数量
* contractId：交易对id
* takerFeeRatio：Taker手续费率
* makerFeeRatio：Maker手续费率
* timeInForce：1(GTC成交),2(IOC成交)，默认前者
* price：下单价格
* quantity：下单数量
* side：buy:1 sell:-1
* status：交易状态：0-未成交，1-部分成交，2-全部成交，3-撤单
* timestamp：
* uuid：即orderId,委托单id
* userId：用户id
* timestamp：时间戳
* orderType:1(限价)3(市价)

### 批量获取订单

#### 请求

POST 1/cash/accounts/orders/get

##### URL参数

* API 访问密钥【apiAccessKey】：您申请的 APIKEY 中的AccessKey。
* 时间戳【apiTimeStamp】：用户当前时间戳，确保请求与服务器的时间在30s内
* 签名【apiSign】：签名计算得出的值，用于确保签名有效和未被篡改。

##### Body参数 List<String> orderList

* 是一个订单id集合  ---- 直接传  ["1532446623381025"] 类似这种即可

#### 响应

{
    "code": 0,
    "data": [
        {
            "canceledQuantity": 0E-18,
            "clientOrderId": "0bf9b194-1003-4849-88ab-187fc5435c0d",
            "contractId": 1,
            "filledCurrency": 0E-18,
            "filledQuantity": 0E-18,
            "makerFeeRatio": 0.001000000000000000,
            "minimalQuantity": 0E-18,
            "orderType": 1,
            "price": 1.100000000000000000,
            "quantity": 0.200000000000000000,
            "side": 1,
            "status": 0,
            "stopCondition": 0,
            "stopPrice": 0E-18,
            "takerFeeRatio": 0.002000000000000000,
            "timeInForce": 1,
            "timestamp": 1532482918468,
            "userId": 10086,
            "uuid": "1532446623381025"
        }
    ],
    "msg": "success"
}

* filledCurrency：已成交金额
* filledQuantity：已成交数量
* canceledQuantity：撤单数量
* contractId：交易对id
* takerFeeRatio：Taker手续费率
* makerFeeRatio：Maker手续费率
* timeInForce：1(GTC成交),2(IOC成交)，默认前者
* price：下单价格
* quantity：下单数量
* side：buy:1 sell:-1
* status：交易状态：0-未成交，1-部分成交，2-全部成交，3-撤单
* timestamp：
* uuid：即orderId,委托单id
* userId：用户id
* timestamp：时间戳
* orderType:1(限价)3(市价)

