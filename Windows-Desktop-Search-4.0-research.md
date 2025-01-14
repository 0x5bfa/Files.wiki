## Using AQS, NQS or SQL

### Instantiation

```c#
HRESULT hr = default;
ComPtr<ISearchManager> pSearchManager = default;
ComPtr<ISearchCatalogManager> pSearchCatalogManager = default;
ComPtr<ISearchQueryHelper> pSearchQueryHelper = default;

hr = pSearchManager.CoCreateInstance<SearchManager>(/* CLSCTX.CLSCTX_LOCAL_SERVER */);
hr = pSearchManager.Get()->GetCatalog(L"SystemIndex", pSearchCatalogManager.GetAddressOf());
hr = pSearchCatalogManager.Get()->GetQueryHelper(pSearchQueryHelper.GetAddressOf());
```

## Using `ms-search` protocol

### 