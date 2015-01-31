For a general overview of how you can use the `googleanalytics` command-line interface or Python package, take a look at the README. For detailed reference documentation about all functionality of the Python package, you've come to the right place.

Convenience functions for authenticating with Google
and asking for authorization with Google, with 
`authenticate` at its core.

`authenticate` will do what it says on the tin, but unlike 
the basic `googleanalytics.oauth.authenticate`, it also tries 
to get existing credentials from the keyring, from environment
variables, it prompts for information when required and so on.


##### `class Credentials(client_id=None, client_secret=None, access_token=None, refresh_token=None, identity=None)`




---


##### `class Flow()`




---


##### `function authenticate(client_id=False, client_secret=False, access_token=None, refresh_token=None, account=None, webproperty=None, profile=None, identity=None, prefix=None, suffix=None, interactive=None, save=None)`




---


##### `function authorize(client_id=None, client_secret=None, save=None, identity=False, prefix=None, suffix=None)`




---


##### `function find(**kwargs)`




---


##### `function identity(name)`




---


##### `function navigate(accounts, account=None, webproperty=None, profile=None)`




---


##### `function revoke(client_id, client_secret, access_token=None, refresh_token=None, identity=None, prefix=None, suffix=None)`










##### `class Account()`

An account is usually but not always associated with a single 
website. It will often contain multiple web properties 
(different parts of your website that you've configured
Google Analytics to analyze separately, or simply the default
web property that every website has in Google Analytics), 
which in turn will have one or more profiles.

You should navigate to a profile to run queries.

```python
import googleanalytics as ga
accounts = ga.authenticate()
profile = accounts['debrouwere.org'].webproperties['UA-12933299-1'].profiles['debrouwere.org']
report = profile.core.query('pageviews').range('2014-10-01', '2014-10-31').execute()
print(report['pageviews'])
```


---


##### `class Column()`




---


##### `class ColumnList(columns, **options)`




###### `ColumnList#`

L.append(object) -- append object to end


###### `ColumnList#`

L.count(value) -> integer -- return number of occurrences of value


###### `ColumnList#`

L.extend(iterable) -- extend list by appending elements from the iterable


###### `ColumnList#`

L.insert(index, object) -- insert object before index


###### `ColumnList#`

L.pop([index]) -> item -- remove and return item at index (default last).
Raises IndexError if list is empty or index is out of range.


###### `ColumnList#`

L.remove(value) -- remove first occurrence of value.
Raises ValueError if the value is not present.


###### `ColumnList#`

L.reverse() -- reverse *IN PLACE*


###### `ColumnList#serialize(values, *vargs, **kwargs)`

Greedy serialization requires the value to either be a column 
or convertible to a column, whereas non-greedy serialization 
will pass through any string as-is and will only serialize 
Column objects.

Non-greedy serialization is useful when preparing queries with 
custom filters or segments.


###### `ColumnList#`

L.sort(cmp=None, key=None, reverse=False) -- stable sort *IN PLACE*;
cmp(x, y) -> -1, 0, 1




---


##### `class CoreReportingAPI(profile)`




---


##### `class Profile()`

A profile is a particular analytics configuration of a web property.
Each profile belongs to a web property and an account. As all 
queries using the Google Analytics API run against a particular
profile, queries can only be created from a `Profile` object.

```python
profile.query('pageviews').range('2014-01-01', days=7).execute()
```


---


##### `class RealTimeReportingAPI(profile)`




---


##### `class ReportingAPI(endpoint, profile)`




---


##### `class Segment()`




---


##### `class SegmentList(columns, **options)`




###### `SegmentList#`

L.append(object) -- append object to end


###### `SegmentList#`

L.count(value) -> integer -- return number of occurrences of value


###### `SegmentList#`

L.extend(iterable) -- extend list by appending elements from the iterable


###### `SegmentList#`

L.insert(index, object) -- insert object before index


###### `SegmentList#`

L.pop([index]) -> item -- remove and return item at index (default last).
Raises IndexError if list is empty or index is out of range.


###### `SegmentList#`

L.remove(value) -- remove first occurrence of value.
Raises ValueError if the value is not present.


###### `SegmentList#`

L.reverse() -- reverse *IN PLACE*


###### `SegmentList#serialize(values, *vargs, **kwargs)`

