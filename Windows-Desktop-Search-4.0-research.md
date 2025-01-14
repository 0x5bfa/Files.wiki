## The goal

Here, we're going to query storage objects with various query syntaxes in C# but more native-like, like how File Explorer executes file search.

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