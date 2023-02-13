### **FileSystem**

There is a rich functionality for working with the file system implemented as extension methods in the `FileSystemInfoExtension` class and allows you to enumerate file system objects (files and directories) starting from the specified directory using custom filtering and sorting. Methods for copying, moving and deleting these objects are also implemented. Methods with the `Ex` suffix in the `searchPatternSelector` delegate, filtering predicate and output selector (for custom types) take the list of parent directories from the start directory. Thus, there is ready information about the nesting level of the current object and its parent directories. For methods of copying, moving, and deleting file system objects the action is specified by a delegate parameter that takes a file system object and returns a `TryOut<T>` object. A `true` value in the `Success` property of this object indicates that the action should be performed with the options from the Value property, a `false` value in the `Success` indicates that the action should be skipped for this object.
The following describes the common parameters used in these methods:

**startDirectoryInfo** *`DirectoryInfo`*
The starting directory from which file system objects are enumerated.

**searchPattern** *`string`*
The search string to match against the names of files in path. This parameter can contain a combination of valid literal path and wildcard (\* and ?) characters, but it doesn't support regular expressions.
Null value is not allowed for compatibility with the standard API.

**searchPatternSelector** *`Delegate`*
Delegate that returns a SearchPattern.
If the delegate returns null string as the search pattern for the current directory then no filesystem entries are searched for in that directory.
Null value is not allowed for parameter.

If the method does not specify the _searchPattern_ or _searchPatternSelector_ parameter, then in this case the search pattern __*__ is used, i.e. all elements will be output.

**searchOption** *`SearchOption`*
One of the enumeration values that specifies whether the search operation should include only the current directory or should include all subdirectories.

**maxDepth** *int*
The maximum descent depth to enumerate file system objects. 0 - depth of the start directory node.

If no _searchOption_ or _maxDepth_ traversal depth parameter is specified in these extension methods,  then by default it is considered that the traversal is performed to the maximum possible depth of the subtree.

**traversalOptions** *FileSystemTraversalOptions*
Enum type flags value specifying file system object enumeration options.

- `None` - no action.
- `ExcludeStartDirectory` - excludes the start directory from the resulting list of objects.
- `ExcludeEmptyDirectory` - excludes empty directories from the resulting list of objects. If a directory contains empty subdirectories, then it will also be considered empty and will be excluded from the list.
- `Reverse` - reverses the resulting list of objects.
- `Refresh` - causes the state of file system objects to be updated before they are used directly. In some cases, this will avoid the generation of exceptions in the presence of logical errors in the actions performed. For example, when you enumerate a directory in depth and move it or delete it along with its contents. After the content directory is moved or deleted, the underlying items in the list will no longer be valid. When this option is set, the state of the objects will be updated and actions to move or delete them will be skipped. But the correct solution would be to describe a recursive action with each element, or in the case of moving or deleting a directory with contents, limit the depth of enumeration descent.
The presence of this parameter is a hallmark of all extension methods described here.

The methods of copying, moving, or deleting must be passed a delegate that returns options for the corresponding operation for each object from the enumeration. This delegate must return a `TryOut<TOp>` structure where `TOp` is the type of the options for the corresponding operation. The Success property with a value of `false` reports skipping the operation for the specified object, the value of true and options of type TOp will set the operation execution mode for the specified object. The options for the copy, move, and delete operations are described below:

- **`CopyOptions`**

```csharp
public record struct CopyOptions
{
  // Target path
  public string? TargetPath { get; init; }

  // Overwrite target object if already exists with same name.
  public bool Overwrite { get; init; }

  // Create full path directory for target object if missing.
  public bool EnsureDirectory { get; init; }
}
```
  
- **`MoveOptions`**

```csharp
public record struct MoveOptions
{
  // Target path
  public string? TargetPath { get; init; }

  // Overwrite target object if already exists with same name.
  public bool Overwrite { get; init; }

  // Create full path directory for target object if missing.
  public bool EnsureDirectory { get; init; }

  // Clear ReadOnly attribute before moving the object
  public bool ClearReadOnly { get; init; }
}
```
  
- **`DeleteOptions`**

```csharp
public record struct DeleteOptions
{
  // Delete directory recursively.
  public bool Recursive { get; init; }

  // Clear ReadOnly attribute before deleting the object
  public bool ClearReadOnly { get; init; }
}
```

There are several categories of methods:

- **`EnumerateFileSystemInfos`** methods - enumerate filesystem objects.

  <details><summary>Regular methods</summary>

  ``` csharp
  public static IEnumerable<FileSystemInfo> EnumerateFileSystemInfos(this DirectoryInfo startDirectoryInfo, FileSystemTraversalOptions traversalOptions, Predicate<FileSystemInfo>? predicate, Comparison<FileSystemInfo>? comparison);

  public static IEnumerable<FileSystemInfo> EnumerateFileSystemInfos(this DirectoryInfo startDirectoryInfo, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, Predicate<FileSystemInfo>? predicate, Comparison<FileSystemInfo>? comparison);

  public static IEnumerable<FileSystemInfo> EnumerateFileSystemInfos(this DirectoryInfo startDirectoryInfo, int maxDepth, FileSystemTraversalOptions traversalOptions, Predicate<FileSystemInfo>? predicate, Comparison<FileSystemInfo>? comparison);

  public static IEnumerable<FileSystemInfo> EnumerateFileSystemInfos(this DirectoryInfo startDirectoryInfo, string searchPattern, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, Predicate<FileSystemInfo>? predicate, Comparison<FileSystemInfo>? comparison);

  public static IEnumerable<FileSystemInfo> EnumerateFileSystemInfos(this DirectoryInfo startDirectoryInfo, string searchPattern, int maxDepth, FileSystemTraversalOptions traversalOptions, Predicate<FileSystemInfo>? predicate, Comparison<FileSystemInfo>? comparison);

  public static IEnumerable<FileSystemInfo> EnumerateFileSystemInfos(this DirectoryInfo startDirectoryInfo, Func<DirectoryInfo, string?> searchPatternSelector, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, Predicate<FileSystemInfo>? predicate, Comparison<FileSystemInfo>? comparison);

  public static IEnumerable<FileSystemInfo> EnumerateFileSystemInfos(this DirectoryInfo startDirectoryInfo, Func<DirectoryInfo, string?> searchPatternSelector, int maxDepth, FileSystemTraversalOptions traversalOptions, Predicate<FileSystemInfo>? predicate, Comparison<FileSystemInfo>? comparison);

  public static IEnumerable<FileSystemInfo> EnumerateFileSystemInfos(this DirectoryInfo startDirectoryInfo, FileSystemTraversalOptions traversalOptions, IPredicate<FileSystemInfo>? predicate, IComparer<FileSystemInfo>? comparer);

  public static IEnumerable<FileSystemInfo> EnumerateFileSystemInfos(this DirectoryInfo startDirectoryInfo, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, IPredicate<FileSystemInfo>? predicate, IComparer<FileSystemInfo>? comparer);

  public static IEnumerable<FileSystemInfo> EnumerateFileSystemInfos(this DirectoryInfo startDirectoryInfo, int maxDepth, FileSystemTraversalOptions traversalOptions, IPredicate<FileSystemInfo>? predicate, IComparer<FileSystemInfo>? comparer);

  public static IEnumerable<FileSystemInfo> EnumerateFileSystemInfos(this DirectoryInfo startDirectoryInfo, string searchPattern, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, IPredicate<FileSystemInfo>? predicate, IComparer<FileSystemInfo>? comparer);

  public static IEnumerable<FileSystemInfo> EnumerateFileSystemInfos(this DirectoryInfo startDirectoryInfo, string searchPattern, int maxDepth, FileSystemTraversalOptions traversalOptions, IPredicate<FileSystemInfo>? predicate, IComparer<FileSystemInfo>? comparer);

  public static IEnumerable<FileSystemInfo> EnumerateFileSystemInfos(this DirectoryInfo startDirectoryInfo, Func<DirectoryInfo, string?> searchPatternSelector, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, IPredicate<FileSystemInfo>? predicate, IComparer<FileSystemInfo>? comparer);

  public static IEnumerable<FileSystemInfo> EnumerateFileSystemInfos(this DirectoryInfo startDirectoryInfo, Func<DirectoryInfo, string?> searchPatternSelector, int maxDepth, FileSystemTraversalOptions traversalOptions, IPredicate<FileSystemInfo>? predicate, IComparer<FileSystemInfo>? comparer);
  ```

  </details>
  <details><summary>Regular methods with custom output</summary>

  ``` csharp
  public static IEnumerable<TFileSystemInfo> EnumerateFileSystemInfos<TDirectoryInfo>(this DirectoryInfo startDirectoryInfo, FileSystemTraversalOptions traversalOptions, Predicate<FileSystemInfo>? predicate, Comparison<FileSystemInfo>? comparison, Func<FileSystemInfo, TFileSystemInfo> selector);

  public static IEnumerable<TFileSystemInfo> EnumerateFileSystemInfos<TDirectoryInfo>(this DirectoryInfo startDirectoryInfo, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, Predicate<FileSystemInfo>? predicate, Comparison<FileSystemInfo>? comparison, Func<FileSystemInfo, TFileSystemInfo> selector);

  public static IEnumerable<TFileSystemInfo> EnumerateFileSystemInfos<TDirectoryInfo>(this DirectoryInfo startDirectoryInfo, int maxDepth, FileSystemTraversalOptions traversalOptions, Predicate<FileSystemInfo>? predicate, Comparison<FileSystemInfo>? comparison, Func<FileSystemInfo, TFileSystemInfo> selector);

  public static IEnumerable<TFileSystemInfo> EnumerateFileSystemInfos<TDirectoryInfo>(this DirectoryInfo startDirectoryInfo, string searchPattern, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, Predicate<FileSystemInfo>? predicate, Comparison<FileSystemInfo>? comparison, Func<FileSystemInfo, TFileSystemInfo> selector);

  public static IEnumerable<TFileSystemInfo> EnumerateFileSystemInfos<TDirectoryInfo>(this DirectoryInfo startDirectoryInfo, string searchPattern, int maxDepth, FileSystemTraversalOptions traversalOptions, Predicate<FileSystemInfo>? predicate, Comparison<FileSystemInfo>? comparison, Func<FileSystemInfo, TFileSystemInfo> selector);

  public static IEnumerable<TFileSystemInfo> EnumerateFileSystemInfos<TFileSystemInfo>(this DirectoryInfo startDirectoryInfo, Func<DirectoryInfo, string?> searchPatternSelector, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, Predicate<FileSystemInfo>? predicate, Comparison<FileSystemInfo>? comparison, Func<FileSystemInfo, TFileSystemInfo> selector);

  public static IEnumerable<TFileSystemInfo> EnumerateFileSystemInfos<TFileSystemInfo>(this DirectoryInfo startDirectoryInfo, Func<DirectoryInfo, string?> searchPatternSelector, int maxDepth, FileSystemTraversalOptions traversalOptions, Predicate<FileSystemInfo>? predicate, Comparison<FileSystemInfo>? comparison, Func<FileSystemInfo, TFileSystemInfo> selector);

  public static IEnumerable<TFileSystemInfo> EnumerateFileSystemInfos<TDirectoryInfo>(this DirectoryInfo startDirectoryInfo, FileSystemTraversalOptions traversalOptions, IPredicate<FileSystemInfo>? predicate, IComparer<FileSystemInfo>? comparer, Func<FileSystemInfo, TFileSystemInfo> selector);

  public static IEnumerable<TFileSystemInfo> EnumerateFileSystemInfos<TDirectoryInfo>(this DirectoryInfo startDirectoryInfo, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, IPredicate<FileSystemInfo>? predicate, IComparer<FileSystemInfo>? comparer, Func<FileSystemInfo, TFileSystemInfo> selector);

  public static IEnumerable<TFileSystemInfo> EnumerateFileSystemInfos<TDirectoryInfo>(this DirectoryInfo startDirectoryInfo, int maxDepth, FileSystemTraversalOptions traversalOptions, IPredicate<FileSystemInfo>? predicate, IComparer<FileSystemInfo>? comparer, Func<FileSystemInfo, TFileSystemInfo> selector);

  public static IEnumerable<TFileSystemInfo> EnumerateFileSystemInfos<TDirectoryInfo>(this DirectoryInfo startDirectoryInfo, string searchPattern, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, IPredicate<FileSystemInfo>? predicate, IComparer<FileSystemInfo>? comparer, Func<FileSystemInfo, TFileSystemInfo> selector);

  public static IEnumerable<TFileSystemInfo> EnumerateFileSystemInfos<TDirectoryInfo>(this DirectoryInfo startDirectoryInfo, string searchPattern, int maxDepth, FileSystemTraversalOptions traversalOptions, IPredicate<FileSystemInfo>? predicate, IComparer<FileSystemInfo>? comparer, Func<FileSystemInfo, TFileSystemInfo> selector);

  public static IEnumerable<TFileSystemInfo> EnumerateFileSystemInfos<TFileSystemInfo>(this DirectoryInfo startDirectoryInfo, Func<DirectoryInfo, string?> searchPatternSelector, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, IPredicate<FileSystemInfo>? predicate, IComparer<FileSystemInfo>? comparer, Func<FileSystemInfo, TFileSystemInfo> selector);

  public static IEnumerable<TFileSystemInfo> EnumerateFileSystemInfos<TFileSystemInfo>(this DirectoryInfo startDirectoryInfo, Func<DirectoryInfo, string?> searchPatternSelector, int maxDepth, FileSystemTraversalOptions traversalOptions, IPredicate<FileSystemInfo>? predicate, IComparer<FileSystemInfo>? comparer, Func<FileSystemInfo, TFileSystemInfo> selector);
  ```

  </details>
  <details><summary>Extended methods</summary>

  ``` csharp
  public static IEnumerable<FileSystemInfo> EnumerateFileSystemInfosEx(this DirectoryInfo startDirectoryInfo, FileSystemTraversalOptions traversalOptions, Predicate<(FileSystemInfo, IReadOnlyList<DirectoryInfo>)>? predicate, Comparison<FileSystemInfo>? comparison);

  public static IEnumerable<FileSystemInfo> EnumerateFileSystemInfosEx(this DirectoryInfo startDirectoryInfo, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, Predicate<(FileSystemInfo, IReadOnlyList<DirectoryInfo>)>? predicate, Comparison<FileSystemInfo>? comparison);

  public static IEnumerable<FileSystemInfo> EnumerateFileSystemInfosEx(this DirectoryInfo startDirectoryInfo, int maxDepth, FileSystemTraversalOptions traversalOptions, Predicate<(FileSystemInfo, IReadOnlyList<DirectoryInfo>)>? predicate, Comparison<FileSystemInfo>? comparison);

  public static IEnumerable<FileSystemInfo> EnumerateFileSystemInfosEx(this DirectoryInfo startDirectoryInfo, string searchPattern, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, Predicate<(FileSystemInfo, IReadOnlyList<DirectoryInfo>)>? predicate, Comparison<FileSystemInfo>? comparison);

  public static IEnumerable<FileSystemInfo> EnumerateFileSystemInfosEx(this DirectoryInfo startDirectoryInfo, string searchPattern, int maxDepth, FileSystemTraversalOptions traversalOptions, Predicate<(FileSystemInfo, IReadOnlyList<DirectoryInfo>)>? predicate, Comparison<FileSystemInfo>? comparison);

  public static IEnumerable<FileSystemInfo> EnumerateFileSystemInfosEx(this DirectoryInfo startDirectoryInfo, Func<IReadOnlyList<DirectoryInfo>, string?> searchPatternSelector, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, Predicate<(FileSystemInfo fileSystemInfo, IReadOnlyList<DirectoryInfo> parentalDirectoryInfos)>? predicate, Comparison<FileSystemInfo>? comparison);

  public static IEnumerable<FileSystemInfo> EnumerateFileSystemInfosEx(this DirectoryInfo startDirectoryInfo, Func<IReadOnlyList<DirectoryInfo>, string?> searchPatternSelector, int maxDepth, FileSystemTraversalOptions traversalOptions, Predicate<(FileSystemInfo fileSystemInfo, IReadOnlyList<DirectoryInfo> parentalDirectoryInfos)>? predicate, Comparison<FileSystemInfo>? comparison);

  public static IEnumerable<FileSystemInfo> EnumerateFileSystemInfosEx(this DirectoryInfo startDirectoryInfo, FileSystemTraversalOptions traversalOptions, IPredicate<(FileSystemInfo, IReadOnlyList<DirectoryInfo>)>? predicate, IComparer<FileSystemInfo>? comparer);

  public static IEnumerable<FileSystemInfo> EnumerateFileSystemInfosEx(this DirectoryInfo startDirectoryInfo, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, IPredicate<(FileSystemInfo, IReadOnlyList<DirectoryInfo>)>? predicate, IComparer<FileSystemInfo>? comparer);

  public static IEnumerable<FileSystemInfo> EnumerateFileSystemInfosEx(this DirectoryInfo startDirectoryInfo, int maxDepth, FileSystemTraversalOptions traversalOptions, IPredicate<(FileSystemInfo, IReadOnlyList<DirectoryInfo>)>? predicate, IComparer<FileSystemInfo>? comparer);

  public static IEnumerable<FileSystemInfo> EnumerateFileSystemInfosEx(this DirectoryInfo startDirectoryInfo, string searchPattern, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, IPredicate<(FileSystemInfo, IReadOnlyList<DirectoryInfo>)>? predicate, IComparer<FileSystemInfo>? comparer);

  public static IEnumerable<FileSystemInfo> EnumerateFileSystemInfosEx(this DirectoryInfo startDirectoryInfo, string searchPattern, int maxDepth, FileSystemTraversalOptions traversalOptions, IPredicate<(FileSystemInfo, IReadOnlyList<DirectoryInfo>)>? predicate, IComparer<FileSystemInfo>? comparer);

  public static IEnumerable<FileSystemInfo> EnumerateFileSystemInfosEx(this DirectoryInfo startDirectoryInfo, Func<IReadOnlyList<DirectoryInfo>, string?> searchPatternSelector, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, IPredicate<(FileSystemInfo fileSystemInfo, IReadOnlyList<DirectoryInfo> parentalDirectoryInfos)>? predicate, IComparer<FileSystemInfo>? comparer);

  public static IEnumerable<FileSystemInfo> EnumerateFileSystemInfosEx(this DirectoryInfo startDirectoryInfo, Func<IReadOnlyList<DirectoryInfo>, string?> searchPatternSelector, int maxDepth, FileSystemTraversalOptions traversalOptions, IPredicate<(FileSystemInfo fileSystemInfo, IReadOnlyList<DirectoryInfo> parentalDirectoryInfos)>? predicate, IComparer<FileSystemInfo>? comparer);
  ```

  </details>
  <details><summary>Extended methods with custom output</summary>

  ``` csharp
  public static IEnumerable<TFileSystemInfo> EnumerateFileSystemInfosEx<TFileSystemInfo>(this DirectoryInfo startDirectoryInfo, FileSystemTraversalOptions traversalOptions, Predicate<(FileSystemInfo, IReadOnlyList<DirectoryInfo>)>? predicate, Comparison<FileSystemInfo>? comparison, Func<FileSystemInfo, IReadOnlyList<DirectoryInfo>, TFileSystemInfo> selector);

  public static IEnumerable<TFileSystemInfo> EnumerateFileSystemInfosEx<TFileSystemInfo>(this DirectoryInfo startDirectoryInfo, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, Predicate<(FileSystemInfo, IReadOnlyList<DirectoryInfo>)>? predicate, Comparison<FileSystemInfo>? comparison, Func<FileSystemInfo, IReadOnlyList<DirectoryInfo>, TFileSystemInfo> selector);
  
  public static IEnumerable<TFileSystemInfo> EnumerateFileSystemInfosEx<TFileSystemInfo>(this DirectoryInfo startDirectoryInfo, int maxDepth, FileSystemTraversalOptions traversalOptions, Predicate<(FileSystemInfo, IReadOnlyList<DirectoryInfo>)>? predicate, Comparison<FileSystemInfo>? comparison, Func<FileSystemInfo, IReadOnlyList<DirectoryInfo>, TFileSystemInfo> selector);

  public static IEnumerable<TFileSystemInfo> EnumerateFileSystemInfosEx<TFileSystemInfo>(this DirectoryInfo startDirectoryInfo, string searchPattern, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, Predicate<(FileSystemInfo, IReadOnlyList<DirectoryInfo>)>? predicate, Comparison<FileSystemInfo>? comparison, Func<FileSystemInfo, IReadOnlyList<DirectoryInfo>, TFileSystemInfo> selector);
  
  public static IEnumerable<TFileSystemInfo> EnumerateFileSystemInfosEx<TFileSystemInfo>(this DirectoryInfo startDirectoryInfo, string searchPattern, int maxDepth, FileSystemTraversalOptions traversalOptions, Predicate<(FileSystemInfo, IReadOnlyList<DirectoryInfo>)>? predicate, Comparison<FileSystemInfo>? comparison, Func<FileSystemInfo, IReadOnlyList<DirectoryInfo>, TFileSystemInfo> selector);

  public static IEnumerable<TFileSystemInfo> EnumerateFileSystemInfosEx<TFileSystemInfo>(this DirectoryInfo startDirectoryInfo, Func<IReadOnlyList<DirectoryInfo>, string?> searchPatternSelector, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, Predicate<(FileSystemInfo fileSystemInfo, IReadOnlyList<DirectoryInfo> parentalDirectoryInfos)>? predicate, Comparison<FileSystemInfo>? comparison, Func<FileSystemInfo, IReadOnlyList<DirectoryInfo>, TFileSystemInfo> selector);

  public static IEnumerable<TFileSystemInfo> EnumerateFileSystemInfosEx<TFileSystemInfo>(this DirectoryInfo startDirectoryInfo, Func<IReadOnlyList<DirectoryInfo>, string?> searchPatternSelector, int maxDepth, FileSystemTraversalOptions traversalOptions, Predicate<(FileSystemInfo fileSystemInfo, IReadOnlyList<DirectoryInfo> parentalDirectoryInfos)>? predicate, Comparison<FileSystemInfo>? comparison, Func<FileSystemInfo, IReadOnlyList<DirectoryInfo>, TFileSystemInfo> selector);

  public static IEnumerable<TFileSystemInfo> EnumerateFileSystemInfosEx<TFileSystemInfo>(this DirectoryInfo startDirectoryInfo, FileSystemTraversalOptions traversalOptions, IPredicate<(FileSystemInfo, IReadOnlyList<DirectoryInfo>)>? predicate, IComparer<FileSystemInfo>? comparer, Func<FileSystemInfo, IReadOnlyList<DirectoryInfo>, TFileSystemInfo> selector);

  public static IEnumerable<TFileSystemInfo> EnumerateFileSystemInfosEx<TFileSystemInfo>(this DirectoryInfo startDirectoryInfo, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, IPredicate<(FileSystemInfo, IReadOnlyList<DirectoryInfo>)>? predicate, IComparer<FileSystemInfo>? comparer, Func<FileSystemInfo, IReadOnlyList<DirectoryInfo>, TFileSystemInfo> selector);

  public static IEnumerable<TFileSystemInfo> EnumerateFileSystemInfosEx<TFileSystemInfo>(this DirectoryInfo startDirectoryInfo, int maxDepth, FileSystemTraversalOptions traversalOptions, IPredicate<(FileSystemInfo, IReadOnlyList<DirectoryInfo>)>? predicate, IComparer<FileSystemInfo>? comparer, Func<FileSystemInfo, IReadOnlyList<DirectoryInfo>, TFileSystemInfo> selector);

  public static IEnumerable<TFileSystemInfo> EnumerateFileSystemInfosEx<TFileSystemInfo>(this DirectoryInfo startDirectoryInfo, string searchPattern, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, IPredicate<(FileSystemInfo, IReadOnlyList<DirectoryInfo>)>? predicate, IComparer<FileSystemInfo>? comparer, Func<FileSystemInfo, IReadOnlyList<DirectoryInfo>, TFileSystemInfo> selector);

  public static IEnumerable<TFileSystemInfo> EnumerateFileSystemInfosEx<TFileSystemInfo>(this DirectoryInfo startDirectoryInfo, string searchPattern, int maxDepth, FileSystemTraversalOptions traversalOptions, IPredicate<(FileSystemInfo, IReadOnlyList<DirectoryInfo>)>? predicate, IComparer<FileSystemInfo>? comparer, Func<FileSystemInfo, IReadOnlyList<DirectoryInfo>, TFileSystemInfo> selector);

  public static IEnumerable<TFileSystemInfo> EnumerateFileSystemInfosEx<TFileSystemInfo>(this DirectoryInfo startDirectoryInfo, Func<IReadOnlyList<DirectoryInfo>, string?> searchPatternSelector, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, IPredicate<(FileSystemInfo fileSystemInfo, IReadOnlyList<DirectoryInfo> parentalDirectoryInfos)>? predicate, IComparer<FileSystemInfo>? comparer, Func<FileSystemInfo, IReadOnlyList<DirectoryInfo>, TFileSystemInfo> selector);

  public static IEnumerable<TFileSystemInfo> EnumerateFileSystemInfosEx<TFileSystemInfo>(this DirectoryInfo startDirectoryInfo, Func<IReadOnlyList<DirectoryInfo>, string?> searchPatternSelector, int maxDepth, FileSystemTraversalOptions traversalOptions, IPredicate<(FileSystemInfo fileSystemInfo, IReadOnlyList<DirectoryInfo> parentalDirectoryInfos)>? predicate, IComparer<FileSystemInfo>? comparer, Func<FileSystemInfo, IReadOnlyList<DirectoryInfo>, TFileSystemInfo> selector);
  ```

  </details>