Greedy serialization requires the value to either be a column 
or convertible to a column, whereas non-greedy serialization 
will pass through any string as-is and will only serialize 
Column objects.

Non-greedy serialization is useful when preparing queries with 
custom filters or segments.


###### `SegmentList#`

L.sort(cmp=None, key=None, reverse=False) -- stable sort *IN PLACE*;
cmp(x, y) -> -1, 0, 1




---


##### `class WebProperty()`

A web property is a particular website you're tracking in Google Analytics.
It has one or more profiles, and you will need to pick one from which to 
launch your queries.


###### `WebProperty#query(*vargs, **kwargs)`

A shortcut to the first profile of this webproperty.










##### `class Column()`




---


##### `class CoreQuery(api, metrics=None, dimensions=None, meta=[], title=[])`

CoreQuery is the main way through which to produce reports
from data in Google Analytics.

The most important methods are:

* `metrics` and `dimensions` (both of which you can also pass as 
  lists when creating the query)
* `range` and its shortcuts that have the granularity already set: 
  `hourly`, `daily`, `weekly`, `monthly`, `yearly`
* `filter` to filter which rows are analyzed before running the query
* `segment` to filter down to a certain kind of session or user (as 
  opposed to `filter` which works on individual rows of data)
* `limit` to ask for a subset of results
* `sort` to sort the query


CoreQuery is mostly immutable: wherever possible, methods 
return a new query rather than modifying the existing one,
so for example this works as you'd expect it to:

```python
base = profile.query('pageviews')
january = base.daily('2014-01-01', months=1).get()
february = base.daily('2014-02-01', months=1).get()
```


###### `CoreQuery#daily(start, stop=None, months=1, days=0, precision=0, granularity=None)`

Return a new query that fetches metrics within a certain date range.

```python
query.range('2014-01-01', '2014-06-30')
```

If you don't specify a `stop` argument, the date range will end today. If instead 
you meant to fetch just a single day's results, try: 

```python
query.range('2014-01-01', days=1)
```

More generally, you can specify that you'd like a certain number of days, 
starting from a certain date:

```python
query.range('2014-01-01', months=3)
query.range('2014-01-01', days=28)
```

Note that if you don't specify a granularity (either through the `granularity`
argument or through the `hourly`, `daily`, `weekly`, `monthly` or `yearly`
shortcut methods) you will get only a single result, encompassing the 
entire date range, per metric.

For queries that should run faster, you may specify a lower precision, 
and for those that need to be more precise, a higher precision:

```
# faster queries
query.range('2014-01-01', '2014-01-31', precision=0)
query.range('2014-01-01', '2014-01-31', precision='FASTER')
# queries with the default level of precision (usually what you want)
query.range('2014-01-01', '2014-01-31')
query.range('2014-01-01', '2014-01-31', precision=1)
query.range('2014-01-01', '2014-01-31', precision='DEFAULT')
# queries that are more precise
query.range('2014-01-01', '2014-01-31', precision=2)
query.range('2014-01-01', '2014-01-31', precision='HIGH_PRECISION')        
```

**Note:** it is currently not possible to easily specify that you'd like 
to query the last last full week or weeks. This will be added sometime
in the future.

As a stopgap measure, it is possible to use the [`nDaysAgo` format][query]
format for your start date.

[query]: https://developers.google.com/analytics/devguides/reporting/core/v3/reference#q_summary


###### `CoreQuery#dimensions(*dimensions)`

Return a new query with additional dimensions.

```python
query.dimensions('search term', 'search depth')
```


###### `CoreQuery#filter(value)`

Most of the actual functionality lives on the Column 
object and the `all` and `any` functions. 


###### `CoreQuery#get()`

Run the query and return a `Report`.

This method transparently handles paginated results, so even for results that 
are larger than the maximum amount of rows the Google Analytics API will 
return in a single request, or larger than the amount of rows as specified 
through `CoreQuery#step`, `get` will leaf through all pages,  
concatenate the results and produce a single Report instance.


###### `CoreQuery#hourly(start, stop=None, months=1, days=0, precision=0, granularity=None)`

Return a new query that fetches metrics within a certain date range.

```python
query.range('2014-01-01', '2014-06-30')
```

If you don't specify a `stop` argument, the date range will end today. If instead 
you meant to fetch just a single day's results, try: 

