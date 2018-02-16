# Public API
This API provides access to such information as tickers of currency pairs, active orders on different pairs, the latest trades for each pair etc.

[Official documentation](https://wex.com/api/3/docs) or [here](https://wex.nz/api/3/docs)
## Info
This method provides all the information about currently active pairs, such as the maximum number of digits after the decimal point, the minimum price, the maximum price, the minimum transaction size, whether the pair is hidden, the commission for each pair.

Code:

`Info info = new WexClient("https://wex.com").publicApi().getInfo();`

Equals request:

`GET https://wex.com/api/3/info`
## Ticker
This method provides all the information about currently active pairs, such as: the maximum price, the minimum price, average price, trade volume, trade volume in currency, the last trade, Buy and Sell price.

Code:

```
Map<String, Ticker> tickers = new WexClient("https://wex.com")
    .publicApi()
    .getTicker("btc_usd")
    .execute();
```

Equals request:

`GET https://wex.com/api/3/ticker/btc_usd`
## Depth
This method provides the information about active orders on the pair.

Code:

```
Map<String, Depth> depths = new WexClient("https://wex.com")
    .publicApi()
    .getDepth("btc_usd")
    .execute();
```

Equals request:

`GET https://wex.com/api/3/depth/btc_usd`
## Trades
This method provides the information about the last trades.

Code:

```
Map<String, List<Trade>> tradeMap = new WexClient("https://wex.com")
    .publicApi()
    .getTrade("btc_usd")
    .execute();
```

Equals request:

`GET https://wex.com/api/3/trades/btc_usd`

## Also
All methods with **execute()** can have additional parameters. For example:

```
new WexClient("https://wex.com")
    .publicApi()
    .getDepth("btc_usd")
    .setLimit(1)        // indicates how many orders should be displayed
    .ignoreInvalid()    // request has no error for a non-existent pair
    .execute();
```
# Trade API
## GetInfo
Returns information about the user’s current balance, API-key privileges, the number of open orders and Server Time.

Code:

```
GetInfo info = new WexClient("https://wex.nz", key, secret)
    .tradeApi()
    .getInfo();
```

Equals request:

```
POST https://wex.nz/tapi

HEADERS:
    Key  -> <API-key from account>
    Sign -> <From all parameters from request's body and secret-key from account>

BODY:
    method=getInfo&nonce=0

```
## Trade
The basic method that can be used for creating orders and trading on the exchange.

Code:

```
Trade trade = new WexClient("https://wex.nz", key, secret)
    .tradeApi()
    .trade(
        "btc_usd", 
        OrderType.BUY, 
        BigDecimal.valueOf(100.0), 
        BigDecimal.valueOf(1.0)
    );
```

Equals request:

```
POST https://wex.nz/tapi
<<HEADERS>>
<<BODY>>
```
## ActiveOrders
Returns the list of your active orders.

Code:

```
ActiveOrders orders = new WexClient("https://wex.nz", key, secret)
    .tradeApi()
    .activeOrders("btc_usd");
```

Equals request:

```
POST https://wex.nz/tapi
<<HEADERS>>
<<BODY>>
```
## OrderInfo
Returns the information on particular order.

Code:

```
OrderInfo info = new WexClient("https://wex.nz", key, secret)
    .tradeApi()
    .orderInfo(12345);
```

Equals request:

```
POST https://wex.nz/tapi
<<HEADERS>>
<<BODY>>
```
## CancelOrder
This method is used for order cancelation.

Code:

```
CancelOrder cancel = new WexClient("https://wex.nz", key, secret)
    .tradeApi()
    .cancelOrder(12345);
```

Equals request:

```
POST https://wex.nz/tapi
<<HEADERS>>
<<BODY>>
```
## TradeHistory
Returns trade history.

Code:

```
TradeHistory history = new WexClient("https://wex.nz", key, secret)
    .tradeApi()
    .tradeHistory()
    .from(1234)
    .count(1)                 
    .fromId(1234)             
    .endId(1234)              
    .order(SortOrder.DESC)    // sorting
    .since(1234)              // the time to start the display
    .end(1234)                // the time to end the display
    .pair("btc_usd")          // pair to be displayed
    .execute();
```

Equals request:

```
POST https://wex.nz/tapi
<<HEADERS>>
<<BODY>>
```
## TransHistory
Returns the history of transactions.

Code:

```
TransactionsHistory history = new WexClient("https://wex.nz", key, secret)
    .tradeApi()
    .transactionsHistory()
    .from(1234)
    .count(1)
    .fromId(1234)
    .endId(1234)
    .order(SortOrder.DESC)
    .since(1234)
    .end(1234)
    .execute();
```

Equals request:

```
POST https://wex.nz/tapi
<<HEADERS>>
<<BODY>>
```
## CoinDepositAddress
This method can be used to retrieve the address for depositing crypto-currency.

Code:

```
CoinDepositAddress address = new WexClient("https://wex.nz", key, secret)
    .tradeApi()
    .coinDepositAddress(coinName);
```

Equals request:

```
POST https://wex.nz/tapi
<<HEADERS>>
<<BODY>>
```
## WithdrawCoin
The method is designed for cryptocurrency withdrawals.

Code:

```
WithdrawCoin withdrawCoin = new WexClient("https://wex.nz", key, secret)
    .tradeApi()
    .withdrawCoin(coinName, amount, address);
```

Equals request:

```
POST https://wex.nz/tapi
<<HEADERS>>
<<BODY>>
```
## CreateCoupon
This method allows you to create Coupons.

Code:

```
CreateCoupon createCoupon = new WexClient("https://wex.nz", key, secret)
    .tradeApi()
    .createCoupon(currency, amount, receive);
```

Equals request:

```
POST https://wex.nz/tapi
<<HEADERS>>
<<BODY>>
```
## RedeemCoupon
This method is used to redeem coupons.

Code:

```
RedeemCoupon redeemCoupon = new WexClient("https://wex.nz", key, secret)
    .tradeApi()
    .redeemCoupon(coupon);
```

Equals request:

```
POST https://wex.nz/tapi
<<HEADERS>>
<<BODY>>
```
# Push API
## 