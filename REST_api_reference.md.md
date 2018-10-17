# REST_api_reference

>
API Reference
>

`It is recommended to set user agent in the header to be`

```
User-Agent': 'Mozilla/5.0 (Windows NT 6.1; WOW64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/39.0.2171.71 Safari/537.36'
``` 

>
API reference
>

| API name | Request Address | Request description | `Access Key` required |
| -------- | -------- |-------- |-------- |
| Market data   | <a href="#api/v1/coin_matching">`GET` api/v1/coin_matching</a> | Get all trading pairs |  ✖ |
| Market data   | <a href="#api/v1/kline">`GET` api/v1/kline</a> | Get trading pair K chart |  ✖ |
| Market data   | <a href="#api/v1/transaction/realtimeDone">`GET` api/v1/transaction/realtimeDone</a> |Real-time transaction data |  ✖ |
| Market data   | <a href="#api/v1/ticker">`GET` api/v1/ticker</a> |Get symbol market data|  ✖ |
| Market data   | <a href="#api/v1/ticker_all">`GET` api/v1/ticker_all</a> |Get all market data|  ✖ |
| Market data   | <a href="#api/v1/getLatestPrice">`GET` api/v1/getLatestPrice</a> |Get the latest price of the specified coin |  ✔ |
| Market data   | <a href="#api/v1/transactionRate">`GET` api/v1/transactionRate</a> |Trading fee rate |  ✖ |
| Transaction coin info   | <a href="#api/v1/currencyList">`GET` api/v1/currencyList</a> | The list of currencies available|  ✖ |
| User info   | <a href="#api/v1/currencyBalance">`GET` api/v1/currencyBalance</a> | Get users’ balance info of specified coin |  ✔ |
| Trade   | <a href="#api/v1/transaction/limit">`POST` api/v1/transaction/limit</a> | Limit order|  ✔ |
| Trade   | <a href="#api/v1/transaction/now">`POST` api/v1/transaction/now</a> | Market order|  ✔ |
| Trade   | <a href="#api/v1/transaction/back">`POST` api/v1/transaction/back</a> | Cancel orders|  ✔ |
| Order   | <a href="#api/v1/transaction/current">`GET` api/v1/transaction/current</a> | Open orders|  ✔ |
| Order   | <a href="#api/v1/transaction/history">`GET` api/v1/transaction/history</a> | Order history|  ✔ |
| Order   | <a href="#api/v1/transaction/info">`GET` api/v1/transaction/info</a> | Get order details|  ✔ |
| Order   | <a href="#api/v1/transaction/buy_sell_queue">`GET` api/v1/transaction/buy_sell_queue</a> | Get data of buying and selling list |  ✖ |

### <a name="api/v1/coin_matching">`GET` `Get all trading pairs` api/v1/coin_matching </a>

- Request parameter:

`None`

- Return parameters:

| Field	|Type	| Description |
| -------- | -------- |-------- |
| id | Numeric | Trading pair ID |
| pageIdentifier | String | Coin short name in English|
| matchcoins.id | String | id |
| matchcoins.eid | String | eid |
| matchcoins.isMain | String | Mainstream coins |
| matchcoins.isLabel | String | Label or not |
| matchcoins.labelText | String | Label text |
| matchcoins.pageIdentifier | String | Coin short name in English |
| matchcoins.matchcoin_id | String | matchcoin_id |
| matchcoins.price | String | Last price |
| matchcoins.updown | String | Coin appreciation percent |
| matchcoins.hour24 | String | Coin appreciation percent |
| matchcoins.high | String | Highest price |
| matchcoins.low | String | Lowest price |
| matchcoins.count_decimals | String | Coin precision |
| matchcoins.market_min_price | String | Lowest market price |
| matchcoins.market_min_count | String | Min coin amount |

- Return json:

```json
{
    "status": {
        "code": 200,
        "message": "success"
    },
    "data": [
        {
            "id": 8,
            "pageIdentifier": "USD.T",
            "eid": "jya7ma",
            "matchcoins": [
                {
                    "id": 12,
                    "isMain": 0,
                    "isLabel": 0,
                    "labelText": "",
                    "pageIdentifier": "IMX",
                    "matchcoin_id": 19,
                    "price": "0.5100",
                    "high": "0.0000",
                    "low": "0.0000",
                    "updown": "0.00",
                    "hour24": "0.00",
                    "cny": "3.34",
                    "decimals": 4,
                    "count_decimals": 2,
                    "market_min_price": "1.000000000000000000",
                    "market_min_count": "1.000000000000000000"
                }
            ]
        }
    ]
}
```
### <a name="api/v1/kline">`GET` `Get trading pair K chart` api/v1/kline </a>