```python
query.range('2014-01-01', days=1)
```

More generally, you can specify that you'd like a certain number of days, 
starting from a certain date:

```python
query.range('2014-01-01', months=3)
query.range('2014-01-01', days=28)
```

Note that if you don't specify a granularity (either through the `granularity`
argument or through the `hourly`, `daily`, `weekly`, `monthly` or `yearly`
shortcut methods) you will get only a single result, encompassing the 
entire date range, per metric.

For queries that should run faster, you may specify a lower precision, 
and for those that need to be more precise, a higher precision:

```
# faster queries
query.range('2014-01-01', '2014-01-31', precision=0)
query.range('2014-01-01', '2014-01-31', precision='FASTER')
# queries with the default level of precision (usually what you want)
query.range('2014-01-01', '2014-01-31')
query.range('2014-01-01', '2014-01-31', precision=1)
query.range('2014-01-01', '2014-01-31', precision='DEFAULT')
# queries that are more precise
query.range('2014-01-01', '2014-01-31', precision=2)
query.range('2014-01-01', '2014-01-31', precision='HIGH_PRECISION')        
```

**Note:** it is currently not possible to easily specify that you'd like 
to query the last last full week or weeks. This will be added sometime
in the future.

As a stopgap measure, it is possible to use the [`nDaysAgo` format][query]
format for your start date.

[query]: https://developers.google.com/analytics/devguides/reporting/core/v3/reference#q_summary


###### `CoreQuery#lifetime(start, stop=None, months=1, days=0, precision=0, granularity=None)`

Return a new query that fetches metrics within a certain date range.

```python
query.range('2014-01-01', '2014-06-30')
```

If you don't specify a `stop` argument, the date range will end today. If instead 
you meant to fetch just a single day's results, try: 

```python
query.range('2014-01-01', days=1)
```

More generally, you can specify that you'd like a certain number of days, 
starting from a certain date:

```python
query.range('2014-01-01', months=3)
query.range('2014-01-01', days=28)
```

Note that if you don't specify a granularity (either through the `granularity`
argument or through the `hourly`, `daily`, `weekly`, `monthly` or `yearly`
shortcut methods) you will get only a single result, encompassing the 
entire date range, per metric.

For queries that should run faster, you may specify a lower precision, 
and for those that need to be more precise, a higher precision:

```
# faster queries
query.range('2014-01-01', '2014-01-31', precision=0)
query.range('2014-01-01', '2014-01-31', precision='FASTER')
# queries with the default level of precision (usually what you want)
query.range('2014-01-01', '2014-01-31')
query.range('2014-01-01', '2014-01-31', precision=1)
query.range('2014-01-01', '2014-01-31', precision='DEFAULT')
# queries that are more precise
query.range('2014-01-01', '2014-01-31', precision=2)
query.range('2014-01-01', '2014-01-31', precision='HIGH_PRECISION')        
```

**Note:** it is currently not possible to easily specify that you'd like 
to query the last last full week or weeks. This will be added sometime
in the future.

As a stopgap measure, it is possible to use the [`nDaysAgo` format][query]
format for your start date.

[query]: https://developers.google.com/analytics/devguides/reporting/core/v3/reference#q_summary


###### `CoreQuery#limit(*_range)`

Return a new query, limited to a certain number of results.

```python
# first 100
query.limit(100)
# 50 to 60
query.limit(50, 10)
```

Please note carefully that Google Analytics uses 
1-indexing on its rows.


###### `CoreQuery#metrics(*metrics)`

Return a new query with additional metrics.

```python
query.metrics('pageviews', 'page load time')
```


###### `CoreQuery#monthly(start, stop=None, months=1, days=0, precision=0, granularity=None)`

Return a new query that fetches metrics within a certain date range.

```python
query.range('2014-01-01', '2014-06-30')
```

If you don't specify a `stop` argument, the date range will end today. If instead 
you meant to fetch just a single day's results, try: 

```python
query.range('2014-01-01', days=1)
```

More generally, you can specify that you'd like a certain number of days, 
starting from a certain date:

```python
query.range('2014-01-01', months=3)
query.range('2014-01-01', days=28)
```

Note that if you don't specify a granularity (either through the `granularity`
argument or through the `hourly`, `daily`, `weekly`, `monthly` or `yearly`
shortcut methods) you will get only a single result, encompassing the 
entire date range, per metric.

