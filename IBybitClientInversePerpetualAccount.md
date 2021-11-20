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