- **`GetFileSystemInfos`** methods - materialize enumerated filesystem objects into an array.

  <details><summary>Regular methods</summary>

  ``` csharp
  public static FileSystemInfo[] GetFileSystemInfos(this DirectoryInfo startDirectoryInfo, FileSystemTraversalOptions traversalOptions, Predicate<FileSystemInfo>? predicate, Comparison<FileSystemInfo>? comparison);

  public static FileSystemInfo[] GetFileSystemInfos(this DirectoryInfo startDirectoryInfo, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, Predicate<FileSystemInfo>? predicate, Comparison<FileSystemInfo>? comparison);

  public static FileSystemInfo[] GetFileSystemInfos(this DirectoryInfo startDirectoryInfo, int maxDepth, FileSystemTraversalOptions traversalOptions, Predicate<FileSystemInfo>? predicate, Comparison<FileSystemInfo>? comparison);

  public static FileSystemInfo[] GetFileSystemInfos(this DirectoryInfo startDirectoryInfo, string searchPattern, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, Predicate<FileSystemInfo>? predicate, Comparison<FileSystemInfo>? comparison);

  public static FileSystemInfo[] GetFileSystemInfos(this DirectoryInfo startDirectoryInfo, string searchPattern, int maxDepth, FileSystemTraversalOptions traversalOptions, Predicate<FileSystemInfo>? predicate, Comparison<FileSystemInfo>? comparison);

  public static FileSystemInfo[] GetFileSystemInfos(this DirectoryInfo startDirectoryInfo, Func<DirectoryInfo, string?> searchPatternSelector, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, Predicate<FileSystemInfo>? predicate, Comparison<FileSystemInfo>? comparison);

  public static FileSystemInfo[] GetFileSystemInfos(this DirectoryInfo startDirectoryInfo, Func<DirectoryInfo, string?> searchPatternSelector, int maxDepth, FileSystemTraversalOptions traversalOptions, Predicate<FileSystemInfo>? predicate, Comparison<FileSystemInfo>? comparison);

  public static FileSystemInfo[] GetFileSystemInfos(this DirectoryInfo startDirectoryInfo, FileSystemTraversalOptions traversalOptions, IPredicate<FileSystemInfo>? predicate, IComparer<FileSystemInfo>? comparer);

  public static FileSystemInfo[] GetFileSystemInfos(this DirectoryInfo startDirectoryInfo, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, IPredicate<FileSystemInfo>? predicate, IComparer<FileSystemInfo>? comparer);

  public static FileSystemInfo[] GetFileSystemInfos(this DirectoryInfo startDirectoryInfo, int maxDepth, FileSystemTraversalOptions traversalOptions, IPredicate<FileSystemInfo>? predicate, IComparer<FileSystemInfo>? comparer);

  public static FileSystemInfo[] GetFileSystemInfos(this DirectoryInfo startDirectoryInfo, string searchPattern, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, IPredicate<FileSystemInfo>? predicate, IComparer<FileSystemInfo>? comparer);

  public static FileSystemInfo[] GetFileSystemInfos(this DirectoryInfo startDirectoryInfo, string searchPattern, int maxDepth, FileSystemTraversalOptions traversalOptions, IPredicate<FileSystemInfo>? predicate, IComparer<FileSystemInfo>? comparer);

  public static FileSystemInfo[] GetFileSystemInfos(this DirectoryInfo startDirectoryInfo, Func<DirectoryInfo, string?> searchPatternSelector, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, IPredicate<FileSystemInfo>? predicate, IComparer<FileSystemInfo>? comparer);

  public static FileSystemInfo[] GetFileSystemInfos(this DirectoryInfo startDirectoryInfo, Func<DirectoryInfo, string?> searchPatternSelector, int maxDepth, FileSystemTraversalOptions traversalOptions, IPredicate<FileSystemInfo>? predicate, IComparer<FileSystemInfo>? comparer);
  ```

  </details>
  <details><summary>Regular methods with custom output</summary>

  ``` csharp
  public static TFileSystemInfo[] GetFileSystemInfos<TDirectoryInfo>(this DirectoryInfo startDirectoryInfo, FileSystemTraversalOptions traversalOptions, Predicate<FileSystemInfo>? predicate, Comparison<FileSystemInfo>? comparison, Func<FileSystemInfo, TFileSystemInfo> selector);

  public static TFileSystemInfo[] GetFileSystemInfos<TDirectoryInfo>(this DirectoryInfo startDirectoryInfo, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, Predicate<FileSystemInfo>? predicate, Comparison<FileSystemInfo>? comparison, Func<FileSystemInfo, TFileSystemInfo> selector);

  public static TFileSystemInfo[] GetFileSystemInfos<TDirectoryInfo>(this DirectoryInfo startDirectoryInfo, int maxDepth, FileSystemTraversalOptions traversalOptions, Predicate<FileSystemInfo>? predicate, Comparison<FileSystemInfo>? comparison, Func<FileSystemInfo, TFileSystemInfo> selector);

  public static TFileSystemInfo[] GetFileSystemInfos<TDirectoryInfo>(this DirectoryInfo startDirectoryInfo, string searchPattern, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, Predicate<FileSystemInfo>? predicate, Comparison<FileSystemInfo>? comparison, Func<FileSystemInfo, TFileSystemInfo> selector);

  public static TFileSystemInfo[] GetFileSystemInfos<TDirectoryInfo>(this DirectoryInfo startDirectoryInfo, string searchPattern, int maxDepth, FileSystemTraversalOptions traversalOptions, Predicate<FileSystemInfo>? predicate, Comparison<FileSystemInfo>? comparison, Func<FileSystemInfo, TFileSystemInfo> selector);

  public static TFileSystemInfo[] GetFileSystemInfos<TFileSystemInfo>(this DirectoryInfo startDirectoryInfo, Func<DirectoryInfo, string?> searchPatternSelector, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, Predicate<FileSystemInfo>? predicate, Comparison<FileSystemInfo>? comparison, Func<FileSystemInfo, TFileSystemInfo> selector);

  public static TFileSystemInfo[] GetFileSystemInfos<TFileSystemInfo>(this DirectoryInfo startDirectoryInfo, Func<DirectoryInfo, string?> searchPatternSelector, int maxDepth, FileSystemTraversalOptions traversalOptions, Predicate<FileSystemInfo>? predicate, Comparison<FileSystemInfo>? comparison, Func<FileSystemInfo, TFileSystemInfo> selector);

  public static TFileSystemInfo[] GetFileSystemInfos<TDirectoryInfo>(this DirectoryInfo startDirectoryInfo, FileSystemTraversalOptions traversalOptions, IPredicate<FileSystemInfo>? predicate, IComparer<FileSystemInfo>? comparer, Func<FileSystemInfo, TFileSystemInfo> selector);

  public static TFileSystemInfo[] GetFileSystemInfos<TDirectoryInfo>(this DirectoryInfo startDirectoryInfo, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, IPredicate<FileSystemInfo>? predicate, IComparer<FileSystemInfo>? comparer, Func<FileSystemInfo, TFileSystemInfo> selector);

  public static TFileSystemInfo[] GetFileSystemInfos<TDirectoryInfo>(this DirectoryInfo startDirectoryInfo, int maxDepth, FileSystemTraversalOptions traversalOptions, IPredicate<FileSystemInfo>? predicate, IComparer<FileSystemInfo>? comparer, Func<FileSystemInfo, TFileSystemInfo> selector);

  public static TFileSystemInfo[] GetFileSystemInfos<TDirectoryInfo>(this DirectoryInfo startDirectoryInfo, string searchPattern, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, IPredicate<FileSystemInfo>? predicate, IComparer<FileSystemInfo>? comparer, Func<FileSystemInfo, TFileSystemInfo> selector);

  public static TFileSystemInfo[] GetFileSystemInfos<TDirectoryInfo>(this DirectoryInfo startDirectoryInfo, string searchPattern, int maxDepth, FileSystemTraversalOptions traversalOptions, IPredicate<FileSystemInfo>? predicate, IComparer<FileSystemInfo>? comparer, Func<FileSystemInfo, TFileSystemInfo> selector);

  public static TFileSystemInfo[] GetFileSystemInfos<TFileSystemInfo>(this DirectoryInfo startDirectoryInfo, Func<DirectoryInfo, string?> searchPatternSelector, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, IPredicate<FileSystemInfo>? predicate, IComparer<FileSystemInfo>? comparer, Func<FileSystemInfo, TFileSystemInfo> selector);

  public static TFileSystemInfo[] GetFileSystemInfos<TFileSystemInfo>(this DirectoryInfo startDirectoryInfo, Func<DirectoryInfo, string?> searchPatternSelector, int maxDepth, FileSystemTraversalOptions traversalOptions, IPredicate<FileSystemInfo>? predicate, IComparer<FileSystemInfo>? comparer, Func<FileSystemInfo, TFileSystemInfo> selector);
  ```

  </details>
  <details><summary>Extended methods</summary>

  ``` csharp
  public static FileSystemInfo[] GetFileSystemInfosEx(this DirectoryInfo startDirectoryInfo, FileSystemTraversalOptions traversalOptions, Predicate<(FileSystemInfo, IReadOnlyList<DirectoryInfo>)>? predicate, Comparison<FileSystemInfo>? comparison);

  public static FileSystemInfo[] GetFileSystemInfosEx(this DirectoryInfo startDirectoryInfo, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, Predicate<(FileSystemInfo, IReadOnlyList<DirectoryInfo>)>? predicate, Comparison<FileSystemInfo>? comparison);

  public static FileSystemInfo[] GetFileSystemInfosEx(this DirectoryInfo startDirectoryInfo, int maxDepth, FileSystemTraversalOptions traversalOptions, Predicate<(FileSystemInfo, IReadOnlyList<DirectoryInfo>)>? predicate, Comparison<FileSystemInfo>? comparison);

  public static FileSystemInfo[] GetFileSystemInfosEx(this DirectoryInfo startDirectoryInfo, string searchPattern, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, Predicate<(FileSystemInfo, IReadOnlyList<DirectoryInfo>)>? predicate, Comparison<FileSystemInfo>? comparison);

  public static FileSystemInfo[] GetFileSystemInfosEx(this DirectoryInfo startDirectoryInfo, string searchPattern, int maxDepth, FileSystemTraversalOptions traversalOptions, Predicate<(FileSystemInfo, IReadOnlyList<DirectoryInfo>)>? predicate, Comparison<FileSystemInfo>? comparison);

  public static FileSystemInfo[] GetFileSystemInfosEx(this DirectoryInfo startDirectoryInfo, Func<IReadOnlyList<DirectoryInfo>, string?> searchPatternSelector, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, Predicate<(FileSystemInfo fileSystemInfo, IReadOnlyList<DirectoryInfo> parentalDirectoryInfos)>? predicate, Comparison<FileSystemInfo>? comparison);

  public static FileSystemInfo[] GetFileSystemInfosEx(this DirectoryInfo startDirectoryInfo, Func<IReadOnlyList<DirectoryInfo>, string?> searchPatternSelector, int maxDepth, FileSystemTraversalOptions traversalOptions, Predicate<(FileSystemInfo fileSystemInfo, IReadOnlyList<DirectoryInfo> parentalDirectoryInfos)>? predicate, Comparison<FileSystemInfo>? comparison);

  public static FileSystemInfo[] GetFileSystemInfosEx(this DirectoryInfo startDirectoryInfo, FileSystemTraversalOptions traversalOptions, IPredicate<(FileSystemInfo, IReadOnlyList<DirectoryInfo>)>? predicate, IComparer<FileSystemInfo>? comparer);

  public static FileSystemInfo[] GetFileSystemInfosEx(this DirectoryInfo startDirectoryInfo, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, IPredicate<(FileSystemInfo, IReadOnlyList<DirectoryInfo>)>? predicate, IComparer<FileSystemInfo>? comparer);

  public static FileSystemInfo[] GetFileSystemInfosEx(this DirectoryInfo startDirectoryInfo, int maxDepth, FileSystemTraversalOptions traversalOptions, IPredicate<(FileSystemInfo, IReadOnlyList<DirectoryInfo>)>? predicate, IComparer<FileSystemInfo>? comparer);

  public static FileSystemInfo[] GetFileSystemInfosEx(this DirectoryInfo startDirectoryInfo, string searchPattern, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, IPredicate<(FileSystemInfo, IReadOnlyList<DirectoryInfo>)>? predicate, IComparer<FileSystemInfo>? comparer);

  public static FileSystemInfo[] GetFileSystemInfosEx(this DirectoryInfo startDirectoryInfo, string searchPattern, int maxDepth, FileSystemTraversalOptions traversalOptions, IPredicate<(FileSystemInfo, IReadOnlyList<DirectoryInfo>)>? predicate, IComparer<FileSystemInfo>? comparer);

  public static FileSystemInfo[] GetFileSystemInfosEx(this DirectoryInfo startDirectoryInfo, Func<IReadOnlyList<DirectoryInfo>, string?> searchPatternSelector, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, IPredicate<(FileSystemInfo fileSystemInfo, IReadOnlyList<DirectoryInfo> parentalDirectoryInfos)>? predicate, IComparer<FileSystemInfo>? comparer);

  public static FileSystemInfo[] GetFileSystemInfosEx(this DirectoryInfo startDirectoryInfo, Func<IReadOnlyList<DirectoryInfo>, string?> searchPatternSelector, int maxDepth, FileSystemTraversalOptions traversalOptions, IPredicate<(FileSystemInfo fileSystemInfo, IReadOnlyList<DirectoryInfo> parentalDirectoryInfos)>? predicate, IComparer<FileSystemInfo>? comparer);
  ```

  </details>
  <details><summary>Extended methods with custom output</summary>

  ``` csharp
  public static TFileSystemInfo[] GetFileSystemInfosEx<TFileSystemInfo>(this DirectoryInfo startDirectoryInfo, FileSystemTraversalOptions traversalOptions, Predicate<(FileSystemInfo, IReadOnlyList<DirectoryInfo>)>? predicate, Comparison<FileSystemInfo>? comparison, Func<FileSystemInfo, IReadOnlyList<DirectoryInfo>, TFileSystemInfo> selector);

  public static TFileSystemInfo[] GetFileSystemInfosEx<TFileSystemInfo>(this DirectoryInfo startDirectoryInfo, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, Predicate<(FileSystemInfo, IReadOnlyList<DirectoryInfo>)>? predicate, Comparison<FileSystemInfo>? comparison, Func<FileSystemInfo, IReadOnlyList<DirectoryInfo>, TFileSystemInfo> selector);

  public static TFileSystemInfo[] GetFileSystemInfosEx<TFileSystemInfo>(this DirectoryInfo startDirectoryInfo, int maxDepth, FileSystemTraversalOptions traversalOptions, Predicate<(FileSystemInfo, IReadOnlyList<DirectoryInfo>)>? predicate, Comparison<FileSystemInfo>? comparison, Func<FileSystemInfo, IReadOnlyList<DirectoryInfo>, TFileSystemInfo> selector);

  public static TFileSystemInfo[] GetFileSystemInfosEx<TFileSystemInfo>(this DirectoryInfo startDirectoryInfo, string searchPattern, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, Predicate<(FileSystemInfo, IReadOnlyList<DirectoryInfo>)>? predicate, Comparison<FileSystemInfo>? comparison, Func<FileSystemInfo, IReadOnlyList<DirectoryInfo>, TFileSystemInfo> selector);

  public static TFileSystemInfo[] GetFileSystemInfosEx<TFileSystemInfo>(this DirectoryInfo startDirectoryInfo, string searchPattern, int maxDepth, FileSystemTraversalOptions traversalOptions, Predicate<(FileSystemInfo, IReadOnlyList<DirectoryInfo>)>? predicate, Comparison<FileSystemInfo>? comparison, Func<FileSystemInfo, IReadOnlyList<DirectoryInfo>, TFileSystemInfo> selector);

  public static TFileSystemInfo[] GetFileSystemInfosEx<TFileSystemInfo>(this DirectoryInfo startDirectoryInfo, Func<IReadOnlyList<DirectoryInfo>, string?> searchPatternSelector, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, Predicate<(FileSystemInfo fileSystemInfo, IReadOnlyList<DirectoryInfo> parentalDirectoryInfos)>? predicate, Comparison<FileSystemInfo>? comparison, Func<FileSystemInfo, IReadOnlyList<DirectoryInfo>, TFileSystemInfo> selector);

  public static TFileSystemInfo[] GetFileSystemInfosEx<TFileSystemInfo>(this DirectoryInfo startDirectoryInfo, Func<IReadOnlyList<DirectoryInfo>, string?> searchPatternSelector, int maxDepth, FileSystemTraversalOptions traversalOptions, Predicate<(FileSystemInfo fileSystemInfo, IReadOnlyList<DirectoryInfo> parentalDirectoryInfos)>? predicate, Comparison<FileSystemInfo>? comparison, Func<FileSystemInfo, IReadOnlyList<DirectoryInfo>, TFileSystemInfo> selector);

  public static TFileSystemInfo[] GetFileSystemInfosEx<TFileSystemInfo>(this DirectoryInfo startDirectoryInfo, FileSystemTraversalOptions traversalOptions, IPredicate<(FileSystemInfo, IReadOnlyList<DirectoryInfo>)>? predicate, IComparer<FileSystemInfo>? comparer, Func<FileSystemInfo, IReadOnlyList<DirectoryInfo>, TFileSystemInfo> selector);

  public static TFileSystemInfo[] GetFileSystemInfosEx<TFileSystemInfo>(this DirectoryInfo startDirectoryInfo, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, IPredicate<(FileSystemInfo, IReadOnlyList<DirectoryInfo>)>? predicate, IComparer<FileSystemInfo>? comparer, Func<FileSystemInfo, IReadOnlyList<DirectoryInfo>, TFileSystemInfo> selector);

  public static TFileSystemInfo[] GetFileSystemInfosEx<TFileSystemInfo>(this DirectoryInfo startDirectoryInfo, int maxDepth, FileSystemTraversalOptions traversalOptions, IPredicate<(FileSystemInfo, IReadOnlyList<DirectoryInfo>)>? predicate, IComparer<FileSystemInfo>? comparer, Func<FileSystemInfo, IReadOnlyList<DirectoryInfo>, TFileSystemInfo> selector);

  public static TFileSystemInfo[] GetFileSystemInfosEx<TFileSystemInfo>(this DirectoryInfo startDirectoryInfo, string searchPattern, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, IPredicate<(FileSystemInfo, IReadOnlyList<DirectoryInfo>)>? predicate, IComparer<FileSystemInfo>? comparer, Func<FileSystemInfo, IReadOnlyList<DirectoryInfo>, TFileSystemInfo> selector);

  public static TFileSystemInfo[] GetFileSystemInfosEx<TFileSystemInfo>(this DirectoryInfo startDirectoryInfo, string searchPattern, int maxDepth, FileSystemTraversalOptions traversalOptions, IPredicate<(FileSystemInfo, IReadOnlyList<DirectoryInfo>)>? predicate, IComparer<FileSystemInfo>? comparer, Func<FileSystemInfo, IReadOnlyList<DirectoryInfo>, TFileSystemInfo> selector);

  public static TFileSystemInfo[] GetFileSystemInfosEx<TFileSystemInfo>(this DirectoryInfo startDirectoryInfo, Func<IReadOnlyList<DirectoryInfo>, string?> searchPatternSelector, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, IPredicate<(FileSystemInfo fileSystemInfo, IReadOnlyList<DirectoryInfo> parentalDirectoryInfos)>? predicate, IComparer<FileSystemInfo>? comparer, Func<FileSystemInfo, IReadOnlyList<DirectoryInfo>, TFileSystemInfo> selector);

  public static TFileSystemInfo[] GetFileSystemInfosEx<TFileSystemInfo>(this DirectoryInfo startDirectoryInfo, Func<IReadOnlyList<DirectoryInfo>, string?> searchPatternSelector, int maxDepth, FileSystemTraversalOptions traversalOptions, IPredicate<(FileSystemInfo fileSystemInfo, IReadOnlyList<DirectoryInfo> parentalDirectoryInfos)>? predicate, IComparer<FileSystemInfo>? comparer, Func<FileSystemInfo, IReadOnlyList<DirectoryInfo>, TFileSystemInfo> selector);
  ```

  </details>

