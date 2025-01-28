## UserSettings.Base.cs

```c#
namespace Files.App.Helpers;

public static partial class UserSettings : IDisposable
{
    private UserSettings() {}

    public async Task<bool> InitializeAsync() {}

    public async Task<bool> ImportJsonAsync() {}

    public async Task<bool> ExportJsonAsync() {}

    private TValue? Get<TValue>(TValue? defaultValue, [CallerMemberName] string propertyName = "") {}

    private virtual bool Set<TValue>(TValue? value, [CallerMemberName] string propertyName = "") {}

    public async Task DisposeAsync() {}
}
```