# HypertextAttributesInterpolatable

A type that provides attributes for a hypertext literal element.

``` swift
public protocol HypertextAttributesInterpolatable
```

## Requirements

## html(in:​)

Returns the attributes that correspond to this instance
for an element in a hypertext literal.

``` swift
func html(in element:​ String) -> HTML
```

### Parameters

  - element:​ The name of the element.

### Returns

An HTML representation, or `nil`.
