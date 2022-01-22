# getFilteredStreamRules(ids:)

Return a list of rules currently active on the streaming endpoint, either as a list or individually.

``` swift
public func getFilteredStreamRules(ids: [FilteredStreamRule.ID]? = nil)
```

Equivalent to `get /2/tweets/search/stream/rules`

## Parameters

  - ids: A list of rule IDs to return. If omitted, all rules are returned.

## Returns

A response object containing an array of fetched stream rules.
