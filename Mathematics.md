### Combinatorics

Here is an implementation of several basic combinatorial analysis methods for the .NET framework:
* subsets generation
* permutations generation
* combinations generation
* arrangements generation
* arrangements with repetition generation

The base class for all combinatorial generators is the `Combinatorial<T>` class which implements the `IEnumerator<IEnumerable<T>>` interface. The `Reset` method resets the generator to its original state (to the position before the first element). Each subsequent call to the `MoveNext` method generates the next subset of values of the main set. A list of these elements can be obtained through the `Current` property.

#### 1. Subsets generation

#### 2. Permutations generation

#### 3. Combinations generation

#### 4. Arrangements generation

#### 5. Arrangements with repetition generation