- **`EnumerateDirectories`** methods - enumerate directory objects.

  <details><summary>Regular methods</summary>

  ``` csharp
  public static IEnumerable<DirectoryInfo> EnumerateDirectories(this DirectoryInfo startDirectoryInfo, FileSystemTraversalOptions traversalOptions, Predicate<DirectoryInfo>? predicate, Comparison<DirectoryInfo>? comparison);

  public static IEnumerable<DirectoryInfo> EnumerateDirectories(this DirectoryInfo startDirectoryInfo, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, Predicate<DirectoryInfo>? predicate, Comparison<DirectoryInfo>? comparison);

  public static IEnumerable<DirectoryInfo> EnumerateDirectories(this DirectoryInfo startDirectoryInfo, int maxDepth, FileSystemTraversalOptions traversalOptions, Predicate<DirectoryInfo>? predicate, Comparison<DirectoryInfo>? comparison);

  public static IEnumerable<DirectoryInfo> EnumerateDirectories(this DirectoryInfo startDirectoryInfo, string searchPattern, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, Predicate<DirectoryInfo>? predicate, Comparison<DirectoryInfo>? comparison);

  public static IEnumerable<DirectoryInfo> EnumerateDirectories(this DirectoryInfo startDirectoryInfo, string searchPattern, int maxDepth, FileSystemTraversalOptions traversalOptions, Predicate<DirectoryInfo>? predicate, Comparison<DirectoryInfo>? comparison);

  public static IEnumerable<DirectoryInfo> EnumerateDirectories(this DirectoryInfo startDirectoryInfo, Func<DirectoryInfo, string?> searchPatternSelector, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, Predicate<DirectoryInfo>? predicate, Comparison<DirectoryInfo>? comparison);

  public static IEnumerable<DirectoryInfo> EnumerateDirectories(this DirectoryInfo startDirectoryInfo, Func<DirectoryInfo, string?> searchPatternSelector, int maxDepth, FileSystemTraversalOptions traversalOptions, Predicate<DirectoryInfo>? predicate, Comparison<DirectoryInfo>? comparison);

  public static IEnumerable<DirectoryInfo> EnumerateDirectories(this DirectoryInfo startDirectoryInfo, FileSystemTraversalOptions traversalOptions, IPredicate<DirectoryInfo>? predicate, IComparer<DirectoryInfo>? comparer);

  public static IEnumerable<DirectoryInfo> EnumerateDirectories(this DirectoryInfo startDirectoryInfo, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, IPredicate<DirectoryInfo>? predicate, IComparer<DirectoryInfo>? comparer);

  public static IEnumerable<DirectoryInfo> EnumerateDirectories(this DirectoryInfo startDirectoryInfo, int maxDepth, FileSystemTraversalOptions traversalOptions, IPredicate<DirectoryInfo>? predicate, IComparer<DirectoryInfo>? comparer);

  public static IEnumerable<DirectoryInfo> EnumerateDirectories(this DirectoryInfo startDirectoryInfo, string searchPattern, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, IPredicate<DirectoryInfo>? predicate, IComparer<DirectoryInfo>? comparer);

  public static IEnumerable<DirectoryInfo> EnumerateDirectories(this DirectoryInfo startDirectoryInfo, string searchPattern, int maxDepth, FileSystemTraversalOptions traversalOptions, IPredicate<DirectoryInfo>? predicate, IComparer<DirectoryInfo>? comparer);

  public static IEnumerable<DirectoryInfo> EnumerateDirectories(this DirectoryInfo startDirectoryInfo, Func<DirectoryInfo, string?> searchPatternSelector, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, IPredicate<DirectoryInfo>? predicate, IComparer<DirectoryInfo>? comparer);

  public static IEnumerable<DirectoryInfo> EnumerateDirectories(this DirectoryInfo startDirectoryInfo, Func<DirectoryInfo, string?> searchPatternSelector, int maxDepth, FileSystemTraversalOptions traversalOptions, IPredicate<DirectoryInfo>? predicate, IComparer<DirectoryInfo>? comparer);
  ```

  </details>
  <details><summary>Regular methods with custom output</summary>

  ``` csharp
  public static IEnumerable<TDirectoryInfo> EnumerateDirectories<TDirectoryInfo>(this DirectoryInfo startDirectoryInfo, FileSystemTraversalOptions traversalOptions, Predicate<DirectoryInfo>? predicate, Comparison<DirectoryInfo>? comparison, Func<DirectoryInfo, TDirectoryInfo> selector);

  public static IEnumerable<TDirectoryInfo> EnumerateDirectories<TDirectoryInfo>(this DirectoryInfo startDirectoryInfo, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, Predicate<DirectoryInfo>? predicate, Comparison<DirectoryInfo>? comparison, Func<DirectoryInfo, TDirectoryInfo> selector);

  public static IEnumerable<TDirectoryInfo> EnumerateDirectories<TDirectoryInfo>(this DirectoryInfo startDirectoryInfo, int maxDepth, FileSystemTraversalOptions traversalOptions, Predicate<DirectoryInfo>? predicate, Comparison<DirectoryInfo>? comparison, Func<DirectoryInfo, TDirectoryInfo> selector);

  public static IEnumerable<TDirectoryInfo> EnumerateDirectories<TDirectoryInfo>(this DirectoryInfo startDirectoryInfo, string searchPattern, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, Predicate<DirectoryInfo>? predicate, Comparison<DirectoryInfo>? comparison, Func<DirectoryInfo, TDirectoryInfo> selector);

  public static IEnumerable<TDirectoryInfo> EnumerateDirectories<TDirectoryInfo>(this DirectoryInfo startDirectoryInfo, string searchPattern, int maxDepth, FileSystemTraversalOptions traversalOptions, Predicate<DirectoryInfo>? predicate, Comparison<DirectoryInfo>? comparison, Func<DirectoryInfo, TDirectoryInfo> selector);

  public static IEnumerable<TDirectoryInfo> EnumerateDirectories<TDirectoryInfo>(this DirectoryInfo startDirectoryInfo, Func<DirectoryInfo, string?> searchPatternSelector, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, Predicate<DirectoryInfo>? predicate, Comparison<DirectoryInfo>? comparison, Func<DirectoryInfo, TDirectoryInfo> selector);

  public static IEnumerable<TDirectoryInfo> EnumerateDirectories<TDirectoryInfo>(this DirectoryInfo startDirectoryInfo, Func<DirectoryInfo, string?> searchPatternSelector, int maxDepth, FileSystemTraversalOptions traversalOptions, Predicate<DirectoryInfo>? predicate, Comparison<DirectoryInfo>? comparison, Func<DirectoryInfo, TDirectoryInfo> selector);

  public static IEnumerable<TDirectoryInfo> EnumerateDirectories<TDirectoryInfo>(this DirectoryInfo startDirectoryInfo, FileSystemTraversalOptions traversalOptions, IPredicate<DirectoryInfo>? predicate, IComparer<DirectoryInfo>? comparer, Func<DirectoryInfo, TDirectoryInfo> selector);

  public static IEnumerable<TDirectoryInfo> EnumerateDirectories<TDirectoryInfo>(this DirectoryInfo startDirectoryInfo, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, IPredicate<DirectoryInfo>? predicate, IComparer<DirectoryInfo>? comparer, Func<DirectoryInfo, TDirectoryInfo> selector);

  public static IEnumerable<TDirectoryInfo> EnumerateDirectories<TDirectoryInfo>(this DirectoryInfo startDirectoryInfo, int maxDepth, FileSystemTraversalOptions traversalOptions, IPredicate<DirectoryInfo>? predicate, IComparer<DirectoryInfo>? comparer, Func<DirectoryInfo, TDirectoryInfo> selector);

  public static IEnumerable<TDirectoryInfo> EnumerateDirectories<TDirectoryInfo>(this DirectoryInfo startDirectoryInfo, string searchPattern, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, IPredicate<DirectoryInfo>? predicate, IComparer<DirectoryInfo>? comparer, Func<DirectoryInfo, TDirectoryInfo> selector);

  public static IEnumerable<TDirectoryInfo> EnumerateDirectories<TDirectoryInfo>(this DirectoryInfo startDirectoryInfo, string searchPattern, int maxDepth, FileSystemTraversalOptions traversalOptions, IPredicate<DirectoryInfo>? predicate, IComparer<DirectoryInfo>? comparer, Func<DirectoryInfo, TDirectoryInfo> selector);

  public static IEnumerable<TDirectoryInfo> EnumerateDirectories<TDirectoryInfo>(this DirectoryInfo startDirectoryInfo, Func<DirectoryInfo, string?> searchPatternSelector, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, IPredicate<DirectoryInfo>? predicate, IComparer<DirectoryInfo>? comparer, Func<DirectoryInfo, TDirectoryInfo> selector);

  public static IEnumerable<TDirectoryInfo> EnumerateDirectories<TDirectoryInfo>(this DirectoryInfo startDirectoryInfo, Func<DirectoryInfo, string?> searchPatternSelector, int maxDepth, FileSystemTraversalOptions traversalOptions, IPredicate<DirectoryInfo>? predicate, IComparer<DirectoryInfo>? comparer, Func<DirectoryInfo, TDirectoryInfo> selector);
  ```

  </details>
  <details><summary>Extended methods</summary>

  ``` csharp
  public static IEnumerable<DirectoryInfo> EnumerateDirectoriesEx(this DirectoryInfo startDirectoryInfo, FileSystemTraversalOptions traversalOptions, Predicate<(DirectoryInfo, IReadOnlyList<DirectoryInfo>)>? predicate, Comparison<DirectoryInfo>? comparison);

  public static IEnumerable<DirectoryInfo> EnumerateDirectoriesEx(this DirectoryInfo startDirectoryInfo, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, Predicate<(DirectoryInfo, IReadOnlyList<DirectoryInfo>)>? predicate, Comparison<DirectoryInfo>? comparison);

  public static IEnumerable<DirectoryInfo> EnumerateDirectoriesEx(this DirectoryInfo startDirectoryInfo, int maxDepth, FileSystemTraversalOptions traversalOptions, Predicate<(DirectoryInfo, IReadOnlyList<DirectoryInfo>)>? predicate, Comparison<DirectoryInfo>? comparison);

  public static IEnumerable<DirectoryInfo> EnumerateDirectoriesEx(this DirectoryInfo startDirectoryInfo, string searchPattern, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, Predicate<(DirectoryInfo, IReadOnlyList<DirectoryInfo>)>? predicate, Comparison<DirectoryInfo>? comparison);

  public static IEnumerable<DirectoryInfo> EnumerateDirectoriesEx(this DirectoryInfo startDirectoryInfo, string searchPattern, int maxDepth, FileSystemTraversalOptions traversalOptions, Predicate<(DirectoryInfo, IReadOnlyList<DirectoryInfo>)>? predicate, Comparison<DirectoryInfo>? comparison);

  public static IEnumerable<DirectoryInfo> EnumerateDirectoriesEx(this DirectoryInfo startDirectoryInfo, Func<IReadOnlyList<DirectoryInfo>, string?> searchPatternSelector, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, Predicate<(DirectoryInfo directoryInfo, IReadOnlyList<DirectoryInfo> parentalDirectoryInfos)>? predicate, Comparison<DirectoryInfo>? comparison);

  public static IEnumerable<DirectoryInfo> EnumerateDirectoriesEx(this DirectoryInfo startDirectoryInfo, Func<IReadOnlyList<DirectoryInfo>, string?> searchPatternSelector, int maxDepth, FileSystemTraversalOptions traversalOptions, Predicate<(DirectoryInfo directoryInfo, IReadOnlyList<DirectoryInfo> parentalDirectoryInfos)>? predicate, Comparison<DirectoryInfo>? comparison);

  public static IEnumerable<DirectoryInfo> EnumerateDirectoriesEx(this DirectoryInfo startDirectoryInfo, FileSystemTraversalOptions traversalOptions, IPredicate<(DirectoryInfo, IReadOnlyList<DirectoryInfo>)>? predicate, IComparer<DirectoryInfo>? comparer);

  public static IEnumerable<DirectoryInfo> EnumerateDirectoriesEx(this DirectoryInfo startDirectoryInfo, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, IPredicate<(DirectoryInfo, IReadOnlyList<DirectoryInfo>)>? predicate, IComparer<DirectoryInfo>? comparer);

  public static IEnumerable<DirectoryInfo> EnumerateDirectoriesEx(this DirectoryInfo startDirectoryInfo, int maxDepth, FileSystemTraversalOptions traversalOptions, IPredicate<(DirectoryInfo, IReadOnlyList<DirectoryInfo>)>? predicate, IComparer<DirectoryInfo>? comparer);

  public static IEnumerable<DirectoryInfo> EnumerateDirectoriesEx(this DirectoryInfo startDirectoryInfo, string searchPattern, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, IPredicate<(DirectoryInfo, IReadOnlyList<DirectoryInfo>)>? predicate, IComparer<DirectoryInfo>? comparer);

  public static IEnumerable<DirectoryInfo> EnumerateDirectoriesEx(this DirectoryInfo startDirectoryInfo, string searchPattern, int maxDepth, FileSystemTraversalOptions traversalOptions, IPredicate<(DirectoryInfo, IReadOnlyList<DirectoryInfo>)>? predicate, IComparer<DirectoryInfo>? comparer);

  public static IEnumerable<DirectoryInfo> EnumerateDirectoriesEx(this DirectoryInfo startDirectoryInfo, Func<IReadOnlyList<DirectoryInfo>, string?> searchPatternSelector, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, IPredicate<(DirectoryInfo directoryInfo, IReadOnlyList<DirectoryInfo> parentalDirectoryInfos)>? predicate, IComparer<DirectoryInfo>? comparer);

  public static IEnumerable<DirectoryInfo> EnumerateDirectoriesEx(this DirectoryInfo startDirectoryInfo, Func<IReadOnlyList<DirectoryInfo>, string?> searchPatternSelector, int maxDepth, FileSystemTraversalOptions traversalOptions, IPredicate<(DirectoryInfo directoryInfo, IReadOnlyList<DirectoryInfo> parentalDirectoryInfos)>? predicate, IComparer<DirectoryInfo>? comparer);

  ```

  </details>
  <details><summary>Extended methods with custom output</summary>

  ``` csharp
  public static IEnumerable<TDirectoryInfo> EnumerateDirectoriesEx<TDirectoryInfo>(this DirectoryInfo startDirectoryInfo, FileSystemTraversalOptions traversalOptions, Predicate<(DirectoryInfo, IReadOnlyList<DirectoryInfo>)>? predicate, Comparison<DirectoryInfo>? comparison, Func<DirectoryInfo, IReadOnlyList<DirectoryInfo>, TDirectoryInfo> selector);

  public static IEnumerable<TDirectoryInfo> EnumerateDirectoriesEx<TDirectoryInfo>(this DirectoryInfo startDirectoryInfo, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, Predicate<(DirectoryInfo, IReadOnlyList<DirectoryInfo>)>? predicate, Comparison<DirectoryInfo>? comparison, Func<DirectoryInfo, IReadOnlyList<DirectoryInfo>, TDirectoryInfo> selector);

  public static IEnumerable<TDirectoryInfo> EnumerateDirectoriesEx<TDirectoryInfo>(this DirectoryInfo startDirectoryInfo, int maxDepth, FileSystemTraversalOptions traversalOptions, Predicate<(DirectoryInfo, IReadOnlyList<DirectoryInfo>)>? predicate, Comparison<DirectoryInfo>? comparison, Func<DirectoryInfo, IReadOnlyList<DirectoryInfo>, TDirectoryInfo> selector);

  public static IEnumerable<TDirectoryInfo> EnumerateDirectoriesEx<TDirectoryInfo>(this DirectoryInfo startDirectoryInfo, string searchPattern, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, Predicate<(DirectoryInfo, IReadOnlyList<DirectoryInfo>)>? predicate, Comparison<DirectoryInfo>? comparison, Func<DirectoryInfo, IReadOnlyList<DirectoryInfo>, TDirectoryInfo> selector);

  public static IEnumerable<TDirectoryInfo> EnumerateDirectoriesEx<TDirectoryInfo>(this DirectoryInfo startDirectoryInfo, string searchPattern, int maxDepth, FileSystemTraversalOptions traversalOptions, Predicate<(DirectoryInfo, IReadOnlyList<DirectoryInfo>)>? predicate, Comparison<DirectoryInfo>? comparison, Func<DirectoryInfo, IReadOnlyList<DirectoryInfo>, TDirectoryInfo> selector);

  public static IEnumerable<TDirectoryInfo> EnumerateDirectoriesEx<TDirectoryInfo>(this DirectoryInfo startDirectoryInfo, Func<IReadOnlyList<DirectoryInfo>, string?> searchPatternSelector, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, Predicate<(DirectoryInfo directoryInfo, IReadOnlyList<DirectoryInfo> parentalDirectoryInfos)>? predicate, Comparison<DirectoryInfo>? comparison, Func<DirectoryInfo, IReadOnlyList<DirectoryInfo>, TDirectoryInfo> selector);

  public static IEnumerable<TDirectoryInfo> EnumerateDirectoriesEx<TDirectoryInfo>(this DirectoryInfo startDirectoryInfo, Func<IReadOnlyList<DirectoryInfo>, string?> searchPatternSelector, int maxDepth, FileSystemTraversalOptions traversalOptions, Predicate<(DirectoryInfo directoryInfo, IReadOnlyList<DirectoryInfo> parentalDirectoryInfos)>? predicate, Comparison<DirectoryInfo>? comparison, Func<DirectoryInfo, IReadOnlyList<DirectoryInfo>, TDirectoryInfo> selector);

  public static IEnumerable<TDirectoryInfo> EnumerateDirectoriesEx<TDirectoryInfo>(this DirectoryInfo startDirectoryInfo, FileSystemTraversalOptions traversalOptions, IPredicate<(DirectoryInfo, IReadOnlyList<DirectoryInfo>)>? predicate, IComparer<DirectoryInfo>? comparer, Func<DirectoryInfo, IReadOnlyList<DirectoryInfo>, TDirectoryInfo> selector);

  public static IEnumerable<TDirectoryInfo> EnumerateDirectoriesEx<TDirectoryInfo>(this DirectoryInfo startDirectoryInfo, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, IPredicate<(DirectoryInfo, IReadOnlyList<DirectoryInfo>)>? predicate, IComparer<DirectoryInfo>? comparer, Func<DirectoryInfo, IReadOnlyList<DirectoryInfo>, TDirectoryInfo> selector);

  public static IEnumerable<TDirectoryInfo> EnumerateDirectoriesEx<TDirectoryInfo>(this DirectoryInfo startDirectoryInfo, int maxDepth, FileSystemTraversalOptions traversalOptions, IPredicate<(DirectoryInfo, IReadOnlyList<DirectoryInfo>)>? predicate, IComparer<DirectoryInfo>? comparer, Func<DirectoryInfo, IReadOnlyList<DirectoryInfo>, TDirectoryInfo> selector);

  public static IEnumerable<TDirectoryInfo> EnumerateDirectoriesEx<TDirectoryInfo>(this DirectoryInfo startDirectoryInfo, string searchPattern, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, IPredicate<(DirectoryInfo, IReadOnlyList<DirectoryInfo>)>? predicate, IComparer<DirectoryInfo>? comparer, Func<DirectoryInfo, IReadOnlyList<DirectoryInfo>, TDirectoryInfo> selector);

  public static IEnumerable<TDirectoryInfo> EnumerateDirectoriesEx<TDirectoryInfo>(this DirectoryInfo startDirectoryInfo, string searchPattern, int maxDepth, FileSystemTraversalOptions traversalOptions, IPredicate<(DirectoryInfo, IReadOnlyList<DirectoryInfo>)>? predicate, IComparer<DirectoryInfo>? comparer, Func<DirectoryInfo, IReadOnlyList<DirectoryInfo>, TDirectoryInfo> selector);

  public static IEnumerable<TDirectoryInfo> EnumerateDirectoriesEx<TDirectoryInfo>(this DirectoryInfo startDirectoryInfo, Func<IReadOnlyList<DirectoryInfo>, string?> searchPatternSelector, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, IPredicate<(DirectoryInfo directoryInfo, IReadOnlyList<DirectoryInfo> parentalDirectoryInfos)>? predicate, IComparer<DirectoryInfo>? comparer, Func<DirectoryInfo, IReadOnlyList<DirectoryInfo>, TDirectoryInfo> selector);

  public static IEnumerable<TDirectoryInfo> EnumerateDirectoriesEx<TDirectoryInfo>(this DirectoryInfo startDirectoryInfo, Func<IReadOnlyList<DirectoryInfo>, string?> searchPatternSelector, int maxDepth, FileSystemTraversalOptions traversalOptions, IPredicate<(DirectoryInfo directoryInfo, IReadOnlyList<DirectoryInfo> parentalDirectoryInfos)>? predicate, IComparer<DirectoryInfo>? comparer, Func<DirectoryInfo, IReadOnlyList<DirectoryInfo>, TDirectoryInfo> selector);
  ```

  </details>

