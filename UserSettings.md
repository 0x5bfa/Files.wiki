## UserSettings.Base.cs

```c#
namespace Files.App.Helpers;

public static partial class UserSettings : IDisposable
{
    private IDictionary<string, object?>? _cache;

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

    private bool Set<TValue>(TValue? value, [CallerMemberName] string propertyName = "")
    {
        if (String.IsNullOrWhiteSpace(propertyName)) return defaultValue;

        _cache ??= GetDeserialized();

        if (_settingsCache.TryAdd(key, newValue))
        {
            return SaveSettings(_settingsCache);
        }
        else
        {
            bool isDifferent = _cache[key] is IEnumerable newEnumerable && value is IEnumerable oldEnumerable
                ? !enumerableValue.Cast<object>().SequenceEqual(enumerableNewValue.Cast<object>())
                : value != (object?)newValue;

            if (!isDifferent)
                return false;

            _cache[key] = value;
            return SaveSettings(_settingsCache);
        }
    }

    public async Task DisposeAsync() {}
}
```