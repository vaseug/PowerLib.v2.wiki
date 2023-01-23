### **Reflection**

The static *Reflector* class from namespace *PowerLib.System.Reflection* implements methods for both getting and setting field and property values, and calling methods or constructors using reflection. The peculiarity of this functionality is that the search for the desired member (field, property, method, class) is performed by its name, access specifiers and the signature of the types of parameters and arguments, as well as by the value for fields and properties or the return value for methods. All methods are divided into several categories.
The first category is determined by where the member is defined: instance or type. To work with static members, the type is used as the first parameter or generic method argument. To work with instance members, an instance of the required type specified by the first parameter is used. The second category determines whether the method must be performed on the member. If a required member is not found or the required functionality is not available for direct methods an exception is thrown. Methods with optional performing return a Boolean value indicating the success of the required operation, and their name begins with the ***Try*** prefix. The name of the method indicates what type of member it works with (*Field*, *Property*, *Method*, *Constructor* or *Event*) and the type of membership of the member to the class (*Static* or *Instance*)
All member access methods require the MemberAccessibility enum parameter to be set, which specifies flags that specify how the required member is to be found:

> *`IgnoreCase`* - specifies that the case of the member name should not be considered when member searching;<br/>
  *`DeclaredOnly`* - specifies that only members declared at the level of the supplied type's hierarchy should be considered. Inherited members are not considered;<br/>
  *`FlattenHierarchy`* - specifies that public and protected static members up the hierarchy should be returned. Private static members in inherited classes are not returned;<br/>
  *`TopHierarchy`* - specifies that if multiple members are found by the given condition, the member from the top level of the inheritance hierarchy should be returned instead of generating an ambiguous error. If the members are at the same level, then an ambiguous error is always generated.;<br/>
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
The event handler cleanup and raise methods have an *eventHandlerResolver* delegate parameter. It is used in case of custom implementation of event handlers and must return a delegate of these event handlers. If this parameter is not specified, the standard storage of the handler delegate in a private field is assumed.
Reflector can generate two expected errors: a member may not be found, or it may be found ambiguously.

- **Methods to work with fields**
  + Instance fields methods
    * Try methods

      <details><summary>Get info methods</summary>

      ```csharp
      public static bool TryGetInstanceField(object source, string name, MemberAccessibility memberAccessibility, Type? valueType, out FieldInfo? fieldInfo);

      public static bool TryGetInstanceField<TValue>(object source, string name, MemberAccessibility memberAccessibility, out FieldInfo? fieldInfo);

      public static bool TryGetInstanceField<TSource>(TSource source, string name, MemberAccessibility memberAccessibility, Type? valueType, out FieldInfo? fieldInfo);

      public static bool TryGetInstanceField<TSource, TValue>(TSource source, string name, MemberAccessibility memberAccessibility, out FieldInfo? fieldInfo);
      ```

      </details>
      <details><summary>Get value methods</summary>

      ```csharp
      public static bool TryGetInstanceFieldValue(object source, string name, MemberAccessibility memberAccessibility, Type? valueType, out object? value);

      public static bool TryGetInstanceFieldValue<TValue>(object source, string name, MemberAccessibility memberAccessibility, out TValue? value);

      public static bool TryGetInstanceFieldValue<TSource>(TSource source, string name, MemberAccessibility memberAccessibility, Type? valueType, out object? value);

      public static bool TryGetInstanceFieldValue<TSource, TValue>(TSource source, string name, MemberAccessibility memberAccessibility, out TValue? value);
      ```

      </details>
      <details><summary>Set value methods</summary>

      ```csharp
      public static bool TrySetInstanceFieldValue(object source, string name, MemberAccessibility memberAccessibility, object? value);

      public static bool TrySetInstanceFieldValue<TValue>(object source, string name, MemberAccessibility memberAccessibility, TValue? value);

      public static bool TrySetInstanceFieldValue<TSource>(TSource source, string name, MemberAccessibility memberAccessibility, object? value);

      public static bool TrySetInstanceFieldValue<TSource, TValue>(TSource source, string name, MemberAccessibility memberAccessibility, TValue? value);
      ```

      </details>
      <details><summary>Replace value methods</summary>

      ```csharp
      public static bool TryReplaceInstanceFieldValue(object source, string name, MemberAccessibility memberAccessibility, object? newValue, out object? oldValue);

      public static bool TryReplaceInstanceFieldValue<TValue>(object source, string name, MemberAccessibility memberAccessibility, TValue? newValue, out TValue? oldValue);

      public static bool TryReplaceInstanceFieldValue<TSource>(TSource source, string name, MemberAccessibility memberAccessibility, object? newValue, out object? oldValue);

      public static bool TryReplaceInstanceFieldValue<TSource, TValue>(TSource source, string name, MemberAccessibility memberAccessibility, TValue? newValue, out TValue? oldValue);
      ```

      </details>
      <details><summary>Exchange value methods</summary>

      ```csharp
      public static bool TryExchangeInstanceFieldValue(object source, string name, MemberAccessibility memberAccessibility, ref object? value);

      public static bool TryExchangeInstanceFieldValue<TValue>(object source, string name, MemberAccessibility memberAccessibility, ref TValue? value);

      public static bool TryExchangeInstanceFieldValue<TSource>(TSource source, string name, MemberAccessibility memberAccessibility, ref object? value);

      public static bool TryExchangeInstanceFieldValue<TSource, TValue>(TSource source, string name, MemberAccessibility memberAccessibility, ref TValue? value);
      ```
      </details>

    * Direct methods

      <details><summary>Get info methods</summary>

      ```csharp
      public static FieldInfo GetInstanceField(object source, string name, MemberAccessibility memberAccessibility, Type? valueType);

      public static FieldInfo GetInstanceField<TValue>(object source, string name, MemberAccessibility memberAccessibility);

      public static FieldInfo GetInstanceField<TSource>(TSource source, string name, MemberAccessibility memberAccessibility, Type? valueType);

      public static FieldInfo GetInstanceField<TSource, TValue>(TSource source, string name, MemberAccessibility memberAccessibility);
      ```

      </details>
      <details><summary>Get value methods</summary>

      ```csharp
      public static object? GetInstanceFieldValue(object source, string name, MemberAccessibility memberAccessibility, Type? valueType);

      public static TValue? GetInstanceFieldValue<TValue>(object source, string name, MemberAccessibility memberAccessibility);

      public static object? GetInstanceFieldValue<TSource>(TSource source, string name, MemberAccessibility memberAccessibility, Type? valueType);

      public static TValue? GetInstanceFieldValue<TSource, TValue>(TSource source, string name, MemberAccessibility memberAccessibility);
      ```

      </details>
      <details><summary>Set value methods</summary>

      ```csharp
      public static void SetInstanceFieldValue(object source, string name, MemberAccessibility memberAccessibility, object? value);

      public static void SetInstanceFieldValue<TValue>(object source, string name, MemberAccessibility memberAccessibility, TValue? value);

      public static void SetInstanceFieldValue<TSource>(TSource source, string name, MemberAccessibility memberAccessibility, object? value);

      public static void SetInstanceFieldValue<TSource, TValue>(TSource source, string name, MemberAccessibility memberAccessibility, TValue? value);
      ```

      </details>
      <details><summary>Replace value methods</summary>

      ```csharp
      public static object? ReplaceInstanceFieldValue(object source, string name, MemberAccessibility memberAccessibility, object? value);

      public static TValue? ReplaceInstanceFieldValue<TValue>(object source, string name, MemberAccessibility memberAccessibility, TValue? value);

      public static object? ReplaceInstanceFieldValue<TSource>(TSource source, string name, MemberAccessibility memberAccessibility, object? value);

      public static TValue? ReplaceInstanceFieldValue<TSource, TValue>(TSource source, string name, MemberAccessibility memberAccessibility, TValue? value);
      ```

      </details>
      <details><summary>Exchange value methods</summary>

      ```csharp
      public static void ExchangeInstanceFieldValue(object source, string name, MemberAccessibility memberAccessibility, ref object? value);

      public static void ExchangeInstanceFieldValue<TValue>(object source, string name, MemberAccessibility memberAccessibility, ref TValue? value);

      public static void ExchangeInstanceFieldValue<TSource>(TSource source, string name, MemberAccessibility memberAccessibility, ref object? value);

      public static void ExchangeInstanceFieldValue<TSource, TValue>(TSource source, string name, MemberAccessibility memberAccessibility, ref TValue? value);
      ```

      </details>

  + Static fields methods
    * Try methods

      <details><summary>Get info methods</summary>
  
      ```csharp
      public static bool TryGetStaticField(Type sourceType, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, Type? valueType, out FieldInfo? fieldInfo);

      public static bool TryGetStaticField<TValue>(Type sourceType, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, out FieldInfo? fieldInfo);

      public static bool TryGetStaticField<TSource>(string name, MemberAccessibility memberAccessibility, Type? valueType, out FieldInfo? fieldInfo);

      public static bool TryGetStaticField<TSource, TValue>(string name, MemberAccessibility memberAccessibility, out FieldInfo? fieldInfo);
      ```

      </details>
      <details><summary>Get value methods</summary>
  
      ```csharp
      public static bool TryGetStaticFieldValue(Type sourceType, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, Type? valueType, out object? value);

      public static bool TryGetStaticFieldValue<TValue>(Type sourceType, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, out TValue? value);

      public static bool TryGetStaticFieldValue<TSource>(string name, MemberAccessibility memberAccessibility, Type? valueType, out object? value);

      public static bool TryGetStaticFieldValue<TSource, TValue>(string name, MemberAccessibility memberAccessibility, out TValue? value);
      ```

      </details>
      <details><summary>Set value methods</summary>
  
      ```csharp
      public static bool TrySetStaticFieldValue(Type sourceType, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, object? value);

      public static bool TrySetStaticFieldValue<TValue>(Type sourceType, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, TValue? value);

      public static bool TrySetStaticFieldValue<TSource>(string name, MemberAccessibility memberAccessibility, object? value);

      public static bool TrySetStaticFieldValue<TSource, TValue>(string name, MemberAccessibility memberAccessibility, TValue? value);
      ```

      </details>
      <details><summary>Replace value methods</summary>
  
      ```csharp
      public static bool TryReplaceStaticFieldValue(Type sourceType, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, object? newValue, out object? oldValue);

      public static bool TryReplaceStaticFieldValue<TValue>(Type sourceType, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, TValue? newValue, out TValue? oldValue);

      public static bool TryReplaceStaticFieldValue<TSource>(string name, MemberAccessibility memberAccessibility, object? newValue, out object? oldValue);

      public static bool TryReplaceStaticFieldValue<TSource, TValue>(string name, MemberAccessibility memberAccessibility, TValue? newValue, out TValue? oldValue);
      ```

      </details>
      <details><summary>Exchange value methods</summary>
  
      ```csharp
      public static bool TryExchangeStaticFieldValue(Type sourceType, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, ref object? value);

      public static bool TryExchangeStaticFieldValue<TValue>(Type sourceType, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, ref TValue? value);

      public static bool TryExchangeStaticFieldValue<TSource>(string name, MemberAccessibility memberAccessibility, ref object? value);

      public static bool TryExchangeStaticFieldValue<TSource, TValue>(string name, MemberAccessibility memberAccessibility, ref TValue? value);
      ```

      </details>

    * Direct methods

      <details><summary>Get info methods</summary>
  
      ```csharp
      public static FieldInfo GetStaticField(Type sourceType, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, Type? valueType);

      public static FieldInfo GetStaticField<TValue>(Type sourceType, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments);

      public static FieldInfo GetStaticField<TSource>(string name, MemberAccessibility memberAccessibility, Type? valueType);

      public static FieldInfo GetStaticField<TSource, TValue>(string name, MemberAccessibility memberAccessibility);
      ```

      </details>
      <details><summary>Get value methods</summary>
  
      ```csharp
      public static object? GetStaticFieldValue(Type sourceType, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, Type? valueType);

      public static TValue? GetStaticFieldValue<TValue>(Type sourceType, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments);

      public static object? GetStaticFieldValue<TSource>(string name, MemberAccessibility memberAccessibility, Type? valueType);

      public static TValue? GetStaticFieldValue<TSource, TValue>(string name, MemberAccessibility memberAccessibility);
      ```

      </details>
      <details><summary>Set value methods</summary>
  
      ```csharp
      public static void SetStaticFieldValue(Type sourceType, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, object? value);

      public static void SetStaticFieldValue<TValue>(Type sourceType, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, TValue? value);

      public static void SetStaticFieldValue<TSource>(string name, MemberAccessibility memberAccessibility, object? value);

      public static void SetStaticFieldValue<TSource, TValue>(string name, MemberAccessibility memberAccessibility, TValue? value);
      ```

      </details>
      <details><summary>Replace value methods</summary>
  
      ```csharp
      public static object? ReplaceStaticFieldValue(Type sourceType, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, object? value);

      public static TValue? ReplaceStaticFieldValue<TValue>(Type sourceType, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, TValue? value);

      public static object? ReplaceStaticFieldValue<TSource>(string name, MemberAccessibility memberAccessibility, object? value);

      public static TValue? ReplaceStaticFieldValue<TSource, TValue>(string name, MemberAccessibility memberAccessibility, TValue? value);
      ```

      </details>
      <details><summary>Exchange value methods</summary>
  
      ```csharp
      public static void ExchangeStaticFieldValue(Type sourceType, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, ref object? value);

      public static void ExchangeStaticFieldValue<TValue>(Type sourceType, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, ref TValue? value);

      public static void ExchangeStaticFieldValue<TSource>(string name, MemberAccessibility memberAccessibility, ref object? value);

      public static void ExchangeStaticFieldValue<TSource, TValue>(string name, MemberAccessibility memberAccessibility, ref TValue? value);
      ```

      </details>

