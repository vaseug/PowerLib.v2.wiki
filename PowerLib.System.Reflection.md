### **Reflection**

The static *Reflector* class from namespace *PowerLib.System.Reflection* implements methods for both getting and setting field and property values, and calling methods or constructors using reflection. The peculiarity of this functionality is that the search for the desired member (field, property, method, class) is performed by its name, access specifiers and the signature of the types of parameters and arguments, as well as by the value for fields and properties or the return value for methods. All methods are divided into several categories.
The first category is determined by where the member is defined: instance or type. To work with static members, the type is used as the first parameter or generic method argument. To work with instance members, an instance of the required type specified by the first parameter is used. The second category determines whether the method must be performed on the member. If a required member is not found or the required functionality is not available for direct methods an exception is thrown. Methods with optional performing return a Boolean value indicating the success of the required operation, and their name begins with the ***Try*** prefix.
All member access methods require the MemberAccessibility enum parameter to be set, which specifies flags that specify how the required member is to be found:

> *`IgnoreCase`* - specifies that the case of the member name should not be considered when member searching;<br/>
  *`DeclaredOnly`* - specifies that only members declared at the level of the supplied type's hierarchy should be considered. Inherited members are not considered;<br/>
  *`FlattenHierarchy`* - specifies that public and protected static members up the hierarchy should be returned. Private static members in inherited classes are not returned;<br/>
  *`Family`* - specifies that members with family access are to be included in the search;<br/>
  *`Assembly`* - specifies that members with assembly access are to be included in the search;<br/>
  *`FamilyOrAssembly`* - specifies that members with family or assembly access are to be included in the search;<br/>
  *`FamilyAndAssembly`* - specifies that members with family and assembly access are to be included in the search;<br/>
  *`Private`* - specifies that private members are to be included in the search;<br/>
  *`Public`* - specifies that public members are to be included in the search;<br/>
  *`NonPublic`* - specifies that non-public members are to be included in the search;<br/>
  *`AnyAccess`* - specifies that any access members are to be included in the search.<br/>

Also, for all members except for constructors, it is required to specify its name.
All member methods allow a typed stub value of the TypedValue type, in which, along with the value, its type is specified. A *Type* can be a real *Value* type, any of its base types, or any interface it implements.
For static type members with generic arguments, they can be specified in the typeArguments parameter. This list is required when specifying a generic type definition as the type containing the required member. The length of this list must be equal to the number of generic type arguments. Although the values of the arguments that can be specified via the parameters or the specified value or type of the member can be omitted by padding its position with a null value. For members of generic methods, arguments can be specified in the methodArguments parameter. If the type of the argument can be inferred from the parameters or the return value, then the value at the corresponding position can be filled with a null value. Passing empty lists in the above parameters indicates that the type or method is not generic. If the above argument lists are not specified, then control over this parameter is passed to the framework.
For method members, constructors, and indexed properties, it is possible to set parameter values in two collections. The positionalParameterValues list contains the values of the positional parameters. The namedParameterValues dictionary contains the values of the named parameters. Parameters with default values may not be specified. If any parameters in the original method are returned or passed by reference, then, accordingly, after the method call, there will be new values in the position of these parameters of the corresponding collections.
There are also methods that support calling asynchronous methods through reflection.
Reflector can generate two expected errors: a member may not be found, or it may be found ambiguously.

