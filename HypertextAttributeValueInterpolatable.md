# HypertextAttributeValueInterpolatable

A type that customizes its representation in
a hypertext literal attribute value.

``` swift
public protocol HypertextAttributeValueInterpolatable
```

## Requirements

## html(for:​in:​)

Returns a representative value of this instance
for an attribute value in a hypertext literal.

``` swift
func html(for attribute:​ String, in element:​ String) -> HTML?
```

### Parameters

  - attribute:​ The name of the attribute.
  - element:​ The name of the element.

### Returns

An HTML representation, or `nil`.