- **`GetDirectories`** methods - materialize enumerated directory objects into an array.

  <details><summary>Regular methods</summary>

  ``` csharp
  public static DirectoryInfo[] GetDirectories(this DirectoryInfo startDirectoryInfo, FileSystemTraversalOptions traversalOptions, Predicate<DirectoryInfo>? predicate, Comparison<DirectoryInfo>? comparison);

  public static DirectoryInfo[] GetDirectories(this DirectoryInfo startDirectoryInfo, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, Predicate<DirectoryInfo>? predicate, Comparison<DirectoryInfo>? comparison);

  public static DirectoryInfo[] GetDirectories(this DirectoryInfo startDirectoryInfo, int maxDepth, FileSystemTraversalOptions traversalOptions, Predicate<DirectoryInfo>? predicate, Comparison<DirectoryInfo>? comparison);

  public static DirectoryInfo[] GetDirectories(this DirectoryInfo startDirectoryInfo, string searchPattern, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, Predicate<DirectoryInfo>? predicate, Comparison<DirectoryInfo>? comparison);

  public static DirectoryInfo[] GetDirectories(this DirectoryInfo startDirectoryInfo, string searchPattern, int maxDepth, FileSystemTraversalOptions traversalOptions, Predicate<DirectoryInfo>? predicate, Comparison<DirectoryInfo>? comparison);

  public static DirectoryInfo[] GetDirectories(this DirectoryInfo startDirectoryInfo, Func<DirectoryInfo, string?> searchPatternSelector, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, Predicate<DirectoryInfo>? predicate, Comparison<DirectoryInfo>? comparison);

  public static DirectoryInfo[] GetDirectories(this DirectoryInfo startDirectoryInfo, Func<DirectoryInfo, string?> searchPatternSelector, int maxDepth, FileSystemTraversalOptions traversalOptions, Predicate<DirectoryInfo>? predicate, Comparison<DirectoryInfo>? comparison);

  public static DirectoryInfo[] GetDirectories(this DirectoryInfo startDirectoryInfo, FileSystemTraversalOptions traversalOptions, IPredicate<DirectoryInfo>? predicate, IComparer<DirectoryInfo>? comparer);

  public static DirectoryInfo[] GetDirectories(this DirectoryInfo startDirectoryInfo, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, IPredicate<DirectoryInfo>? predicate, IComparer<DirectoryInfo>? comparer);

  public static DirectoryInfo[] GetDirectories(this DirectoryInfo startDirectoryInfo, int maxDepth, FileSystemTraversalOptions traversalOptions, IPredicate<DirectoryInfo>? predicate, IComparer<DirectoryInfo>? comparer);

  public static DirectoryInfo[] GetDirectories(this DirectoryInfo startDirectoryInfo, string searchPattern, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, IPredicate<DirectoryInfo>? predicate, IComparer<DirectoryInfo>? comparer);

  public static DirectoryInfo[] GetDirectories(this DirectoryInfo startDirectoryInfo, string searchPattern, int maxDepth, FileSystemTraversalOptions traversalOptions, IPredicate<DirectoryInfo>? predicate, IComparer<DirectoryInfo>? comparer);

  public static DirectoryInfo[] GetDirectories(this DirectoryInfo startDirectoryInfo, Func<DirectoryInfo, string?> searchPatternSelector, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, IPredicate<DirectoryInfo>? predicate, IComparer<DirectoryInfo>? comparer);

  public static DirectoryInfo[] GetDirectories(this DirectoryInfo startDirectoryInfo, Func<DirectoryInfo, string?> searchPatternSelector, int maxDepth, FileSystemTraversalOptions traversalOptions, IPredicate<DirectoryInfo>? predicate, IComparer<DirectoryInfo>? comparer);
  ```

  </details>
  <details><summary>Regular methods with custom output</summary>

  ``` csharp
  public static TDirectoryInfo[] GetDirectories<TDirectoryInfo>(this DirectoryInfo startDirectoryInfo, FileSystemTraversalOptions traversalOptions, Predicate<DirectoryInfo>? predicate, Comparison<DirectoryInfo>? comparison, Func<DirectoryInfo, TDirectoryInfo> selector);

  public static TDirectoryInfo[] GetDirectories<TDirectoryInfo>(this DirectoryInfo startDirectoryInfo, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, Predicate<DirectoryInfo>? predicate, Comparison<DirectoryInfo>? comparison, Func<DirectoryInfo, TDirectoryInfo> selector);

  public static TDirectoryInfo[] GetDirectories<TDirectoryInfo>(this DirectoryInfo startDirectoryInfo, int maxDepth, FileSystemTraversalOptions traversalOptions, Predicate<DirectoryInfo>? predicate, Comparison<DirectoryInfo>? comparison, Func<DirectoryInfo, TDirectoryInfo> selector);

  public static TDirectoryInfo[] GetDirectories<TDirectoryInfo>(this DirectoryInfo startDirectoryInfo, string searchPattern, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, Predicate<DirectoryInfo>? predicate, Comparison<DirectoryInfo>? comparison, Func<DirectoryInfo, TDirectoryInfo> selector);

  public static TDirectoryInfo[] GetDirectories<TDirectoryInfo>(this DirectoryInfo startDirectoryInfo, string searchPattern, int maxDepth, FileSystemTraversalOptions traversalOptions, Predicate<DirectoryInfo>? predicate, Comparison<DirectoryInfo>? comparison, Func<DirectoryInfo, TDirectoryInfo> selector);

  public static TDirectoryInfo[] GetDirectories<TDirectoryInfo>(this DirectoryInfo startDirectoryInfo, Func<DirectoryInfo, string?> searchPatternSelector, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, Predicate<DirectoryInfo>? predicate, Comparison<DirectoryInfo>? comparison, Func<DirectoryInfo, TDirectoryInfo> selector);

  public static TDirectoryInfo[] GetDirectories<TDirectoryInfo>(this DirectoryInfo startDirectoryInfo, Func<DirectoryInfo, string?> searchPatternSelector, int maxDepth, FileSystemTraversalOptions traversalOptions, Predicate<DirectoryInfo>? predicate, Comparison<DirectoryInfo>? comparison, Func<DirectoryInfo, TDirectoryInfo> selector);

  public static TDirectoryInfo[] GetDirectories<TDirectoryInfo>(this DirectoryInfo startDirectoryInfo, FileSystemTraversalOptions traversalOptions, IPredicate<DirectoryInfo>? predicate, IComparer<DirectoryInfo>? comparer, Func<DirectoryInfo, TDirectoryInfo> selector);

  public static TDirectoryInfo[] GetDirectories<TDirectoryInfo>(this DirectoryInfo startDirectoryInfo, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, IPredicate<DirectoryInfo>? predicate, IComparer<DirectoryInfo>? comparer, Func<DirectoryInfo, TDirectoryInfo> selector);

  public static TDirectoryInfo[] GetDirectories<TDirectoryInfo>(this DirectoryInfo startDirectoryInfo, int maxDepth, FileSystemTraversalOptions traversalOptions, IPredicate<DirectoryInfo>? predicate, IComparer<DirectoryInfo>? comparer, Func<DirectoryInfo, TDirectoryInfo> selector);

  public static TDirectoryInfo[] GetDirectories<TDirectoryInfo>(this DirectoryInfo startDirectoryInfo, string searchPattern, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, IPredicate<DirectoryInfo>? predicate, IComparer<DirectoryInfo>? comparer, Func<DirectoryInfo, TDirectoryInfo> selector);

  public static TDirectoryInfo[] GetDirectories<TDirectoryInfo>(this DirectoryInfo startDirectoryInfo, string searchPattern, int maxDepth, FileSystemTraversalOptions traversalOptions, IPredicate<DirectoryInfo>? predicate, IComparer<DirectoryInfo>? comparer, Func<DirectoryInfo, TDirectoryInfo> selector);

  public static TDirectoryInfo[] GetDirectories<TDirectoryInfo>(this DirectoryInfo startDirectoryInfo, Func<DirectoryInfo, string?> searchPatternSelector, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, IPredicate<DirectoryInfo>? predicate, IComparer<DirectoryInfo>? comparer, Func<DirectoryInfo, TDirectoryInfo> selector);

  public static TDirectoryInfo[] GetDirectories<TDirectoryInfo>(this DirectoryInfo startDirectoryInfo, Func<DirectoryInfo, string?> searchPatternSelector, int maxDepth, FileSystemTraversalOptions traversalOptions, IPredicate<DirectoryInfo>? predicate, IComparer<DirectoryInfo>? comparer, Func<DirectoryInfo, TDirectoryInfo> selector);
  ```

  </details>
  <details><summary>Extended methods</summary>

  ``` csharp
  public static DirectoryInfo[] GetDirectoriesEx(this DirectoryInfo startDirectoryInfo, FileSystemTraversalOptions traversalOptions, Predicate<(DirectoryInfo, IReadOnlyList<DirectoryInfo>)>? predicate, Comparison<DirectoryInfo>? comparison);

  public static DirectoryInfo[] GetDirectoriesEx(this DirectoryInfo startDirectoryInfo, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, Predicate<(DirectoryInfo, IReadOnlyList<DirectoryInfo>)>? predicate, Comparison<DirectoryInfo>? comparison);

  public static DirectoryInfo[] GetDirectoriesEx(this DirectoryInfo startDirectoryInfo, int maxDepth, FileSystemTraversalOptions traversalOptions, Predicate<(DirectoryInfo, IReadOnlyList<DirectoryInfo>)>? predicate, Comparison<DirectoryInfo>? comparison);

  public static DirectoryInfo[] GetDirectoriesEx(this DirectoryInfo startDirectoryInfo, string searchPattern, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, Predicate<(DirectoryInfo, IReadOnlyList<DirectoryInfo>)>? predicate, Comparison<DirectoryInfo>? comparison);

  public static DirectoryInfo[] GetDirectoriesEx(this DirectoryInfo startDirectoryInfo, string searchPattern, int maxDepth, FileSystemTraversalOptions traversalOptions, Predicate<(DirectoryInfo, IReadOnlyList<DirectoryInfo>)>? predicate, Comparison<DirectoryInfo>? comparison);

  public static DirectoryInfo[] GetDirectoriesEx(this DirectoryInfo startDirectoryInfo, Func<IReadOnlyList<DirectoryInfo>, string?> searchPatternSelector, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, Predicate<(DirectoryInfo directoryInfo, IReadOnlyList<DirectoryInfo> parentalDirectoryInfos)>? predicate, Comparison<DirectoryInfo>? comparison);

  public static DirectoryInfo[] GetDirectoriesEx(this DirectoryInfo startDirectoryInfo, Func<IReadOnlyList<DirectoryInfo>, string?> searchPatternSelector, int maxDepth, FileSystemTraversalOptions traversalOptions, Predicate<(DirectoryInfo directoryInfo, IReadOnlyList<DirectoryInfo> parentalDirectoryInfos)>? predicate, Comparison<DirectoryInfo>? comparison);

  public static DirectoryInfo[] GetDirectoriesEx(this DirectoryInfo startDirectoryInfo, FileSystemTraversalOptions traversalOptions, IPredicate<(DirectoryInfo, IReadOnlyList<DirectoryInfo>)>? predicate, IComparer<DirectoryInfo>? comparer);

  public static DirectoryInfo[] GetDirectoriesEx(this DirectoryInfo startDirectoryInfo, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, IPredicate<(DirectoryInfo, IReadOnlyList<DirectoryInfo>)>? predicate, IComparer<DirectoryInfo>? comparer);

  public static DirectoryInfo[] GetDirectoriesEx(this DirectoryInfo startDirectoryInfo, int maxDepth, FileSystemTraversalOptions traversalOptions, IPredicate<(DirectoryInfo, IReadOnlyList<DirectoryInfo>)>? predicate, IComparer<DirectoryInfo>? comparer);

  public static DirectoryInfo[] GetDirectoriesEx(this DirectoryInfo startDirectoryInfo, string searchPattern, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, IPredicate<(DirectoryInfo, IReadOnlyList<DirectoryInfo>)>? predicate, IComparer<DirectoryInfo>? comparer);

  public static DirectoryInfo[] GetDirectoriesEx(this DirectoryInfo startDirectoryInfo, string searchPattern, int maxDepth, FileSystemTraversalOptions traversalOptions, IPredicate<(DirectoryInfo, IReadOnlyList<DirectoryInfo>)>? predicate, IComparer<DirectoryInfo>? comparer);

  public static DirectoryInfo[] GetDirectoriesEx(this DirectoryInfo startDirectoryInfo, Func<IReadOnlyList<DirectoryInfo>, string?> searchPatternSelector, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, IPredicate<(DirectoryInfo directoryInfo, IReadOnlyList<DirectoryInfo> parentalDirectoryInfos)>? predicate, IComparer<DirectoryInfo>? comparer);

  public static DirectoryInfo[] GetDirectoriesEx(this DirectoryInfo startDirectoryInfo, Func<IReadOnlyList<DirectoryInfo>, string?> searchPatternSelector, int maxDepth, FileSystemTraversalOptions traversalOptions, IPredicate<(DirectoryInfo directoryInfo, IReadOnlyList<DirectoryInfo> parentalDirectoryInfos)>? predicate, IComparer<DirectoryInfo>? comparer);
  ```

  </details>
  <details><summary>Extended methods with custom output</summary>

  ``` csharp
  public static TDirectoryInfo[] GetDirectoriesEx<TDirectoryInfo>(this DirectoryInfo startDirectoryInfo, FileSystemTraversalOptions traversalOptions, Predicate<(DirectoryInfo, IReadOnlyList<DirectoryInfo>)>? predicate, Comparison<DirectoryInfo>? comparison, Func<DirectoryInfo, IReadOnlyList<DirectoryInfo>, TDirectoryInfo> selector);

  public static TDirectoryInfo[] GetDirectoriesEx<TDirectoryInfo>(this DirectoryInfo startDirectoryInfo, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, Predicate<(DirectoryInfo, IReadOnlyList<DirectoryInfo>)>? predicate, Comparison<DirectoryInfo>? comparison, Func<DirectoryInfo, IReadOnlyList<DirectoryInfo>, TDirectoryInfo> selector);

  public static TDirectoryInfo[] GetDirectoriesEx<TDirectoryInfo>(this DirectoryInfo startDirectoryInfo, int maxDepth, FileSystemTraversalOptions traversalOptions, Predicate<(DirectoryInfo, IReadOnlyList<DirectoryInfo>)>? predicate, Comparison<DirectoryInfo>? comparison, Func<DirectoryInfo, IReadOnlyList<DirectoryInfo>, TDirectoryInfo> selector);

  public static TDirectoryInfo[] GetDirectoriesEx<TDirectoryInfo>(this DirectoryInfo startDirectoryInfo, string searchPattern, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, Predicate<(DirectoryInfo, IReadOnlyList<DirectoryInfo>)>? predicate, Comparison<DirectoryInfo>? comparison, Func<DirectoryInfo, IReadOnlyList<DirectoryInfo>, TDirectoryInfo> selector);

  public static TDirectoryInfo[] GetDirectoriesEx<TDirectoryInfo>(this DirectoryInfo startDirectoryInfo, string searchPattern, int maxDepth, FileSystemTraversalOptions traversalOptions, Predicate<(DirectoryInfo, IReadOnlyList<DirectoryInfo>)>? predicate, Comparison<DirectoryInfo>? comparison, Func<DirectoryInfo, IReadOnlyList<DirectoryInfo>, TDirectoryInfo> selector);

  public static TDirectoryInfo[] GetDirectoriesEx<TDirectoryInfo>(this DirectoryInfo startDirectoryInfo, Func<IReadOnlyList<DirectoryInfo>, string?> searchPatternSelector, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, Predicate<(DirectoryInfo directoryInfo, IReadOnlyList<DirectoryInfo> parentalDirectoryInfos)>? predicate, Comparison<DirectoryInfo>? comparison, Func<DirectoryInfo, IReadOnlyList<DirectoryInfo>, TDirectoryInfo> selector);

  public static TDirectoryInfo[] GetDirectoriesEx<TDirectoryInfo>(this DirectoryInfo startDirectoryInfo, Func<IReadOnlyList<DirectoryInfo>, string?> searchPatternSelector, int maxDepth, FileSystemTraversalOptions traversalOptions, Predicate<(DirectoryInfo directoryInfo, IReadOnlyList<DirectoryInfo> parentalDirectoryInfos)>? predicate, Comparison<DirectoryInfo>? comparison, Func<DirectoryInfo, IReadOnlyList<DirectoryInfo>, TDirectoryInfo> selector);

  public static TDirectoryInfo[] GetDirectoriesEx<TDirectoryInfo>(this DirectoryInfo startDirectoryInfo, FileSystemTraversalOptions traversalOptions, IPredicate<(DirectoryInfo, IReadOnlyList<DirectoryInfo>)>? predicate, IComparer<DirectoryInfo>? comparer, Func<DirectoryInfo, IReadOnlyList<DirectoryInfo>, TDirectoryInfo> selector);

  public static TDirectoryInfo[] GetDirectoriesEx<TDirectoryInfo>(this DirectoryInfo startDirectoryInfo, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, IPredicate<(DirectoryInfo, IReadOnlyList<DirectoryInfo>)>? predicate, IComparer<DirectoryInfo>? comparer, Func<DirectoryInfo, IReadOnlyList<DirectoryInfo>, TDirectoryInfo> selector);

  public static TDirectoryInfo[] GetDirectoriesEx<TDirectoryInfo>(this DirectoryInfo startDirectoryInfo, int maxDepth, FileSystemTraversalOptions traversalOptions, IPredicate<(DirectoryInfo, IReadOnlyList<DirectoryInfo>)>? predicate, IComparer<DirectoryInfo>? comparer, Func<DirectoryInfo, IReadOnlyList<DirectoryInfo>, TDirectoryInfo> selector);

  public static TDirectoryInfo[] GetDirectoriesEx<TDirectoryInfo>(this DirectoryInfo startDirectoryInfo, string searchPattern, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, IPredicate<(DirectoryInfo, IReadOnlyList<DirectoryInfo>)>? predicate, IComparer<DirectoryInfo>? comparer, Func<DirectoryInfo, IReadOnlyList<DirectoryInfo>, TDirectoryInfo> selector);

  public static TDirectoryInfo[] GetDirectoriesEx<TDirectoryInfo>(this DirectoryInfo startDirectoryInfo, string searchPattern, int maxDepth, FileSystemTraversalOptions traversalOptions, IPredicate<(DirectoryInfo, IReadOnlyList<DirectoryInfo>)>? predicate, IComparer<DirectoryInfo>? comparer, Func<DirectoryInfo, IReadOnlyList<DirectoryInfo>, TDirectoryInfo> selector);

  public static TDirectoryInfo[] GetDirectoriesEx<TDirectoryInfo>(this DirectoryInfo startDirectoryInfo, Func<IReadOnlyList<DirectoryInfo>, string?> searchPatternSelector, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, IPredicate<(DirectoryInfo directoryInfo, IReadOnlyList<DirectoryInfo> parentalDirectoryInfos)>? predicate, IComparer<DirectoryInfo>? comparer, Func<DirectoryInfo, IReadOnlyList<DirectoryInfo>, TDirectoryInfo> selector);

  public static TDirectoryInfo[] GetDirectoriesEx<TDirectoryInfo>(this DirectoryInfo startDirectoryInfo, Func<IReadOnlyList<DirectoryInfo>, string?> searchPatternSelector, int maxDepth, FileSystemTraversalOptions traversalOptions, IPredicate<(DirectoryInfo directoryInfo, IReadOnlyList<DirectoryInfo> parentalDirectoryInfos)>? predicate, IComparer<DirectoryInfo>? comparer, Func<DirectoryInfo, IReadOnlyList<DirectoryInfo>, TDirectoryInfo> selector);
  ```

  </details>

