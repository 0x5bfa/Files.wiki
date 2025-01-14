## Instantiation

```c#
ComPtr<ISearchManager> pSearchManager;
HRESULT hr = pSearchManager.CoCreateInstance<SearchManager>(/* CLSCTX.CLSCTX_LOCAL_SERVER */);
```