For queries that should run faster, you may specify a lower precision, 
and for those that need to be more precise, a higher precision:

```
# faster queries
query.range('2014-01-01', '2014-01-31', precision=0)
query.range('2014-01-01', '2014-01-31', precision='FASTER')
# queries with the default level of precision (usually what you want)
query.range('2014-01-01', '2014-01-31')
query.range('2014-01-01', '2014-01-31', precision=1)
query.range('2014-01-01', '2014-01-31', precision='DEFAULT')
# queries that are more precise
query.range('2014-01-01', '2014-01-31', precision=2)
query.range('2014-01-01', '2014-01-31', precision='HIGH_PRECISION')        
```

**Note:** it is currently not possible to easily specify that you'd like 
to query the last last full week or weeks. This will be added sometime
in the future.

As a stopgap measure, it is possible to use the [`nDaysAgo` format][query]
format for your start date.

[query]: https://developers.google.com/analytics/devguides/reporting/core/v3/reference#q_summary


###### `CoreQuery#next()`

Return a new query with a modified `start_index`.
Mainly used internally to paginate through results.


###### `CoreQuery#range(start, stop=None, months=1, days=0, precision=0, granularity=None)`

Return a new query that fetches metrics within a certain date range.

```python
query.range('2014-01-01', '2014-06-30')
```

If you don't specify a `stop` argument, the date range will end today. If instead 
you meant to fetch just a single day's results, try: 

```python
query.range('2014-01-01', days=1)
```

More generally, you can specify that you'd like a certain number of days, 
starting from a certain date:

```python
query.range('2014-01-01', months=3)
query.range('2014-01-01', days=28)
```

Note that if you don't specify a granularity (either through the `granularity`
argument or through the `hourly`, `daily`, `weekly`, `monthly` or `yearly`
shortcut methods) you will get only a single result, encompassing the 
entire date range, per metric.

For queries that should run faster, you may specify a lower precision, 
and for those that need to be more precise, a higher precision:

```
# faster queries
query.range('2014-01-01', '2014-01-31', precision=0)
query.range('2014-01-01', '2014-01-31', precision='FASTER')
# queries with the default level of precision (usually what you want)
query.range('2014-01-01', '2014-01-31')
query.range('2014-01-01', '2014-01-31', precision=1)
query.range('2014-01-01', '2014-01-31', precision='DEFAULT')
# queries that are more precise
query.range('2014-01-01', '2014-01-31', precision=2)
query.range('2014-01-01', '2014-01-31', precision='HIGH_PRECISION')        
```

**Note:** it is currently not possible to easily specify that you'd like 
to query the last last full week or weeks. This will be added sometime
in the future.

As a stopgap measure, it is possible to use the [`nDaysAgo` format][query]
format for your start date.

[query]: https://developers.google.com/analytics/devguides/reporting/core/v3/reference#q_summary


###### `CoreQuery#segment(value, type=None)`

Return a new query, limited to a segment of all users or sessions.

Accepts segment objects, filtered segment objects and segment names:

```python
query.segment(account.segments['browser'])
query.segment('browser')
query.segment(account.segments['browser'].any('Chrome', 'Firefox'))
```

Segment can also accept a segment expression when you pass 
in a `type` argument. The type argument can be either `users`
or `sessions`. This is pretty close to the metal.

```python
# will be translated into `users::condition::perUser::ga:sessions>10`
query.segment('condition::perUser::ga:sessions>10', type='users')
```

See the [Google Analytics dynamic segments documentation][segments]

You can also use the `any`, `all`, `followed_by` and 
`immediately_followed_by` functions in this module to 
chain together segments.

Everything about how segments get handled is still in flux.
Feel free to propose ideas for a nicer interface on 
the [GitHub issues page][issues]

[segments]: https://developers.google.com/analytics/devguides/reporting/core/v3/segments#reference
[issues]: https://github.com/debrouwere/google-analytics/issues


###### `CoreQuery#set(key=None, value=None, **kwargs)`

`set` is a way to add raw properties to the request, 
for features that this module does not 
support or supports incompletely. For convenience's 
sake, it will serialize Column objects but will 
leave any other kind of value alone.


###### `CoreQuery#sort(*columns)`

