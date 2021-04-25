### Cache Sample Validation

RedisMemo has built-in cache sampling logic. An error reporter will be invoked if some methods have incorrect dependencies that cause the cache results to be out of date.

We highly recommend sampling at least 1% of the cached methods in production. When rolling out a new cached code path, one could start with a 100% cache sample rate until they feel confident enough to reduce the sample rate.

### Kill switches

Cached queries can be disabled per model by setting an ENV variable REDIS_MEMO_DISABLE_<table name>. RedisMemo can be turned off globally when REDIS_MEMO_DISABLE_ALL is set to true.