- **Methods for working with fields**
  + Instance fields methods

    <details><summary>Try methods</summary>

    ```csharp
    public static bool TryGetField(object source, string name, MemberAccessibility memberAccessibility, Type? valueType, out object? value);

    public static bool TryGetField<TValue>(object source, string name, MemberAccessibility memberAccessibility, out TValue? value);

    public static bool TryGetField<TSource>(TSource source, string name, MemberAccessibility memberAccessibility, Type? valueType, out object? value);

    public static bool TryGetField<TSource, TValue>(TSource source, string name, MemberAccessibility memberAccessibility, out TValue? value);

    public static bool TrySetField(object source, string name, MemberAccessibility memberAccessibility, object? value);

    public static bool TrySetField<TValue>(object source, string name, MemberAccessibility memberAccessibility, TValue? value);

    public static bool TrySetField<TSource>(TSource source, string name, MemberAccessibility memberAccessibility, object? value);

    public static bool TrySetField<TSource, TValue>(TSource source, string name, MemberAccessibility memberAccessibility, TValue? value);

    public static bool TryReplaceField(object source, string name, MemberAccessibility memberAccessibility, object? newValue, out object? oldValue);

    public static bool TryReplaceField<TValue>(object source, string name, MemberAccessibility memberAccessibility, TValue? newValue, out TValue? oldValue);

    public static bool TryReplaceField<TSource>(TSource source, string name, MemberAccessibility memberAccessibility, object? newValue, out object? oldValue);

    public static bool TryReplaceField<TSource, TValue>(TSource source, string name, MemberAccessibility memberAccessibility, TValue? newValue, out TValue? oldValue);

    public static bool TryExchangeField(object source, string name, MemberAccessibility memberAccessibility, ref object? value);

    public static bool TryExchangeField<TValue>(object source, string name, MemberAccessibility memberAccessibility, ref TValue? value);

    public static bool TryExchangeField<TSource>(TSource source, string name, MemberAccessibility memberAccessibility, ref object? value);

    public static bool TryExchangeField<TSource, TValue>(TSource source, string name, MemberAccessibility memberAccessibility, ref TValue? value);
    ```

    </details>
    <details><summary>Direct methods</summary>
  
    ```csharp
    public static object? GetField(object source, string name, MemberAccessibility memberAccessibility, Type? valueType);

    public static TValue? GetField<TValue>(object source, string name, MemberAccessibility memberAccessibility);

    public static object? GetField<TSource>(TSource source, string name, MemberAccessibility memberAccessibility, Type? valueType);

    public static TValue? GetField<TSource, TValue>(TSource source, string name, MemberAccessibility memberAccessibility);

    public static void SetField(object source, string name, MemberAccessibility memberAccessibility, object? value);

    public static void SetField<TValue>(object source, string name, MemberAccessibility memberAccessibility, TValue? value);

    public static void SetField<TSource>(TSource source, string name, MemberAccessibility memberAccessibility, object? value);

    public static void SetField<TSource, TValue>(TSource source, string name, MemberAccessibility memberAccessibility, TValue? value);

    public static object? ReplaceField(object source, string name, MemberAccessibility memberAccessibility, object? value);

    public static TValue? ReplaceField<TValue>(object source, string name, MemberAccessibility memberAccessibility, TValue? value);

    public static object? ReplaceField<TSource>(TSource source, string name, MemberAccessibility memberAccessibility, object? value);

    public static TValue? ReplaceField<TSource, TValue>(TSource source, string name, MemberAccessibility memberAccessibility, TValue? value);

    public static void ExchangeField(object source, string name, MemberAccessibility memberAccessibility, ref object? value);

    public static void ExchangeField<TValue>(object source, string name, MemberAccessibility memberAccessibility, ref TValue? value);

    public static void ExchangeField<TSource>(TSource source, string name, MemberAccessibility memberAccessibility, ref object? value);

    public static void ExchangeField<TSource, TValue>(TSource source, string name, MemberAccessibility memberAccessibility, ref TValue? value);
    ```

    </details>

  + Static fields methods

    <details><summary>Try methods</summary>
  
    ```csharp
    public static bool TryGetField(Type type, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, Type? valueType, out object? value);

    public static bool TryGetField<TValue>(Type type, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, out TValue? value);

    public static bool TryGetField<TSource>(string name, MemberAccessibility memberAccessibility, Type? valueType, out object? value);

    public static bool TryGetField<TSource, TValue>(string name, MemberAccessibility memberAccessibility, out TValue? value);

    public static bool TrySetField(Type type, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, object? value);

    public static bool TrySetField<TValue>(Type type, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, TValue? value);

    public static bool TrySetField<TSource>(string name, MemberAccessibility memberAccessibility, object? value);

    public static bool TrySetField<TSource, TValue>(string name, MemberAccessibility memberAccessibility, TValue? value);

    public static bool TryReplaceField(Type type, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, object? newValue, out object? oldValue);

    public static bool TryReplaceField<TValue>(Type type, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, TValue? newValue, out TValue? oldValue);

    public static bool TryReplaceField<TSource>(string name, MemberAccessibility memberAccessibility, object? newValue, out object? oldValue);

    public static bool TryReplaceField<TSource, TValue>(string name, MemberAccessibility memberAccessibility, TValue? newValue, out TValue? oldValue);

    public static bool TryExchangeField(Type type, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, ref object? value);

    public static bool TryExchangeField<TValue>(Type type, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, ref TValue? value);

    public static bool TryExchangeField<TSource>(string name, MemberAccessibility memberAccessibility, ref object? value);

    public static bool TryExchangeField<TSource, TValue>(string name, MemberAccessibility memberAccessibility, ref TValue? value);
    ```

    </details>
    <details><summary>Direct methods</summary>
  
    ```csharp
    public static object? GetField(Type type, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, Type? valueType);

    public static TValue? GetField<TValue>(Type type, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments);

    public static object? GetField<TSource>(string name, MemberAccessibility memberAccessibility, Type? valueType);

    public static TValue? GetField<TSource, TValue>(string name, MemberAccessibility memberAccessibility);

    public static void SetField(Type type, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, object? value);

    public static void SetField<TValue>(Type type, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, TValue? value);

    public static void SetField<TSource>(string name, MemberAccessibility memberAccessibility, object? value);

    public static void SetField<TSource, TValue>(string name, MemberAccessibility memberAccessibility, TValue? value);

    public static object? ReplaceField(Type type, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, object? value);

    public static TValue? ReplaceField<TValue>(Type type, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, TValue? value);

    public static object? ReplaceField<TSource>(string name, MemberAccessibility memberAccessibility, object? value);

    public static TValue? ReplaceField<TSource, TValue>(string name, MemberAccessibility memberAccessibility, TValue? value);

    public static void ExchangeField(Type type, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, ref object? value);

    public static void ExchangeField<TValue>(Type type, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, ref TValue? value);

    public static void ExchangeField<TSource>(string name, MemberAccessibility memberAccessibility, ref object? value);

    public static void ExchangeField<TSource, TValue>(string name, MemberAccessibility memberAccessibility, ref TValue? value);
    ```

    </details>
