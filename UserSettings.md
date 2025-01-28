## UserSettings.Base.cs

```c#
namespace Files.App.Helpers;

public static partial class UserSettings : IDisposable
{
    private UserSettings() {}

    public async Task<bool> InitializeAsync() {}

    protected virtual TValue? Get<TValue>(TValue? defaultValue, [CallerMemberName] string propertyName = "") {}

    protected virtual bool Set<TValue>(TValue? value, [CallerMemberName] string propertyName = "") {}

    public async Task<bool> ImportJsonAsync() {}

    public async Task<bool> ExportJsonAsync() {}

    public async Task DisposeAsync() {}
}
```