- **`EnumerateFiles`** methods - enumerate file objects.

  <details><summary>Regular methods</summary>

  ``` csharp
  public static IEnumerable<FileInfo> EnumerateFiles(this DirectoryInfo startDirectoryInfo, FileSystemTraversalOptions traversalOptions, Predicate<FileInfo>? filePredicate, Predicate<DirectoryInfo>? directoryPredicate, Comparison<FileSystemInfo>? comparison);

  public static IEnumerable<FileInfo> EnumerateFiles(this DirectoryInfo startDirectoryInfo, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, Predicate<FileInfo>? filePredicate, Predicate<DirectoryInfo>? directoryPredicate, Comparison<FileSystemInfo>? comparison);

  public static IEnumerable<FileInfo> EnumerateFiles(this DirectoryInfo startDirectoryInfo, int maxDepth, FileSystemTraversalOptions traversalOptions, Predicate<FileInfo>? filePredicate, Predicate<DirectoryInfo>? directoryPredicate, Comparison<FileSystemInfo>? comparison);

  public static IEnumerable<FileInfo> EnumerateFiles(this DirectoryInfo startDirectoryInfo, string searchPattern, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, Predicate<FileInfo>? filePredicate, Predicate<DirectoryInfo>? directoryPredicate, Comparison<FileSystemInfo>? comparison);

  public static IEnumerable<FileInfo> EnumerateFiles(this DirectoryInfo startDirectoryInfo, string searchPattern, int maxDepth, FileSystemTraversalOptions traversalOptions, Predicate<FileInfo>? filePredicate, Predicate<DirectoryInfo>? directoryPredicate, Comparison<FileSystemInfo>? comparison);

  public static IEnumerable<FileInfo> EnumerateFiles(this DirectoryInfo startDirectoryInfo, Func<DirectoryInfo, string?> searchPatternSelector, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, Predicate<FileInfo>? filePredicate, Predicate<DirectoryInfo>? directoryPredicate, Comparison<FileSystemInfo>? comparison);

  public static IEnumerable<FileInfo> EnumerateFiles(this DirectoryInfo startDirectoryInfo, Func<DirectoryInfo, string?> searchPatternSelector, int maxDepth, FileSystemTraversalOptions traversalOptions, Predicate<FileInfo>? filePredicate, Predicate<DirectoryInfo>? directoryPredicate, Comparison<FileSystemInfo>? comparison);

  public static IEnumerable<FileInfo> EnumerateFiles(this DirectoryInfo startDirectoryInfo, FileSystemTraversalOptions traversalOptions, IPredicate<FileInfo>? filePredicate, IPredicate<DirectoryInfo>? directoryPredicate, IComparer<FileSystemInfo>? comparer);

  public static IEnumerable<FileInfo> EnumerateFiles(this DirectoryInfo startDirectoryInfo, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, IPredicate<FileInfo>? filePredicate, IPredicate<DirectoryInfo>? directoryPredicate, IComparer<FileSystemInfo>? comparer);

  public static IEnumerable<FileInfo> EnumerateFiles(this DirectoryInfo startDirectoryInfo, int maxDepth, FileSystemTraversalOptions traversalOptions, IPredicate<FileInfo>? filePredicate, IPredicate<DirectoryInfo>? directoryPredicate, IComparer<FileSystemInfo>? comparer);

  public static IEnumerable<FileInfo> EnumerateFiles(this DirectoryInfo startDirectoryInfo, string searchPattern, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, IPredicate<FileInfo>? filePredicate, IPredicate<DirectoryInfo>? directoryPredicate, IComparer<FileSystemInfo>? comparer);

  public static IEnumerable<FileInfo> EnumerateFiles(this DirectoryInfo startDirectoryInfo, string searchPattern, int maxDepth, FileSystemTraversalOptions traversalOptions, IPredicate<FileInfo>? filePredicate, IPredicate<DirectoryInfo>? directoryPredicate, IComparer<FileSystemInfo>? comparer);

  public static IEnumerable<FileInfo> EnumerateFiles(this DirectoryInfo startDirectoryInfo, Func<DirectoryInfo, string?> searchPatternSelector, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, IPredicate<FileInfo>? filePredicate, IPredicate<DirectoryInfo>? directoryPredicate, IComparer<FileSystemInfo>? comparer);

  public static IEnumerable<FileInfo> EnumerateFiles(this DirectoryInfo startDirectoryInfo, Func<DirectoryInfo, string?> searchPatternSelector, int maxDepth, FileSystemTraversalOptions traversalOptions, IPredicate<FileInfo>? filePredicate, IPredicate<DirectoryInfo>? directoryPredicate, IComparer<FileSystemInfo>? comparer);
  ```

  </details>
  <details><summary>Regular methods with custom output</summary>

  ``` csharp
  public static IEnumerable<TFileInfo> EnumerateFiles<TFileInfo>(this DirectoryInfo startDirectoryInfo, FileSystemTraversalOptions traversalOptions, Predicate<FileInfo>? filePredicate, Predicate<DirectoryInfo>? directoryPredicate, Comparison<FileSystemInfo>? comparison, Func<FileInfo, TFileInfo> selector);

  public static IEnumerable<TFileInfo> EnumerateFiles<TFileInfo>(this DirectoryInfo startDirectoryInfo, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, Predicate<FileInfo>? filePredicate, Predicate<DirectoryInfo>? directoryPredicate, Comparison<FileSystemInfo>? comparison, Func<FileInfo, TFileInfo> selector);

  public static IEnumerable<TFileInfo> EnumerateFiles<TFileInfo>(this DirectoryInfo startDirectoryInfo, int maxDepth, FileSystemTraversalOptions traversalOptions, Predicate<FileInfo>? filePredicate, Predicate<DirectoryInfo>? directoryPredicate, Comparison<FileSystemInfo>? comparison, Func<FileInfo, TFileInfo> selector);

  public static IEnumerable<TFileInfo> EnumerateFiles<TFileInfo>(this DirectoryInfo startDirectoryInfo, string searchPattern, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, Predicate<FileInfo>? filePredicate, Predicate<DirectoryInfo>? directoryPredicate, Comparison<FileSystemInfo>? comparison, Func<FileInfo, TFileInfo> selector);

  public static IEnumerable<TFileInfo> EnumerateFiles<TFileInfo>(this DirectoryInfo startDirectoryInfo, string searchPattern, int maxDepth, FileSystemTraversalOptions traversalOptions, Predicate<FileInfo>? filePredicate, Predicate<DirectoryInfo>? directoryPredicate, Comparison<FileSystemInfo>? comparison, Func<FileInfo, TFileInfo> selector);

  public static IEnumerable<TFileInfo> EnumerateFiles<TFileInfo>(this DirectoryInfo startDirectoryInfo, Func<DirectoryInfo, string?> searchPatternSelector, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, Predicate<FileInfo>? filePredicate, Predicate<DirectoryInfo>? directoryPredicate, Comparison<FileSystemInfo>? comparison, Func<FileInfo, TFileInfo> selector);

  public static IEnumerable<TFileInfo> EnumerateFiles<TFileInfo>(this DirectoryInfo startDirectoryInfo, Func<DirectoryInfo, string?> searchPatternSelector, int maxDepth, FileSystemTraversalOptions traversalOptions, Predicate<FileInfo>? filePredicate, Predicate<DirectoryInfo>? directoryPredicate, Comparison<FileSystemInfo>? comparison, Func<FileInfo, TFileInfo> selector);

  public static IEnumerable<TFileInfo> EnumerateFiles<TFileInfo>(this DirectoryInfo startDirectoryInfo, FileSystemTraversalOptions traversalOptions, IPredicate<FileInfo>? filePredicate, IPredicate<DirectoryInfo>? directoryPredicate, IComparer<FileSystemInfo>? comparer, Func<FileInfo, TFileInfo> selector);

  public static IEnumerable<TFileInfo> EnumerateFiles<TFileInfo>(this DirectoryInfo startDirectoryInfo, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, IPredicate<FileInfo>? filePredicate, IPredicate<DirectoryInfo>? directoryPredicate, IComparer<FileSystemInfo>? comparer, Func<FileInfo, TFileInfo> selector);

  public static IEnumerable<TFileInfo> EnumerateFiles<TFileInfo>(this DirectoryInfo startDirectoryInfo, int maxDepth, FileSystemTraversalOptions traversalOptions, IPredicate<FileInfo>? filePredicate, IPredicate<DirectoryInfo>? directoryPredicate, IComparer<FileSystemInfo>? comparer, Func<FileInfo, TFileInfo> selector);

  public static IEnumerable<TFileInfo> EnumerateFiles<TFileInfo>(this DirectoryInfo startDirectoryInfo, string searchPattern, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, IPredicate<FileInfo>? filePredicate, IPredicate<DirectoryInfo>? directoryPredicate, IComparer<FileSystemInfo>? comparer, Func<FileInfo, TFileInfo> selector);

  public static IEnumerable<TFileInfo> EnumerateFiles<TFileInfo>(this DirectoryInfo startDirectoryInfo, string searchPattern, int maxDepth, FileSystemTraversalOptions traversalOptions, IPredicate<FileInfo>? filePredicate, IPredicate<DirectoryInfo>? directoryPredicate, IComparer<FileSystemInfo>? comparer, Func<FileInfo, TFileInfo> selector);

  public static IEnumerable<TFileInfo> EnumerateFiles<TFileInfo>(this DirectoryInfo startDirectoryInfo, Func<DirectoryInfo, string?> searchPatternSelector, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, IPredicate<FileInfo>? filePredicate, IPredicate<DirectoryInfo>? directoryPredicate, IComparer<FileSystemInfo>? comparer, Func<FileInfo, TFileInfo> selector);

  public static IEnumerable<TFileInfo> EnumerateFiles<TFileInfo>(this DirectoryInfo startDirectoryInfo, Func<DirectoryInfo, string?> searchPatternSelector, int maxDepth, FileSystemTraversalOptions traversalOptions, IPredicate<FileInfo>? filePredicate, IPredicate<DirectoryInfo>? directoryPredicate, IComparer<FileSystemInfo>? comparer, Func<FileInfo, TFileInfo> selector);
  ```

  </details>
  <details><summary>Extended methods</summary>

  ``` csharp
  public static IEnumerable<FileInfo> EnumerateFilesEx(this DirectoryInfo startDirectoryInfo, FileSystemTraversalOptions traversalOptions, Predicate<(FileInfo, IReadOnlyList<DirectoryInfo>)>? filePredicate, Predicate<(DirectoryInfo, IReadOnlyList<DirectoryInfo>)>? directoryPredicate, Comparison<FileSystemInfo>? comparison);

  public static IEnumerable<FileInfo> EnumerateFilesEx(this DirectoryInfo startDirectoryInfo, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, Predicate<(FileInfo, IReadOnlyList<DirectoryInfo>)>? filePredicate, Predicate<(DirectoryInfo, IReadOnlyList<DirectoryInfo>)>? directoryPredicate, Comparison<FileSystemInfo>? comparison);

  public static IEnumerable<FileInfo> EnumerateFilesEx(this DirectoryInfo startDirectoryInfo, int maxDepth, FileSystemTraversalOptions traversalOptions, Predicate<(FileInfo, IReadOnlyList<DirectoryInfo>)>? filePredicate, Predicate<(DirectoryInfo, IReadOnlyList<DirectoryInfo>)>? directoryPredicate, Comparison<FileSystemInfo>? comparison);

  public static IEnumerable<FileInfo> EnumerateFilesEx(this DirectoryInfo startDirectoryInfo, string searchPattern, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, Predicate<(FileInfo, IReadOnlyList<DirectoryInfo>)>? filePredicate, Predicate<(DirectoryInfo, IReadOnlyList<DirectoryInfo>)>? directoryPredicate, Comparison<FileSystemInfo>? comparison);

  public static IEnumerable<FileInfo> EnumerateFilesEx(this DirectoryInfo startDirectoryInfo, string searchPattern, int maxDepth, FileSystemTraversalOptions traversalOptions, Predicate<(FileInfo, IReadOnlyList<DirectoryInfo>)>? filePredicate, Predicate<(DirectoryInfo, IReadOnlyList<DirectoryInfo>)>? directoryPredicate, Comparison<FileSystemInfo>? comparison);

  public static IEnumerable<FileInfo> EnumerateFilesEx(this DirectoryInfo startDirectoryInfo, Func<IReadOnlyList<DirectoryInfo>, string?> searchPatternSelector, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, Predicate<(FileInfo fileInfo, IReadOnlyList<DirectoryInfo> parentalDirectoryInfos)>? filePredicate, Predicate<(DirectoryInfo directoryInfo, IReadOnlyList<DirectoryInfo> parentalDirectoryInfos)>? directoryPredicate, Comparison<FileSystemInfo>? comparison);

  public static IEnumerable<FileInfo> EnumerateFilesEx(this DirectoryInfo startDirectoryInfo, Func<IReadOnlyList<DirectoryInfo>, string?> searchPatternSelector, int maxDepth, FileSystemTraversalOptions traversalOptions, Predicate<(FileInfo fileInfo, IReadOnlyList<DirectoryInfo> parentalDirectoryInfos)>? filePredicate, Predicate<(DirectoryInfo directoryInfo, IReadOnlyList<DirectoryInfo> parentalDirectoryInfos)>? directoryPredicate, Comparison<FileSystemInfo>? comparison);

  public static IEnumerable<FileInfo> EnumerateFilesEx(this DirectoryInfo startDirectoryInfo, FileSystemTraversalOptions traversalOptions, IPredicate<(FileInfo, IReadOnlyList<DirectoryInfo>)>? filePredicate, IPredicate<(DirectoryInfo, IReadOnlyList<DirectoryInfo>)>? directoryPredicate, IComparer<FileSystemInfo>? comparer);

  public static IEnumerable<FileInfo> EnumerateFilesEx(this DirectoryInfo startDirectoryInfo, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, IPredicate<(FileInfo, IReadOnlyList<DirectoryInfo>)>? filePredicate, IPredicate<(DirectoryInfo, IReadOnlyList<DirectoryInfo>)>? directoryPredicate, IComparer<FileSystemInfo>? comparer);

  public static IEnumerable<FileInfo> EnumerateFilesEx(this DirectoryInfo startDirectoryInfo, int maxDepth, FileSystemTraversalOptions traversalOptions, IPredicate<(FileInfo, IReadOnlyList<DirectoryInfo>)>? filePredicate, IPredicate<(DirectoryInfo, IReadOnlyList<DirectoryInfo>)>? directoryPredicate, IComparer<FileSystemInfo>? comparer);

  public static IEnumerable<FileInfo> EnumerateFilesEx(this DirectoryInfo startDirectoryInfo, string searchPattern, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, IPredicate<(FileInfo, IReadOnlyList<DirectoryInfo>)>? filePredicate, IPredicate<(DirectoryInfo, IReadOnlyList<DirectoryInfo>)>? directoryPredicate, IComparer<FileSystemInfo>? comparer);

  public static IEnumerable<FileInfo> EnumerateFilesEx(this DirectoryInfo startDirectoryInfo, string searchPattern, int maxDepth, FileSystemTraversalOptions traversalOptions, IPredicate<(FileInfo, IReadOnlyList<DirectoryInfo>)>? filePredicate, IPredicate<(DirectoryInfo, IReadOnlyList<DirectoryInfo>)>? directoryPredicate, IComparer<FileSystemInfo>? comparer);

  public static IEnumerable<FileInfo> EnumerateFilesEx(this DirectoryInfo startDirectoryInfo, Func<IReadOnlyList<DirectoryInfo>, string?> searchPatternSelector, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, IPredicate<(FileInfo fileInfo, IReadOnlyList<DirectoryInfo> parentalDirectoryInfos)>? filePredicate, IPredicate<(DirectoryInfo directoryInfo, IReadOnlyList<DirectoryInfo> parentalDirectoryInfos)>? directoryPredicate, IComparer<FileSystemInfo>? comparer);

  public static IEnumerable<FileInfo> EnumerateFilesEx(this DirectoryInfo startDirectoryInfo, Func<IReadOnlyList<DirectoryInfo>, string?> searchPatternSelector, int maxDepth, FileSystemTraversalOptions traversalOptions, IPredicate<(FileInfo fileInfo, IReadOnlyList<DirectoryInfo> parentalDirectoryInfos)>? filePredicate, IPredicate<(DirectoryInfo directoryInfo, IReadOnlyList<DirectoryInfo> parentalDirectoryInfos)>? directoryPredicate, IComparer<FileSystemInfo>? comparer);
  ```

  </details>
  <details><summary>Extended methods with custom output</summary>

  ``` csharp
  public static IEnumerable<TFileInfo> EnumerateFilesEx<TFileInfo>(this DirectoryInfo startDirectoryInfo, FileSystemTraversalOptions traversalOptions, Predicate<(FileInfo, IReadOnlyList<DirectoryInfo>)>? filePredicate, Predicate<(DirectoryInfo, IReadOnlyList<DirectoryInfo>)>? directoryPredicate, Comparison<FileSystemInfo>? comparison, Func<FileInfo, IReadOnlyList<DirectoryInfo>, TFileInfo> selector);

  public static IEnumerable<TFileInfo> EnumerateFilesEx<TFileInfo>(this DirectoryInfo startDirectoryInfo, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, Predicate<(FileInfo, IReadOnlyList<DirectoryInfo>)>? filePredicate, Predicate<(DirectoryInfo, IReadOnlyList<DirectoryInfo>)>? directoryPredicate, Comparison<FileSystemInfo>? comparison, Func<FileInfo, IReadOnlyList<DirectoryInfo>, TFileInfo> selector);

  public static IEnumerable<TFileInfo> EnumerateFilesEx<TFileInfo>(this DirectoryInfo startDirectoryInfo, int maxDepth, FileSystemTraversalOptions traversalOptions, Predicate<(FileInfo, IReadOnlyList<DirectoryInfo>)>? filePredicate, Predicate<(DirectoryInfo, IReadOnlyList<DirectoryInfo>)>? directoryPredicate, Comparison<FileSystemInfo>? comparison, Func<FileInfo, IReadOnlyList<DirectoryInfo>, TFileInfo> selector);

  public static IEnumerable<TFileInfo> EnumerateFilesEx<TFileInfo>(this DirectoryInfo startDirectoryInfo, string searchPattern, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, Predicate<(FileInfo, IReadOnlyList<DirectoryInfo>)>? filePredicate, Predicate<(DirectoryInfo, IReadOnlyList<DirectoryInfo>)>? directoryPredicate, Comparison<FileSystemInfo>? comparison, Func<FileInfo, IReadOnlyList<DirectoryInfo>, TFileInfo> selector);

  public static IEnumerable<TFileInfo> EnumerateFilesEx<TFileInfo>(this DirectoryInfo startDirectoryInfo, string searchPattern, int maxDepth, FileSystemTraversalOptions traversalOptions, Predicate<(FileInfo, IReadOnlyList<DirectoryInfo>)>? filePredicate, Predicate<(DirectoryInfo, IReadOnlyList<DirectoryInfo>)>? directoryPredicate, Comparison<FileSystemInfo>? comparison, Func<FileInfo, IReadOnlyList<DirectoryInfo>, TFileInfo> selector);

  public static IEnumerable<TFileInfo> EnumerateFilesEx<TFileInfo>(this DirectoryInfo startDirectoryInfo, Func<IReadOnlyList<DirectoryInfo>, string?> searchPatternSelector, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, Predicate<(FileInfo fileInfo, IReadOnlyList<DirectoryInfo> parentalDirectoryInfos)>? filePredicate, Predicate<(DirectoryInfo directoryInfo, IReadOnlyList<DirectoryInfo> parentalDirectoryInfos)>? directoryPredicate, Comparison<FileSystemInfo>? comparison, Func<FileInfo, IReadOnlyList<DirectoryInfo>, TFileInfo> selector);

  public static IEnumerable<TFileInfo> EnumerateFilesEx<TFileInfo>(this DirectoryInfo startDirectoryInfo, Func<IReadOnlyList<DirectoryInfo>, string?> searchPatternSelector, int maxDepth, FileSystemTraversalOptions traversalOptions, Predicate<(FileInfo fileInfo, IReadOnlyList<DirectoryInfo> parentalDirectoryInfos)>? filePredicate, Predicate<(DirectoryInfo directoryInfo, IReadOnlyList<DirectoryInfo> parentalDirectoryInfos)>? directoryPredicate, Comparison<FileSystemInfo>? comparison, Func<FileInfo, IReadOnlyList<DirectoryInfo>, TFileInfo> selector);

  public static IEnumerable<TFileInfo> EnumerateFilesEx<TFileInfo>(this DirectoryInfo startDirectoryInfo, FileSystemTraversalOptions traversalOptions, IPredicate<(FileInfo, IReadOnlyList<DirectoryInfo>)>? filePredicate, IPredicate<(DirectoryInfo, IReadOnlyList<DirectoryInfo>)>? directoryPredicate, IComparer<FileSystemInfo>? comparer, Func<FileInfo, IReadOnlyList<DirectoryInfo>, TFileInfo> selector);

  public static IEnumerable<TFileInfo> EnumerateFilesEx<TFileInfo>(this DirectoryInfo startDirectoryInfo, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, IPredicate<(FileInfo, IReadOnlyList<DirectoryInfo>)>? filePredicate, IPredicate<(DirectoryInfo, IReadOnlyList<DirectoryInfo>)>? directoryPredicate, IComparer<FileSystemInfo>? comparer, Func<FileInfo, IReadOnlyList<DirectoryInfo>, TFileInfo> selector);

  public static IEnumerable<TFileInfo> EnumerateFilesEx<TFileInfo>(this DirectoryInfo startDirectoryInfo, int maxDepth, FileSystemTraversalOptions traversalOptions, IPredicate<(FileInfo, IReadOnlyList<DirectoryInfo>)>? filePredicate, IPredicate<(DirectoryInfo, IReadOnlyList<DirectoryInfo>)>? directoryPredicate, IComparer<FileSystemInfo>? comparer, Func<FileInfo, IReadOnlyList<DirectoryInfo>, TFileInfo> selector);

  public static IEnumerable<TFileInfo> EnumerateFilesEx<TFileInfo>(this DirectoryInfo startDirectoryInfo, string searchPattern, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, IPredicate<(FileInfo, IReadOnlyList<DirectoryInfo>)>? filePredicate, IPredicate<(DirectoryInfo, IReadOnlyList<DirectoryInfo>)>? directoryPredicate, IComparer<FileSystemInfo>? comparer, Func<FileInfo, IReadOnlyList<DirectoryInfo>, TFileInfo> selector);

  public static IEnumerable<TFileInfo> EnumerateFilesEx<TFileInfo>(this DirectoryInfo startDirectoryInfo, string searchPattern, int maxDepth, FileSystemTraversalOptions traversalOptions, IPredicate<(FileInfo, IReadOnlyList<DirectoryInfo>)>? filePredicate, IPredicate<(DirectoryInfo, IReadOnlyList<DirectoryInfo>)>? directoryPredicate, IComparer<FileSystemInfo>? comparer, Func<FileInfo, IReadOnlyList<DirectoryInfo>, TFileInfo> selector);

  public static IEnumerable<TFileInfo> EnumerateFilesEx<TFileInfo>(this DirectoryInfo startDirectoryInfo, Func<IReadOnlyList<DirectoryInfo>, string?> searchPatternSelector, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, IPredicate<(FileInfo fileInfo, IReadOnlyList<DirectoryInfo> parentalDirectoryInfos)>? filePredicate, IPredicate<(DirectoryInfo directoryInfo, IReadOnlyList<DirectoryInfo> parentalDirectoryInfos)>? directoryPredicate, IComparer<FileSystemInfo>? comparer, Func<FileInfo, IReadOnlyList<DirectoryInfo>, TFileInfo> selector);

  public static IEnumerable<TFileInfo> EnumerateFilesEx<TFileInfo>(this DirectoryInfo startDirectoryInfo, Func<IReadOnlyList<DirectoryInfo>, string?> searchPatternSelector, int maxDepth, FileSystemTraversalOptions traversalOptions, IPredicate<(FileInfo fileInfo, IReadOnlyList<DirectoryInfo> parentalDirectoryInfos)>? filePredicate, IPredicate<(DirectoryInfo directoryInfo, IReadOnlyList<DirectoryInfo> parentalDirectoryInfos)>? directoryPredicate, IComparer<FileSystemInfo>? comparer, Func<FileInfo, IReadOnlyList<DirectoryInfo>, TFileInfo> selector);
  ```

  </details>

