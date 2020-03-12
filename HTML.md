# HTML

An object whose content can be created using string interpolation
in a way that interprets values according to the context
at which the interpolation occurs.

``` swift
public struct HTML: LosslessStringConvertible, Equatable, Hashable
```

For more information,
see [this project's README](https://github.com/NSHipster/HypertextLiteral).

## Inheritance

`Equatable`, `Hashable`, `LosslessStringConvertible`

## Nested Types

[`HTML.HTML.HTML.Parser.State.QuotationMark.Disposition.HTML.HTML.HTML.HTML.StringInterpolation`](HTML_HTML_HTML_Parser_State_QuotationMark_Disposition_HTML_HTML_HTML_HTML_StringInterpolation)

## Initializers

## init(\_:)

Creates an HTML object with the specified content.

``` swift
public init(_ description: String)
```

  - Parameter description: The HTML content.

## init(decoder:)

``` swift
public init(decoder: Decoder) throws
```

## init(literalCapacity:interpolationCount:)

``` swift
public init(literalCapacity: Int, interpolationCount: Int)
```

## init(stringInterpolation:)

``` swift
public init(stringInterpolation: StringInterpolation)
```

## init(stringLiteral:)

``` swift
public init(stringLiteral value: String)
```

## Properties

## description

The HTML content.

``` swift
var description: String
```

## html

``` swift
var html: HTML
```

## Methods

## \<(lhs:rhs:)

``` swift
public static func <(lhs: HTML, rhs: HTML) -> Bool
```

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

## encode(to:)

``` swift
public func encode(to encoder: Encoder) throws
```
