# createList(name:description:isPrivate:)

Enables the authenticated user to create a new List.

``` swift
public func createList(name: String, description: String? = "", isPrivate: Bool = false)
```

Equivalent to `POST /2/lists`

## Parameters

  - name: List name (required)
  - description: Description for the list (optional)
  - private: Whether created list is private and viewable only by the authenticated user or publicly viewable
  - Returns: A response object containing the name and the ID of the list.
