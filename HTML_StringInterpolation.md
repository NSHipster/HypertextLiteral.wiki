# HTML.StringInterpolation

The type each segment of a string literal containing interpolations should be appended to.

``` swift
public struct StringInterpolation:​ StringInterpolationProtocol
```

## Inheritance

`StringInterpolationProtocol`

## Initializers

### `init(literalCapacity:​interpolationCount:​)`

``` swift
public init(literalCapacity:​ Int, interpolationCount:​ Int)
```

## Methods

### `appendLiteral(_:​)`

``` swift
public mutating func appendLiteral(_ literal:​ String)
```

### `appendInterpolation(_:​)`

``` swift
public mutating func appendInterpolation<T>(_ value:​ T) where T:​ CustomStringConvertible
```

### `appendInterpolation(unsafeUnescaped:​)`

``` swift
public mutating func appendInterpolation(unsafeUnescaped string:​ String)
```

### `appendInterpolation(comment:​)`

``` swift
public mutating func appendInterpolation(comment string:​ String)
```
