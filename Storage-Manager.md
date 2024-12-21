## Converting string to IStorable

If you don't know what type to target to convert, this is helpful. If no suitable type found, the method throws an InvalidOperationException.

```c#
public IStorable ToStorable(this path);
```

## Cnvrrting IStorable to various kinds of paths.

```c#
// WindowsStorableHelper
string ToPath(this IWindowsStorable, WindowsStorablePathConversionType type);
```