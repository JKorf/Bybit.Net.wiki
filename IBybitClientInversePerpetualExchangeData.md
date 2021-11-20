### BybitClientInversePerpetualExchangeData (BybitClientInversePerpetual.ExchangeData)  
*ex*  
  

***

<details>
<summary>
<b>GetAnnouncementsAsync</b>
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BybitAnnouncement>>> GetAnnouncementsAsync(CancellationToken ct = default);  
```  

|Parameter|Description|
|---|---|
|`ct`||

*1*  

</p>
</details>

***

<details>
<summary>
<b>GetIndexPriceKlinesAsync</b>
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BybitIndexPriceKline>>> GetIndexPriceKlinesAsync(string symbol, KlineInterval interval, DateTime from, int? limit = null, long? receiveWindow = null, CancellationToken ct = default);  
```  

|Parameter|Description|
|---|---|
|`symbol`||
|`interval`||
|`from`||
|`limit`||
|`receiveWindow`||
|`ct`||

*2*  

</p>
</details>

***

<details>
<summary>
<b>GetKlinesAsync</b>
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BybitKline>>> GetKlinesAsync(string symbol, KlineInterval interval, DateTime from, int? limit = null, long? receiveWindow = null, CancellationToken ct = default);  
```  

|Parameter|Description|
|---|---|
|`symbol`||
|`interval`||
|`from`||
|`limit`||
|`receiveWindow`||
|`ct`||

*3*  

</p>
</details>

***

<details>
<summary>
<b>GetLastFundingRateAsync</b>
</summary>
<p>

```C#  
Task<WebCallResult<BybitFundingRate>> GetLastFundingRateAsync(string symbol, long? receiveWindow = null, CancellationToken ct = default);  
```  

|Parameter|Description|
|---|---|
|`symbol`||
|`receiveWindow`||
|`ct`||

*4*  

</p>
</details>

***

<details>
<summary>
<b>GetLongShortRatioAsync</b>
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BybitAccountRatio>>> GetLongShortRatioAsync(string symbol, DataPeriod period, int? limit = null, long? receiveWindow = null, CancellationToken ct = default);  
```  

|Parameter|Description|
|---|---|
|`symbol`||
|`period`||
|`limit`||
|`receiveWindow`||
|`ct`||

*5*  

</p>
</details>

***

<details>
<summary>
<b>GetMarkPriceKlinesAsync</b>
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BybitMarkPriceKline>>> GetMarkPriceKlinesAsync(string symbol, KlineInterval interval, DateTime from, int? limit = null, long? receiveWindow = null, CancellationToken ct = default);  
```  

|Parameter|Description|
|---|---|
|`symbol`||
|`interval`||
|`from`||
|`limit`||
|`receiveWindow`||
|`ct`||

*6*  

</p>
</details>

***

<details>
<summary>
<b>GetOpenInterestAsync</b>
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BybitOpenInterest>>> GetOpenInterestAsync(string symbol, DataPeriod period, int? limit = null, long? receiveWindow = null, CancellationToken ct = default);  
```  

|Parameter|Description|
|---|---|
|`symbol`||
|`period`||
|`limit`||
|`receiveWindow`||
|`ct`||

*7*  

</p>
</details>

***

<details>
<summary>
<b>GetOrderBookAsync</b>
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BybitOrderBookEntry>>> GetOrderBookAsync(string symbol, long? receiveWindow = null, CancellationToken ct = default);  
```  

|Parameter|Description|
|---|---|
|`symbol`||
|`receiveWindow`||
|`ct`||

*7*  

</p>
</details>

***

<details>
<summary>
<b>GetPremiumIndexKlinesAsync</b>
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BybitIndexPriceKline>>> GetPremiumIndexKlinesAsync(string symbol, KlineInterval interval, DateTime from, int? limit = null, long? receiveWindow = null, CancellationToken ct = default);  
```  

|Parameter|Description|
|---|---|
|`symbol`||
|`interval`||
|`from`||
|`limit`||
|`receiveWindow`||
|`ct`||

*8*  

</p>
</details>

***

<details>
<summary>
<b>GetRecentBigTradesAsync</b>
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BybitBigTrade>>> GetRecentBigTradesAsync(string symbol, int? limit = null, long? receiveWindow = null, CancellationToken ct = default);  
```  

|Parameter|Description|
|---|---|
|`symbol`||
|`limit`||
|`receiveWindow`||
|`ct`||

*9*  

</p>
</details>

***

<details>
<summary>
<b>GetServerTimeAsync</b>
</summary>
<p>

```C#  
Task<WebCallResult<DateTime>> GetServerTimeAsync(CancellationToken ct = default);  
```  

|Parameter|Description|
|---|---|
|`ct`||

*10*  

</p>
</details>

***

<details>
<summary>
<b>GetSymbolsAsync</b>
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BybitSymbol>>> GetSymbolsAsync(long? receiveWindow = null, CancellationToken ct = default);  
```  

|Parameter|Description|
|---|---|
|`receiveWindow`||
|`ct`||

*11*  

</p>
</details>

***

<details>
<summary>
<b>GetTickerAsync</b>
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BybitTicker>>> GetTickerAsync(string? symbol = null, long? receiveWindow = null, CancellationToken ct = default);  
```  

|Parameter|Description|
|---|---|
|`symbol`||
|`receiveWindow`||
|`ct`||

*12*  

</p>
</details>

***

<details>
<summary>
<b>GetTradeHistoryAsync</b>
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BybitTrade>>> GetTradeHistoryAsync(string symbol, long? fromId = null, int? limit = null, long? receiveWindow = null, CancellationToken ct = default);  
```  

|Parameter|Description|
|---|---|
|`symbol`||
|`fromId`||
|`limit`||
|`receiveWindow`||
|`ct`||

*13*  

</p>
</details>
