### Options
You can configure and set various RedisMemo options in your initializer `config/initializers/redis_memo.rb`:
```ruby
RedisMemo.configure do |config|

  config.expires_in = 3.hours
  config.global_cache_key_version = SecureRandom.uuid
  ...
end
```

The RedisMemo cache is built on top of the Rails RedisCacheStore class. The following options are configurable:

- **expires_in**: Passed along to the RedisCacheStore, sets the TTL on cache entries in Redis.
- **compress**: Passed along to the RedisCacheStore, determines whether or not to compress entries before storing them. default: `true`
- **compress_threshold**: Passed along to the RedisCacheStore, the size threshold for which to compress cached entries. default: `1 kB`
- **redis_config**: Configurations passed to the [redis-rb](https://github.com/redis/redis-rb) client (e.g. read, connect, or write timeouts).
- **redis_error_handler**: Passed along to the RedisCacheStore, the error handler called for Redis related errors.
- **tracer**: Object used to trace RedisMemo operations to collect latency and error metrics, e.g. `Datadog.tracer`
- **global_cache_key_version**: A global cache key version prepended to each cached entry. For example, the commit hash of the current version deployed to your application.
- **async**: A handler used to asynchronously perform cache writes and invalidations. If no value is provided, RedisMemo will perform these operations synchronously.
- **max_connection_attempts**: The max number of failed connection attempts RedisMemo will make for a single request before bypassing the caching layer. This helps make RedisMemo resilient to errors and performance issues when there's an issue with the Redis cluster itself.
- **disable_all**: A global kill switch to disable all RedisMemo operations.
- **disable_cached_select**: A kill switch to disable RedisMemo caching on database queries. This does not disable the invalidation after_save hooks that are installed on memoized models.
- **disabled_models**: A list of ActiveRecord models for which to disable RedisMemo caching and invalidation on.
- **cache_validation_sample_rate**: The percentage at which to sample the uncached flow to validate cached results. We highly recommend sampling at least 1% of the cached methods in production. When rolling out a new cached code path, one could start with a 100% cache sample rate until they feel confident enough to reduce the sample rate.
- **cache_out_of_date_handler**: Handler called when the cached result does not match the uncached result (sampled at the cache_validation_sample_rate). This might indicate that invalidation is happening too slowly or that there are incorrect dependencies specified on a cached method.