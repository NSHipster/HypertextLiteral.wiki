# HTML.HTML.HTML.Parser.State.QuotationMark.Disposition.HTML.HTML.HTML.HTML.StringInterpolation

``` swift
public struct StringInterpolation: StringInterpolationProtocol
```

## Inheritance

`StringInterpolationProtocol`, [`HypertextLiteralConvertible`](HypertextLiteralConvertible)

## Initializers

## init(literalCapacity:interpolationCount:)

``` swift
public init(literalCapacity: Int, interpolationCount: Int)
```

## Methods

## appendInterpolation(\_:)

``` swift
public mutating func appendInterpolation<T>(_ value: T) where T: CustomStringConvertible
```

## appendInterpolation(comment:)

``` swift
public mutating func appendInterpolation(comment string: String)
```

## appendInterpolation(unsafeUnescaped:)

``` swift
public mutating func appendInterpolation(unsafeUnescaped string: String)
```

## appendLiteral(\_:)

``` swift
public mutating func appendLiteral(_ literal: String)
```
