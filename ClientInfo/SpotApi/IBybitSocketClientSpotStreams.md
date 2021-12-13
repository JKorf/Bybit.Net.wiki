### IBybitSocketClientSpotStreams
*Bybit spot streams*
  

***

<details>
<summary>
<b>SubscribeToAccountUpdatesAsync</b>
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToAccountUpdatesAsync(Action<DataEvent<BybitSpotAccountUpdate>> accountUpdateHandler, Action<DataEvent<BybitSpotOrderUpdate>> orderUpdateHandler, Action<DataEvent<BybitSpotUserTradeUpdate>> tradeUpdateHandler, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`accountUpdateHandler`|Account(balance) update handler|
|`orderUpdateHandler`|Order update handler|
|`tradeUpdateHandler`|User trade update handler|
|`ct`|Cancellation token for closing this subscription|

*Subscribe to account data updates*  

[https://bybit-exchange.github.io/docs/spot/#t-privatetopics](https://bybit-exchange.github.io/docs/spot/#t-privatetopics)  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToBookPriceUpdatesAsync</b>
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToBookPriceUpdatesAsync(string symbol, Action<DataEvent<BybitSpotBookPrice>> handler, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol|
|`handler`|Data handler|
|`ct`|Cancellation token for closing this subscription|

*Subscribe to book price updates*  

[https://bybit-exchange.github.io/docs/spot/#t-websocketv2bookticker](https://bybit-exchange.github.io/docs/spot/#t-websocketv2bookticker)  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToKlineUpdatesAsync</b>
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToKlineUpdatesAsync(string symbol, KlineInterval interval, Action<DataEvent<BybitSpotKlineUpdate>> handler, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol|
|`interval`|Interval of the kline data|
|`handler`|Data handler|
|`ct`|Cancellation token for closing this subscription|

*Subscribe to kline updates*  

[https://bybit-exchange.github.io/docs/spot/#t-websocketv2kline](https://bybit-exchange.github.io/docs/spot/#t-websocketv2kline)  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToOrderBookUpdatesAsync</b>
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToOrderBookUpdatesAsync(string symbol, Action<DataEvent<BybitSpotOrderBookUpdate>> handler, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol|
|`handler`|Data handler|
|`ct`|Cancellation token for closing this subscription|

*Subscribe to order book updates*  

[https://bybit-exchange.github.io/docs/spot/#t-websocketv2depth](https://bybit-exchange.github.io/docs/spot/#t-websocketv2depth)  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToTickerUpdatesAsync</b>
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToTickerUpdatesAsync(string symbol, Action<DataEvent<BybitSpotTickerUpdate>> handler, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol|
|`handler`|Data handler|
|`ct`|Cancellation token for closing this subscription|

*Subscribe to ticker updates*  

[https://bybit-exchange.github.io/docs/spot/#t-websocketv2realtimes](https://bybit-exchange.github.io/docs/spot/#t-websocketv2realtimes)  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToTradeUpdatesAsync</b>
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToTradeUpdatesAsync(string symbol, Action<DataEvent<BybitSpotTradeUpdate>> handler, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol|
|`handler`|Data handler|
|`ct`|Cancellation token for closing this subscription|

*Subscribe to public trade updates*  

[https://bybit-exchange.github.io/docs/spot/#t-websocketv2trade](https://bybit-exchange.github.io/docs/spot/#t-websocketv2trade)  

</p>
</details>
