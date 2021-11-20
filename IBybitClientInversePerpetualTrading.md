### BybitClientInversePerpetualTrading (BybitClientInversePerpetual.Trading)  
*Trad*  
  

***

<details>
<summary>
<b>CancelAllOrdersAsync</b>
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BybitCanceledOrder>>> CancelAllOrdersAsync(string symbol, long? receiveWindow = null, CancellationToken ct = default);  
```  

|Parameter|Description|
|---|---|
|`symbol`||
|`receiveWindow`||
|`ct`||

*1*  

</p>
</details>

***

<details>
<summary>
<b>CancelOrderAsync</b>
</summary>
<p>

```C#  
Task<WebCallResult<BybitOrder>> CancelOrderAsync(string symbol, string? orderId = null, string? clientOrderId = null, long? receiveWindow = null, CancellationToken ct = default);  
```  

|Parameter|Description|
|---|---|
|`symbol`||
|`orderId`||
|`clientOrderId`||
|`receiveWindow`||
|`ct`||

*2*  

</p>
</details>

***

<details>
<summary>
<b>GetOpenOrderRealTimeAsync</b>
</summary>
<p>

```C#  
Task<WebCallResult<BybitOrder>> GetOpenOrderRealTimeAsync(string symbol, string? orderId = null, string? clientOrderId = null, long? receiveWindow = null, CancellationToken ct = default);  
```  

|Parameter|Description|
|---|---|
|`symbol`||
|`orderId`||
|`clientOrderId`||
|`receiveWindow`||
|`ct`||

*3*  

</p>
</details>

***

<details>
<summary>
<b>GetOpenOrdersAsync</b>
</summary>
<p>

```C#  
Task<WebCallResult<BybitCursorPage<IEnumerable<BybitOrder>>>> GetOpenOrdersAsync(string symbol, OrderStatus? status = null, SearchDirection? direction = null, int? limit = null, string? cursor = null, long? receiveWindow = null, CancellationToken ct = default);  
```  

|Parameter|Description|
|---|---|
|`symbol`||
|`status`||
|`direction`||
|`limit`||
|`cursor`||
|`receiveWindow`||
|`ct`||

*4*  

</p>
</details>

***

<details>
<summary>
<b>GetOpenOrdersRealTimeAsync</b>
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BybitOrder>>> GetOpenOrdersRealTimeAsync(string symbol, long? receiveWindow = null, CancellationToken ct = default);  
```  

|Parameter|Description|
|---|---|
|`symbol`||
|`receiveWindow`||
|`ct`||

*5*  

</p>
</details>

***

<details>
<summary>
<b>ModifyOrderAsync</b>
</summary>
<p>

```C#  
Task<WebCallResult<BybitOrderId>> ModifyOrderAsync(string symbol, string? orderId = null, string? clientOrderId = null, decimal? newPrice = null, decimal? newQuantity = null, decimal? takeProfitPrice = null, decimal? stopLossPrice = null, TriggerType? takeProfitTriggerType = null, TriggerType? stopLossTriggerType = null, long? receiveWindow = null, CancellationToken ct = default);  
```  

|Parameter|Description|
|---|---|
|`symbol`||
|`orderId`||
|`clientOrderId`||
|`newPrice`||
|`newQuantity`||
|`takeProfitPrice`||
|`stopLossPrice`||
|`takeProfitTriggerType`||
|`stopLossTriggerType`||
|`receiveWindow`||
|`ct`||

*6*  

</p>
</details>

***

<details>
<summary>
<b>PlaceOrderAsync</b>
</summary>
<p>

```C#  
Task<WebCallResult<BybitOrder>> PlaceOrderAsync(string symbol, OrderSide side, OrderType type, decimal quantity, TimeInForce timeInForce, decimal? price = null, bool? closeOnTrigger = null, string? clientOrderId = null, decimal? takeProfitPrice = null, decimal? stopLossPrice = null, TriggerType? takeProfitTriggerType = null, TriggerType? stopLossTriggerType = null, bool? reduceOnly = null, long? receiveWindow = null, CancellationToken ct = default);  
```  

|Parameter|Description|
|---|---|
|`symbol`||
|`side`||
|`type`||
|`quantity`||
|`timeInForce`||
|`price`||
|`closeOnTrigger`||
|`clientOrderId`||
|`takeProfitPrice`||
|`stopLossPrice`||
|`takeProfitTriggerType`||
|`stopLossTriggerType`||
|`reduceOnly`||
|`receiveWindow`||
|`ct`||

*7*  

</p>
</details>