- **Methods to work with properties**
  + Methods for instance properties without indices
    * Try methods

      <details><summary>Get info methods</summary>

      ```csharp
      public static bool TryGetInstanceProperty(object source, string name, MemberAccessibility memberAccessibility, Type? valueType, out PropertyInfo? propertyInfo);

      public static bool TryGetInstanceProperty<TValue>(object source, string name, MemberAccessibility memberAccessibility, out PropertyInfo? propertyInfo);

      public static bool TryGetInstanceProperty<TSource>(TSource source, string name, MemberAccessibility memberAccessibility, Type? valueType, out PropertyInfo? propertyInfo);

      public static bool TryGetInstanceProperty<TSource, TValue>(TSource source, string name, MemberAccessibility memberAccessibility, out PropertyInfo? propertyInfo);
      ```

      </details>

      <details><summary>Get value methods</summary>

      ```csharp
      public static bool TryGetInstancePropertyValue(object source, string name, MemberAccessibility memberAccessibility, Type? valueType, out object? value);

      public static bool TryGetInstancePropertyValue<TValue>(object source, string name, MemberAccessibility memberAccessibility, out TValue? value);

      public static bool TryGetInstancePropertyValue<TSource>(TSource source, string name, MemberAccessibility memberAccessibility, Type? valueType, out object? value);

      public static bool TryGetInstancePropertyValue<TSource, TValue>(TSource source, string name, MemberAccessibility memberAccessibility, out TValue? value);
      ```

      </details>

      <details><summary>Set value methods</summary>

      ```csharp
      public static bool TrySetInstancePropertyValue(object source, string name, MemberAccessibility memberAccessibility, object? value);

      public static bool TrySetInstancePropertyValue<TValue>(object source, string name, MemberAccessibility memberAccessibility, TValue? value);

      public static bool TrySetInstancePropertyValue<TSource>(TSource source, string name, MemberAccessibility memberAccessibility, object? value);

      public static bool TrySetInstancePropertyValue<TSource, TValue>(TSource source, string name, MemberAccessibility memberAccessibility, TValue? value);
      ```

      </details>

      <details><summary>Replace value methods</summary>

      ```csharp
      public static bool TryReplaceInstancePropertyValue(object source, string name, MemberAccessibility memberAccessibility, object? newValue, out object? oldValue);

      public static bool TryReplaceInstancePropertyValue<TValue>(object source, string name, MemberAccessibility memberAccessibility, TValue? newValue, out TValue? oldValue);

      public static bool TryReplaceInstancePropertyValue<TSource>(TSource source, string name, MemberAccessibility memberAccessibility, object? newValue, out object? oldValue);

      public static bool TryReplaceInstancePropertyValue<TSource, TValue>(TSource source, string name, MemberAccessibility memberAccessibility, TValue? newValue, out TValue? oldValue);
      ```

      </details>

      <details><summary>Exchange value methods</summary>

      ```csharp
      public static bool TryExchangeInstancePropertyValue(object source, string name, MemberAccessibility memberAccessibility, ref object? value);

      public static bool TryExchangeInstancePropertyValue<TValue>(object source, string name, MemberAccessibility memberAccessibility, ref TValue? value);

      public static bool TryExchangeInstancePropertyValue<TSource>(TSource source, string name, MemberAccessibility memberAccessibility, ref object? value);

      public static bool TryExchangeInstancePropertyValue<TSource, TValue>(TSource source, string name, MemberAccessibility memberAccessibility, ref TValue? value);
      ```

      </details>

    * Direct methods

      <details><summary>Get info methods</summary>

      ```csharp
      public static PropertyInfo GetInstanceProperty(object source, string name, MemberAccessibility memberAccessibility, Type? valueType);

      public static PropertyInfo GetInstanceProperty<TValue>(object source, string name, MemberAccessibility memberAccessibility);

      public static PropertyInfo GetInstanceProperty<TSource>(TSource source, string name, MemberAccessibility memberAccessibility, Type? valueType);

      public static PropertyInfo GetInstanceProperty<TSource, TValue>(TSource source, string name, MemberAccessibility memberAccessibility);
      ```

      </details>

      <details><summary>Get value methods</summary>

      ```csharp
      public static object? GetInstancePropertyValue(object source, string name, MemberAccessibility memberAccessibility, Type? valueType);

      public static TValue? GetInstancePropertyValue<TValue>(object source, string name, MemberAccessibility memberAccessibility);

      public static object? GetInstancePropertyValue<TSource>(TSource source, string name, MemberAccessibility memberAccessibility, Type? valueType);

      public static TValue? GetInstancePropertyValue<TSource, TValue>(TSource source, string name, MemberAccessibility memberAccessibility);
      ```

      </details>

      <details><summary>Set value methods</summary>

      ```csharp
      public static void SetInstancePropertyValue(object source, string name, MemberAccessibility memberAccessibility, object? value);

      public static void SetInstancePropertyValue<TValue>(object source, string name, MemberAccessibility memberAccessibility, TValue? value);

      public static void SetInstancePropertyValue<TSource>(TSource source, string name, MemberAccessibility memberAccessibility, object? value);

      public static void SetInstancePropertyValue<TSource, TValue>(TSource source, string name, MemberAccessibility memberAccessibility, TValue? value);
      ```

      </details>

      <details><summary>Replace value methods</summary>

      ```csharp
      public static object? ReplaceInstancePropertyValue(object source, string name, MemberAccessibility memberAccessibility, object? value);

      public static TValue? ReplaceInstancePropertyValue<TValue>(object source, string name, MemberAccessibility memberAccessibility, TValue? value);

      public static object? ReplaceInstancePropertyValue<TSource>(TSource source, string name, MemberAccessibility memberAccessibility, object? value);

      public static TValue? ReplaceInstancePropertyValue<TSource, TValue>(TSource source, string name, MemberAccessibility memberAccessibility, TValue? value);
      ```

      </details>

      <details><summary>Exchange value methods</summary>

      ```csharp
      public static void ExchangeInstancePropertyValue(object source, string name, MemberAccessibility memberAccessibility, ref object? value);

      public static void ExchangeInstancePropertyValue<TValue>(object source, string name, MemberAccessibility memberAccessibility, ref TValue? value);

      public static void ExchangeInstancePropertyValue<TSource>(TSource source, string name, MemberAccessibility memberAccessibility, ref object? value);

      public static void ExchangeInstancePropertyValue<TSource, TValue>(TSource source, string name, MemberAccessibility memberAccessibility, ref TValue? value);
      ```

      </details>

  + Methods for instance properties with indices
    * Try methods

      <details><summary>Get info methods</summary>

      ```csharp
      public static bool TryGetInstanceProperty(object source, string name, MemberAccessibility memberAccessibility, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes, Type? valueType, out PropertyInfo? propertyInfo);

      public static bool TryGetInstanceProperty<TValue>(object source, string name, MemberAccessibility memberAccessibility, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes, out PropertyInfo? propertyInfo);

      public static bool TryGetInstanceProperty<TSource>(TSource source, string name, MemberAccessibility memberAccessibility, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes, Type? valueType, out PropertyInfo? propertyInfo);

      public static bool TryGetInstanceProperty<TSource, TValue>(TSource source, string name, MemberAccessibility memberAccessibility, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes, out PropertyInfo? propertyInfo);
      ```

      </details>

      <details><summary>Get value methods</summary>

      ```csharp
      public static bool TryGetInstancePropertyValue(object source, string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, Type? valueType, out object? value);

      public static bool TryGetInstancePropertyValue<TValue>(object source, string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, out TValue? value);

      public static bool TryGetInstancePropertyValue<TSource>(TSource source, string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, Type? valueType, out object? value);

      public static bool TryGetInstancePropertyValue<TSource, TValue>(TSource source, string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, out TValue? value);
      ```

      </details>

      <details><summary>Set value methods</summary>

      ```csharp
      public static bool TrySetInstancePropertyValue(object source, string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, object? value);

      public static bool TrySetInstancePropertyValue<TValue>(object source, string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, TValue? value);

      public static bool TrySetInstancePropertyValue<TSource>(TSource source, string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, object? value);

      public static bool TrySetInstancePropertyValue<TSource, TValue>(TSource source, string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, TValue? value);
      ```

      </details>

      <details><summary>Replace value methods</summary>

      ```csharp
      public static bool TryReplaceInstancePropertyValue(object source, string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, object? newValue, out object? oldValue);

      public static bool TryReplaceInstancePropertyValue<TValue>(object source, string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, TValue? newValue, out TValue? oldValue);

      public static bool TryReplaceInstancePropertyValue<TSource>(TSource source, string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, object? newValue, out object? oldValue);

      public static bool TryReplaceInstancePropertyValue<TSource, TValue>(TSource source, string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, TValue? newValue, out TValue? oldValue);
      ```

      </details>

      <details><summary>Exchange value methods</summary>

      ```csharp
      public static bool TryExchangeInstancePropertyValue(object source, string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, ref object? value);

      public static bool TryExchangeInstancePropertyValue<TValue>(object source, string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, ref TValue? value);

      public static bool TryExchangeInstancePropertyValue<TSource>(TSource source, string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, ref object? value);

      public static bool TryExchangeInstancePropertyValue<TSource, TValue>(TSource source, string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, ref TValue? value);
      ```

      </details>

    * Direct methods

      <details><summary>Get info methods</summary>

      ```csharp
      public static PropertyInfo GetInstanceProperty(object source, string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, Type? valueType);

      public static PropertyInfo GetInstanceProperty<TValue>(object source, string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues);

      public static PropertyInfo GetInstanceProperty<TSource>(TSource source, string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, Type? valueType);

      public static PropertyInfo GetInstanceProperty<TSource, TValue>(TSource source, string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues);
      ```

      </details>

      <details><summary>Get value methods</summary>

      ```csharp
      public static object? GetInstancePropertyValue(object source, string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, Type? valueType);

      public static TValue? GetInstancePropertyValue<TValue>(object source, string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues);

      public static object? GetInstancePropertyValue<TSource>(TSource source, string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, Type? valueType);

      public static TValue? GetInstancePropertyValue<TSource, TValue>(TSource source, string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues);
      ```

      </details>

      <details><summary>Set value methods</summary>

      ```csharp
      public static void SetInstancePropertyValue(object source, string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, object? value);

      public static void SetInstancePropertyValue<TValue>(object source, string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, TValue? value);

      public static void SetInstancePropertyValue<TSource>(TSource source, string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, object? value);

      public static void SetInstancePropertyValue<TSource, TValue>(TSource source, string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, TValue? value);
      ```

      </details>

      <details><summary>Replace value methods</summary>

      ```csharp
      public static object? ReplaceInstancePropertyValue(object source, string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, object? value);

      public static TValue? ReplaceInstancePropertyValue<TValue>(object source, string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, TValue? value);

      public static object? ReplaceInstancePropertyValue<TSource>(TSource source, string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, object? value);

      public static TValue? ReplaceInstancePropertyValue<TSource, TValue>(TSource source, string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, TValue? value);
      ```

      </details>

      <details><summary>Exchange value methods</summary>

      ```csharp
      public static void ExchangeInstancePropertyValue(object source, string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, ref object? value);

      public static void ExchangeInstancePropertyValue<TValue>(object source, string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, ref TValue? value);

      public static void ExchangeInstancePropertyValue<TSource>(TSource source, string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, ref object? value);

      public static void ExchangeInstancePropertyValue<TSource, TValue>(TSource source, string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, ref TValue? value);
      ```

      </details>

  + Methods for static properties without indices
    * Try methods

      <details><summary>Get info methods</summary>

      ```csharp
      public static bool TryGetStaticProperty(Type sourceType, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, Type? valueType, out PropertyInfo? propertyInfo);

      public static bool TryGetStaticProperty<TValue>(Type sourceType, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, out PropertyInfo? propertyInfo);

      public static bool TryGetStaticProperty<TSource>(string name, MemberAccessibility memberAccessibility, Type? valueType, out PropertyInfo? propertyInfo);

      public static bool TryGetStaticProperty<TSource, TValue>(string name, MemberAccessibility memberAccessibility, out PropertyInfo? propertyInfo);
      ```

      </details>

      <details><summary>Get value methods</summary>

      ```csharp
      public static bool TryGetStaticPropertyValue(Type sourceType, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, Type? valueType, out object? value);

      public static bool TryGetStaticPropertyValue<TValue>(Type sourceType, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, out TValue? value);

      public static bool TryGetStaticPropertyValue<TSource>(string name, MemberAccessibility memberAccessibility, Type? valueType, out object? value);

      public static bool TryGetStaticPropertyValue<TSource, TValue>(string name, MemberAccessibility memberAccessibility, out TValue? value);
      ```

      </details>

      <details><summary>Set value methods</summary>

      ```csharp
      public static bool TrySetStaticPropertyValue(Type sourceType, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, object? value);

      public static bool TrySetStaticPropertyValue<TValue>(Type sourceType, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, TValue? value);

      public static bool TrySetStaticPropertyValue<TSource>(string name, MemberAccessibility memberAccessibility, object? value);

      public static bool TrySetStaticPropertyValue<TSource, TValue>(string name, MemberAccessibility memberAccessibility, TValue? value);
      ```

      </details>

      <details><summary>Replace value methods</summary>

      ```csharp
      public static bool TryReplaceStaticPropertyValue(Type sourceType, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, object? newValue, out object? oldValue);

      public static bool TryReplaceStaticPropertyValue<TValue>(Type sourceType, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, TValue? newValue, out TValue? oldValue);

      public static bool TryReplaceStaticPropertyValue<TSource>(string name, MemberAccessibility memberAccessibility, object? newValue, out object? oldValue);

      public static bool TryReplaceStaticPropertyValue<TSource, TValue>(string name, MemberAccessibility memberAccessibility, TValue? newValue, out TValue? oldValue);
      ```

      </details>

      <details><summary>Exchange value methods</summary>

      ```csharp
      public static bool TryExchangeStaticPropertyValue(Type sourceType, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, ref object? value);

      public static bool TryExchangeStaticPropertyValue<TValue>(Type sourceType, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, ref TValue? value);

      public static bool TryExchangeStaticPropertyValue<TSource>(string name, MemberAccessibility memberAccessibility, ref object? value);

      public static bool TryExchangeStaticPropertyValue<TSource, TValue>(string name, MemberAccessibility memberAccessibility, ref TValue? value);
      ```

      </details>

    * Direct methods

      <details><summary>Get info  methods</summary>

      ```csharp
      public static PropertyInfo GetStaticProperty(Type sourceType, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, Type? valueType);

      public static PropertyInfo GetStaticProperty<TValue>(Type sourceType, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments);

      public static PropertyInfo GetStaticProperty<TSource>(string name, MemberAccessibility memberAccessibility, Type? valueType);

      public static PropertyInfo GetStaticProperty<TSource, TValue>(string name, MemberAccessibility memberAccessibility);
      ```

      </details>

      <details><summary>Get value methods</summary>

      ```csharp
      public static object? GetStaticPropertyValue(Type sourceType, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, Type? valueType);

      public static TValue? GetStaticPropertyValue<TValue>(Type sourceType, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments);

      public static object? GetStaticPropertyValue<TSource>(string name, MemberAccessibility memberAccessibility, Type? valueType);

      public static TValue? GetStaticPropertyValue<TSource, TValue>(string name, MemberAccessibility memberAccessibility);
      ```

      </details>

      <details><summary>Set value methods</summary>

      ```csharp
      public static void SetStaticPropertyValue(Type sourceType, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, object? value);

      public static void SetStaticPropertyValue<TValue>(Type sourceType, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, TValue? value);

      public static void SetStaticPropertyValue<TSource>(string name, MemberAccessibility memberAccessibility, object? value);

      public static void SetStaticPropertyValue<TSource, TValue>(string name, MemberAccessibility memberAccessibility, TValue? value);
      ```

      </details>

      <details><summary>Replace value methods</summary>

      ```csharp
      public static object? ReplaceStaticPropertyValue(Type sourceType, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, object? value);

      public static TValue? ReplaceStaticPropertyValue<TValue>(Type sourceType, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, TValue? value);

      public static object? ReplaceStaticPropertyValue<TSource>(string name, MemberAccessibility memberAccessibility, object? value);

      public static TValue? ReplaceStaticPropertyValue<TSource, TValue>(string name, MemberAccessibility memberAccessibility, TValue? value);
      ```

      </details>

      <details><summary>Exchange value methods</summary>

      ```csharp
      public static void ExchangeStaticPropertyValue(Type sourceType, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, ref object? value);

      public static void ExchangeStaticPropertyValue<TValue>(Type sourceType, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, ref TValue? value);

      public static void ExchangeStaticPropertyValue<TSource>(string name, MemberAccessibility memberAccessibility, ref object? value);

      public static void ExchangeStaticPropertyValue<TSource, TValue>(string name, MemberAccessibility memberAccessibility, ref TValue? value);
      ```

      </details>

  + Methods for static properties with indices
    * Try methods

      <details><summary>Get info methods</summary>

      ```csharp
      public static bool TryGetStaticProperty(Type sourceType, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes, Type? valueType, out PropertyInfo? propertyInfo);

      public static bool TryGetStaticProperty<TValue>(Type sourceType, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes, out PropertyInfo? propertyInfo);

      public static bool TryGetStaticProperty<TSource>(string name, MemberAccessibility memberAccessibility, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes, Type? valueType, out PropertyInfo? propertyInfo);

      public static bool TryGetStaticProperty<TSource, TValue>(string name, MemberAccessibility memberAccessibility, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes, out PropertyInfo? propertyInfo);
      ```

      </details>

      <details><summary>Get value methods</summary>

      ```csharp
      public static bool TryGetStaticPropertyValue(Type sourceType, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, Type? valueType, out object? value);

      public static bool TryGetStaticPropertyValue<TValue>(Type sourceType, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, out TValue? value);

      public static bool TryGetStaticPropertyValue<TSource>(string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, Type? valueType, out object? value);

      public static bool TryGetStaticPropertyValue<TSource, TValue>(string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, out TValue? value);
      ```

      </details>

      <details><summary>Set value methods</summary>

      ```csharp
      public static bool TrySetProperty(Type sourceType, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, object? value);

      public static bool TrySetProperty<TValue>(Type sourceType, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, TValue? value);

      public static bool TrySetProperty<TSource>(string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, object? value);

      public static bool TrySetProperty<TSource, TValue>(string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, TValue? value);
      ```

      </details>

      <details><summary>Replace value methods</summary>

      ```csharp
      public static bool TryReplaceStaticPropertyValue(Type sourceType, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, object? newValue, out object? oldValue);

      public static bool TryReplaceStaticPropertyValue<TValue>(Type sourceType, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, TValue? newValue, out TValue? oldValue);

      public static bool TryReplaceStaticPropertyValue<TSource>(string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, object? newValue, out object? oldValue);

      public static bool TryReplaceStaticPropertyValue<TSource, TValue>(string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, TValue? newValue, out TValue? oldValue);
      ```

      </details>

      <details><summary>Exchange value methods</summary>

      ```csharp
      public static bool TryExchangeStaticPropertyValue(Type sourceType, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, ref object? value);

      public static bool TryExchangeStaticPropertyValue<TValue>(Type sourceType, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, ref TValue? value);

      public static bool TryExchangeStaticPropertyValue<TSource>(string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, ref object? value);

      public static bool TryExchangeStaticPropertyValue<TSource, TValue>(string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, ref TValue? value);
      ```

      </details>

    * Direct methods

      <details><summary>Get info methods</summary>

      ```csharp
      public static PropertyInfo GetStaticProperty(Type sourceType, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, Type? valueType);

      public static PropertyInfo GetStaticProperty<TValue>(Type sourceType, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues);

      public static PropertyInfo GetStaticProperty<TSource>(string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, Type? valueType);

      public static PropertyInfo GetStaticProperty<TSource, TValue>(string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues);
      ```

      </details>

      <details><summary>Get value methods</summary>

      ```csharp
      public static object? GetStaticPropertyValue(Type sourceType, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, Type? valueType);

      public static TValue? GetStaticPropertyValue<TValue>(Type sourceType, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues);

      public static object? GetStaticPropertyValue<TSource>(string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, Type? valueType);

      public static TValue? GetStaticPropertyValue<TSource, TValue>(string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues);
      ```

      </details>

      <details><summary>Set value methods</summary>

      ```csharp
      public static void SetStaticPropertyValue(Type sourceType, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, object? value);

      public static void SetStaticPropertyValue<TValue>(Type sourceType, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, TValue? value);

      public static void SetStaticPropertyValue<TSource>(string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, object? value);

      public static void SetStaticPropertyValue<TSource, TValue>(string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, TValue? value);
      ```

      </details>

      <details><summary>Replace value methods</summary>

      ```csharp
      public static object? ReplaceStaticPropertyValue(Type sourceType, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, object? value);

      public static TValue? ReplaceStaticPropertyValue<TValue>(Type sourceType, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, TValue? value);

      public static object? ReplaceStaticPropertyValue<TSource>(string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, object? value);

      public static TValue? ReplaceStaticPropertyValue<TSource, TValue>(string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, TValue? value);
      ```

      </details>

      <details><summary>Exchange value methods</summary>

      ```csharp
      public static void ExchangeStaticPropertyValue(Type sourceType, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, ref object? value);

      public static void ExchangeStaticPropertyValue<TValue>(Type sourceType, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, ref TValue? value);

      public static void ExchangeStaticPropertyValue<TSource>(string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, ref object? value);

      public static void ExchangeStaticPropertyValue<TSource, TValue>(string name, MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, ref TValue? value);
      ```

      </details>