- **Methods for working with properties**
  + Methods for instance properties without indices

    <details><summary>Try methods</summary>

    ```csharp
    public static bool TryGetProperty(object source, string name, MemberAccessibility memberAccessibility, Type? valueType, out object? value);

    public static bool TryGetProperty<TValue>(object source, string name, MemberAccessibility memberAccessibility, out TValue? value);

    public static bool TryGetProperty<TSource>(TSource source, string name, MemberAccessibility memberAccessibility, Type? valueType, out object? value);

    public static bool TryGetProperty<TSource, TValue>(TSource source, string name, MemberAccessibility memberAccessibility, out TValue? value);

    public static bool TrySetProperty(object source, string name, MemberAccessibility memberAccessibility, object? value);

    public static bool TrySetProperty<TValue>(object source, string name, MemberAccessibility memberAccessibility, TValue? value);

    public static bool TrySetProperty<TSource>(TSource source, string name, MemberAccessibility memberAccessibility, object? value);

    public static bool TrySetProperty<TSource, TValue>(TSource source, string name, MemberAccessibility memberAccessibility, TValue? value);

    public static bool TryReplaceProperty(object source, string name, MemberAccessibility memberAccessibility, object? newValue, out object? oldValue);

    public static bool TryReplaceProperty<TValue>(object source, string name, MemberAccessibility memberAccessibility, TValue? newValue, out TValue? oldValue);

    public static bool TryReplaceProperty<TSource>(TSource source, string name, MemberAccessibility memberAccessibility, object? newValue, out object? oldValue);

    public static bool TryReplaceProperty<TSource, TValue>(TSource source, string name, MemberAccessibility memberAccessibility, TValue? newValue, out TValue? oldValue);

    public static bool TryExchangeProperty(object source, string name, MemberAccessibility memberAccessibility, ref object? value);

    public static bool TryExchangeProperty<TValue>(object source, string name, MemberAccessibility memberAccessibility, ref TValue? value);

    public static bool TryExchangeProperty<TSource>(TSource source, string name, MemberAccessibility memberAccessibility, ref object? value);

    public static bool TryExchangeProperty<TSource, TValue>(TSource source, string name, MemberAccessibility memberAccessibility, ref TValue? value);
    ```

    </details>
    <details><summary>Direct methods</summary>
  
    ```csharp
    public static object? GetProperty(object source, string name, MemberAccessibility memberAccessibility, Type? valueType);

    public static TValue? GetProperty<TValue>(object source, string name, MemberAccessibility memberAccessibility);

    public static object? GetProperty<TSource>(TSource source, string name, MemberAccessibility memberAccessibility, Type? valueType);

    public static TValue? GetProperty<TSource, TValue>(TSource source, string name, MemberAccessibility memberAccessibility);

    public static void SetProperty(object source, string name, MemberAccessibility memberAccessibility, object? value);

    public static void SetProperty<TValue>(object source, string name, MemberAccessibility memberAccessibility, TValue? value);

    public static void SetProperty<TSource>(TSource source, string name, MemberAccessibility memberAccessibility, object? value);

    public static void SetProperty<TSource, TValue>(TSource source, string name, MemberAccessibility memberAccessibility, TValue? value);

    public static object? ReplaceProperty(object source, string name, MemberAccessibility memberAccessibility, object? value);

    public static TValue? ReplaceProperty<TValue>(object source, string name, MemberAccessibility memberAccessibility, TValue? value);

    public static object? ReplaceProperty<TSource>(TSource source, string name, MemberAccessibility memberAccessibility, object? value);

    public static TValue? ReplaceProperty<TSource, TValue>(TSource source, string name, MemberAccessibility memberAccessibility, TValue? value);

    public static void ExchangeProperty(object source, string name, MemberAccessibility memberAccessibility, ref object? value);

    public static void ExchangeProperty<TValue>(object source, string name, MemberAccessibility memberAccessibility, ref TValue? value);

    public static void ExchangeProperty<TSource>(TSource source, string name, MemberAccessibility memberAccessibility, ref object? value);

    public static void ExchangeProperty<TSource, TValue>(TSource source, string name, MemberAccessibility memberAccessibility, ref TValue? value);
    ```

    </details>

  + Methods for instance properties with indices

    <details><summary>Try methods</summary>

    ```csharp
    public static bool TryGetProperty(object source, string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, Type? valueType, out object? value);

    public static bool TryGetProperty<TValue>(object source, string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, out TValue? value);

    public static bool TryGetProperty<TSource>(TSource source, string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, Type? valueType, out object? value);

    public static bool TryGetProperty<TSource, TValue>(TSource source, string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, out TValue? value);

    public static bool TrySetProperty(object source, string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, object? value);

    public static bool TrySetProperty<TValue>(object source, string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, TValue? value);

    public static bool TrySetProperty<TSource>(TSource source, string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, object? value);

    public static bool TrySetProperty<TSource, TValue>(TSource source, string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, TValue? value);

    public static bool TryReplaceProperty(object source, string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, object? newValue, out object? oldValue);

    public static bool TryReplaceProperty<TValue>(object source, string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, TValue? newValue, out TValue? oldValue);

    public static bool TryReplaceProperty<TSource>(TSource source, string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, object? newValue, out object? oldValue);

    public static bool TryReplaceProperty<TSource, TValue>(TSource source, string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, TValue? newValue, out TValue? oldValue);

    public static bool TryExchangeProperty(object source, string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, ref object? value);

    public static bool TryExchangeProperty<TValue>(object source, string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, ref TValue? value);

    public static bool TryExchangeProperty<TSource>(TSource source, string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, ref object? value);

    public static bool TryExchangeProperty<TSource, TValue>(TSource source, string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, ref TValue? value);
    ```

    </details>
    <details><summary>Direct methods</summary>
  
    ```csharp
    public static object? GetProperty(object source, string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, Type? valueType);

    public static TValue? GetProperty<TValue>(object source, string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues);

    public static object? GetProperty<TSource>(TSource source, string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, Type? valueType);

    public static TValue? GetProperty<TSource, TValue>(TSource source, string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues);

    public static void SetProperty(object source, string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, object? value);

    public static void SetProperty<TValue>(object source, string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, TValue? value);

    public static void SetProperty<TSource>(TSource source, string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, object? value);

    public static void SetProperty<TSource, TValue>(TSource source, string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, TValue? value);

    public static object? ReplaceProperty(object source, string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, object? value);

    public static TValue? ReplaceProperty<TValue>(object source, string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, TValue? value);

    public static object? ReplaceProperty<TSource>(TSource source, string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, object? value);

    public static TValue? ReplaceProperty<TSource, TValue>(TSource source, string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, TValue? value);

    public static void ExchangeProperty(object source, string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, ref object? value);

    public static void ExchangeProperty<TValue>(object source, string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, ref TValue? value);

    public static void ExchangeProperty<TSource>(TSource source, string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, ref object? value);

    public static void ExchangeProperty<TSource, TValue>(TSource source, string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, ref TValue? value);
    ```

    </details>

  + Methods for static properties without indices

    <details><summary>Try methods</summary>

    ```csharp
    public static bool TryGetProperty(Type type, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, Type? valueType, out object? value);

    public static bool TryGetProperty<TValue>(Type type, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, out TValue? value);

    public static bool TryGetProperty<TSource>(string name, MemberAccessibility memberAccessibility, Type? valueType, out object? value);

    public static bool TryGetProperty<TSource, TValue>(string name, MemberAccessibility memberAccessibility, out TValue? value);

    public static bool TrySetProperty(Type type, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, object? value);

    public static bool TrySetProperty<TValue>(Type type, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, TValue? value);

    public static bool TrySetProperty<TSource>(string name, MemberAccessibility memberAccessibility, object? value);

    public static bool TrySetProperty<TSource, TValue>(string name, MemberAccessibility memberAccessibility, TValue? value);

    public static bool TryReplaceProperty(Type type, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, object? newValue, out object? oldValue);

    public static bool TryReplaceProperty<TValue>(Type type, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, TValue? newValue, out TValue? oldValue);

    public static bool TryReplaceProperty<TSource>(string name, MemberAccessibility memberAccessibility, object? newValue, out object? oldValue);

    public static bool TryReplaceProperty<TSource, TValue>(string name, MemberAccessibility memberAccessibility, TValue? newValue, out TValue? oldValue);

    public static bool TryExchangeProperty(Type type, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, ref object? value);

    public static bool TryExchangeProperty<TValue>(Type type, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, ref TValue? value);

    public static bool TryExchangeProperty<TSource>(string name, MemberAccessibility memberAccessibility, ref object? value);

    public static bool TryExchangeProperty<TSource, TValue>(string name, MemberAccessibility memberAccessibility, ref TValue? value);
    ```

    </details>
    <details><summary>Direct methods</summary>
  
    ```csharp
    public static object? GetProperty(Type type, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, Type? valueType);

    public static TValue? GetProperty<TValue>(Type type, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments);

    public static object? GetProperty<TSource>(string name, MemberAccessibility memberAccessibility, Type? valueType);

    public static TValue? GetProperty<TSource, TValue>(string name, MemberAccessibility memberAccessibility);

    public static void SetProperty(Type type, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, object? value);

    public static void SetProperty<TValue>(Type type, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, TValue? value);

    public static void SetProperty<TSource>(string name, MemberAccessibility memberAccessibility, object? value);

    public static void SetProperty<TSource, TValue>(string name, MemberAccessibility memberAccessibility, TValue? value);

    public static object? ReplaceProperty(Type type, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, object? value);

    public static TValue? ReplaceProperty<TValue>(Type type, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, TValue? value);

    public static object? ReplaceProperty<TSource>(string name, MemberAccessibility memberAccessibility, object? value);

    public static TValue? ReplaceProperty<TSource, TValue>(string name, MemberAccessibility memberAccessibility, TValue? value);

    public static void ExchangeProperty(Type type, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, ref object? value);

    public static void ExchangeProperty<TValue>(Type type, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, ref TValue? value);

    public static void ExchangeProperty<TSource>(string name, MemberAccessibility memberAccessibility, ref object? value);

    public static void ExchangeProperty<TSource, TValue>(string name, MemberAccessibility memberAccessibility, ref TValue? value);
    ```

    </details>

  + Methods for static properties with indices

    <details><summary>Try methods</summary>

    ```csharp
    public static bool TryGetProperty(Type type, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, Type? valueType, out object? value);

    public static bool TryGetProperty<TValue>(Type type, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, out TValue? value);

    public static bool TryGetProperty<TSource>(string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, Type? valueType, out object? value);

    public static bool TryGetProperty<TSource, TValue>(string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, out TValue? value);

    public static bool TrySetProperty(Type type, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, object? value);

    public static bool TrySetProperty<TValue>(Type type, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, TValue? value);

    public static bool TrySetProperty<TSource>(string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, object? value);

    public static bool TrySetProperty<TSource, TValue>(string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, TValue? value);

    public static bool TryReplaceProperty(Type type, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, object? newValue, out object? oldValue);

    public static bool TryReplaceProperty<TValue>(Type type, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, TValue? newValue, out TValue? oldValue);

    public static bool TryReplaceProperty<TSource>(string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, object? newValue, out object? oldValue);

    public static bool TryReplaceProperty<TSource, TValue>(string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, TValue? newValue, out TValue? oldValue);

    public static bool TryExchangeProperty(Type type, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, ref object? value);

    public static bool TryExchangeProperty<TValue>(Type type, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, ref TValue? value);

    public static bool TryExchangeProperty<TSource>(string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, ref object? value);

    public static bool TryExchangeProperty<TSource, TValue>(string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, ref TValue? value);
    ```

    </details>
    <details><summary>Direct methods</summary>
  
    ```csharp
    public static object? GetProperty(Type type, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, Type? valueType);

    public static TValue? GetProperty<TValue>(Type type, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues);

    public static object? GetProperty<TSource>(string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, Type? valueType);

    public static TValue? GetProperty<TSource, TValue>(string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues);

    public static void SetProperty(Type type, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, object? value);

    public static void SetProperty<TValue>(Type type, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, TValue? value);

    public static void SetProperty<TSource>(string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, object? value);

    public static void SetProperty<TSource, TValue>(string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, TValue? value);

    public static object? ReplaceProperty(Type type, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, object? value);

    public static TValue? ReplaceProperty<TValue>(Type type, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, TValue? value);

    public static object? ReplaceProperty<TSource>(string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, object? value);

    public static TValue? ReplaceProperty<TSource, TValue>(string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, TValue? value);

    public static void ExchangeProperty(Type type, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, ref object? value);

    public static void ExchangeProperty<TValue>(Type type, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, ref TValue? value);

    public static void ExchangeProperty<TSource>(string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, ref object? value);

    public static void ExchangeProperty<TSource, TValue>(string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, ref TValue? value);
    ```

    </details>

