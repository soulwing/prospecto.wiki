This section describe the inherent type coercion capabilities for view value types as well as the use of custom `ValueTypeConverter` instances when the built-in support is not sufficient to meet the needs of your application.

* [What is a Value Type?] (#what-is-a-value-type)
* [Value Type Coercion] (#value-type-coercion)
* [Using Custom Value Type Converters] (#using-custom-value-type-converters)
* [Converters Included with Prospecto] (#converters-included-with-prospecto)
  * [Date Type Converter] (#date-type-converter)
  * [Calendar Type Converter] (#calendar-type-converter)
  * [Property-Extracting Value Type Converter] (#property-extracting-value-type-converter)

## What is a Value Type?

In Prospecto, a value type is anything that is represented in a view as a string, number, or boolean.  Using a combination of type _coercion_ and type _conversion_, Prospecto can treat a wide variety of Java types as value types.

## Value Type Coercion

In the textual representation of a view, all value types are represented as strings, numbers, or booleans; these correspond to the fundamental types supported by JSON, and are representable in virtually any other format (e.g. XML, YAML, etc).

When writing a view or reading a textual representation to create a view, Prospecto automatically coerces many value types automatically. _Coercion_ is a bi-directional mapping between a Java type and either a string, number, or boolean representation in a view.  Prospecto can automatically coerce any of these Java types:

* `String`, `Boolean`
* all JDK subtypes of `Number` (including `BigDecimal` and `BigInteger`)
* all Java primitive types (`int`,`long`, `boolean`, etc)
* all `enum` types
* `java.util.Date` and its subtypes
* `java.util.Calendar`
* `java.util.UUID`

Most of these types have obvious view representations using a string, number, or boolean. When coercing values from a view representation, Prospecto allows a string to be used in place of number or boolean, where the string contains a legitimate number, or the value "true" or "false", respectively.

Values of a Java `enum` are represented using a string containing the value of `name()` for an instance in the enumeration.

In JSON, `Date` and `Calendar` values are represented using the epoch offset in milliseconds. In XML, these values are represented using the XML Schema `dateTime` type. When coercing a view representation to model property for one of these types, if the view value is a number, it is assumed to be the epoch offset in milliseconds. If the view value is a string, it assumed to use the XML Schema `dateTime` type format.

In addition to the types above, Prospecto can treat as a value type almost any Java type that has a well-defined string representation and a means of creating a new instance given a string representation; either a public constructor or a public static `valueOf` method. 

If `MyValueType` has a public constructor that takes a string argument, given an instance _v_ of `MyValueType`, the following must hold true:

```
v.equals(new MyValueType(v.toString()))
```

Similarly, if `MyValueType` has a public static `valueOf` method that takes a string argument, given an instance _v_ of `MyValueType`, the following must hold true:

```
v.equals(MyValueType.valueOf(v.toString()))
```

## Using Custom Value Type Converters



### Date Type Converter

### Calendar Type Converter

### Property-Extracting Value Type Converter
