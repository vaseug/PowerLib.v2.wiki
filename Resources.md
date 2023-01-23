### **Resources**

There are several simple and useful classes for mapping keys of a specified type to resources. The main base class is the `ResourceAccessor<TKey>` abstract class from the PowerLib.System.Resources namespace. It provides public methods for getting resources (strings, streams, or other objects). Classes that inherit from it must ensure that the key value is converted to a string representation of the resource identifier. Resource access methods contain a formatProvider parameter of type IFormatProvider. If it can be cast to or through a CultureInfo object, then the requested resource is looked up in the appropriate locale. If it was not possible to get the CultureInfo, then the default CultureInfo will be used.
The `CustomResourceAccessor<TKey>` class inherits the `ResourceAccessor<TKey>` class, one of its constructor parameters is a delegate that maps the generic TKey type to a resource identifier. Another class, `EnumResourceAccessor<TKey>`, accepts only an enumerated type as a TKey key type, and its name is a resource identifier. If no resource source is specified in the constructor, then the resource manager will attempt to load the resources attached to the TKey.
To work with such a mapper for resource files (.resx), it is necessary to remove the wrapper class generation in the Custom Tool property, because it is no longer required.

<details><summary>Methods to access resources</summary>
  
```csharp
public string FormatString(TKey key, params object[] args);

public string FormatString(IFormatProvider? formatProvider, TKey key, params object?[] args);

public string? GetString(TKey key);

public string? GetString(TKey key, IFormatProvider? formatProvider);

public Stream? GetStream(TKey key);

public Stream? GetStream(TKey key, IFormatProvider? formatProvider);

public object? GetObject(TKey key);

public object? GetObject(TKey key, IFormatProvider? formatProvider);
```

</details>

<details><summary>EnumResourceAccessor constructors</summary>

```csharp
public EnumResourceAccessor();

public EnumResourceAccessor(CultureInfo? cultureInfo);

public EnumResourceAccessor(Type resourceSource);

public EnumResourceAccessor(Type resourceSource, CultureInfo? cultureInfo);

public EnumResourceAccessor(ResourceManager resourceManager);

public EnumResourceAccessor(ResourceManager resourceManager, CultureInfo? cultureInfo);
```

</details>
<details><summary>CustomResourceAccessor constructors</summary>

```csharp
public CustomResourceAccessor(Func<TKey, string> keySelector);

public CustomResourceAccessor(Func<TKey, string> keySelector, CultureInfo? cultureInfo);

public CustomResourceAccessor(Type resourceSource, Func<TKey, string> keySelector);

public CustomResourceAccessor(Type resourceSource, Func<TKey, string> keySelector, CultureInfo? cultureInfo);

public CustomResourceAccessor(ResourceManager resourceManager, Func<TKey, string> keySelector);

public CustomResourceAccessor(ResourceManager resourceManager, Func<TKey, string> keySelector, CultureInfo? cultureInfo);
```

</details>
