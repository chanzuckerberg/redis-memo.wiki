To [reliably](https://github.com/chanzuckerberg/redis-memo/wiki/Add-caching-without-changing-any-call-sites#a-case-study-of-activerecord) perform query caching with ActiveRecord, we overwrite the database adaptor instead of adding separate cached querying methods.

### Inspect SQL AST
We extract dependencies from SQL queries to memozie SELECT queries or methods depend on SELECT queries. Consider the following query
```sql
SELECT * FROM my_records WHERE value = 'a'
```

The rows returned from the database would not change unless records with the
value `a` have been updated. Therefore, if we are to cache this query, we
need to set dependencies on this query and discard the cache if the
dependencies have changed.

We bump the column dependencies automatically when updating a record that has
the `memoize_table_column` declaration on the model class.
```ruby
class MyRecord < ApplicationRecord
  extend RedisMemo::MemoizeQuery
  memoize_table_column :value
end
```

After saving any `MyRecord`, we will bump the dependencies versions filled with
the record's current and past values:
```ruby
my_record.update(value: 'new_value') # from 'old_value'
```

Then we will bump the versions for dependencies representing any `MyRecord` with `old_value` and `new_value`:
```ruby
RedisMemo::MemoizeQuery.create_memoizable(MyRecord, value: 'new_value')
RedisMemo::MemoizeQuery.create_memoizable(MyRecord, value: 'old_value')
```
Learn more about memoizable here (link to memoizable doc).