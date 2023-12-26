#### General

Here is an implementation of basic mathematical methods to work with integers.

* **`GetPrime`** - finds a [prime number](https://en.wikipedia.org/wiki/Prime_number) starting from the one specified by the `min` parameter and has the following signature:

  <details><summary>Methods</summary>

  ```csharp

  public static TNumber GetPrime(TNumber min)

  ```

  </details>

* **`IsPrime`** - returns a flag indicating whether the specified number in the parameter is a [prime number](https://en.wikipedia.org/wiki/Prime_number) and has the following signature:

  <details><summary>Methods</summary>

  ```csharp

  public static bool IsPrime(TNumber number)

  ```

  </details>

* **`Gcd`** ([Greatest common divisor](https://en.wikipedia.org/wiki/Greatest_common_divisor)) - returns the gcd value of two integers and has the following signature:

  <details><summary>Methods</summary>

  ```csharp

  public static TNumber Gcd(TNumber a, TNumber b)

  ```

  </details>

* **`Lcm`** ([Least common multiple](https://en.wikipedia.org/wiki/Least_common_multiple)) - returns the lcm value of two integers and has the following signature:

  <details><summary>Methods</summary>

  ```csharp

  public static TNumber Lcm(TNumber a, TNumber b)

  ```

  </details>

* **`Pow`** ([Power](https://en.wikipedia.org/wiki/Exponentiation)) - returns the value specified by the `number` parameter of the method raised to the power specified by the `power` parameter and has the following signature:

  <details><summary>Methods</summary>

  ```csharp

  public static TNumber Pow(TNumber number, int power)

  ```

  </details>

* **`Sqrt`** ([Square root](https://en.wikipedia.org/wiki/Square_root)) - returns the square root of the integer specified in the method parameter and has the following signature:

  <details><summary>Methods</summary>

  ```csharp

  public static TNumber Sqrt(TNumber number)

  ```

  </details>

* **`Root`** ([Nth root](https://en.wikipedia.org/wiki/Nth_root)) - returns the _N_-th root of the integer specified by `number` parameter and degree integer specified by `power` parameter and has the following signature:

  <details><summary>Methods</summary>

  ```csharp

  public static TNumber Root(TNumber number, int power)

  ```

  </details>

* **`Log`** ([Logarithm](https://en.wikipedia.org/wiki/Logarithm)) - returns the logarithm of the integer specified by `number` parameter to the base integer specified by `base` parameter and has following signature:

  <details><summary>Methods</summary>

  ```csharp

  public static int Log(TNumber number, TNumber @base)

  ```

  </details>

#### [Factorial](https://en.wikipedia.org/wiki/Factorial)

  <details><summary>Methods</summary>

  ```csharp

  public static IEnumerable<TNumeral> FactorialSequence(TNumeral number);

  public static IEnumerable<TNumeral> RisingFactorialSequence(TNumeral number, int power);

  public static IEnumerable<TNumeral> FallingFactorialSequence(TNumeral number, int power);

  ```

  </details>

  <details><summary>Methods</summary>

  ```csharp

  public static TNumeral Factorial(TNumeral number);

  public static TNumeral RisingFactorial(TNumeral number, int power);

  public static TNumeral FallingFactorial(TNumeral number, int power);

  ```

  </details>

  <details><summary>Methods</summary>

  ```csharp

  public static TNumeral Factorial(TNumeral number, int degreeOfParallelism, CancellationToken cancellationToken = default);

  public static TNumeral RisingFactorial(TNumeral number, int power, int degreeOfParallelism, CancellationToken cancellationToken = default);

  public static TNumeral FallingFactorial(TNumeral number, int power, int degreeOfParallelism, CancellationToken cancellationToken = default);

  ```

  </details>

  <details><summary>Methods</summary>

  ```csharp

  public static double ApproxFactorial(TNumeral number);

  public static double RisingApproxFactorial(TNumeral number, int power);

  public static double FallingApproxFactorial(TNumeral number, int power);

  ```

  </details>


#### [Factorization](https://en.wikipedia.org/wiki/Factorization)

  <details><summary>Methods</summary>

  ```csharp

  public static IEnumerable<Factor<TNumeral>> Factorize<TNumeral>(TNumeral number);

  public static IEnumerable<Factor<TNumeral>> Factorize<TNumeral>(this IEnumerable<TNumeral> numbers);

  public static IEnumerable<Factor<TNumeral>> Factorize<TNumeral>(this IEnumerable<TNumeral> numbers, int degreeOfParallelism, CancellationToken cancellationToken = default);

  ```

  </details>
  <details><summary>Methods</summary>

  ```csharp

  public static TNumeral Product<TNumeral>(this IEnumerable<Factor<TNumeral>> factors);

  public static TNumeral Product<TNumeral>(this IEnumerable<Factor<TNumeral>> factors, int degreeOfParallelism, CancellationToken cancellationToken = default);

  ```

  </details>
  <details><summary>Methods</summary>

  ```csharp

  public static IEnumerable<Factor<TNumeral>> Mul<TNumeral>(this IEnumerable<Factor<TNumeral>> multiplicand, IEnumerable<Factor<TNumeral>> multiplier);

  public static IEnumerable<Factor<TNumeral>> Div<TNumeral>(this IEnumerable<Factor<TNumeral>> dividend, IEnumerable<Factor<TNumeral>> divider);

  public static IEnumerable<Factor<TNumeral>> Pow<TNumeral>(this IEnumerable<Factor<TNumeral>> factors, int power);

  ```

  </details>
