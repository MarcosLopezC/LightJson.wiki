## Overview

`LightJson.JsonValue` is a struct in the LightJson library, designed to represent a JSON value.
It encapsulates various JSON data types such as _null_, _boolean_, _number_, _string_, _object_, and _array_.


## Constructors

- `public JsonValue(bool? value)`
<br>Initializes a new instance of the `JsonValue` struct, representing a _boolean_ value.

- `public JsonValue(double? value)`
<br>Initializes a new instance of the `JsonValue` struct, representing a _number_ value.

- `public JsonValue(string value)`
<br>Initializes a new instance of the `JsonValue` struct, representing a _string_ value.

- `public JsonValue(JsonObject value)`
<br>Initializes a new instance of the `JsonValue` struct, representing a `JsonObject` value.

- `public JsonValue(JsonArray value)`
<br>Initializes a new instance of the `JsonValue` struct, representing a `JsonArray` value.


## Properties

- `public JsonValueType Type { get; }`
<br>Gets the type of this `JsonValue`.

- `public bool IsNull { get; }`
<br>Gets a value indicating whether this `JsonValue` is `null`.

- `public bool IsBoolean { get; }`
<br>Gets a value indicating whether this `JsonValue` represents a _boolean_ value.

- `public bool IsInteger { get; }`
<br>Gets a value indicating whether this `JsonValue` represents an _integer_ value.

- `public bool IsNumber { get; }`
<br>Gets a value indicating whether this `JsonValue` represents a _number_.

- `public bool IsString { get; }`
<br>Gets a value indicating whether this `JsonValue` represents a _string_.

- `public bool IsJsonObject { get; }`
<br>Gets a value indicating whether this `JsonValue` is a `JsonObject`.

- `public bool IsJsonArray { get; }`
<br>Gets a value indicating whether this `JsonValue` is a `JsonArray`.

- `public bool IsDateTime { get; }`
<br>Gets a value indicating whether this `JsonValue` represents a `DateTime`.


## Methods

- `public JsonValue Parse(string text)`
<br>Returns a `JsonValue` by parsing the given string.


## Operators

- `== Operator`
<br>Returns a value indicating whether the two given `JsonValue` instances are equal.

- `!= Operator`
<br>Returns a value indicating whether the two given `JsonValue` instances are unequal.


## Implicit Conversions

The `JsonValue` struct provides implicit conversion operators for various data types such as `bool`, `int`, `double`, `string`, `JsonObject`, `JsonArray`, and `DateTime`.


## Remarks

`JsonValue` stores `DateTime` values as strings using ISO 8601 format since JSON does not define a `DateTime` type.
The struct provides methods and operators for easy conversion between JSON data types and .NET data types.
JsonValue is lightweight and designed for efficient handling of JSON data.
