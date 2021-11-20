### BybitClientInversePerpetualAccount (BybitClientInversePerpetual.Account)  
*Ac*  
  

***

<details>
<summary>
<b>GetApiKeyInfoAsync</b>
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<ByBitApiKeyInfo>>> GetApiKeyInfoAsync(long? receiveWindow = null, CancellationToken ct = default);  
```  

|Parameter|Description|
|---|---|
|`receiveWindow`||
|`ct`||

*1*  

</p>
</details>

***

<details>
<summary>
<b>GetAssetExchangeHistoryAsync</b>
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BybitExchangeHistoryEntry>>> GetAssetExchangeHistoryAsync(long? fromId = null, SearchDirection? direction = null, int? limit = null, long? receiveWindow = null, CancellationToken ct = default);  
```  

|Parameter|Description|
|---|---|
|`fromId`||
|`direction`||
|`limit`||
|`receiveWindow`||
|`ct`||

*2*  

</p>
</details>

***

<details>
<summary>
<b>GetBalancesAsync</b>
</summary>
<p>

```C#  
Task<WebCallResult<Dictionary<string, BybitBalance>>> GetBalancesAsync(string? asset = null, long? receiveWindow = null, CancellationToken ct = default);  
```  

|Parameter|Description|
|---|---|
|`asset`||
|`receiveWindow`||
|`ct`||

*3*  

</p>
</details>

***

<details>
<summary>
<b>GetUserLastFundingFeeAsync</b>
</summary>
<p>

```C#  
Task<WebCallResult<BybitFundingSettlement>> GetUserLastFundingFeeAsync(string symbol, long? receiveWindow = null, CancellationToken ct = default);  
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
<b>GetUserPredictedFundingRateAsync</b>
</summary>
<p>

```C#  
Task<WebCallResult<BybitPredictedFunding>> GetUserPredictedFundingRateAsync(string symbol, long? receiveWindow = null, CancellationToken ct = default);  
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
<b>GetWalletFundHistoryAsync</b>
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BybitWalletFundRecord>>> GetWalletFundHistoryAsync(string? asset = null, DateTime? startTime = null, DateTime? endTime = null, WalletFundType? type = null, int? pageSize = null, int? page = null, long? receiveWindow = null, CancellationToken ct = default);  
```  

|Parameter|Description|
|---|---|
|`asset`||
|`startTime`||
|`endTime`||
|`type`||
|`pageSize`||
|`page`||
|`receiveWindow`||
|`ct`||

*6*  

</p>
</details>

***

<details>
<summary>
<b>GetWithdrawalHistoryAsync</b>
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BybitWithdrawal>>> GetWithdrawalHistoryAsync(string? asset = null, DateTime? startTime = null, DateTime? endTime = null, WithdrawStatus? status = null, int? pageSize = null, int? page = null, long? receiveWindow = null, CancellationToken ct = default);  
```  

|Parameter|Description|
|---|---|
|`asset`||
|`startTime`||
|`endTime`||
|`status`||
|`pageSize`||
|`page`||
|`receiveWindow`||
|`ct`||

*7*  

</p>
</details>
