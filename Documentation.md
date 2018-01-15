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
## Trade
The basic method that can be used for creating orders and trading on the exchange.
## ActiveOrders
Returns the list of your active orders.
## OrderInfo
Returns the information on particular order.
## CancelOrder
This method is used for order cancelation.
## TradeHistory
Returns trade history.
## TransHistory
Returns the history of transactions.
## CoinDepositAddress
This method can be used to retrieve the address for depositing crypto-currency.
## WithdrawCoin
The method is designed for cryptocurrency withdrawals.
## CreateCoupon
This method allows you to create Coupons.
## RedeemCoupon
This method is used to redeem coupons.
# Push API
## 