Return a new query which will produce results sorted by 
one or more metrics or dimensions. You may use plain 
strings for the columns, or actual `Column`, `Metric` 
and `Dimension` objects.

Add a minus in front of the metric (either the string or 
the object) to sort in descending order.

```python
# sort using strings
query.sort('pageviews', '-device type')

# sort using metric, dimension or column objects
pageviews = account.metrics['pageviews']
query.sort(-pageviews)
```


###### `CoreQuery#step(maximum)`

Return a new query with a maximum amount of results to be returned 
in any one request, without implying that we should stop 
fetching beyond that limit (unlike `CoreQuery#limit`.)

Useful in debugging pagination functionality.

Perhaps also useful when you  want to be able to decide whether to
continue fetching data, based  on the data you've already received.


###### `CoreQuery#weekly(start, stop=None, months=1, days=0, precision=0, granularity=None)`

Return a new query that fetches metrics within a certain date range.

```python
query.range('2014-01-01', '2014-06-30')
```

If you don't specify a `stop` argument, the date range will end today. If instead 
you meant to fetch just a single day's results, try: 

```python
query.range('2014-01-01', days=1)
```

More generally, you can specify that you'd like a certain number of days, 
starting from a certain date:

```python
query.range('2014-01-01', months=3)
query.range('2014-01-01', days=28)
```

Note that if you don't specify a granularity (either through the `granularity`
argument or through the `hourly`, `daily`, `weekly`, `monthly` or `yearly`
shortcut methods) you will get only a single result, encompassing the 
entire date range, per metric.

For queries that should run faster, you may specify a lower precision, 
and for those that need to be more precise, a higher precision:

```
# faster queries
query.range('2014-01-01', '2014-01-31', precision=0)
query.range('2014-01-01', '2014-01-31', precision='FASTER')
# queries with the default level of precision (usually what you want)
query.range('2014-01-01', '2014-01-31')
query.range('2014-01-01', '2014-01-31', precision=1)
query.range('2014-01-01', '2014-01-31', precision='DEFAULT')
# queries that are more precise
query.range('2014-01-01', '2014-01-31', precision=2)
query.range('2014-01-01', '2014-01-31', precision='HIGH_PRECISION')        
```

**Note:** it is currently not possible to easily specify that you'd like 
to query the last last full week or weeks. This will be added sometime
in the future.

As a stopgap measure, it is possible to use the [`nDaysAgo` format][query]
format for your start date.

[query]: https://developers.google.com/analytics/devguides/reporting/core/v3/reference#q_summary


###### `CoreQuery#yearly(start, stop=None, months=1, days=0, precision=0, granularity=None)`

Return a new query that fetches metrics within a certain date range.

```python
query.range('2014-01-01', '2014-06-30')
```

If you don't specify a `stop` argument, the date range will end today. If instead 
you meant to fetch just a single day's results, try: 

```python
query.range('2014-01-01', days=1)
```

More generally, you can specify that you'd like a certain number of days, 
starting from a certain date:

```python
query.range('2014-01-01', months=3)
query.range('2014-01-01', days=28)
```

Note that if you don't specify a granularity (either through the `granularity`
argument or through the `hourly`, `daily`, `weekly`, `monthly` or `yearly`
shortcut methods) you will get only a single result, encompassing the 
entire date range, per metric.

For queries that should run faster, you may specify a lower precision, 
and for those that need to be more precise, a higher precision:

```
# faster queries
query.range('2014-01-01', '2014-01-31', precision=0)
query.range('2014-01-01', '2014-01-31', precision='FASTER')
# queries with the default level of precision (usually what you want)
query.range('2014-01-01', '2014-01-31')
query.range('2014-01-01', '2014-01-31', precision=1)
query.range('2014-01-01', '2014-01-31', precision='DEFAULT')
# queries that are more precise
query.range('2014-01-01', '2014-01-31', precision=2)
query.range('2014-01-01', '2014-01-31', precision='HIGH_PRECISION')        
```

**Note:** it is currently not possible to easily specify that you'd like 
to query the last last full week or weeks. This will be added sometime
in the future.

As a stopgap measure, it is possible to use the [`nDaysAgo` format][query]
format for your start date.

[query]: https://developers.google.com/analytics/devguides/reporting/core/v3/reference#q_summary




---


##### `class Query()`

Return a query for certain metrics and dimensions.