- **Methods to work with methods**
  + Methods for instance methods
    * Try methods

      <details><summary>Get info methods</summary>

      ```csharp
      public static bool TryGetInstanceMethod(object source, string name, MemberAccessibility memberAccessibility, IList<Type?>? methodArguments, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes, out MethodInfo? methodInfo);

      public static bool TryGetInstanceMethod(object source, string name, MemberAccessibility memberAccessibility, IList<Type?>? methodArguments, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes, Type? returnType, out MethodInfo? methodInfo);

      public static bool TryGetInstanceMethod<TSource>(TSource source, string name, MemberAccessibility memberAccessibility, IList<Type?>? methodArguments, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes, out MethodInfo? methodInfo);

      public static bool TryGetInstanceMethod<TSource>(TSource source, string name, MemberAccessibility memberAccessibility, IList<Type?>? methodArguments, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes, Type? returnType, out MethodInfo? methodInfo);
      ```

      </details>
      <details><summary>Call methods</summary>

      ```csharp
      public static bool TryCallInstanceMethod(object source, string name, MemberAccessibility memberAccessibility, IList<Type?>? methodArguments, IList<object?>? positionalParameterValues, IDictionary<string, object?>? namedParameterValues);

      public static bool TryCallInstanceMethod(object source, string name, MemberAccessibility memberAccessibility, IList<Type?>? methodArguments, IList<object?>? positionalParameterValues, IDictionary<string, object?>? namedParameterValues, Type? returnType, out object? returnValue);

      public static bool TryCallInstanceMethod<TSource>(TSource source, string name, MemberAccessibility memberAccessibility, IList<Type?>? methodArguments, IList<object?>? positionalParameterValues, IDictionary<string, object?>? namedParameterValues);

      public static bool TryCallInstanceMethod<TSource>(TSource source, string name, MemberAccessibility memberAccessibility, IList<Type?>? methodArguments, IList<object?>? positionalParameterValues, IDictionary<string, object?>? namedParameterValues, Type? returnType, out object? returnValue);
      ```

      </details>
      <details><summary>Call asynchronous methods</summary>

      ```csharp
      public static async Task<bool> TryCallInstanceMethodAsync(object source, string name, MemberAccessibility memberAccessibility, IList<Type?>? methodArguments, IList<object?>? positionalParameterValues, IDictionary<string, object?>? namedParameterValues);

      public static Task<TryOut<object>> TryCallInstanceMethodAsync(object source, string name, MemberAccessibility memberAccessibility, IList<Type?>? methodArguments, IList<object?>? positionalParameterValues, IDictionary<string, object?>? namedParameterValues, Type? returnType);

      public static async Task<bool> TryCallInstanceMethodAsync<TSource>(TSource source, string name, MemberAccessibility memberAccessibility, IList<Type?>? methodArguments, IList<object?>? positionalParameterValues, IDictionary<string, object?>? namedParameterValues);

      public static Task<TryOut<object>> TryCallInstanceMethodAsync<TSource>(TSource source, string name, MemberAccessibility memberAccessibility, IList<Type?>? methodArguments, IList<object?>? positionalParameterValues, IDictionary<string, object?>? namedParameterValues, Type? returnType);
      ```

      </details>

    * Direct methods

      <details><summary>Get info methods</summary>

      ```csharp
      public static MethodInfo GetInstanceMethod(object source, string name, MemberAccessibility memberAccessibility, IList<Type?>? methodArguments, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes);

      public static MethodInfo GetInstanceMethod(object source, string name, MemberAccessibility memberAccessibility, IList<Type?>? methodArguments, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes, Type? returnType);

      public static MethodInfo GetInstanceMethod<TSource>(TSource source, string name, MemberAccessibility memberAccessibility, IList<Type?>? methodArguments, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes);

      public static MethodInfo GetInstanceMethod<TSource>(TSource source, string name, MemberAccessibility memberAccessibility, IList<Type?>? methodArguments, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes, Type? returnType);
      ```

      </details>
      <details><summary>Call methods</summary>

      ```csharp
      public static void CallInstanceMethod(object source, string name, MemberAccessibility memberAccessibility, IList<Type?>? methodArguments, IList<object?>? positionalParameterValues, IDictionary<string, object?>? namedParameterValues);

      public static object? CallInstanceMethod(object source, string name, MemberAccessibility memberAccessibility, IList<Type?>? methodArguments, IList<object?>? positionalParameterValues, IDictionary<string, object?>? namedParameterValues, Type? returnType);

      public static void CallInstanceMethod<TSource>(TSource source, string name, MemberAccessibility memberAccessibility, IList<Type?>? methodArguments, IList<object?>? positionalParameterValues, IDictionary<string, object?>? namedParameterValues);

      public static object? CallInstanceMethod<TSource>(TSource source, string name, MemberAccessibility memberAccessibility, IList<Type?>? methodArguments, IList<object?>? positionalParameterValues, IDictionary<string, object?>? namedParameterValues, Type? returnType);
      ```

      </details>
      <details><summary>Call asynchronous methods</summary>

      ```csharp
      public static Task CallInstanceMethodAsync(object source, string name, MemberAccessibility memberAccessibility, IList<Type?>? methodArguments, IList<object?>? positionalParameterValues, IDictionary<string, object?>? namedParameterValues);

      public static Task<object?> CallInstanceMethodAsync(object source, string name, MemberAccessibility memberAccessibility, IList<Type?>? methodArguments, IList<object?>? positionalParameterValues, IDictionary<string, object?>? namedParameterValues, Type? returnType);

      public static Task CallInstanceMethodAsync<TSource>(TSource source, string name, MemberAccessibility memberAccessibility, IList<Type?>? methodArguments, IList<object?>? positionalParameterValues, IDictionary<string, object?>? namedParameterValues);

      public static Task<object?> CallInstanceMethodAsync<TSource>(TSource source, string name, MemberAccessibility memberAccessibility, IList<Type?>? methodArguments, IList<object?>? positionalParameterValues, IDictionary<string, object?>? namedParameterValues, Type? returnType);
      ```

      </details>

  + Methods for static methods
    * Try methods

      <details><summary>Get info methods</summary>

      ```csharp
      public static bool TryGetStaticMethod(Type sourceType, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, IList<Type?>? methodArguments, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes, out MethodInfo? methodInfo);

      public static bool TryGetStaticMethod(Type sourceType, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, IList<Type?>? methodArguments, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes, Type? returnType, out MethodInfo? methodInfo);

      public static bool TryGetStaticMethod<TSource>(string name, MemberAccessibility memberAccessibility, IList<Type?>? methodArguments, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes, out MethodInfo? methodInfo);

      public static bool TryGetStaticMethod<TSource>(string name, MemberAccessibility memberAccessibility, IList<Type?>? methodArguments, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes, Type? returnType, out MethodInfo? methodInfo);
      ```

      </details>
      <details><summary>Call methods</summary>

      ```csharp
      public static bool TryCallStaticMethod(Type sourceType, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, IList<Type?>? methodArguments, IList<object?>? positionalParameterValues, IDictionary<string, object?>? namedParameterValues);

      public static bool TryCallStaticMethod(Type sourceType, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, IList<Type?>? methodArguments, IList<object?>? positionalParameterValues, IDictionary<string, object?>? namedParameterValues, Type? returnType, out object? returnValue);

      public static bool TryCallStaticMethod<TSource>(string name, MemberAccessibility memberAccessibility, IList<Type?>? methodArguments, IList<object?>? positionalParameterValues, IDictionary<string, object?>? namedParameterValues);

      public static bool TryCallStaticMethod<TSource>(string name, MemberAccessibility memberAccessibility, IList<Type?>? methodArguments, IList<object?>? positionalParameterValues, IDictionary<string, object?>? namedParameterValues, Type? returnType, out object? returnValue);
      ```

      </details>
      <details><summary>Call asynchronous methods</summary>

      ```csharp
      public static async Task<bool> TryCallStaticMethodAsync(Type sourceType, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, IList<Type?>? methodArguments, IList<object?>? positionalParameterValues, IDictionary<string, object?>? namedParameterValues);

      public static Task<TryOut<object>> TryCallStaticMethodAsync(Type sourceType, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, IList<Type?>? methodArguments, IList<object?>? positionalParameterValues, IDictionary<string, object?>? namedParameterValues, Type? returnType);

      public static async Task<bool> TryCallStaticMethodAsync<TSource>(string name, MemberAccessibility memberAccessibility, IList<Type?>? methodArguments, IList<object?>? positionalParameterValues, IDictionary<string, object?>? namedParameterValues);

      public static Task<TryOut<object>> TryCallStaticMethodAsync<TSource>(string name, MemberAccessibility memberAccessibility, IList<Type?>? methodArguments, IList<object?>? positionalParameterValues, IDictionary<string, object?>? namedParameterValues, Type? returnType);
      ```

      </details>

    * Direct methods

      <details><summary>Get info methods</summary>

      ```csharp
      public static MethodInfo GetStaticMethod(Type sourceType, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, IList<Type?>? methodArguments, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes);

      public static MethodInfo GetStaticMethod(Type sourceType, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, IList<Type?>? methodArguments, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes, Type? returnType);

      public static MethodInfo GetStaticMethod<TSource>(string name, MemberAccessibility memberAccessibility, IList<Type?>? methodArguments, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes);

      public static MethodInfo GetStaticMethod<TSource>(string name, MemberAccessibility memberAccessibility, IList<Type?>? methodArguments, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes, Type? returnType);
      ```

      </details>
      <details><summary>Call methods</summary>

      ```csharp
      public static void CallStaticMethod(Type sourceType, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, IList<Type?>? methodArguments, IList<object?>? positionalParameterValues, IDictionary<string, object?>? namedParameterValues);

      public static object? CallStaticMethod(Type sourceType, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, IList<Type?>? methodArguments, IList<object?>? positionalParameterValues, IDictionary<string, object?>? namedParameterValues, Type? returnType);

      public static void CallStaticMethod<TSource>(string name, MemberAccessibility memberAccessibility, IList<Type?>? methodArguments, IList<object?>? positionalParameterValues, IDictionary<string, object?>? namedParameterValues);

      public static object? CallStaticMethod<TSource>(string name, MemberAccessibility memberAccessibility, IList<Type?>? methodArguments, IList<object?>? positionalParameterValues, IDictionary<string, object?>? namedParameterValues, Type? returnType);
      ```

      </details>
      <details><summary>Call asynchronous methods</summary>

      ```csharp
      public static Task CallStaticMethodAsync(Type sourceType, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, IList<Type?>? methodArguments, IList<object?>? positionalParameterValues, IDictionary<string, object?>? namedParameterValues);

      public static Task<object?> CallStaticMethodAsync(Type sourceType, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, IList<Type?>? methodArguments, IList<object?>? positionalParameterValues, IDictionary<string, object?>? namedParameterValues, Type? returnType);

      public static Task CallStaticMethodAsync<TSource>(string name, MemberAccessibility memberAccessibility, IList<Type?>? methodArguments, IList<object?>? positionalParameterValues, IDictionary<string, object?>? namedParameterValues);

      public static Task<object?> CallStaticMethodAsync<TSource>(string name, MemberAccessibility memberAccessibility, IList<Type?>? methodArguments, IList<object?>? positionalParameterValues, IDictionary<string, object?>? namedParameterValues, Type? returnType);
      ```

      </details>

