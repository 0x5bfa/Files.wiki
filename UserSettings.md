## UserSettings.Base.cs

```c#
namespace Files.App.Helpers;

public static partial class UserSettings : IDisposable
{
    private IDictionary<string, object?>? _cache;

    private UserSettings() {}

    public async Task<bool> InitializeAsync() {}

    public async Task<bool> ImportJsonAsync() {}

    public async Task<bool> ExportJsonAsync() {}

    private TValue? Get<TValue>(TValue? defaultValue, [CallerMemberName] string key = "")
    {
        if (String.IsNullOrWhiteSpace(propertyName)) return defaultValue;

        _cache ??= GetDeserialized();

        if (_cache.TryGetValue(key, out var cachedValue))
        {
            return obj is JsonElement jsonElement
                ? jsonElement.Deserialize<TValue>();
                : (TValue?)obj;
        }
        else
        {
            if (base.SetValue(key, defaultValue))
                _cache.TryAdd(key, defaultValue);

            return defaultValue;
        }
    }

    private virtual bool Set<TValue>(TValue? value, [CallerMemberName] string propertyName = "") {}

    public async Task DisposeAsync() {}
}
```