- Request parameter:

| Field	|Type	| Description | Value range |
| -------- | -------- |-------- |-------- |
|matchcoin_id	| Number	| Trading pair ID| |
|time_type	| Number	| K line chart type | `1,5,15,30,60,240,D,W,M`|

- Return parameters:

| Field	|Type	| Description |
| -------- | -------- |-------- |
| time | TIMESTAMP | K chart time|
| amount | Float | Transaction amount|
| count | DECIMAL | Completion orders|
| open | DECIMAL | Opening price|
| close | DECIMAL | Closing price|
| low | DECIMAL | Lowest price|
| high | DECIMAL | Highest price|
| volume | DECIMAL | Transaction volume |

- Return json:

```json
{
    "status": {
        "code": 200,
        "message": "success"
    },
    "data": [
        {
            "time": 1522540800000,
            "amount": "46950.00000000",
            "count": 1570,
            "open": 108,
            "close": 108,
            "low": 100,
            "high": 120,
            "volume": "5155195.00000000"
        }
    ]
}
```

### <a name="api/v1/transaction/realtimeDone">`GET` `Real-time transaction data` api/v1/transaction/realtimeDone </a>

- Request parameter:

| Field	|Type	| Description | Value range |
| -------- | -------- |-------- |-------- |
|matchcoin_id	| Number	| Trading pair ID| Required |

- Return parameters:

| Field	|Type	| Description |
| -------- | -------- |-------- |
| time | TIMESTAMP | K chart time|
| in_out | BOOL | Buy/Sell |
| price | DECIMAL | Price|
| count | DECIMAL | Amount|

- Return json:

```json
{
    "status": {
        "code": 200,
        "message": "success"
    },
    "data": [
        {
            "time": "03:48:56",
            "in_out": false,
            "price": 1,
            "count": 21
        }
    ]
}
```

### <a name="api/v1/ticker">`GET` `Get symbol market data` api/v1/ticker </a>

- Request parameter:

| Field	|Type	| Description | Value range |
| -------- | -------- |-------- |-------- |
|matchcoin_id	| Number	| Corresponding coin ID | Required| 

- Return parameters:

| Field	|Type	| Description |
| -------- | -------- |-------- |
| high | String | High price |
| last | String | Last price |
| low | String | Low price |
| vol | String | 24h average price |
| buy | String | Buying price |
| sell | String | Selling price |

- Return json:

```json
{
    "status": {
        "code": "200",
        "message": "success"
    },
    "data": {
        "high": "0.0642",
        "last": "0.0642",
        "low": "0.0642",
        "vol": 20.58,
        "buy": 0.0009,
        "sell": 0.001
    }
}
```

### <a name="api/v1/ticker_all">`GET` `Get all market data` api/v1/ticker_all </a>

- Return parameters:

| Field	|Type	| Description |
| -------- | -------- |-------- |
| date | Int | timestamp |
| ticker | Object |  |
| ticker.symbol | String | symbol name |
| ticker.high | String | High price |
| ticker.last | String | Last Price |
| ticker.low | String | Low price |
| ticker.vol | Float | 24h average price |
| ticker.buy | Float | Buy price |
| ticker.sell | Float | Sell price |
| ticker.change | Float | Change price |

- Return json:

```json
{
  "date": 1539743949,
  "ticker": [
    {
      "symbol": "eth_usdt",
      "high": "216.54",
      "last": "215.65",
      "low": "211.87",
      "vol": 12437.03,
      "buy": 215,
      "sell": 215.74,
      "change": 1.17
    }
  ]
}
```

### <a name="api/v1/currencyList">`GET` `The list of currencies available` api/v1/currencyList </a>

- Request parameter:

`None`

- Return parameters:

