The `FriendlyName` extension method on `System.Type` returns the type name, using language-specific syntax. For example:

```csharp
// using ZSpitz.Util
Console.WriteLine(typeof(System.String).FriendlyName("C#"));
// prints: string

Console.WriteLine(typeof(System.String).FriendlyName("Visual Basic"));
// prints: String
```

Type names are rendered using language-specific keywords: e.g. `int` instead of `Int32` with `C#` passed as the language, or `Date` instead of `DateTime` when `Visual Basic` is passed in.

Generic types use the language-specific syntax -- `List<string>` or `List(Of Date)` instead of ``List`1``.

The extension method also handles:

* array types, including jagged and multidimensional array types
* nullable value types
* anonymous types, using the property names and return types of its members
* closure types are represented using `"<closure>"` for C#, or `"<Closure>"` for Visual Basic