- **Methods to work with constructors**
  + Try methods

    <details><summary>Get info methods</summary>

    ```csharp
    public static bool TryGetInstanceConstructor(Type sourceType, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, out ConstructorInfo? constructorInfo);

    public static bool TryGetInstanceConstructor<TSource>(MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, out ConstructorInfo? constructorInfo);
    ```

    </details>
    <details><summary>Construct methods</summary>

    ```csharp
    public static bool TryConstructInstance(Type sourceType, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, out object? constructedValue);

    public static bool TryConstructInstance<TSource>(MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues, out object? constructedValue);
    ```

    </details>

  + Direct methods

    <details><summary>Get info methods</summary>

    ```csharp
    public static ConstructorInfo GetInstanceConstructor(Type sourceType, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues);

    public static ConstructorInfo GetInstanceConstructor<TSource>(MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues);
    ```

    </details>
    <details><summary>Construct methods</summary>

    ```csharp
    public static object ConstructInstance(Type sourceType, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues);

    public static object ConstructInstance<TSource>(MemberAccessibility memberAccessibility, IReadOnlyList<object?>? positionalParameterValues, IReadOnlyDictionary<string, object?>? namedParameterValues);
    ```

    </details>

- **Methods to work with events**
  + Methods for instance events
    * Try methods

      <details><summary>Get info methods</summary>

      ```csharp
      public static bool TryGetInstanceEvent(object source, string name, MemberAccessibility memberAccessibility, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes, out EventInfo? eventInfo);

      public static bool TryGetInstanceEvent(object source, string name, MemberAccessibility memberAccessibility, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes, Type? returnType, out EventInfo? eventInfo);

      public static bool TryGetInstanceEvent<TSource>(TSource source, string name, MemberAccessibility memberAccessibility, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes, out EventInfo? eventInfo);

      public static bool TryGetInstanceEvent<TSource>(TSource source, string name, MemberAccessibility memberAccessibility, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes, Type? returnType, out EventInfo? eventInfo);
      ```

      </details>
      <details><summary>Add handler methods</summary>

      ```csharp
      public static bool TryAddInstanceEventInstanceHandler( object eventSource, string eventName, MemberAccessibility eventAccessibility, object methodSource, string methodName, MemberAccessibility methodAccessibility, IList<Type?>? methodMethodArguments, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes);

      public static bool TryAddInstanceEventInstanceHandler(object eventSource, string eventName, MemberAccessibility eventAccessibility, object methodSource, string methodName, MemberAccessibility methodAccessibility, IList<Type?>? methodMethodArguments, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes, Type? returnType);

      public static bool TryAddInstanceEventStaticHandler(object eventSource, string eventName, MemberAccessibility eventAccessibility, Type methodType, string methodName, MemberAccessibility methodAccessibility, IList<Type?>? methodTypeArguments, IList<Type?>? methodMethodArguments, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes);

      public static bool TryAddInstanceEventStaticHandler(object eventSource, string eventName, MemberAccessibility eventAccessibility, Type methodType, string methodName, MemberAccessibility methodAccessibility, IList<Type?>? methodTypeArguments, IList<Type?>? methodMethodArguments, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes, Type? returnType);

      public static bool TryAddInstanceEventInstanceHandler<TEventSource, TMethodSource>(TEventSource eventSource, string eventName, MemberAccessibility eventAccessibility, TMethodSource methodSource, string methodName, MemberAccessibility methodAccessibility, IList<Type?>? methodMethodArguments, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes);

      public static bool TryAddInstanceEventInstanceHandler<TEventSource, TMethodSource>(TEventSource eventSource, string eventName, MemberAccessibility eventAccessibility, TMethodSource methodSource, string methodName, MemberAccessibility methodAccessibility, IList<Type?>? methodMethodArguments, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes, Type? returnType);

      public static bool TryAddInstanceEventStaticHandler<TEventSource, TMethodSource>(TEventSource eventSource, string eventName, MemberAccessibility eventAccessibility, string methodName, MemberAccessibility methodAccessibility, IList<Type?>? methodMethodArguments, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes);

      public static bool TryAddInstanceEventStaticHandler<TEventSource, TMethodSource>(TEventSource eventSource, string eventName, MemberAccessibility eventAccessibility, string methodName, MemberAccessibility methodAccessibility, IList<Type?>? methodMethodArguments, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes, Type? returnType);
      ```

      </details>
      <details><summary>Remove handler methods</summary>

      ```csharp
      public static bool TryRemoveInstanceEventInstanceHandler(object eventSource, string eventName, MemberAccessibility eventAccessibility, object methodSource, string methodName, MemberAccessibility methodAccessibility, IList<Type?>? methodMethodArguments, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes);

      public static bool TryRemoveInstanceEventInstanceHandler(object eventSource, string eventName, MemberAccessibility eventAccessibility, object methodSource, string methodName, MemberAccessibility methodAccessibility, IList<Type?>? methodMethodArguments, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes, Type? returnType);

      public static bool TryRemoveInstanceEventStaticHandler(object eventSource, string eventName, MemberAccessibility eventAccessibility, Type methodType, string methodName, MemberAccessibility methodAccessibility, IList<Type?>? methodTypeArguments, IList<Type?>? methodMethodArguments, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes);

      public static bool TryRemoveInstanceEventStaticHandler(object eventSource, string eventName, MemberAccessibility eventAccessibility, Type methodType, string methodName, MemberAccessibility methodAccessibility, IList<Type?>? methodTypeArguments, IList<Type?>? methodMethodArguments, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes, Type? returnType);

      public static bool TryRemoveInstanceEventInstanceHandler<TEventSource, TMethodSource>(TEventSource eventSource, string eventName, MemberAccessibility eventAccessibility, TMethodSource methodSource, string methodName, MemberAccessibility methodAccessibility, IList<Type?>? methodMethodArguments, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes);

      public static bool TryRemoveInstanceEventInstanceHandler<TEventSource, TMethodSource>(TEventSource eventSource, string eventName, MemberAccessibility eventAccessibility, TMethodSource methodSource, string methodName, MemberAccessibility methodAccessibility, IList<Type?>? methodMethodArguments, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes, Type? returnType);

      public static bool TryRemoveInstanceEventStaticHandler<TEventSource, TMethodSource>(TEventSource eventSource, string eventName, MemberAccessibility eventAccessibility, string methodName, MemberAccessibility methodAccessibility, IList<Type?>? methodMethodArguments, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes);

      public static bool TryRemoveInstanceEventStaticHandler<TEventSource, TMethodSource>(TEventSource eventSource, string eventName, MemberAccessibility eventAccessibility, string methodName, MemberAccessibility methodAccessibility, IList<Type?>? methodMethodArguments, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes, Type? returnType);
      ```

      </details>
      <details><summary>Clear handlers methods</summary>

      ```csharp
      public static bool TryClearInstantEventHandlers(object source, string name, MemberAccessibility memberAccessibility, Func<EventInfo, object, Delegate?>? eventHandlerResolver, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes);

      public static bool TryClearInstantEventHandlers(object source, string name, MemberAccessibility memberAccessibility, Func<EventInfo, object, Delegate?>? eventHandlerResolver, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes, Type? returnType);

      public static bool TryClearInstantEventHandlers<TSource>(TSource source, string name, MemberAccessibility memberAccessibility, Func<EventInfo, TSource, Delegate?>? eventHandlerResolver, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes);

      public static bool TryClearInstantEventHandlers<TSource>(TSource source, string name, MemberAccessibility memberAccessibility, Func<EventInfo, TSource, Delegate?>? eventHandlerResolver, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes, Type? returnType);
      ```

      </details>
      <details><summary>Raise handler methods</summary>

      ```csharp
      public static bool TryRaiseInstanceEvent(object source, string name, MemberAccessibility memberAccessibility, Func<EventInfo, object, Delegate?>? eventHandlerResolver, IList<object?>? positionalParameterValues, IDictionary<string, object?>? namedParameterValues);

      public static bool TryRaiseInstanceEvent(object source, string name, MemberAccessibility memberAccessibility, Func<EventInfo, object, Delegate?>? eventHandlerResolver, IList<object?>? positionalParameterValues, IDictionary<string, object?>? namedParameterValues, Type? returnType, out object? returnValue);

      public static bool TryRaiseInstanceEvent<TSource>(TSource source, string name, MemberAccessibility memberAccessibility, Func<EventInfo, TSource, Delegate?>? eventHandlerResolver, IList<object?>? positionalParameterValues, IDictionary<string, object?>? namedParameterValues);

      public static bool TryRaiseInstanceEvent<TSource>(TSource source, string name, MemberAccessibility memberAccessibility, Func<EventInfo, TSource, Delegate?>? eventHandlerResolver, IList<object?>? positionalParameterValues, IDictionary<string, object?>? namedParameterValues, Type? returnType, out object? returnValue);
      ```

      </details>

    * Direct methods

      <details><summary>Get info methods</summary>

      ```csharp
      public static EventInfo GetInstanceEvent(object source, string name, MemberAccessibility memberAccessibility, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes);

      public static EventInfo GetInstanceEvent(object source, string name, MemberAccessibility memberAccessibility, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes, Type? returnType);

      public static EventInfo GetInstanceEvent<TSource>(TSource source, string name, MemberAccessibility memberAccessibility, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes);

      public static EventInfo GetInstanceEvent<TSource>(TSource source, string name, MemberAccessibility memberAccessibility, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes, Type? returnType);
      ```

      </details>
      <details><summary>Add handler methods</summary>

      ```csharp
      public static void AddInstanceEventInstanceHandler(object eventSource, string eventName, MemberAccessibility eventAccessibility, object methodSource, string methodName, MemberAccessibility methodAccessibility, IList<Type?>? methodMethodArguments, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes);

      public static void AddInstanceEventInstanceHandler(object eventSource, string eventName, MemberAccessibility eventAccessibility, object methodSource, string methodName, MemberAccessibility methodAccessibility, IList<Type?>? methodMethodArguments, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes, Type? returnType);

      public static void AddInstanceEventStaticHandler(object eventSource, string eventName, MemberAccessibility eventAccessibility, Type methodType, string methodName, MemberAccessibility methodAccessibility, IList<Type?>? methodTypeArguments, IList<Type?>? methodMethodArguments, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes);

      public static void AddInstanceEventStaticHandler(object eventSource, string eventName, MemberAccessibility eventAccessibility, Type methodType, string methodName, MemberAccessibility methodAccessibility, IList<Type?>? methodTypeArguments, IList<Type?>? methodMethodArguments, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes, Type? returnType);

      public static void AddInstanceEventInstanceHandler<TEventSource, TMethodSource>(TEventSource eventSource, string eventName, MemberAccessibility eventAccessibility, TMethodSource methodSource, string methodName, MemberAccessibility methodAccessibility, IList<Type?>? methodMethodArguments, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes);

      public static void AddInstanceEventInstanceHandler<TEventSource, TMethodSource>(TEventSource eventSource, string eventName, MemberAccessibility eventAccessibility, TMethodSource methodSource, string methodName, MemberAccessibility methodAccessibility, IList<Type?>? methodMethodArguments, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes, Type? returnType);

      public static void AddInstanceEventStaticHandler<TEventSource, TMethodSource>(TEventSource eventSource, string eventName, MemberAccessibility eventAccessibility, string methodName, MemberAccessibility methodAccessibility, IList<Type?>? methodMethodArguments, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes);

      public static void AddInstanceEventStaticHandler<TEventSource, TMethodSource>(TEventSource eventSource, string eventName, MemberAccessibility eventAccessibility, string methodName, MemberAccessibility methodAccessibility, IList<Type?>? methodMethodArguments, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes, Type? returnType);
      ```

      </details>
      <details><summary>Remove handler methods</summary>

      ```csharp
      public static void RemoveInstanceEventInstanceHandler(object eventSource, string eventName, MemberAccessibility eventAccessibility, object methodSource, string methodName, MemberAccessibility methodAccessibility, IList<Type?>? methodMethodArguments, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes);

      public static void RemoveInstanceEventInstanceHandler(object eventSource, string eventName, MemberAccessibility eventAccessibility, object methodSource, string methodName, MemberAccessibility methodAccessibility, IList<Type?>? methodMethodArguments, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes, Type? returnType);

      public static void RemoveInstanceEventStaticHandler(object eventSource, string eventName, MemberAccessibility eventAccessibility, Type methodType, string methodName, MemberAccessibility methodAccessibility, IList<Type?>? methodTypeArguments, IList<Type?>? methodMethodArguments, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes);

      public static void RemoveInstanceEventStaticHandler(object eventSource, string eventName, MemberAccessibility eventAccessibility, Type methodType, string methodName, MemberAccessibility methodAccessibility, IList<Type?>? methodTypeArguments, IList<Type?>? methodMethodArguments, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes, Type? returnType);

      public static void RemoveInstanceEventInstanceHandler<TEventSource, TMethodSource>(TEventSource eventSource, string eventName, MemberAccessibility eventAccessibility, TMethodSource methodSource, string methodName, MemberAccessibility methodAccessibility, IList<Type?>? methodMethodArguments, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes);

      public static void RemoveInstanceEventInstanceHandler<TEventSource, TMethodSource>(TEventSource eventSource, string eventName, MemberAccessibility eventAccessibility, TMethodSource methodSource, string methodName, MemberAccessibility methodAccessibility, IList<Type?>? methodMethodArguments, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes, Type? returnType);

      public static void RemoveInstanceEventStaticHandler<TEventSource, TMethodSource>(TEventSource eventSource, string eventName, MemberAccessibility eventAccessibility, string methodName, MemberAccessibility methodAccessibility, IList<Type?>? methodMethodArguments, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes);

      public static void RemoveInstanceEventStaticHandler<TEventSource, TMethodSource>(TEventSource eventSource, string eventName, MemberAccessibility eventAccessibility, string methodName, MemberAccessibility methodAccessibility, IList<Type?>? methodMethodArguments, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes, Type? returnType);
      ```

      </details>
      <details><summary>Clear handlers methods</summary>

      ```csharp
      public static void ClearInstanceEventHandlers(object source, string name, MemberAccessibility memberAccessibility, Func<EventInfo, object, Delegate?>? eventHandlerResolver, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes);

      public static void ClearInstanceEventHandlers(object source, string name, MemberAccessibility memberAccessibility, Func<EventInfo, object, Delegate?>? eventHandlerResolver, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes, Type? returnType);

      public static void ClearInstanceEventHandlers<TSource>(TSource source, string name, MemberAccessibility memberAccessibility, Func<EventInfo, TSource, Delegate?>? eventHandlerResolver, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes);

      public static void ClearInstanceEventHandlers<TSource>(TSource source, string name, MemberAccessibility memberAccessibility, Func<EventInfo, TSource, Delegate?>? eventHandlerResolver, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes, Type? returnType);
      ```

      </details>
      <details><summary>Raise handler methods</summary>

      ```csharp
      public static void RaiseInstanceEvent(object source, string name, MemberAccessibility memberAccessibility, Func<EventInfo, object, Delegate?>? eventHandlerResolver, IList<object?>? positionalParameterValues, IDictionary<string, object?>? namedParameterValues);

      public static object? RaiseInstanceEvent(object source, string name, MemberAccessibility memberAccessibility, Func<EventInfo, object, Delegate?>? eventHandlerResolver, IList<object?>? positionalParameterValues, IDictionary<string, object?>? namedParameterValues, Type? returnType);

      public static void RaiseInstanceEvent<TSource>(TSource source, string name, MemberAccessibility memberAccessibility, Func<EventInfo, TSource, Delegate?>? eventHandlerResolver, IList<object?>? positionalParameterValues, IDictionary<string, object?>? namedParameterValues);

      public static object? RaiseInstanceEvent<TSource>(TSource source, string name, MemberAccessibility memberAccessibility, Func<EventInfo, TSource, Delegate?>? eventHandlerResolver, IList<object?>? positionalParameterValues, IDictionary<string, object?>? namedParameterValues, Type? returnType);
      ```

      </details>

  + Methods for static events
    * Try methods

      <details><summary>Get info methods</summary>

      ```csharp
      public static bool TryGetStaticEvent(Type sourceType, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes, out EventInfo? eventInfo);

      public static bool TryGetStaticEvent(Type sourceType, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes, Type? returnType, out EventInfo? eventInfo);

      public static bool TryGetStaticEvent<TSource>(string name, MemberAccessibility memberAccessibility, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes, out EventInfo? eventInfo);

      public static bool TryGetStaticEvent<TSource>(string name, MemberAccessibility memberAccessibility, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes, Type? returnType, out EventInfo? eventInfo);
      ```

      </details>
      <details><summary>Add handler methods</summary>

      ```csharp
      public static bool TryAddStaticEventInstanceHandler(Type eventType, string eventName, MemberAccessibility eventAccessibility, IList<Type?>? eventTypeArguments, object methodSource, string methodName, MemberAccessibility methodAccessibility, IList<Type?>? methodMethodArguments, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes);

      public static bool TryAddStaticEventInstanceHandler(Type eventType, string eventName, MemberAccessibility eventAccessibility, IList<Type?>? eventTypeArguments, object methodSource, string methodName, MemberAccessibility methodAccessibility, IList<Type?>? methodMethodArguments, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes, Type? returnType);

      public static bool TryAddStaticEventStaticHandler(Type eventType, string eventName, MemberAccessibility eventAccessibility, IList<Type?>? eventTypeArguments, Type methodType, string methodName, MemberAccessibility methodAccessibility, IList<Type?>? methodTypeArguments, IList<Type?>? methodMethodArguments, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes);

      public static bool TryAddStaticEventStaticHandler(Type eventType, string eventName, MemberAccessibility eventAccessibility, IList<Type?>? eventTypeArguments, Type methodType, string methodName, MemberAccessibility methodAccessibility, IList<Type?>? methodTypeArguments, IList<Type?>? methodMethodArguments, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes, Type? returnType);

      public static bool TryAddStaticEventInstanceHandler<TEventSource, TMethodSource>(string eventName, MemberAccessibility eventAccessibility, TMethodSource methodSource, string methodName, MemberAccessibility methodAccessibility, IList<Type?>? methodMethodArguments, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes);

      public static bool TryAddStaticEventInstanceHandler<TEventSource, TMethodSource>(string eventName, MemberAccessibility eventAccessibility, TMethodSource methodSource, string methodName, MemberAccessibility methodAccessibility, IList<Type?>? methodMethodArguments, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes, Type? returnType);

      public static bool TryAddStaticEventStaticHandler<TEventSource, TMethodSource>(string eventName, MemberAccessibility eventAccessibility, string methodName, MemberAccessibility methodAccessibility, IList<Type?>? methodMethodArguments, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes);

      public static bool TryAddStaticEventStaticHandler<TEventSource, TMethodSource>(string eventName, MemberAccessibility eventAccessibility, string methodName, MemberAccessibility methodAccessibility, IList<Type?>? methodMethodArguments, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes, Type? returnType);
      ```

      </details>
      <details><summary>Remove handler methods</summary>

      ```csharp
      public static bool TryRemoveStaticEventInstanceHandler(Type eventType, string eventName, MemberAccessibility eventAccessibility, IList<Type?>? eventTypeArguments, object methodSource, string methodName, MemberAccessibility methodAccessibility, IList<Type?>? methodMethodArguments, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes);

      public static bool TryRemoveStaticEventInstanceHandler(Type eventType, string eventName, MemberAccessibility eventAccessibility, IList<Type?>? eventTypeArguments, object methodSource, string methodName, MemberAccessibility methodAccessibility, IList<Type?>? methodMethodArguments, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes, Type? returnType);

      public static bool TryRemoveStaticEventStaticHandler(Type eventType, string eventName, MemberAccessibility eventAccessibility, IList<Type?>? eventTypeArguments, Type methodType, string methodName, MemberAccessibility methodAccessibility, IList<Type?>? methodTypeArguments, IList<Type?>? methodMethodArguments, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes);

      public static bool TryRemoveStaticEventStaticHandler(Type eventType, string eventName, MemberAccessibility eventAccessibility, IList<Type?>? eventTypeArguments, Type methodType, string methodName, MemberAccessibility methodAccessibility, IList<Type?>? methodTypeArguments, IList<Type?>? methodMethodArguments, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes, Type? returnType);

      public static bool TryRemoveStaticEventInstanceHandler<TEventSource, TMethodSource>(string eventName, MemberAccessibility eventAccessibility, TMethodSource methodSource, string methodName, MemberAccessibility methodAccessibility, IList<Type?>? methodMethodArguments, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes);

      public static bool TryRemoveStaticEventInstanceHandler<TEventSource, TMethodSource>(string eventName, MemberAccessibility eventAccessibility, TMethodSource methodSource, string methodName, MemberAccessibility methodAccessibility, IList<Type?>? methodMethodArguments, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes, Type? returnType);

      public static bool TryRemoveStaticEventStaticHandler<TEventSource, TMethodSource>(string eventName, MemberAccessibility eventAccessibility, string methodName, MemberAccessibility methodAccessibility, IList<Type?>? methodMethodArguments, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes);

      public static bool TryRemoveStaticEventStaticHandler<TEventSource, TMethodSource>(string eventName, MemberAccessibility eventAccessibility, string methodName, MemberAccessibility methodAccessibility, IList<Type?>? methodMethodArguments, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes, Type? returnType);
      ```

      </details>
      <details><summary>Clear handlers methods</summary>

      ```csharp
      public static bool TryClearStaticEventHandlers(Type sourceType, string name, MemberAccessibility memberAccessibility, Func<EventInfo, Delegate?>? eventHandlerResolver, IList<Type?>? typeArguments, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes);

      public static bool TryClearStaticEventHandlers(Type sourceType, string name, MemberAccessibility memberAccessibility, Func<EventInfo, Delegate?>? eventHandlerResolver, IList<Type?>? typeArguments, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes, Type? returnType);

      public static bool TryClearStaticEventHandlers<TSource>(string name, MemberAccessibility memberAccessibility, Func<EventInfo, Delegate?>? eventHandlerResolver, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes);

      public static bool TryClearStaticEventHandlers<TSource>(string name, MemberAccessibility memberAccessibility, Func<EventInfo, Delegate?>? eventHandlerResolver, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes, Type? returnType);
      ```

      </details>
      <details><summary>Raise handler methods</summary>

      ```csharp
      public static bool TryRaiseStaticEvent(Type sourceType, string name, MemberAccessibility memberAccessibility, Func<EventInfo, Delegate?>? eventHandlerResolver, IList<Type?>? typeArguments, IList<object?>? positionalParameterValues, IDictionary<string, object?>? namedParameterValues);

      public static bool TryRaiseStaticEvent(Type sourceType, string name, MemberAccessibility memberAccessibility, Func<EventInfo, Delegate?>? eventHandlerResolver, IList<Type?>? typeArguments, IList<object?>? positionalParameterValues, IDictionary<string, object?>? namedParameterValues, Type? returnType, out object? returnValue);

      public static bool TryRaiseStaticEvent<TSource>(string name, MemberAccessibility memberAccessibility, Func<EventInfo, Delegate?>? eventHandlerResolver, IList<object?>? positionalParameterValues, IDictionary<string, object?>? namedParameterValues);

      public static bool TryRaiseStaticEvent<TSource>(string name, MemberAccessibility memberAccessibility, Func<EventInfo, Delegate?>? eventHandlerResolver, IList<object?>? positionalParameterValues, IDictionary<string, object?>? namedParameterValues, Type? returnType, out object? returnValue);
      ```

      </details>

    * Direct methods

      <details><summary>Get info methods</summary>

      ```csharp
      public static EventInfo GetStaticEvent(Type sourceType, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes);

      public static EventInfo GetStaticEvent(Type sourceType, string name, MemberAccessibility memberAccessibility, IList<Type?>? typeArguments, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes, Type? returnType);

      public static EventInfo GetStaticEvent<TSource>(string name, MemberAccessibility memberAccessibility, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes);

      public static EventInfo GetStaticEvent<TSource>(string name, MemberAccessibility memberAccessibility, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes, Type? returnType);
      ```

      </details>
      <details><summary>Add handler methods</summary>

      ```csharp
      public static void AddStaticEventInstanceHandler(Type eventType, string eventName, MemberAccessibility eventAccessibility, IList<Type?>? eventTypeArguments, object methodSource, string methodName, MemberAccessibility methodAccessibility, IList<Type?>? methodMethodArguments, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes);

      public static void AddStaticEventInstanceHandler(Type eventType, string eventName, MemberAccessibility eventAccessibility, IList<Type?>? eventTypeArguments, object methodSource, string methodName, MemberAccessibility methodAccessibility, IList<Type?>? methodMethodArguments, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes, Type? returnType);

      public static void AddStaticEventInstanceHandler(Type eventType, string eventName, MemberAccessibility eventAccessibility, IList<Type?>? eventTypeArguments, Type methodType, string methodName, MemberAccessibility methodAccessibility, IList<Type?>? methodTypeArguments, IList<Type?>? methodMethodArguments, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes);

      public static void AddStaticEventInstanceHandler(Type eventType, string eventName, MemberAccessibility eventAccessibility, IList<Type?>? eventTypeArguments, Type methodType, string methodName, MemberAccessibility methodAccessibility, IList<Type?>? methodTypeArguments, IList<Type?>? methodMethodArguments, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes, Type? returnType);

      public static void AddStaticEventInstanceHandler<TEventSource, TMethodSource>(string eventName, MemberAccessibility eventAccessibility, TMethodSource methodSource, string methodName, MemberAccessibility methodAccessibility, IList<Type?>? methodMethodArguments, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes);

      public static void AddStaticEventInstanceHandler<TEventSource, TMethodSource>(string eventName, MemberAccessibility eventAccessibility, TMethodSource methodSource, string methodName, MemberAccessibility methodAccessibility, IList<Type?>? methodMethodArguments, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes, Type? returnType);

      public static void AddStaticEventInstanceHandler<TEventSource, TMethodSource>(string eventName, MemberAccessibility eventAccessibility, string methodName, MemberAccessibility methodAccessibility, IList<Type?>? methodMethodArguments, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes);

      public static void AddStaticEventInstanceHandler<TEventSource, TMethodSource>(string eventName, MemberAccessibility eventAccessibility, string methodName, MemberAccessibility methodAccessibility, IList<Type?>? methodMethodArguments, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes, Type? returnType);
      ```

      </details>
      <details><summary>Remove handler methods</summary>

      ```csharp
      public static void RemoveStaticEventInstanceHandler(Type eventType, string eventName, MemberAccessibility eventAccessibility, IList<Type?>? eventTypeArguments, object methodSource, string methodName, MemberAccessibility methodAccessibility, IList<Type?>? methodMethodArguments, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes);

      public static void RemoveStaticEventInstanceHandler(Type eventType, string eventName, MemberAccessibility eventAccessibility, IList<Type?>? eventTypeArguments, object methodSource, string methodName, MemberAccessibility methodAccessibility, IList<Type?>? methodMethodArguments, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes, Type? returnType);

      public static void RemoveStaticEventStaticHandler(Type eventType, string eventName, MemberAccessibility eventAccessibility, IList<Type?>? eventTypeArguments, Type methodType, string methodName, MemberAccessibility methodAccessibility, IList<Type?>? methodTypeArguments, IList<Type?>? methodMethodArguments, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes);

      public static void RemoveStaticEventStaticHandler(Type eventType, string eventName, MemberAccessibility eventAccessibility, IList<Type?>? eventTypeArguments, Type methodType, string methodName, MemberAccessibility methodAccessibility, IList<Type?>? methodTypeArguments, IList<Type?>? methodMethodArguments, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes, Type? returnType);

      public static void RemoveStaticEventInstanceHandler<TEventSource, TMethodSource>(string eventName, MemberAccessibility eventAccessibility, TMethodSource methodSource, string methodName, MemberAccessibility methodAccessibility, IList<Type?>? methodMethodArguments, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes);

      public static void RemoveStaticEventInstanceHandler<TEventSource, TMethodSource>(string eventName, MemberAccessibility eventAccessibility, TMethodSource methodSource, string methodName, MemberAccessibility methodAccessibility, IList<Type?>? methodMethodArguments, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes, Type? returnType);

      public static void RemoveStaticEventStaticHandler<TEventSource, TMethodSource>(string eventName, MemberAccessibility eventAccessibility, string methodName, MemberAccessibility methodAccessibility, IList<Type?>? methodMethodArguments, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes);

      public static void RemoveStaticEventStaticHandler<TEventSource, TMethodSource>(string eventName, MemberAccessibility eventAccessibility, string methodName, MemberAccessibility methodAccessibility, IList<Type?>? methodMethodArguments, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes, Type? returnType);
      ```

      </details>
      <details><summary>Clear handlers methods</summary>

      ```csharp
      public static void ClearStaticEventHandlers(Type sourceType, string name, MemberAccessibility memberAccessibility, Func<EventInfo, Delegate?>? eventHandlerResolver, IList<Type?>? typeArguments, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes);

      public static void ClearStaticEventHandlers(Type sourceType, string name, MemberAccessibility memberAccessibility, Func<EventInfo, Delegate?>? eventHandlerResolver, IList<Type?>? typeArguments, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes, Type? returnType);

      public static void ClearStaticEventHandlers<TSource>(string name, MemberAccessibility memberAccessibility, Func<EventInfo, Delegate?>? eventHandlerResolver, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes);

      public static void ClearStaticEventHandlers<TSource>(string name, MemberAccessibility memberAccessibility, Func<EventInfo, Delegate?>? eventHandlerResolver, IReadOnlyList<Type?>? positionalParameterTypes, IReadOnlyDictionary<string, Type?>? namedParameterTypes, Type? returnType);
      ```

      </details>
      <details><summary>Raise handler methods</summary>

      ```csharp
      public static void RaiseStaticEvent(Type sourceType, string name, MemberAccessibility memberAccessibility, Func<EventInfo, Delegate?>? eventHandlerResolver, IList<Type?>? typeArguments, IList<object?>? positionalParameterValues, IDictionary<string, object?>? namedParameterValues);

      public static object? RaiseStaticEvent(Type sourceType, string name, MemberAccessibility memberAccessibility, Func<EventInfo, Delegate?>? eventHandlerResolver, IList<Type?>? typeArguments, IList<object?>? positionalParameterValues, IDictionary<string, object?>? namedParameterValues, Type? returnType);

      public static void RaiseStaticEvent<TSource>(string name, MemberAccessibility memberAccessibility, Func<EventInfo, Delegate?>? eventHandlerResolver, IList<object?>? positionalParameterValues, IDictionary<string, object?>? namedParameterValues);

      public static object? RaiseStaticEvent<TSource>(string name, MemberAccessibility memberAccessibility, Func<EventInfo, Delegate?>? eventHandlerResolver, IList<object?>? positionalParameterValues, IDictionary<string, object?>? namedParameterValues, Type? returnType);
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