- **`GetFiles`** methods - materialize enumerated file objects into an array.

  <details><summary>Regular methods</summary>

  ``` csharp
  public static FileInfo[] GetFiles(this DirectoryInfo startDirectoryInfo, FileSystemTraversalOptions traversalOptions, Predicate<FileInfo>? filePredicate, Predicate<DirectoryInfo>? directoryPredicate, Comparison<FileSystemInfo>? comparison);

  public static FileInfo[] GetFiles(this DirectoryInfo startDirectoryInfo, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, Predicate<FileInfo>? filePredicate, Predicate<DirectoryInfo>? directoryPredicate, Comparison<FileSystemInfo>? comparison);

  public static FileInfo[] GetFiles(this DirectoryInfo startDirectoryInfo, int maxDepth, FileSystemTraversalOptions traversalOptions, Predicate<FileInfo>? filePredicate, Predicate<DirectoryInfo>? directoryPredicate, Comparison<FileSystemInfo>? comparison);

  public static FileInfo[] GetFiles(this DirectoryInfo startDirectoryInfo, string searchPattern, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, Predicate<FileInfo>? filePredicate, Predicate<DirectoryInfo>? directoryPredicate, Comparison<FileSystemInfo>? comparison);

  public static FileInfo[] GetFiles(this DirectoryInfo startDirectoryInfo, string searchPattern, int maxDepth, FileSystemTraversalOptions traversalOptions, Predicate<FileInfo>? filePredicate, Predicate<DirectoryInfo>? directoryPredicate, Comparison<FileSystemInfo>? comparison);

  public static FileInfo[] GetFiles(this DirectoryInfo startDirectoryInfo, Func<DirectoryInfo, string?> searchPatternSelector, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, Predicate<FileInfo>? filePredicate, Predicate<DirectoryInfo>? directoryPredicate, Comparison<FileSystemInfo>? comparison);

  public static FileInfo[] GetFiles(this DirectoryInfo startDirectoryInfo, Func<DirectoryInfo, string?> searchPatternSelector, int maxDepth, FileSystemTraversalOptions traversalOptions, Predicate<FileInfo>? filePredicate, Predicate<DirectoryInfo>? directoryPredicate, Comparison<FileSystemInfo>? comparison);

  public static FileInfo[] GetFiles(this DirectoryInfo startDirectoryInfo, FileSystemTraversalOptions traversalOptions, IPredicate<FileInfo>? filePredicate, IPredicate<DirectoryInfo>? directoryPredicate, IComparer<FileSystemInfo>? comparer);

  public static FileInfo[] GetFiles(this DirectoryInfo startDirectoryInfo, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, IPredicate<FileInfo>? filePredicate, IPredicate<DirectoryInfo>? directoryPredicate, IComparer<FileSystemInfo>? comparer);

  public static FileInfo[] GetFiles(this DirectoryInfo startDirectoryInfo, int maxDepth, FileSystemTraversalOptions traversalOptions, IPredicate<FileInfo>? filePredicate, IPredicate<DirectoryInfo>? directoryPredicate, IComparer<FileSystemInfo>? comparer);

  public static FileInfo[] GetFiles(this DirectoryInfo startDirectoryInfo, string searchPattern, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, IPredicate<FileInfo>? filePredicate, IPredicate<DirectoryInfo>? directoryPredicate, IComparer<FileSystemInfo>? comparer);

  public static FileInfo[] GetFiles(this DirectoryInfo startDirectoryInfo, string searchPattern, int maxDepth, FileSystemTraversalOptions traversalOptions, IPredicate<FileInfo>? filePredicate, IPredicate<DirectoryInfo>? directoryPredicate, IComparer<FileSystemInfo>? comparer);

  public static FileInfo[] GetFiles(this DirectoryInfo startDirectoryInfo, Func<DirectoryInfo, string?> searchPatternSelector, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, IPredicate<FileInfo>? filePredicate, IPredicate<DirectoryInfo>? directoryPredicate, IComparer<FileSystemInfo>? comparer);

  public static FileInfo[] GetFiles(this DirectoryInfo startDirectoryInfo, Func<DirectoryInfo, string?> searchPatternSelector, int maxDepth, FileSystemTraversalOptions traversalOptions, IPredicate<FileInfo>? filePredicate, IPredicate<DirectoryInfo>? directoryPredicate, IComparer<FileSystemInfo>? comparer);
  ```

  </details>
  <details><summary>Regular methods with custom output</summary>

  ``` csharp
  public static TFileInfo[] GetFiles<TFileInfo>(this DirectoryInfo startDirectoryInfo, FileSystemTraversalOptions traversalOptions, Predicate<FileInfo>? filePredicate, Predicate<DirectoryInfo>? directoryPredicate, Comparison<FileSystemInfo>? comparison, Func<FileInfo, TFileInfo> selector);

  public static TFileInfo[] GetFiles<TFileInfo>(this DirectoryInfo startDirectoryInfo, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, Predicate<FileInfo>? filePredicate, Predicate<DirectoryInfo>? directoryPredicate, Comparison<FileSystemInfo>? comparison, Func<FileInfo, TFileInfo> selector);

  public static TFileInfo[] GetFiles<TFileInfo>(this DirectoryInfo startDirectoryInfo, int maxDepth, FileSystemTraversalOptions traversalOptions, Predicate<FileInfo>? filePredicate, Predicate<DirectoryInfo>? directoryPredicate, Comparison<FileSystemInfo>? comparison, Func<FileInfo, TFileInfo> selector);

  public static TFileInfo[] GetFiles<TFileInfo>(this DirectoryInfo startDirectoryInfo, string searchPattern, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, Predicate<FileInfo>? filePredicate, Predicate<DirectoryInfo>? directoryPredicate, Comparison<FileSystemInfo>? comparison, Func<FileInfo, TFileInfo> selector);

  public static TFileInfo[] GetFiles<TFileInfo>(this DirectoryInfo startDirectoryInfo, string searchPattern, int maxDepth, FileSystemTraversalOptions traversalOptions, Predicate<FileInfo>? filePredicate, Predicate<DirectoryInfo>? directoryPredicate, Comparison<FileSystemInfo>? comparison, Func<FileInfo, TFileInfo> selector);

  public static TFileInfo[] GetFiles<TFileInfo>(this DirectoryInfo startDirectoryInfo, Func<DirectoryInfo, string?> searchPatternSelector, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, Predicate<FileInfo>? filePredicate, Predicate<DirectoryInfo>? directoryPredicate, Comparison<FileSystemInfo>? comparison, Func<FileInfo, TFileInfo> selector);

  public static TFileInfo[] GetFiles<TFileInfo>(this DirectoryInfo startDirectoryInfo, Func<DirectoryInfo, string?> searchPatternSelector, int maxDepth, FileSystemTraversalOptions traversalOptions, Predicate<FileInfo>? filePredicate, Predicate<DirectoryInfo>? directoryPredicate, Comparison<FileSystemInfo>? comparison, Func<FileInfo, TFileInfo> selector);

  public static TFileInfo[] GetFiles<TFileInfo>(this DirectoryInfo startDirectoryInfo, FileSystemTraversalOptions traversalOptions, IPredicate<FileInfo>? filePredicate, IPredicate<DirectoryInfo>? directoryPredicate, IComparer<FileSystemInfo>? comparer, Func<FileInfo, TFileInfo> selector);

  public static TFileInfo[] GetFiles<TFileInfo>(this DirectoryInfo startDirectoryInfo, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, IPredicate<FileInfo>? filePredicate, IPredicate<DirectoryInfo>? directoryPredicate, IComparer<FileSystemInfo>? comparer, Func<FileInfo, TFileInfo> selector);

  public static TFileInfo[] GetFiles<TFileInfo>(this DirectoryInfo startDirectoryInfo, int maxDepth, FileSystemTraversalOptions traversalOptions, IPredicate<FileInfo>? filePredicate, IPredicate<DirectoryInfo>? directoryPredicate, IComparer<FileSystemInfo>? comparer, Func<FileInfo, TFileInfo> selector);

  public static TFileInfo[] GetFiles<TFileInfo>(this DirectoryInfo startDirectoryInfo, string searchPattern, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, IPredicate<FileInfo>? filePredicate, IPredicate<DirectoryInfo>? directoryPredicate, IComparer<FileSystemInfo>? comparer, Func<FileInfo, TFileInfo> selector);

  public static TFileInfo[] GetFiles<TFileInfo>(this DirectoryInfo startDirectoryInfo, string searchPattern, int maxDepth, FileSystemTraversalOptions traversalOptions, IPredicate<FileInfo>? filePredicate, IPredicate<DirectoryInfo>? directoryPredicate, IComparer<FileSystemInfo>? comparer, Func<FileInfo, TFileInfo> selector);

  public static TFileInfo[] GetFiles<TFileInfo>(this DirectoryInfo startDirectoryInfo, Func<DirectoryInfo, string?> searchPatternSelector, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, IPredicate<FileInfo>? filePredicate, IPredicate<DirectoryInfo>? directoryPredicate, IComparer<FileSystemInfo>? comparer, Func<FileInfo, TFileInfo> selector);

  public static TFileInfo[] GetFiles<TFileInfo>(this DirectoryInfo startDirectoryInfo, Func<DirectoryInfo, string?> searchPatternSelector, int maxDepth, FileSystemTraversalOptions traversalOptions, IPredicate<FileInfo>? filePredicate, IPredicate<DirectoryInfo>? directoryPredicate, IComparer<FileSystemInfo>? comparer, Func<FileInfo, TFileInfo> selector);
  ```

  </details>
  <details><summary>Extended methods</summary>

  ``` csharp
  public static FileInfo[] GetFilesEx(this DirectoryInfo startDirectoryInfo, FileSystemTraversalOptions traversalOptions, Predicate<(FileInfo, IReadOnlyList<DirectoryInfo>)>? filePredicate, Predicate<(DirectoryInfo, IReadOnlyList<DirectoryInfo>)>? directoryPredicate, Comparison<FileSystemInfo>? comparison);

  public static FileInfo[] GetFilesEx(this DirectoryInfo startDirectoryInfo, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, Predicate<(FileInfo, IReadOnlyList<DirectoryInfo>)>? filePredicate, Predicate<(DirectoryInfo, IReadOnlyList<DirectoryInfo>)>? directoryPredicate, Comparison<FileSystemInfo>? comparison);

  public static FileInfo[] GetFilesEx(this DirectoryInfo startDirectoryInfo, int maxDepth, FileSystemTraversalOptions traversalOptions, Predicate<(FileInfo, IReadOnlyList<DirectoryInfo>)>? filePredicate, Predicate<(DirectoryInfo, IReadOnlyList<DirectoryInfo>)>? directoryPredicate, Comparison<FileSystemInfo>? comparison);

  public static FileInfo[] GetFilesEx(this DirectoryInfo startDirectoryInfo, string searchPattern, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, Predicate<(FileInfo, IReadOnlyList<DirectoryInfo>)>? filePredicate, Predicate<(DirectoryInfo, IReadOnlyList<DirectoryInfo>)>? directoryPredicate, Comparison<FileSystemInfo>? comparison);

  public static FileInfo[] GetFilesEx(this DirectoryInfo startDirectoryInfo, string searchPattern, int maxDepth, FileSystemTraversalOptions traversalOptions, Predicate<(FileInfo, IReadOnlyList<DirectoryInfo>)>? filePredicate, Predicate<(DirectoryInfo, IReadOnlyList<DirectoryInfo>)>? directoryPredicate, Comparison<FileSystemInfo>? comparison);

  public static FileInfo[] GetFilesEx(this DirectoryInfo startDirectoryInfo, Func<IReadOnlyList<DirectoryInfo>, string?> searchPatternSelector, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, Predicate<(FileInfo fileInfo, IReadOnlyList<DirectoryInfo> parentalDirectoryInfos)>? filePredicate, Predicate<(DirectoryInfo directoryInfo, IReadOnlyList<DirectoryInfo> parentalDirectoryInfos)>? directoryPredicate, Comparison<FileSystemInfo>? comparison);

  public static FileInfo[] GetFilesEx(this DirectoryInfo startDirectoryInfo, Func<IReadOnlyList<DirectoryInfo>, string?> searchPatternSelector, int maxDepth, FileSystemTraversalOptions traversalOptions, Predicate<(FileInfo fileInfo, IReadOnlyList<DirectoryInfo> parentalDirectoryInfos)>? filePredicate, Predicate<(DirectoryInfo directoryInfo, IReadOnlyList<DirectoryInfo> parentalDirectoryInfos)>? directoryPredicate, Comparison<FileSystemInfo>? comparison);

  public static FileInfo[] GetFilesEx(this DirectoryInfo startDirectoryInfo, FileSystemTraversalOptions traversalOptions, IPredicate<(FileInfo, IReadOnlyList<DirectoryInfo>)>? filePredicate, IPredicate<(DirectoryInfo, IReadOnlyList<DirectoryInfo>)>? directoryPredicate, IComparer<FileSystemInfo>? comparer);

  public static FileInfo[] GetFilesEx(this DirectoryInfo startDirectoryInfo, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, IPredicate<(FileInfo, IReadOnlyList<DirectoryInfo>)>? filePredicate, IPredicate<(DirectoryInfo, IReadOnlyList<DirectoryInfo>)>? directoryPredicate, IComparer<FileSystemInfo>? comparer);

  public static FileInfo[] GetFilesEx(this DirectoryInfo startDirectoryInfo, int maxDepth, FileSystemTraversalOptions traversalOptions, IPredicate<(FileInfo, IReadOnlyList<DirectoryInfo>)>? filePredicate, IPredicate<(DirectoryInfo, IReadOnlyList<DirectoryInfo>)>? directoryPredicate, IComparer<FileSystemInfo>? comparer);

  public static FileInfo[] GetFilesEx(this DirectoryInfo startDirectoryInfo, string searchPattern, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, IPredicate<(FileInfo, IReadOnlyList<DirectoryInfo>)>? filePredicate, IPredicate<(DirectoryInfo, IReadOnlyList<DirectoryInfo>)>? directoryPredicate, IComparer<FileSystemInfo>? comparer);

  public static FileInfo[] GetFilesEx(this DirectoryInfo startDirectoryInfo, string searchPattern, int maxDepth, FileSystemTraversalOptions traversalOptions, IPredicate<(FileInfo, IReadOnlyList<DirectoryInfo>)>? filePredicate, IPredicate<(DirectoryInfo, IReadOnlyList<DirectoryInfo>)>? directoryPredicate, IComparer<FileSystemInfo>? comparer);

  public static FileInfo[] GetFilesEx(this DirectoryInfo startDirectoryInfo, Func<IReadOnlyList<DirectoryInfo>, string?> searchPatternSelector, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, IPredicate<(FileInfo fileInfo, IReadOnlyList<DirectoryInfo> parentalDirectoryInfos)>? filePredicate, IPredicate<(DirectoryInfo directoryInfo, IReadOnlyList<DirectoryInfo> parentalDirectoryInfos)>? directoryPredicate, IComparer<FileSystemInfo>? comparer);

  public static FileInfo[] GetFilesEx(this DirectoryInfo startDirectoryInfo, Func<IReadOnlyList<DirectoryInfo>, string?> searchPatternSelector, int maxDepth, FileSystemTraversalOptions traversalOptions, IPredicate<(FileInfo fileInfo, IReadOnlyList<DirectoryInfo> parentalDirectoryInfos)>? filePredicate, IPredicate<(DirectoryInfo directoryInfo, IReadOnlyList<DirectoryInfo> parentalDirectoryInfos)>? directoryPredicate, IComparer<FileSystemInfo>? comparer);
  ```

  </details>
  <details><summary>Extended methods with custom output</summary>

  ``` csharp
  public static TFileInfo[] GetFilesEx<TFileInfo>(this DirectoryInfo startDirectoryInfo, FileSystemTraversalOptions traversalOptions, Predicate<(FileInfo, IReadOnlyList<DirectoryInfo>)>? filePredicate, Predicate<(DirectoryInfo, IReadOnlyList<DirectoryInfo>)>? directoryPredicate, Comparison<FileSystemInfo>? comparison, Func<FileInfo, IReadOnlyList<DirectoryInfo>, TFileInfo> selector);

  public static TFileInfo[] GetFilesEx<TFileInfo>(this DirectoryInfo startDirectoryInfo, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, Predicate<(FileInfo, IReadOnlyList<DirectoryInfo>)>? filePredicate, Predicate<(DirectoryInfo, IReadOnlyList<DirectoryInfo>)>? directoryPredicate, Comparison<FileSystemInfo>? comparison, Func<FileInfo, IReadOnlyList<DirectoryInfo>, TFileInfo> selector);

  public static TFileInfo[] GetFilesEx<TFileInfo>(this DirectoryInfo startDirectoryInfo, int maxDepth, FileSystemTraversalOptions traversalOptions, Predicate<(FileInfo, IReadOnlyList<DirectoryInfo>)>? filePredicate, Predicate<(DirectoryInfo, IReadOnlyList<DirectoryInfo>)>? directoryPredicate, Comparison<FileSystemInfo>? comparison, Func<FileInfo, IReadOnlyList<DirectoryInfo>, TFileInfo> selector);

  public static TFileInfo[] GetFilesEx<TFileInfo>(this DirectoryInfo startDirectoryInfo, string searchPattern, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, Predicate<(FileInfo, IReadOnlyList<DirectoryInfo>)>? filePredicate, Predicate<(DirectoryInfo, IReadOnlyList<DirectoryInfo>)>? directoryPredicate, Comparison<FileSystemInfo>? comparison, Func<FileInfo, IReadOnlyList<DirectoryInfo>, TFileInfo> selector);

  public static TFileInfo[] GetFilesEx<TFileInfo>(this DirectoryInfo startDirectoryInfo, string searchPattern, int maxDepth, FileSystemTraversalOptions traversalOptions, Predicate<(FileInfo, IReadOnlyList<DirectoryInfo>)>? filePredicate, Predicate<(DirectoryInfo, IReadOnlyList<DirectoryInfo>)>? directoryPredicate, Comparison<FileSystemInfo>? comparison, Func<FileInfo, IReadOnlyList<DirectoryInfo>, TFileInfo> selector);

  public static TFileInfo[] GetFilesEx<TFileInfo>(this DirectoryInfo startDirectoryInfo, Func<IReadOnlyList<DirectoryInfo>, string?> searchPatternSelector, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, Predicate<(FileInfo fileInfo, IReadOnlyList<DirectoryInfo> parentalDirectoryInfos)>? filePredicate, Predicate<(DirectoryInfo directoryInfo, IReadOnlyList<DirectoryInfo> parentalDirectoryInfos)>? directoryPredicate, Comparison<FileSystemInfo>? comparison, Func<FileInfo, IReadOnlyList<DirectoryInfo>, TFileInfo> selector);

  public static TFileInfo[] GetFilesEx<TFileInfo>(this DirectoryInfo startDirectoryInfo, Func<IReadOnlyList<DirectoryInfo>, string?> searchPatternSelector, int maxDepth, FileSystemTraversalOptions traversalOptions, Predicate<(FileInfo fileInfo, IReadOnlyList<DirectoryInfo> parentalDirectoryInfos)>? filePredicate, Predicate<(DirectoryInfo directoryInfo, IReadOnlyList<DirectoryInfo> parentalDirectoryInfos)>? directoryPredicate, Comparison<FileSystemInfo>? comparison, Func<FileInfo, IReadOnlyList<DirectoryInfo>, TFileInfo> selector);

  public static TFileInfo[] GetFilesEx<TFileInfo>(this DirectoryInfo startDirectoryInfo, FileSystemTraversalOptions traversalOptions, IPredicate<(FileInfo, IReadOnlyList<DirectoryInfo>)>? filePredicate, IPredicate<(DirectoryInfo, IReadOnlyList<DirectoryInfo>)>? directoryPredicate, IComparer<FileSystemInfo>? comparer, Func<FileInfo, IReadOnlyList<DirectoryInfo>, TFileInfo> selector);

  public static TFileInfo[] GetFilesEx<TFileInfo>(this DirectoryInfo startDirectoryInfo, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, IPredicate<(FileInfo, IReadOnlyList<DirectoryInfo>)>? filePredicate, IPredicate<(DirectoryInfo, IReadOnlyList<DirectoryInfo>)>? directoryPredicate, IComparer<FileSystemInfo>? comparer, Func<FileInfo, IReadOnlyList<DirectoryInfo>, TFileInfo> selector);

  public static TFileInfo[] GetFilesEx<TFileInfo>(this DirectoryInfo startDirectoryInfo, int maxDepth, FileSystemTraversalOptions traversalOptions, IPredicate<(FileInfo, IReadOnlyList<DirectoryInfo>)>? filePredicate, IPredicate<(DirectoryInfo, IReadOnlyList<DirectoryInfo>)>? directoryPredicate, IComparer<FileSystemInfo>? comparer, Func<FileInfo, IReadOnlyList<DirectoryInfo>, TFileInfo> selector);

  public static TFileInfo[] GetFilesEx<TFileInfo>(this DirectoryInfo startDirectoryInfo, string searchPattern, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, IPredicate<(FileInfo, IReadOnlyList<DirectoryInfo>)>? filePredicate, IPredicate<(DirectoryInfo, IReadOnlyList<DirectoryInfo>)>? directoryPredicate, IComparer<FileSystemInfo>? comparer, Func<FileInfo, IReadOnlyList<DirectoryInfo>, TFileInfo> selector);

  public static TFileInfo[] GetFilesEx<TFileInfo>(this DirectoryInfo startDirectoryInfo, string searchPattern, int maxDepth, FileSystemTraversalOptions traversalOptions, IPredicate<(FileInfo, IReadOnlyList<DirectoryInfo>)>? filePredicate, IPredicate<(DirectoryInfo, IReadOnlyList<DirectoryInfo>)>? directoryPredicate, IComparer<FileSystemInfo>? comparer, Func<FileInfo, IReadOnlyList<DirectoryInfo>, TFileInfo> selector);

  public static TFileInfo[] GetFilesEx<TFileInfo>(this DirectoryInfo startDirectoryInfo, Func<IReadOnlyList<DirectoryInfo>, string?> searchPatternSelector, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, IPredicate<(FileInfo fileInfo, IReadOnlyList<DirectoryInfo> parentalDirectoryInfos)>? filePredicate, IPredicate<(DirectoryInfo directoryInfo, IReadOnlyList<DirectoryInfo> parentalDirectoryInfos)>? directoryPredicate, IComparer<FileSystemInfo>? comparer, Func<FileInfo, IReadOnlyList<DirectoryInfo>, TFileInfo> selector);

  public static TFileInfo[] GetFilesEx<TFileInfo>(this DirectoryInfo startDirectoryInfo, Func<IReadOnlyList<DirectoryInfo>, string?> searchPatternSelector, int maxDepth, FileSystemTraversalOptions traversalOptions, IPredicate<(FileInfo, IReadOnlyList<DirectoryInfo>)>? filePredicate, IPredicate<(DirectoryInfo directoryInfo, IReadOnlyList<DirectoryInfo> parentalDirectoryInfos)>? directoryPredicate, IComparer<FileSystemInfo>? comparer, Func<FileInfo, IReadOnlyList<DirectoryInfo>, TFileInfo> selector);
  ```

  </details>

