A `JsonValue` is an object that represents one of these JSON value types:

- `Null`
- `Boolean`
- `Number`
- `String`
- `Object`
- `Array`

To determine which type of JSON value a `JsonValue` object represents you can either use the `JsonValue.Type` property; or one of the following helper properties:

- `IsNull`
- `IsBoolean`
- `IsInteger`
- `IsString`
- `IsJsonObject`
- `IsJsonArray`

There are useful properties to test whether a value is of a type not supported by JSON:

- `IsInteger`: Indicates whether a value is a `number` type and the number can be represented by a `System.Int32` value.
- `IsDateTime`: Indicates whether a value is a `string` type and the string represents a `System.DateTime` value.

# Type Conversion

A `JsonValue` can be converted form one type to another.
The conversion rules are similar to those of the JavaScript language.

Conversions are **implicit**.
You don't have to use conversion operator.
For example:

```csharp
// 10 gets implicitly converted to a JsonValue.
JsonValue value = 10;

// value gets implicitly converted to a String.
string.IsNullOrEmpty(value);
```

You can use the following properties to convert a `JsonValue` to another type:

- `AsBoolean`
- `AsDateTime`
- `AsInteger`
- `AsJsonArray`
- `AsJsonObject`
- `AsNumber`
- `AsObject`
- `AsString`

For example:

```csharp
// value represents the number 10
JsonValue value = 10;

// The Write method gets a string value "10".
Console.Write(value.AsString);
```