| Field	|Type	| Description |
| -------- | -------- |-------- |
| id | Numeric | id |
| eid | String | eid |
| pageIdentifier | String | Coin short name in English|
| prop_balance | String | Deposit limit|
| fullName | String | Coin full name in English|
| isWallet | Numeric | Support wallet transaction or not (deposit, withdraw)|
| isLabel | String | Withdrawal needs label value or not|
| propFixed | Numeric | Withdrawal fee is fixed or not|
| prop_max_balance | DECIMAL | Max withdrawal amount|
| propCost | DECIMAL | Withdrawal fee|
| propMaxCost | DECIMAL | Max withdrawal fee|
| displayNum | Numeric | Displayed decimal places|
| zhName | String | Coin full name in Chinese|
| sort | String | Sort|
| labelText | String | Label text|

- Return json:

```json
{
    "status": {
        "code": 200,
        "message": "Success"
    },
    "data": [
        {
            "id": 9,
            "pageIdentifier": "ETH",
            "fullName": "Ethereum",
            "isWallet": 0,
            "min_deposit_count": "0.000000",
            "limit_max_count": "1.000000000000000000",
            "limit_min_count": "1.000000000000000000",
            "fee": "0.000000000000000000",
            "displayNum": 8,
            "zhName": "以太坊",
            "coin_promting": null,
            "sort": 3,
            "isLabel": 0,
            "labelText": "",
            "eid": "79ek2e"
        }
    ]
}
```

### <a name="api/v1/getLatestPrice">`GET` `Get the latest price of the specified coin` api/v1/getLatestPrice </a>

- Request parameter:

| Field	|Type	| Description | Value range |
| -------- | -------- |-------- |-------- |
|`Header` Authorization	| String	| Bearer token| Required |
|currency_id	| Number	| Trading pair ID| Required |

- Return parameters:

| Field	|Type	| Description |
| -------- | -------- |-------- |
| data | DECIMAL | Get the latest price of the specified coin|

- Return json:

```json
{
    "status": {
        "code": 200,
        "message": "success"
    },
    "data": 975350
}
```

### <a name="api/v1/transactionRate">`GET` `Trading fee rate` api/v1/transactionRate </a>

- Request parameter:

`None`

- Return parameters:

| Field	|Type	| Description |
| -------- | -------- |-------- |
| lodging_fee | FLOAT | Marker fees |
| eatalone_fee | FLOAT | Taker fees |
| mId | String | Mainstream coin ID |
| cId | String | Corresponding coin ID |
| currency_main.id | Numeric | Mainstream coin ID |
| currency_main.pageIdentifier | String | English short name of mainstream coin  |
| currency.id | Numeric | Corresponding coin ID |
| currency.pageIdentifier | String | English short name of corresponding coin |

- Return json:

```json
{
    "status": {
        "code": 200,
        "message": "success"
    },
    "data": [
        {
            "lodging_fee": 0,
            "eatalone_fee": 0,
            "mId": 8,
            "cId": 9,
            "currency_main": {
                "id": 8,
                "pageIdentifier": "USDT"
            },
            "currency": {
                "id": 9,
                "pageIdentifier": "ETH"
            }
        }
    ]
}

```

### <a name="api/v1/currencyBalance">`GET` `Get users’ balance info of specified coin` api/v1/currencyBalance </a>

- Request parameter:

| Field	|Type	| Description | Value range |
| -------- | -------- |-------- |-------- |
|`Header` Authorization	| String	| Bearer token| Required |
|currency_id	| Number	| Trading pair ID| Required |

- Return parameters:

| Field	|Type	| Description |
| -------- | -------- |-------- |
| balance | DECIMAL | Available balance |
| lock_balance | DECIMAL | Frozen assets |
| balance_total | DECIMAL | Total assets |
| fee | DECIMAL | Withdrawal fee |
| currency | Object | Currency information |

- Return json:

```json
{
    "status": {
        "code": 200,
        "message": "success"
    },
    "data": {
        "balance": "848960.382447940000000000",
        "lock_balance": "649999.499905000000000000",
        "currency_id": 1,
        "balance_total": "1498959.882352940000000000",
        "currency": {
            "id": 1,
            "fee": "1.000000000000000000",
            "limit_max_count": "1.000000000000000000",
            "limit_min_count": "1.000000000000000000",
            "displayNum": 8,
            "min_deposit_count": "10.000000",
            "eid": "74v9je"
        }
    }
}
```

