## Instantiation

```c#
HRESULT hr = default;
ComPtr<ISearchManager> pSearchManager = default;
ComPtr<ISearchCatalogManager> pSearchCatalogManager = default;

hr = pSearchManager.CoCreateInstance<SearchManager>(/* CLSCTX.CLSCTX_LOCAL_SERVER */);
hr = pSearchManager->GetCatalog(L"SystemIndex", pSearchCatalogManager.GetAddressOf());
```