- **Methods for working with methods**
  + Methods for instance methods

    <details><summary>Try methods</summary>

    ```csharp
    public static bool TryCallMethod(object source, string name, MemberAccessibility memberAccessibility, IList<Type?>? methodArguments, IList<object?>? positionalParameterValues, IDictionary<string, object?>? namedParameterValues);

    public static bool TryCallMethod<TSource>(TSource source, string name, MemberAccessibility memberAccessibility, IList<Type?>? methodArguments, IList<object?>? positionalParameterValues, IDictionary<string, object?>? namedParameterValues);

    public static bool TryCallMethod(object source, string name, MemberAccessibility memberAccessibility, IList<Type?>? methodArguments, IList<object?>? positionalParameterValues, IDictionary<string, object?>? namedParameterValues, Type? returnType, out object? result);

    public static bool TryCallMethod<TSource>(TSource source, string name, MemberAccessibility memberAccessibility, IList<Type?>? methodArguments, IList<object?>? positionalParameterValues, IDictionary<string, object?>? namedParameterValues, Type? returnType, out object? result);

    public static async Task<bool> TryCallMethodAsync(object source, string name, MemberAccessibility memberAccessibility, IList<Type?>? methodArguments, IList<object?>? positionalParameterValues, IDictionary<string, object?>? namedParameterValues);

    public static async Task<bool> TryCallMethodAsync<TSource>(TSource source, string name, MemberAccessibility memberAccessibility, IList<Type?>? methodArguments, IList<object?>? positionalParameterValues, IDictionary<string, object?>? namedParameterValues);

    public static async Task<TryOut<object>> TryCallMethodAsync(object source, string name, MemberAccessibility memberAccessibility, IList<Type?>? methodArguments, IList<object?>? positionalParameterValues, IDictionary<string, object?>? namedParameterValues, Type? returnType);

    public static async Task<TryOut<object>> TryCallMethodAsync<TSource>(TSource source, string name, MemberAccessibility memberAccessibility, IList<Type?>? methodArguments, IList<object?>? positionalParameterValues, IDictionary<string, object?>? namedParameterValues, Type? returnType);
    ```

    </details>
    <details><summary>Direct methods</summary>

    ```csharp
    public static void CallMethod(object source, string name, MemberAccessibility memberAccessibility, IList<Type?>? methodArguments, IList<object?>? positionalParameterValues, IDictionary<string, object?>? namedParameterValues);

    public static void CallMethod<TSource>(TSource source, string name, MemberAccessibility memberAccessibility, IList<Type?>? methodArguments, IList<object?>? positionalParameterValues, IDictionary<string, object?>? namedParameterValues);

    public static object? CallMethod(object source, string name, MemberAccessibility memberAccessibility, IList<Type?>? methodArguments, IList<object?>? positionalParameterValues, IDictionary<string, object?>? namedParameterValues, Type? returnType);

    public static object? CallMethod<TSource>(TSource source, string name, MemberAccessibility memberAccessibility, IList<Type?>? methodArguments, IList<object?>? positionalParameterValues, IDictionary<string, object?>? namedParameterValues, Type? returnType);

    public static async Task CallMethodAsync(object source, string name, MemberAccessibility memberAccessibility, IList<Type?>? methodArguments, IList<object?>? positionalParameterValues, IDictionary<string, object?>? namedParameterValues);

    public static async Task CallMethodAsync<TSource>(TSource source, string name, MemberAccessibility memberAccessibility, IList<Type?>? methodArguments, IList<object?>? positionalParameterValues, IDictionary<string, object?>? namedParameterValues);

    public static async Task<object?> CallMethodAsync(object source, string name, MemberAccessibility memberAccessibility, IList<Type?>? methodArguments, IList<object?>? positionalParameterValues, IDictionary<string, object?>? namedParameterValues, Type? returnType);

    public static async Task<object?> CallMethodAsync<TSource>(TSource source, string name, MemberAccessibility memberAccessibility, IList<Type?>? methodArguments, IList<object?>? positionalParameterValues, IDictionary<string, object?>? namedParameterValues, Type? returnType);
    ```

    </details>

  + Methods for static methods

    <details><summary>Try methods</summary>

    ```csharp
    public static bool TryCallMethod(Type type, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, IList<Type?>? methodArguments, IList<object?>? positionalParameterValues, IDictionary<string, object?>? namedParameterValues);

    public static bool TryCallMethod<TSource>(string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, IList<Type?>? methodArguments, IList<object?>? positionalParameterValues, IDictionary<string, object?>? namedParameterValues);

    public static bool TryCallMethod(Type type, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, IList<Type?>? methodArguments, IList<object?>? positionalParameterValues, IDictionary<string, object?>? namedParameterValues, Type? returnType, out object? result);

    public static bool TryCallMethod<TSource>(string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, IList<Type?>? methodArguments, IList<object?>? positionalParameterValues, IDictionary<string, object?>? namedParameterValues, Type? returnType, out object? result);

    public static async Task<bool> TryCallMethodAsync(Type type, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, IList<Type?>? methodArguments, IList<object?>? positionalParameterValues, IDictionary<string, object?>? namedParameterValues);

    public static async Task<bool> TryCallMethodAsync<TSource>(string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, IList<Type?>? methodArguments, IList<object?>? positionalParameterValues, IDictionary<string, object?>? namedParameterValues);

    public static async Task<TryOut<object>> TryCallMethodAsync(Type type, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, IList<Type?>? methodArguments, IList<object?>? positionalParameterValues, IDictionary<string, object?>? namedParameterValues, Type? returnType);

    public static async Task<TryOut<object>> TryCallMethodAsync<TSource>(string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, IList<Type?>? methodArguments, IList<object?>? positionalParameterValues, IDictionary<string, object?>? namedParameterValues, Type? returnType);
    ```

    </details>
    <details><summary>Direct methods</summary>

    ```csharp
    public static void CallMethod(Type type, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, IList<Type?>? methodArguments, IList<object?>? positionalParameterValues, IDictionary<string, object?>? namedParameterValues);

    public static void CallMethod<TSource>(string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, IList<Type?>? methodArguments, IList<object?>? positionalParameterValues, IDictionary<string, object?>? namedParameterValues);

    public static object? CallMethod(Type type, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, IList<Type?>? methodArguments, IList<object?>? positionalParameterValues, IDictionary<string, object?>? namedParameterValues, Type? returnType);

    public static object? CallMethod<TSource>(string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, IList<Type?>? methodArguments, IList<object?>? positionalParameterValues, IDictionary<string, object?>? namedParameterValues, Type? returnType);

    public static async Task CallMethodAsync(Type type, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, IList<Type?>? methodArguments, IList<object?>? positionalParameterValues, IDictionary<string, object?>? namedParameterValues);

    public static async Task CallMethodAsync<TSource>(string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, IList<Type?>? methodArguments, IList<object?>? positionalParameterValues, IDictionary<string, object?>? namedParameterValues);

    public static async Task<object?> CallMethodAsync(Type type, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, IList<Type?>? methodArguments, IList<object?>? positionalParameterValues, IDictionary<string, object?>? namedParameterValues, Type? returnType);

    public static async Task<object?> CallMethodAsync<TSource>(string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, IList<Type?>? methodArguments, IList<object?>? positionalParameterValues, IDictionary<string, object?>? namedParameterValues, Type? returnType);
    ```

    </details>