### <a name="api/v1/transaction/limit">`POST` `Limit order` api/v1/transaction/limit </a>

- Request parameter:

| Field	|Type	| Description | Value range |
| -------- | -------- |-------- |-------- |
|`Header` Authorization	| String	| Bearer token| Required |
|matchcoin_id	|Number	| Trading pair ID|
|type	|String	| buy|sell |
|price	|Number	| Price(mainstream coin) |
|count	|Number	| Amount(corresponding coin) |
- Return parameters:

| Field	|Type	| Description |
| -------- | -------- |-------- |
|data	| String	|Order ID|

- Return json:

```json
{
    "status": {
        "code": 200,
        "message": "success"
    },
    "data": "ddd"
}
```

### <a name="api/v1/transaction/now">`POST` `Market order` api/v1/transaction/now </a>

- Request parameter:

| Field	|Type	| Description | Value range |
| -------- | -------- |-------- |-------- |
|`Header` Authorization	| String	| Bearer token| Required |
|matchcoin_id	| Number	| Trading pair ID | Required| 
|type	| String	| buy/sell | buy/sell |
|amount	| Number	| Transaction amount|Amount |

- Return parameters:

| Field	|Type	| Description |
| -------- | -------- |-------- |
|data	| String	|Order ID|

- Return json:

```json
{
    "status": {
        "code": 200,
        "message": "success"
    },
    "data": "ddd"
}
```

### <a name="api/v1/transaction/back">`POST` `Cancel orders` api/v1/transaction/back </a>

- Request parameter:

| Field	|Type	| Description | Value range |
| -------- | -------- |-------- |-------- |
|`Header` Authorization	| String	| Bearer token| Required |
|transaction_eid	| Number	| Order ID | Required| 

- Return parameters:

| Field	|Type	| Description |
| -------- | -------- |-------- |
|data	| BOOL	|Order canceling result|

- Return json:

```json
{
    "status": {
        "code": 200,
        "message": "success"
    },
    "data": true
}
```

### <a name="api/v1/transaction/current">`GET` `Open orders` api/v1/transaction/current </a>

- Request parameter:

| Field	|Type	| Description | Value range |
| -------- | -------- |-------- |-------- |
|`Header` Authorization	| String	| Bearer token| Required |
|matchcoin_id	| Number | Trading pair ID|Get current trading pairs when it is empty, otherwise get all trading pairs.|
|page	| Number | Page |Default is  1|
|perpage	| Number | Number per page |Default is  5|

- Return parameters:

| Field	|Type	| Description |
| -------- | -------- |-------- |
| amount | Numeric |Total open order amount|
| wait_amount | String |Uncompleted transaction amount|
| created_at | String |created_at|
| price | String |Price|
| matchcoin | String |Matchcoin|
| count | String |Open order amount|
| done_amount | String |Completed transaction amount|
| type | String |1 buy, 0 sell|
| eid | String |Cancel eid|

- Return json:

```json
{
  "status" : {
    "message" : "success",
    "code" : 200
  },
  "data" : [
    {
      "amount" : "180.00000000",
      "wait_amount" : 100,
      "created_at" : "2018-03-16 08:48:58",
      "price" : "1.80000000",
      "matchcoin" : "BCH/ETH",
      "count" : "100.00000000",
      "done_amount" : 0,
      "type" : 1,
      "eid" : "dap37e"
    }
  ]
}
```

### <a name="api/v1/transaction/history">`GET` `Order history` api/v1/transaction/history </a>

- Request parameter:

| Field	|Type	| Description | Value range |
| -------- | -------- |-------- |-------- |
|`Header` Authorization	| String	| Bearer token| Required |
|datetype	|Number	| Date type|0:that day, 1: one week, 2: one month, 4: custom start and stop dates|
|matchcoin_id	|Number	 | Trading pair ID|Optional, default is all.|
|status	|Number	 | Transaction type|Optional,Default is All,1:Display executed only|
|startdate	|String	 | Start date|Required when date type is 4.|
|enddate	|String	 | End date|Required when date type is 4.|
|page	|Number	 | Page| Default is 1|
|perpage	|Number	 | Number per page| Default is 5|

