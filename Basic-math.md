#### General

Here is an implementation of basic mathematical methods to work with integers.

* GetPrime - finds a [prime number](https://en.wikipedia.org/wiki/Prime_number) starting from the one specified by the `min` parameter and has the following signature:

  ```csharp
  static TNumber GetPrime(TNumber min)
  ```

* IsPrime - returns a flag indicating whether the specified number in the parameter is prime and has the following signature:

  ```csharp
  static bool IsPrime(TNumber number)
  ```

* Gcd ([Greatest common divisor](https://en.wikipedia.org/wiki/Greatest_common_divisor)) - returns the gcd value of two integers and has the following signature:

  ```csharp
  static TNumber Gcd(TNumber a, TNumber b)
  ```

* Lcm ([Least common multiple](https://en.wikipedia.org/wiki/Least_common_multiple)) - returns the lcm value of two integers and has the following signature:

  ```csharp
  static TNumber Lcm(TNumber a, TNumber b)
  ```

* Pow ([Power](https://en.wikipedia.org/wiki/Exponentiation)) - returns the value specified by the `number` parameter of the method raised to the power specified by the `power` parameter and has the following signature:

  ```csharp
  static TNumber Pow(TNumber number, int power)
  ```

* Sqrt ([Square root](https://en.wikipedia.org/wiki/Square_root)) - returns the square root of the integer specified in the method parameter and has the following signature:

  ```csharp
  static TNumber Sqrt(TNumber number)
  ```

* Root ([Nth root](https://en.wikipedia.org/wiki/Nth_root)) - returns the _N_-th root of the integer specified by `number` parameter and degree integer specified by `power` parameter and has the following signature:

  ```csharp
  static TNumber Root(TNumber number, int power)
  ```

* Log ([Logarithm](https://en.wikipedia.org/wiki/Logarithm)) - returns the logarithm of the integer specified by `number` parameter to the base integer specified by `base` parameter and has following signature:

  ```csharp
  static int Log(TNumber number, TNumber @base)
  ```

#### [Factorial](https://en.wikipedia.org/wiki/Factorial)


#### [Factorization](https://en.wikipedia.org/wiki/Factorization)

```csharp

public static IEnumerable<Factor<TNumeral>> Factorize<TNumeral>(TNumeral number);

public static IEnumerable<Factor<TNumeral>> Factorize<TNumeral>(this IEnumerable<TNumeral> numbers);

public static IEnumerable<Factor<TNumeral>> Factorize<TNumeral>(this IEnumerable<TNumeral> numbers, int degreeOfParallelism, CancellationToken cancellationToken = default);

```

```csharp

public static TNumeral Product<TNumeral>(this IEnumerable<Factor<TNumeral>> factors);

public static TNumeral Product<TNumeral>(this IEnumerable<Factor<TNumeral>> factors, int degreeOfParallelism, CancellationToken cancellationToken = default);

```

```csharp

public static IEnumerable<Factor<TNumeral>> Mul<TNumeral>(this IEnumerable<Factor<TNumeral>> multiplicand, IEnumerable<Factor<TNumeral>> multiplier);

public static IEnumerable<Factor<TNumeral>> Div<TNumeral>(this IEnumerable<Factor<TNumeral>> dividend, IEnumerable<Factor<TNumeral>> divider);

public static IEnumerable<Factor<TNumeral>> Pow<TNumeral>(this IEnumerable<Factor<TNumeral>> factors, int power);

```