- **Methods for working with constructors**

  <details><summary>Try methods</summary>

  ```csharp
  public static bool TryConstruct(Type type, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, out object? result);

  public static bool TryConstruct<TSource>(MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, out object? result);
  ```

  </details>
  <details><summary>Direct methods</summary>

  ```csharp
  public static object Construct(Type type, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues);

  public static object Construct<TSource>(MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues);
  ```

  </details>

<details><summary>Example</summary>

```csharp
using System;
using System.Collections.Generic;
using PowerLib.System.Reflection;

namespace ReflectorTestApp;

internal class A<T>
{
  protected readonly T _default;

  protected A(T value)
  {
    _default = value;
  }
}

internal class B<T> : A<T>
{
  protected B(T value)
    : base(value)
  { }

  public B()
    : base(default)
  { }

  public T Default
    => _default;

  public void AddItem<L>(L list, T item)
    where L : IList<T>
    => list.Add(item is null ? Default : item);

  public void GetItem<L>(L list, int index, out T result)
    where L : IList<T>
    => result = list[index];

  private bool ExchangeItem<L>(L list, int index, ref T item, bool reserved = false, bool skipOutOfRange = false)
    where L : List<T>
  {
    if (skipOutOfRange && index >= list.Count)
      return false;
    var curr = list[index];
    list[index] = item;
    item = curr;
    return true;
  }
}

internal static class ReflectorTest
{
  internal static void Test()
  {
    var list = new List<double>();

    //  Create instance of class B<T>.
    var posParams_1 = new object[] { 99.5d };
    var typeArgs_1 = new Type[] { null };
    var inst_B = Reflector.Construct(typeof(B<>), MemberAccessibility.Family, typeArgs_1, posParams_1, null);
    //var inst_B = Reflector.Construct(typeof(B<double>), MemberAccessibility.Family, null, posParams_1, null);
    //var inst_B = Reflector.Construct<B<double>>(MemberAccessibility.Family, null, posParams_1, null);
    //var inst_B = Reflector.Construct(typeof(B<>), MemberAccessibility.Public, new[] { typeof(double) }, null, null);
    //var inst_B = Reflector.Construct(typeof(B<double>), MemberAccessibility.Public, null, null, null);
    // inst_B instance of B<double>, typeArgs_1[0] == typeof(double)

    //  Add value 678.99d to empty list.
    var posParams_2 = new object?[] { list, 678.99d };
    Reflector.CallMethod(inst_B, "AddItem", MemberAccessibility.Public, null, posParams_2, null);
    // list[0] == 678.99

    // Get list item at index 0 via output parameter and detect method argument type.
    var posParams_3 = new object[] { list, 0, null };
    var methodArgs_3 = new Type[] { null };
    Reflector.CallMethod(inst_B, "GetItem", MemberAccessibility.Public, methodArgs_3, posParams_3, null);
    // methodArgs_3[0] == typeof(List<double>), posParams_3[2] == 678.99

    // Exchange list item at index 0 via value reference.
    var posParams_4 = new object[] { list, 0, -56789.1234d };
    var namedParams_4 = new Dictionary<string, object>() { { "SKIPOUTOFRANGE", true } };
    var result_4 = Reflector.CallMethod(inst_B, "ExchangeITEM", MemberAccessibility.Private | MemberAccessibility.IgnoreCase, null, posParams_4, namedParams_4, typeof(bool));
    //var result_4 = Reflector.CallMethod(inst_B, "ExchangeITEM", MemberAccessibility.Private | MemberAccessibility.IgnoreCase, null, posParams_4, namedParams_4, null);
    // result_4 == true, posParams_4[2] == 678.99, list[0] == -56789.1234

    //  Get internal '_default' field and 'Default' property.
    var field_5 = Reflector.GetField(inst_B, "_default", MemberAccessibility.Family, null);
    var prop_5 = Reflector.GetProperty<double>(inst_B, "Default", MemberAccessibility.Public);
    // field_5 == 99.5, prop_5 == 99.5
  }
}
```

</details>