- Return parameters:

| Field	|Type	| Description |
| -------- | -------- |-------- |
| created_at | date | Created at |
| matchcoin | Numeric | Trading pair info |
| type | Numeric | 1:Buy,0:Sell |
| price | Numeric/String| Display “market price” when price is 0. |
| count | Numeric | Display “market price” when order amount is 0. |
| amount | Numeric | Display “market price” when total order amount is 0. |
| done_count | Numeric | Total executed amount |
| done_amount | Numeric | Total executed amount |
| wait_amount | Numeric | Unexecuted |
| avg_price | Numeric | Average price |
| status | Numeric | `0: unexecuted, 1: executed, -1:canceled, -2:transaction failed in market price` |

- Return json:

```json
{
	"status": {
		"code": 200,
		"message": "success"
	},
	"data": [{
		"created_at": "2018-03-16 06:17:10",
		"matchcoin": "USD.T/ETH",
		"type": 1,
		"price": "1.02000000",
		"count": "10.00000000",
		"amount": "10.20000000",
		"done_count": "10",
		"done_amount": 10,
		"wait_amount": 0,
		"avg_price": 1.02,
		"status": 1
	}]
}
```

### <a name="api/v1/transaction/info">`GET` `Get order details` api/v1/transaction/info </a>

- Request parameter:

| Field	|Type	| Description | Value range |
| -------- | -------- |-------- |-------- |
|`Header` Authorization	| String	| Bearer token| Required |
|transaction_eid	|String	 | Open order EID Display executed only|Required|

- Return parameters:

| Field	|Type	| Description |
| -------- | -------- |-------- |
| created_at | Numeric | Created at |
| matchcoin | String | Trading pair info |
| type | Numeric | type |
| price | Numeric | Transaction price |
| count | Numeric | Transaction amount |
| amount | Numeric | Amount |
| done_count | Numeric | Transaction amount |
| done_amount | Numeric | Executed mount |
| wait_amount | Numeric | Unexecuted amount |
| avg_price | Numeric | Average price |
| status | Numeric | Status |
| detail.created_at | String | Created at |
| detail.matchcoin | String | Trading pair info |
| detail.type | String | type |
| detail.price | String | Transaction price |
| detail.count | String | Transaction amount |
| detail.total | String | Total executed amount |
| detail.service | String | Fee  |
| detail.pts | String | Point card deduction |

- Return json:

```json
{
    "status": {
        "code": 200,
        "message": "success"
    },
    "data": {
        "created_at": "2018-05-27 09:18:08",
        "matchcoin": "USDT/BTC",
        "type": 0,
        "price": "90.000000000000000000",
        "count": 100,
        "amount": 9000,
        "done_count": "14.0444",
        "done_amount": "1263.9996",
        "wait_amount": 85.9556,
        "avg_price": "90.0002",
        "status": 0,
        "detail": [
            {
                "created_at": "2018-05-27 09:18:08",
                "matchcoin": "USDT/BTC",
                "type": 0,
                "price": "90.000000000000000000",
                "count": "4.000000000000000000",
                "total": "360.000000000000000000",
                "service": "0.360000000000000000",
                "pts": "0.000000000000000000"
            }
        ]
    }
}
```

### <a name="api/v1/transaction/buy_sell_queue">`GET` `Get data of buying and selling list` api/v1/transaction/buy_sell_queue </a>

- Request parameter:

| Field	|Type	| Description | Value range |
| -------- | -------- |-------- |-------- |
|matchcoin_id	| Number	| Trading pair ID |Required|

- Return parameters:

| Field	|Type	| Description |
| -------- | -------- |-------- |
| buy_queues | Object | Buy order |
| buy_queues.count | Numeric | Buy order data  |
| buy_queues.price | Numeric | Price |
| sell_queues | Object | Sell order |
| sell_queues.count | Numeric | Sell order data |
| sell_queues.price | Numeric | Price |

- Return json:

```json
{
  "status": {
    "code": "200",
    "message": "success"
  },
  "data": {
    "buy_queues": [
      {
        "price": 0.5,
        "count": 10
      },
      {
        "price": 0.001,
        "count": 9
      }
    ],
    "sell_queues": [
      {
        "price": 2,
        "count": 1
      }
    ]
  }
}
```