- **`Copy`** methods - copy enumerated file objects.

  <details><summary>Regular methods</summary>

  ``` csharp
  public static int Copy(this DirectoryInfo sourceDirectoryInfo, FileSystemTraversalOptions traversalOptions, Predicate<FileSystemInfo>? predicate, Func<FileSystemInfo, TryOut<CopyOptions>> copying);

  public static int Copy(this DirectoryInfo sourceDirectoryInfo, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, Predicate<FileSystemInfo>? predicate, Func<FileSystemInfo, TryOut<CopyOptions>> copying);

  public static int Copy(this DirectoryInfo sourceDirectoryInfo, int maxDepth, FileSystemTraversalOptions traversalOptions, Predicate<FileSystemInfo>? predicate, Func<FileSystemInfo, TryOut<CopyOptions>> copying);

  public static int Copy(this DirectoryInfo sourceDirectoryInfo, string searchPattern, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, Predicate<FileSystemInfo>? predicate, Func<FileSystemInfo, TryOut<CopyOptions>> copying);

  public static int Copy(this DirectoryInfo sourceDirectoryInfo, string searchPattern, int maxDepth, FileSystemTraversalOptions traversalOptions, Predicate<FileSystemInfo>? predicate, Func<FileSystemInfo, TryOut<CopyOptions>> copying);

  public static int Copy(this DirectoryInfo sourceDirectoryInfo, Func<DirectoryInfo, string?> searchPatternSelector, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, Predicate<FileSystemInfo>? predicate, Func<FileSystemInfo, TryOut<CopyOptions>> copying);

  public static int Copy(this DirectoryInfo sourceDirectoryInfo, Func<DirectoryInfo, string?> searchPatternSelector, int maxDepth, FileSystemTraversalOptions traversalOptions, Predicate<FileSystemInfo>? predicate, Func<FileSystemInfo, TryOut<CopyOptions>> copying);

  public static int Copy(this DirectoryInfo sourceDirectoryInfo, FileSystemTraversalOptions traversalOptions, IPredicate<FileSystemInfo>? predicate, Func<FileSystemInfo, TryOut<CopyOptions>> copying);

  public static int Copy(this DirectoryInfo sourceDirectoryInfo, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, IPredicate<FileSystemInfo>? predicate, Func<FileSystemInfo, TryOut<CopyOptions>> copying);

  public static int Copy(this DirectoryInfo sourceDirectoryInfo, int maxDepth, FileSystemTraversalOptions traversalOptions, IPredicate<FileSystemInfo>? predicate, Func<FileSystemInfo, TryOut<CopyOptions>> copying);

  public static int Copy(this DirectoryInfo sourceDirectoryInfo, string searchPattern, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, IPredicate<FileSystemInfo>? predicate, Func<FileSystemInfo, TryOut<CopyOptions>> copying);

  public static int Copy(this DirectoryInfo sourceDirectoryInfo, string searchPattern, int maxDepth, FileSystemTraversalOptions traversalOptions, IPredicate<FileSystemInfo>? predicate, Func<FileSystemInfo, TryOut<CopyOptions>> copying);

  public static int Copy(this DirectoryInfo sourceDirectoryInfo, Func<DirectoryInfo, string?> searchPatternSelector, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, IPredicate<FileSystemInfo>? predicate, Func<FileSystemInfo, TryOut<CopyOptions>> copying);

  public static int Copy(this DirectoryInfo sourceDirectoryInfo, Func<DirectoryInfo, string?> searchPatternSelector, int maxDepth, FileSystemTraversalOptions traversalOptions, IPredicate<FileSystemInfo>? predicate, Func<FileSystemInfo, TryOut<CopyOptions>> copying);
  ```

  </details>
  <details><summary>Extended methods</summary>

  ``` csharp
  public static int CopyEx(this DirectoryInfo sourceDirectoryInfo, FileSystemTraversalOptions traversalOptions, Predicate<(FileSystemInfo, IReadOnlyList<DirectoryInfo>)>? predicate, Func<FileSystemInfo, TryOut<CopyOptions>> copying);

  public static int CopyEx(this DirectoryInfo sourceDirectoryInfo, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, Predicate<(FileSystemInfo, IReadOnlyList<DirectoryInfo>)>? predicate, Func<FileSystemInfo, TryOut<CopyOptions>> copying);

  public static int CopyEx(this DirectoryInfo sourceDirectoryInfo, int maxDepth, FileSystemTraversalOptions traversalOptions, Predicate<(FileSystemInfo, IReadOnlyList<DirectoryInfo>)>? predicate, Func<FileSystemInfo, TryOut<CopyOptions>> copying);

  public static int CopyEx(this DirectoryInfo sourceDirectoryInfo, string searchPattern, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, Predicate<(FileSystemInfo, IReadOnlyList<DirectoryInfo>)>? predicate, Func<FileSystemInfo, TryOut<CopyOptions>> copying);

  public static int CopyEx(this DirectoryInfo sourceDirectoryInfo, string searchPattern, int maxDepth, FileSystemTraversalOptions traversalOptions, Predicate<(FileSystemInfo, IReadOnlyList<DirectoryInfo>)>? predicate, Func<FileSystemInfo, TryOut<CopyOptions>> copying);

  public static int CopyEx(this DirectoryInfo sourceDirectoryInfo, Func<IReadOnlyList<DirectoryInfo>, string?> searchPatternSelector, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, Predicate<(FileSystemInfo fileSystemInfo, IReadOnlyList<DirectoryInfo> parentalDirectoryInfos)>? predicate, Func<FileSystemInfo, TryOut<CopyOptions>> copying);

  public static int CopyEx(this DirectoryInfo sourceDirectoryInfo, Func<IReadOnlyList<DirectoryInfo>, string?> searchPatternSelector, int maxDepth, FileSystemTraversalOptions traversalOptions, Predicate<(FileSystemInfo fileSystemInfo, IReadOnlyList<DirectoryInfo> parentalDirectoryInfos)>? predicate, Func<FileSystemInfo, TryOut<CopyOptions>> copying);

  public static int CopyEx(this DirectoryInfo sourceDirectoryInfo, FileSystemTraversalOptions traversalOptions, IPredicate<(FileSystemInfo, IReadOnlyList<DirectoryInfo>)>? predicate, Func<FileSystemInfo, TryOut<CopyOptions>> copying);

  public static int CopyEx(this DirectoryInfo sourceDirectoryInfo, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, IPredicate<(FileSystemInfo, IReadOnlyList<DirectoryInfo>)>? predicate, Func<FileSystemInfo, TryOut<CopyOptions>> copying);

  public static int CopyEx(this DirectoryInfo sourceDirectoryInfo, int maxDepth, FileSystemTraversalOptions traversalOptions, IPredicate<(FileSystemInfo, IReadOnlyList<DirectoryInfo>)>? predicate, Func<FileSystemInfo, TryOut<CopyOptions>> copying);

  public static int CopyEx(this DirectoryInfo sourceDirectoryInfo, string searchPattern, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, IPredicate<(FileSystemInfo, IReadOnlyList<DirectoryInfo>)>? predicate, Func<FileSystemInfo, TryOut<CopyOptions>> copying);

  public static int CopyEx(this DirectoryInfo sourceDirectoryInfo, string searchPattern, int maxDepth, FileSystemTraversalOptions traversalOptions, IPredicate<(FileSystemInfo, IReadOnlyList<DirectoryInfo>)>? predicate, Func<FileSystemInfo, TryOut<CopyOptions>> copying);

  public static int CopyEx(this DirectoryInfo sourceDirectoryInfo, Func<IReadOnlyList<DirectoryInfo>, string?> searchPatternSelector, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, IPredicate<(FileSystemInfo fileSystemInfo, IReadOnlyList<DirectoryInfo> parentalDirectoryInfos)>? predicate, Func<FileSystemInfo, TryOut<CopyOptions>> copying);

  public static int CopyEx(this DirectoryInfo sourceDirectoryInfo, Func<IReadOnlyList<DirectoryInfo>, string?> searchPatternSelector, int maxDepth, FileSystemTraversalOptions traversalOptions, IPredicate<(FileSystemInfo fileSystemInfo, IReadOnlyList<DirectoryInfo> parentalDirectoryInfos)>? predicate, Func<FileSystemInfo, TryOut<CopyOptions>> copying);
  ```

  </details>