```python
# pageviews (metric) as a function of geographical region
profile.core.query('pageviews', 'region')
# pageviews as a function of browser
profile.core.query(['pageviews'], ['browser'])
```

The returned query can then be further refined using 
all methods available on the `CoreQuery` object, such as 
`limit`, `sort`, `segment` and so on.

Metrics and dimensions may be either strings (the column id or
the human-readable column name) or Metric or Dimension 
objects.

Metrics and dimensions specified as a string are not case-sensitive.

```python
profile.query('PAGEVIEWS')
```

If specifying only a single metric or dimension, you can 
but are not required to wrap it in a list.


###### `Query#dimensions(*dimensions)`

Return a new query with additional dimensions.

```python
query.dimensions('search term', 'search depth')
```


###### `Query#filter(value)`

Most of the actual functionality lives on the Column 
object and the `all` and `any` functions. 


###### `Query#metrics(*metrics)`

Return a new query with additional metrics.

```python
query.metrics('pageviews', 'page load time')
```


###### `Query#set(key=None, value=None, **kwargs)`

`set` is a way to add raw properties to the request, 
for features that this module does not 
support or supports incompletely. For convenience's 
sake, it will serialize Column objects but will 
leave any other kind of value alone.


###### `Query#sort(*columns)`

Return a new query which will produce results sorted by 
one or more metrics or dimensions. You may use plain 
strings for the columns, or actual `Column`, `Metric` 
and `Dimension` objects.

Add a minus in front of the metric (either the string or 
the object) to sort in descending order.

```python
# sort using strings
query.sort('pageviews', '-device type')

# sort using metric, dimension or column objects
pageviews = account.metrics['pageviews']
query.sort(-pageviews)
```




---


##### `class RealTimeQuery()`

A query against the [Google Analytics Real Time API][realtime].

**Note:** brand new! Please test and submit any issues to GitHub.

[realtime]: https://developers.google.com/analytics/devguides/reporting/realtime/v3/reference/data/realtime#resource


###### `RealTimeQuery#dimensions(*dimensions)`

Return a new query with additional dimensions.

```python
query.dimensions('search term', 'search depth')
```


###### `RealTimeQuery#filter(value)`

Most of the actual functionality lives on the Column 
object and the `all` and `any` functions. 


###### `RealTimeQuery#limit(maximum)`

Return a new query, limited to a certain number of results.

Unlike core reporting queries, you cannot specify a starting 
point for live queries, just the maximum results returned.

```python
# first 50
query.limit(50)
```


###### `RealTimeQuery#metrics(*metrics)`

Return a new query with additional metrics.

```python
query.metrics('pageviews', 'page load time')
```


###### `RealTimeQuery#set(key=None, value=None, **kwargs)`

`set` is a way to add raw properties to the request, 
for features that this module does not 
support or supports incompletely. For convenience's 
sake, it will serialize Column objects but will 
leave any other kind of value alone.


###### `RealTimeQuery#sort(*columns)`

Return a new query which will produce results sorted by 
one or more metrics or dimensions. You may use plain 
strings for the columns, or actual `Column`, `Metric` 
and `Dimension` objects.

Add a minus in front of the metric (either the string or 
the object) to sort in descending order.

```python
# sort using strings
query.sort('pageviews', '-device type')

# sort using metric, dimension or column objects
pageviews = account.metrics['pageviews']
query.sort(-pageviews)
```




---


##### `class Report()`




---


##### `class Segment()`




---


##### `function deepcopy(x, memo=[], _nil=None)`

Deep copy operation on arbitrary Python objects.

See the module's __doc__ string for more info.


---


##### `function describe(profile, description)`

Generate a query by describing it as a series of actions 
and parameters to those actions. These map directly 
to Query methods and arguments to those methods.

This is an alternative to the chaining interface.
Mostly useful if you'd like to put your queries
in a file, rather than in Python code.


---


##### `class partial()`

partial(func, *args, **keywords) - new function with partial application
of the given arguments and keywords.


###### `partial#`

x.__init__(...) initializes x; see help(type(x)) for signature


###### `partial#`

tuple of arguments to future partial calls


###### `partial#`

function object to use in future partial calls


###### `partial#`

dictionary of keyword arguments to future partial calls




---


##### `function refine(query, description)`

Refine a query from a dictionary of parameters that describes it.
See `describe` for more information.





