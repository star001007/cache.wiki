* [Table of Contents](#table-of-contents)
   * [1、用户期权未平、已平持仓业务](#1用户期权未平已平持仓业务)
      * [1.1 获取筛选的期权交易对id列表](#11-获取筛选的期权交易对id列表)
      * [1.2 未平持仓接口](#12-未平持仓接口)
      * [1.3 已平持仓接口](#13-已平持仓接口)
   * [2、期权专家用户申请](#2期权专家用户申请)
      * [2.1、查用户基本信息配置接口](#21查用户基本信息配置接口)
      * [2.2、申请提交接口](#22申请提交接口)
      * [2.3、查看申请情况](#23查看申请情况)
   * [3、个人中心部分接口](#3个人中心部分接口)
      * [3.1、结算接口](#31结算接口)
      * [3.2、交收记录](#32交收记录)
      * [3.3、保证金记录](#33保证金记录)
      * [3.4、备兑记录](#34备兑记录)
   * [其他](#其他)
      * [4.1、期权档位间隔接口](#41期权档位间隔接口)



# 1、用户期权未平、已平持仓业务
## 1.1 获取筛选的期权交易对id列表

**简要描述：** 

- 参照文档 https://gitee.com/star001007/ft-docs/blob/master/api/3.market.md#11-%E8%8E%B7%E5%8F%96%E6%89%80%E6%9C%89%E4%BA%A4%E6%98%93%E5%AF%B9

![输入图片说明](https://images.gitee.com/uploads/images/2020/0419/195535_38054d55_5522919.png "屏幕截图.png")
## 1.2 未平持仓接口

**简要描述：** 

- 未平持仓接口

**请求URL：** 
- ` /api/v1/options/get_opt `
  

**请求方式：**
- post 

**登录授权：**
- 是

**参数：** 

|参数名|必选|类型|中文说明|备注|
|:----    |:---|:----- |:-----   |:-----|
| symbol_ids  |否  |int |交易对id   |如多个交易对id，需传多个symbol_ids参数|
| open_mode  |否  |int |开仓模式|# 开仓模式，买入：1；备兑卖出：2；保证金卖出：3|
| page_index |是  |int | 第几页    |如 1|
| page_size |否  |int | 每页数目    |如 10|


**传参示例：**
```
page_index=1&open_volume=1&symbol_ids=1001&symbol_ids=1002
```
**返回示例**

```php
{
    "data": {
        "items": [
            {
                #可用  open_volume- frozen_volume；
                #总量 open_volume
                "covered_frozen": 0, # 冻结备兑资产数量（备兑占用）
                "expiration_date": 1586509200, # 期权到期日时间戳
                "margin_frozen": 0, # 此持仓当前冻结的保证金数额（保证金占用）
                "open_mode": 1, # 开仓模式，买入：1；备兑卖出：2；保证金卖出：3
                "open_mode_params": "buy", 
                # 开仓模式, 买入：`buy`;备兑卖出：`covered_sell`；保证金卖出：`margin_sell`
                # "简易模式 - 限价平仓"时使用
                "open_profit": 0, # 浮动盈亏
                "open_profit_rate": -19.25, # 浮盈率
                "open_volume": 10, # 未平仓合约数（持仓（张））
                "frozen_volume":1, # 冻结开仓数量
                "symbol": "BTC-0410-7000-C", # 2020-09-16，调整为交易对代码
                "symbol_id": 1002, # 交易对id
                "name":"BTC-0410-7000-C", #交易对名称
                "code":"BTC-0410-7000-C", #交易对代码
                "avg_cost": 78.84, # 持仓成本
                "net_inflow": -315.36, # 净流入
                "outflow": 182.25, # 总流出
                "margin_call": 15.22, # 保证金催缴
            },
            {
                "close_profit": 0,
                "close_time": "",
                "covered_frozen": 0,
                "expiration_date": 1586509200,
                "margin_frozen": 0,
                "open_mode": 1,
                "open_mode_params": "buy", 
                # 开仓模式, 买入：`buy`;备兑卖出：`covered_sell`；保证金卖出：`margin_sell`
                # "简易模式 - 限价平仓"时使用
                "open_profit": 0,   # 浮动盈亏
                "open_profit_rate": -19.25, # 浮盈率
                "open_volume": 10,
                "position_period": "",
                "symbol": "BTC-0410-7250-C",
                "symbol_id": 1001,
                "avg_cost": 16.84, # 持仓成本
                "net_inflow": -32.25, # 净流入
                "outflow": 182.25, # 总流出
                "margin_call": 0, # 保证金催缴
            }
        ],
        "page": {
            "total": 2,
            "page_size": 10
        }
    },
    "errmsg": "",
    "errno": 0
}
```
> 浮动盈亏的动态更新（根据市价进行动态更新）
> 1) 若 open_mode = 1，值为：总市值（open_volume * 市价）+ net_inflow
> 2) 若 open_mode 不等于 1，值为：net_inflow - 总市值（open_volume * 市价）
>
>
> 浮盈率的动态更新（根据变动的浮动盈亏进行动态更新）
> 浮动盈亏 / outflow
>

## 1.3 已平持仓接口

**简要描述：** 

- 已平持仓接口

**请求URL：** 
- ` /api/v1/options/get_opt_close `

**请求方式：**
- get 

**登录授权：**
- 是

**参数：** 

|参数名|必选|类型|中文说明|备注|
|:----    |:---|:----- |:-----   |:-----|
| open_mode  |否  |int |开仓模式|# 开仓模式，买入：1；备兑卖出：2；保证金卖出：3|
| page_index |是  |int | 第几页    |如 1|
| page_size |是  |int | 每页数目    |如 10|

**返回示例**

```php
{
    "data": {
        "items": [
            {
                "deal_time": 1587368847, # 平仓时间
                "open_mode": 1, # 开仓模式，买入：1；备兑卖出：2；保证金卖出：3 
                "open_time": 1587368847, # 开仓时间
                "profit": 33, # 实际盈亏
                "symbol": "BTC-0410-7250-C", # # 2020-09-16，调整为交易对代码
                "symbol_id": 1001 #交易对id
                "name":"BTC-0410-7000-C", #交易对名称，展示用
                "code":"BTC-0410-7000-C", #交易对代码，传参用
            }
        ],
        "page": {
            "total": 1,
            "page_size": 10
        }
    },
    "errmsg": "",
    "errno": 0
}

```

# 2、期权专家用户申请

## 2.1、查用户基本信息配置接口
**简要描述：** 

- 查用户kyc认证接口

**请求URL：** 
- ` /api/v1/user/info  `

**登录授权：**
- 是 

**请求参数：**

| 字段名   | 字段类型 |  是否必须 |  中文说明  |  备注      |
|----------|----------|-----------|------------|------------|
| option   | int | 是 | 期权专家获取用户配置等信息 |如 1|

**返回示例**

```php
{
    "errno": 0,
    "errmsg": "SUCCESS!",
    "data": {
        "email": "1007@qq.com",
        "mobile": "13301326395",
        "reg_country": "CN",  # 注册地所在的国家代码 
        "roles": [
            1, # 普通用户
            4, #普通专家
            5, #高级专家
    
        ],
         "qrCode": {# url 二维码地址
            "url": "https://api.qrserver.com/v1/create-qr-code/?data=otpauth%3A%2F%2Ftotp%2Fbitwell%3A15011317383%3Fsecret%3DK54KQVM7DY5NQN5U&size=200x200&ecc=M", 
            "secret": "K54KQVM7DY5NQN5U" # 秘钥
        }, 
        "auth": {   # 认证信息  true：已认证；false：未认证
            "mobile": true, # 手机号
            "email": true, # 邮件
            "google_auth": true, # google
            "trade_pwd": false, # 资金密码
            "identity_verified": true # kyc实名认证
        },
        "attrs": {
            "user_grade": "10", # 用户等级
            "fee_discount": "8"  # 用户佣金折扣
        }
        "balance": "100", //用户余额
        "grade_configs": {
            "general": "0.5", // 期权普通专家资金要求
            "advanced": "5", //期权高级专家资金要求
            "coin": "BTC" // 资金单位
        },
    }
}
```

## 2.2、申请提交接口
**简要描述：** 

- 申请提交接口

**请求URL：** 
- ` /api/v1/common/expert/apply `
  

**请求方式：**
- post 

**登录授权：**
- 是

**参数：** 

| 字段名   | 字段类型 |  是否必须 |  中文说明  |  备注      |
|----------|----------|-----------|------------|------------|
| expert   | int | 是 | 申请等级id |如4。4：普通专家； 5：高级专家    |


 **返回示例**

```php
{
    "errno": 0,
    "errmsg": "成功",
    "data": []
}

```
## 2.3、查看申请情况
**简要描述：** 

- 查看申请情况

**请求URL：** 
- ` /api/v1/common/expert/applyinfo `
  

**请求方式：**
-  get

**登录授权：**
- 是

**返回示例**

```php
{
    "errno": 0,
    "errmsg": "suceess",
    "data": [
        {
            "expert": "4",  # 专家等级，普通 4；高级 5
            "verifyflag": "0", # 审核状态  -1:被拒绝 0:待审核 1:审核通过
            "created_at": "2020-04-19 16:08:42",
            "updated_at": "2020-04-21 17:40:21"
        }
    ]
}

```
# 3、个人中心部分接口
## 3.1、结算接口
**简要描述：** 

- 结算接口

**请求URL：** 
- ` /api/v1/options/settlement `
  

**请求方式：**
- get 

**登录授权：**
- 是

**参数：** 

| 字段名   | 字段类型 |  是否必须 |  中文说明  |  备注      |
|----------|----------|-----------|------------|------------|
| page_index   | int | 是 | 第几页|   1  |
| page_size   | int | 是 | 每页数目 |10|


 **返回示例**

```php
{
    "data": {
        "items": [
            {
                "deal_time": 1587439999, # 时间
                "margin_change": 44, # 保证金变动
                "open_mode": 1, # 开仓模式，买入：1；备兑卖出：2；保证金卖出：3
                "open_volume": 111, # 结算持仓量
                "symbol": "BTC-0424-6500-P", # 交易对名称
                "symbol_id": 1033 # 交易对id
                "name":"BTC-0410-7000-C", #交易对名称
                "code":"BTC-0410-7000-C", #交易对代码  
            }
        ],
        "page": {
            "total": 1,
            "page_size": 10
        }
    },
    "errmsg": "",
    "errno": 0
}

```

## 3.2、交收记录
**简要描述：** 

- 交收记录

**请求URL：** 
- `/api/v1/options/delivery`

**请求方式：**
- get 

**登录授权：**
- 是

**参数：** 

| 字段名   | 字段类型 |  是否必须 |  中文说明  |  备注      |
|----------|----------|-----------|------------|------------|
| page_index   | int | 是 | 第几页|   1  |
| page_size   | int | 是 | 每页数目 |10|

 **返回示例**

```php
{
    "data": {
        "items": [
            {
                "deal_time": 1587478229, # 时间
                "delivery_volume": 11, # 交收数量
                "hedge_volume": 5, # 对冲数量
                "open_mode": 1, # 开仓模式，买入：1；备兑卖出：2；保证金卖出：3
                "profit": 33, # 交收盈利
                "debit": 0, # 交收欠款
                "state": 1, # 期权状态，1 平值；2 实值；3 虚值
                "symbol": "BTC-0424-6250-P", # 交收合约名称
                "symbol_id": 1034
                "name":"BTC-0410-7000-C", #交易对名称
                "code":"BTC-0410-7000-C", #交易对代码
                "delivery_asset": "USDT"
                "delivery_price": 9831.331332 #交收价格
            }
        ],
        "page": {
            "total": 1,
            "page_size": 10
        }
    },
    "errmsg": "",
    "errno": 0
}

```

## 3.3、保证金记录
**简要描述：** 

- 保证金记录

**请求URL：** 
- ` /api/v1/options/margin `
  

**请求方式：**
- get 

**登录授权：**
- 是

**参数：** 

| 字段名   | 字段类型 |  是否必须 |  中文说明  |  备注      |
|----------|----------|-----------|------------|------------|
| operate_type   | int | 是 | 操作类型 |     |
| page_index   | int | 是 | 第几页|   1  |
| page_size   | int | 是 | 每页数目 |10|

 **返回示例**

```php
{
    "data": {
        "items": [
            {
                "balance": 22, # 余额
                "change": 11, # 变更金额
                "operate_type": 1  # 操作类型：1，委托冻结：2，委托清算；3，每日结算；4，交收结算
                "time": 1587477709 # 时间
                "symbol": "BTC-0424-6250-P", # 交收合约名称
                "symbol_id": 1034,
                "name":"BTC-0410-7000-C", #交易对名称
                "code":"BTC-0410-7000-C", #交易对代码  
            }
        ],
        "page": {
            "total": 1,
            "page_size": 10
        }
    },
    "errmsg": "",
    "errno": 0
}

```

## 3.4、备兑记录
**简要描述：** 

- 备兑记录

**请求URL：** 
- ` /api/v1/options/covered `
  

**请求方式：**
- get 

**登录授权：**
- 是

**参数：** 

| 字段名   | 字段类型 |  是否必须 |  中文说明  |  备注      |
|----------|----------|-----------|------------|------------|
| operate_type   | int | 是 | 操作类型 |     |
| page_index   | int | 是 | 第几页|   1  |
| page_size   | int | 是 | 每页数目 |10|

 **返回示例**

```php
{
    "data": {
        "items": [
            {
                "balance": 22, # 余额
                "change": 11, # 变更金额
                "operate_type": 1  #  操作类型：1，委托冻结：2，委托清算；3，交收结算；
                "time": 1587477709 # 时间
                "symbol": "BTC-0424-6250-P", # 交收合约名称
                "symbol_id": 1034,
              	"name":"BTC-0410-7000-C", #交易对名称
                "code":"BTC-0410-7000-C", #交易对代码
            }
        ],
        "page": {
            "total": 1,
            "page_size": 10
        }
    },
    "errmsg": "",
    "errno": 0
}

```

# 其他
## 4.1、期权档位间隔接口
**简要描述：** 

- 期权档位间隔

**请求URL：** 
- ` /pub/api/v1/options/easy_choose `

**请求方式：**
- get 

**参数：** 

| 字段名   | 字段类型 |  是否必须 |  中文说明  |  备注      |
|----------|----------|-----------|------------|------------|
| market   | string | 是 | 市场| 期权：options  |


 **返回示例**

```php
{
    "data": {
        "amount": 10, # 期权张数
        "price_jump": { # 期权档位间隔
            "BTC": 500,
            "MKR": 100,
            "NEST": 0.1
        },
     	 "switch": 1 #轻松选开关，1 关闭；0 开启
    },
    "errmsg": "",
    "errno": 0
}

```

