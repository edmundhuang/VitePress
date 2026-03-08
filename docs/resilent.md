# Resilent
## Resilent Policy
1. RequestTimeout
2. Retry
核心策略默认参数

### 策略顺序
> 弹性策略在管道中是按特定顺序执行的。根据 AddStandardResilienceHandler 的源代码，其大致顺序是：  

> 总请求超时 -> 重试 -> 断路器 -> 单次尝试超时。
 * TotalRequestTimeout
 * Retry
 * CircuitBreaker
 * AttempTimeout

 ### AddStandardResilienceHandler 默认参数
 1. 重试 (Retry)  
    * MaxRetryAttempts - 3  最大重试次数（不包括首次请求）
    * Delay - 2 重试之间的基础延迟时间
    * BackoffType - Constant 延迟回退类型为常数。这意味着每次重试的延迟时间基本固定，而不是像指数那样逐渐增加
    * UseJitter - false 不使用抖动。抖动可以为延迟添加随机性，避免大量请求在同一时刻重试，造成服务器拥塞
2. 超时 (Timeout)
    * TotalRequestTimeout - 未明确（默认值, 整个HTTP请求（包括重试）的总体超时时间。
    * AttemptTimeout - 未明确（默认值）, 单次重试尝试的超时时间。
3. 断路器 (Circuit Breaker) - 未明确（默认值）, 断路器策略用于检测故障，并在一定时间内暂时切断请求，给下游服务恢复的时间。其具体默认值可参考 HttpCircuitBreakerStrategyOptions。
4. 速率限制 (Rate Limiter) - 未明确（默认值）, 用于限制最大并发请求数。其具体默认值可参考 HttpRateLimiterStrategyOptions。

### 如何自定义参数？
使用 `Action<HttpStandardResilienceOptions>` 委托：这是最常见的自定义方式。你可以在其中调整各个子策略的选项

``` csharp
services.AddHttpClient("MyClient")
    .AddStandardResilienceHandler(options =>
    {
        // 自定义重试策略：修改重试次数和延迟
        options.Retry.MaxRetryAttempts = 5;
        options.Retry.Delay = TimeSpan.FromSeconds(1);
        
        // 自定义超时策略
        options.TotalRequestTimeout.Timeout = TimeSpan.FromSeconds(30);
        options.AttemptTimeout.Timeout = TimeSpan.FromSeconds(5);

        //  可选：禁止对非幂等HTTP方法（如POST）进行重试
        //  options.Retry.DisableForUnsafeHttpMethods(); 
    });  
```

### RequstTimeout
当我们设置 RequestTimeout=1 second之后，有两种情况需要处理。
1. 资源服务繁忙，需要重试，所以我们需要重试策略。