- **`Move`** methods - move or rename filesystem objects.

  <details><summary>Regular methods</summary>

  ``` csharp
  public static int Move(this DirectoryInfo sourceDirectoryInfo, FileSystemTraversalOptions traversalOptions, Predicate<FileSystemInfo>? predicate, Func<FileSystemInfo, TryOut<MoveOptions>> moving);

  public static int Move(this DirectoryInfo sourceDirectoryInfo, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, Predicate<FileSystemInfo>? predicate, Func<FileSystemInfo, TryOut<MoveOptions>> moving);

  public static int Move(this DirectoryInfo sourceDirectoryInfo, int maxDepth, FileSystemTraversalOptions traversalOptions, Predicate<FileSystemInfo>? predicate, Func<FileSystemInfo, TryOut<MoveOptions>> moving);

  public static int Move(this DirectoryInfo sourceDirectoryInfo, string searchPattern, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, Predicate<FileSystemInfo>? predicate, Func<FileSystemInfo, TryOut<MoveOptions>> moving);

  public static int Move(this DirectoryInfo sourceDirectoryInfo, string searchPattern, int maxDepth, FileSystemTraversalOptions traversalOptions, Predicate<FileSystemInfo>? predicate, Func<FileSystemInfo, TryOut<MoveOptions>> moving);

  public static int Move(this DirectoryInfo sourceDirectoryInfo, Func<DirectoryInfo, string?> searchPatternSelector, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, Predicate<FileSystemInfo>? predicate, Func<FileSystemInfo, TryOut<MoveOptions>> moving);

  public static int Move(this DirectoryInfo sourceDirectoryInfo, Func<DirectoryInfo, string?> searchPatternSelector, int maxDepth, FileSystemTraversalOptions traversalOptions, Predicate<FileSystemInfo>? predicate, Func<FileSystemInfo, TryOut<MoveOptions>> moving);

  public static int Move(this DirectoryInfo sourceDirectoryInfo, FileSystemTraversalOptions traversalOptions, IPredicate<FileSystemInfo>? predicate, Func<FileSystemInfo, TryOut<MoveOptions>> moving);

  public static int Move(this DirectoryInfo sourceDirectoryInfo, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, IPredicate<FileSystemInfo>? predicate, Func<FileSystemInfo, TryOut<MoveOptions>> moving);

  public static int Move(this DirectoryInfo sourceDirectoryInfo, int maxDepth, FileSystemTraversalOptions traversalOptions, IPredicate<FileSystemInfo>? predicate, Func<FileSystemInfo, TryOut<MoveOptions>> moving);

  public static int Move(this DirectoryInfo sourceDirectoryInfo, string searchPattern, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, IPredicate<FileSystemInfo>? predicate, Func<FileSystemInfo, TryOut<MoveOptions>> moving);

  public static int Move(this DirectoryInfo sourceDirectoryInfo, string searchPattern, int maxDepth, FileSystemTraversalOptions traversalOptions, IPredicate<FileSystemInfo>? predicate, Func<FileSystemInfo, TryOut<MoveOptions>> moving);

  public static int Move(this DirectoryInfo sourceDirectoryInfo, Func<DirectoryInfo, string?> searchPatternSelector, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, IPredicate<FileSystemInfo>? predicate, Func<FileSystemInfo, TryOut<MoveOptions>> moving);

  public static int Move(this DirectoryInfo sourceDirectoryInfo, Func<DirectoryInfo, string?> searchPatternSelector, int maxDepth, FileSystemTraversalOptions traversalOptions, IPredicate<FileSystemInfo>? predicate, Func<FileSystemInfo, TryOut<MoveOptions>> moving);
  ```

  </details>
  <details><summary>Extended methods</summary>

  ``` csharp
  public static int MoveEx(this DirectoryInfo sourceDirectoryInfo, FileSystemTraversalOptions traversalOptions, Predicate<(FileSystemInfo, IReadOnlyList<DirectoryInfo>)>? predicate, Func<FileSystemInfo, TryOut<MoveOptions>> moving);

  public static int MoveEx(this DirectoryInfo sourceDirectoryInfo, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, Predicate<(FileSystemInfo, IReadOnlyList<DirectoryInfo>)>? predicate, Func<FileSystemInfo, TryOut<MoveOptions>> moving);

  public static int MoveEx(this DirectoryInfo sourceDirectoryInfo, int maxDepth, FileSystemTraversalOptions traversalOptions, Predicate<(FileSystemInfo, IReadOnlyList<DirectoryInfo>)>? predicate, Func<FileSystemInfo, TryOut<MoveOptions>> moving);

  public static int MoveEx(this DirectoryInfo sourceDirectoryInfo, string searchPattern, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, Predicate<(FileSystemInfo, IReadOnlyList<DirectoryInfo>)>? predicate, Func<FileSystemInfo, TryOut<MoveOptions>> moving);

  public static int MoveEx(this DirectoryInfo sourceDirectoryInfo, string searchPattern, int maxDepth, FileSystemTraversalOptions traversalOptions, Predicate<(FileSystemInfo, IReadOnlyList<DirectoryInfo>)>? predicate, Func<FileSystemInfo, TryOut<MoveOptions>> moving);

  public static int MoveEx(this DirectoryInfo sourceDirectoryInfo, Func<IReadOnlyList<DirectoryInfo>, string?> searchPatternSelector, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, Predicate<(FileSystemInfo fileSystemInfo, IReadOnlyList<DirectoryInfo> parentalDirectoryInfos)>? predicate, Func<FileSystemInfo, TryOut<MoveOptions>> moving);

  public static int MoveEx(this DirectoryInfo sourceDirectoryInfo, Func<IReadOnlyList<DirectoryInfo>, string?> searchPatternSelector, int maxDepth, FileSystemTraversalOptions traversalOptions, Predicate<(FileSystemInfo fileSystemInfo, IReadOnlyList<DirectoryInfo> parentalDirectoryInfos)>? predicate, Func<FileSystemInfo, TryOut<MoveOptions>> moving);

  public static int MoveEx(this DirectoryInfo sourceDirectoryInfo, FileSystemTraversalOptions traversalOptions, IPredicate<(FileSystemInfo, IReadOnlyList<DirectoryInfo>)>? predicate, Func<FileSystemInfo, TryOut<MoveOptions>> moving);

  public static int MoveEx(this DirectoryInfo sourceDirectoryInfo, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, IPredicate<(FileSystemInfo, IReadOnlyList<DirectoryInfo>)>? predicate, Func<FileSystemInfo, TryOut<MoveOptions>> moving);

  public static int MoveEx(this DirectoryInfo sourceDirectoryInfo, int maxDepth, FileSystemTraversalOptions traversalOptions, IPredicate<(FileSystemInfo, IReadOnlyList<DirectoryInfo>)>? predicate, Func<FileSystemInfo, TryOut<MoveOptions>> moving);

  public static int MoveEx(this DirectoryInfo sourceDirectoryInfo, string searchPattern, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, IPredicate<(FileSystemInfo, IReadOnlyList<DirectoryInfo>)>? predicate, Func<FileSystemInfo, TryOut<MoveOptions>> moving);

  public static int MoveEx(this DirectoryInfo sourceDirectoryInfo, string searchPattern, int maxDepth, FileSystemTraversalOptions traversalOptions, IPredicate<(FileSystemInfo, IReadOnlyList<DirectoryInfo>)>? predicate, Func<FileSystemInfo, TryOut<MoveOptions>> moving);

  public static int MoveEx(this DirectoryInfo sourceDirectoryInfo, Func<IReadOnlyList<DirectoryInfo>, string?> searchPatternSelector, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, IPredicate<(FileSystemInfo fileSystemInfo, IReadOnlyList<DirectoryInfo> parentalDirectoryInfos)>? predicate, Func<FileSystemInfo, TryOut<MoveOptions>> moving);

  public static int MoveEx(this DirectoryInfo sourceDirectoryInfo, Func<IReadOnlyList<DirectoryInfo>, string?> searchPatternSelector, int maxDepth, FileSystemTraversalOptions traversalOptions, IPredicate<(FileSystemInfo fileSystemInfo, IReadOnlyList<DirectoryInfo> parentalDirectoryInfos)>? predicate, Func<FileSystemInfo, TryOut<MoveOptions>> moving);
  ```

  </details>

- **`Delete`** methods - remove filesystem objects.

  <details><summary>Regular methods</summary>

  ``` csharp
  public static int Delete(this DirectoryInfo sourceDirectoryInfo, FileSystemTraversalOptions traversalOptions, Predicate<FileSystemInfo>? predicate, Func<FileSystemInfo, TryOut<DeleteOptions>> deleting);

  public static int Delete(this DirectoryInfo sourceDirectoryInfo, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, Predicate<FileSystemInfo>? predicate, Func<FileSystemInfo, TryOut<DeleteOptions>> deleting);

  public static int Delete(this DirectoryInfo sourceDirectoryInfo, int maxDepth, FileSystemTraversalOptions traversalOptions, Predicate<FileSystemInfo>? predicate, Func<FileSystemInfo, TryOut<DeleteOptions>> deleting);

  public static int Delete(this DirectoryInfo sourceDirectoryInfo, string searchPattern, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, Predicate<FileSystemInfo>? predicate, Func<FileSystemInfo, TryOut<DeleteOptions>> deleting);

  public static int Delete(this DirectoryInfo sourceDirectoryInfo, string searchPattern, int maxDepth, FileSystemTraversalOptions traversalOptions, Predicate<FileSystemInfo>? predicate, Func<FileSystemInfo, TryOut<DeleteOptions>> deleting);

  public static int Delete(this DirectoryInfo sourceDirectoryInfo, Func<DirectoryInfo, string?> searchPatternSelector, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, Predicate<FileSystemInfo>? predicate, Func<FileSystemInfo, TryOut<DeleteOptions>> deleting);

  public static int Delete(this DirectoryInfo sourceDirectoryInfo, Func<DirectoryInfo, string?> searchPatternSelector, int maxDepth, FileSystemTraversalOptions traversalOptions, Predicate<FileSystemInfo>? predicate, Func<FileSystemInfo, TryOut<DeleteOptions>> deleting);

  public static int Delete(this DirectoryInfo sourceDirectoryInfo, FileSystemTraversalOptions traversalOptions, IPredicate<FileSystemInfo>? predicate, Func<FileSystemInfo, TryOut<DeleteOptions>> deleting);

  public static int Delete(this DirectoryInfo sourceDirectoryInfo, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, IPredicate<FileSystemInfo>? predicate, Func<FileSystemInfo, TryOut<DeleteOptions>> deleting);

  public static int Delete(this DirectoryInfo sourceDirectoryInfo, int maxDepth, FileSystemTraversalOptions traversalOptions, IPredicate<FileSystemInfo>? predicate, Func<FileSystemInfo, TryOut<DeleteOptions>> deleting);

  public static int Delete(this DirectoryInfo sourceDirectoryInfo, string searchPattern, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, IPredicate<FileSystemInfo>? predicate, Func<FileSystemInfo, TryOut<DeleteOptions>> deleting);

  public static int Delete(this DirectoryInfo sourceDirectoryInfo, string searchPattern, int maxDepth, FileSystemTraversalOptions traversalOptions, IPredicate<FileSystemInfo>? predicate, Func<FileSystemInfo, TryOut<DeleteOptions>> deleting);

  public static int Delete(this DirectoryInfo sourceDirectoryInfo, Func<DirectoryInfo, string?> searchPatternSelector, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, IPredicate<FileSystemInfo>? predicate, Func<FileSystemInfo, TryOut<DeleteOptions>> deleting);

  public static int Delete(this DirectoryInfo sourceDirectoryInfo, Func<DirectoryInfo, string?> searchPatternSelector, int maxDepth, FileSystemTraversalOptions traversalOptions, IPredicate<FileSystemInfo>? predicate, Func<FileSystemInfo, TryOut<DeleteOptions>> deleting);
  ```

  </details>
  <details><summary>Extended methods</summary>

  ``` csharp
  public static int DeleteEx(this DirectoryInfo sourceDirectoryInfo, FileSystemTraversalOptions traversalOptions, Predicate<(FileSystemInfo, IReadOnlyList<DirectoryInfo>)>? predicate, Func<FileSystemInfo, TryOut<DeleteOptions>> deleting);

  public static int DeleteEx(this DirectoryInfo sourceDirectoryInfo, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, Predicate<(FileSystemInfo, IReadOnlyList<DirectoryInfo>)>? predicate, Func<FileSystemInfo, TryOut<DeleteOptions>> deleting);

  public static int DeleteEx(this DirectoryInfo sourceDirectoryInfo, int maxDepth, FileSystemTraversalOptions traversalOptions, Predicate<(FileSystemInfo, IReadOnlyList<DirectoryInfo>)>? predicate, Func<FileSystemInfo, TryOut<DeleteOptions>> deleting);

  public static int DeleteEx(this DirectoryInfo sourceDirectoryInfo, string searchPattern, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, Predicate<(FileSystemInfo, IReadOnlyList<DirectoryInfo>)>? predicate, Func<FileSystemInfo, TryOut<DeleteOptions>> deleting);

  public static int DeleteEx(this DirectoryInfo sourceDirectoryInfo, string searchPattern, int maxDepth, FileSystemTraversalOptions traversalOptions, Predicate<(FileSystemInfo, IReadOnlyList<DirectoryInfo>)>? predicate, Func<FileSystemInfo, TryOut<DeleteOptions>> deleting);

  public static int DeleteEx(this DirectoryInfo sourceDirectoryInfo, Func<IReadOnlyList<DirectoryInfo>, string?> searchPatternSelector, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, Predicate<(FileSystemInfo fileSystemInfo, IReadOnlyList<DirectoryInfo> parentalDirectoryInfos)>? predicate, Func<FileSystemInfo, TryOut<DeleteOptions>> deleting);

  public static int DeleteEx(this DirectoryInfo sourceDirectoryInfo, Func<IReadOnlyList<DirectoryInfo>, string?> searchPatternSelector, int maxDepth, FileSystemTraversalOptions traversalOptions, Predicate<(FileSystemInfo fileSystemInfo, IReadOnlyList<DirectoryInfo> parentalDirectoryInfos)>? predicate, Func<FileSystemInfo, TryOut<DeleteOptions>> deleting);

  public static int DeleteEx(this DirectoryInfo sourceDirectoryInfo, FileSystemTraversalOptions traversalOptions, IPredicate<(FileSystemInfo, IReadOnlyList<DirectoryInfo>)>? predicate, Func<FileSystemInfo, TryOut<DeleteOptions>> deleting);

  public static int DeleteEx(this DirectoryInfo sourceDirectoryInfo, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, IPredicate<(FileSystemInfo, IReadOnlyList<DirectoryInfo>)>? predicate, Func<FileSystemInfo, TryOut<DeleteOptions>> deleting);

  public static int DeleteEx(this DirectoryInfo sourceDirectoryInfo, int maxDepth, FileSystemTraversalOptions traversalOptions, IPredicate<(FileSystemInfo, IReadOnlyList<DirectoryInfo>)>? predicate, Func<FileSystemInfo, TryOut<DeleteOptions>> deleting);

  public static int DeleteEx(this DirectoryInfo sourceDirectoryInfo, string searchPattern, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, IPredicate<(FileSystemInfo, IReadOnlyList<DirectoryInfo>)>? predicate, Func<FileSystemInfo, TryOut<DeleteOptions>> deleting);

  public static int DeleteEx(this DirectoryInfo sourceDirectoryInfo, string searchPattern, int maxDepth, FileSystemTraversalOptions traversalOptions, IPredicate<(FileSystemInfo, IReadOnlyList<DirectoryInfo>)>? predicate, Func<FileSystemInfo, TryOut<DeleteOptions>> deleting);

  public static int DeleteEx(this DirectoryInfo sourceDirectoryInfo, Func<IReadOnlyList<DirectoryInfo>, string?> searchPatternSelector, SearchOption searchOption, FileSystemTraversalOptions traversalOptions, IPredicate<(FileSystemInfo fileSystemInfo, IReadOnlyList<DirectoryInfo> parentalDirectoryInfos)>? predicate, Func<FileSystemInfo, TryOut<DeleteOptions>> deleting);

  public static int DeleteEx(this DirectoryInfo sourceDirectoryInfo, Func<IReadOnlyList<DirectoryInfo>, string?> searchPatternSelector, int maxDepth, FileSystemTraversalOptions traversalOptions, IPredicate<(FileSystemInfo fileSystemInfo, IReadOnlyList<DirectoryInfo> parentalDirectoryInfos)>? predicate, Func<FileSystemInfo, TryOut<DeleteOptions>> deleting);
  ```

  </details>

<details><summary>Example</summary>

``` csharp

// Displaying the structure of file system objects from the initial directory with a depth of no more than four levels (all directories and files with names starting with an underscore and two digits) and sorting elements by name within each directory.
var items = new DirectoryInfo(@"C:\Test")
  .EnumerateFileSystemInfosEx("*", 4, FileSystemTraversalOptions.None,
      item => item.fileSystemInfo.IsDirectory() || Regex.IsMatch(item.fileSystemInfo.Name, @"^_\d{2}.+"),
      (x, y) => Comparer<string>.Default.Compare(x.Name, y.Name),
      (fsi, dis) => new { Name = fsi.FullName, Level = dis.Count });

```

</details>
