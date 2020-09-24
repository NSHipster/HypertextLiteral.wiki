# HTML

An object whose content can be created using string interpolation
in a way that interprets values according to the context
at which the interpolation occurs.

``` swift
public struct HTML:​ LosslessStringConvertible, Equatable, Hashable
```

For more information,
see [this project's README](https:​//github.com/NSHipster/HypertextLiteral).

## Inheritance

`Codable`, `Comparable`, `Equatable`, `ExpressibleByStringInterpolation`, `ExpressibleByStringLiteral`, `Hashable`, [`HypertextLiteralConvertible`](./HypertextLiteralConvertible), `LosslessStringConvertible`

## Initializers

### `init(_:​)`

Creates an HTML object with the specified content.

``` swift
public init(_ description:​ String)
```

#### Parameters

  - description:​ The HTML content.

### `init(decoder:​)`

``` swift
public init(decoder:​ Decoder) throws
```

### `init(stringLiteral:​)`

``` swift
public init(stringLiteral value:​ String)
```

### `init(stringInterpolation:​)`

``` swift
public init(stringInterpolation:​ StringInterpolation)
```

## Properties

### `description`

The HTML content.

``` swift
var description:​ String
```

### `html`

A representation of this instance in a hypertext literal.

``` swift
var html:​ HTML
```

## Methods

### `<(lhs:​rhs:​)`

``` swift
public static func <(lhs:​ HTML, rhs:​ HTML) -> Bool
```

### `encode(to:​)`

``` swift
public func encode(to encoder:​ Encoder) throws
```
