## The goal

Here, we're going to query storage objects with various query syntaxes in C# but more native-like, like how File Explorer executes file search.

This is the steps your application has to do to query:
1. Initialize `ISearchQueryHelper` to get connection string
2. Convert AQS to SQL if necessary
3. Connect to `OLE DB`
4. Execute query through `OLE DB`

> [!NOTE]
> `ISearchDesktop` of WDS 2.x has been deprecated since Windows XP. The successor is `ISearchQueryHelper`.

### 1. Initialize ISearchQueryHelper

```c#
HRESULT hr = default;
ComPtr<ISearchManager> pSearchManager = default;
ComPtr<ISearchCatalogManager> pSearchCatalogManager = default;
ComPtr<ISearchQueryHelper> pSearchQueryHelper = default;

hr = pSearchManager.CoCreateInstance<SearchManager>(/* CLSCTX.CLSCTX_LOCAL_SERVER */);
hr = pSearchManager.Get()->GetCatalog(L"SystemIndex", pSearchCatalogManager.GetAddressOf());
hr = pSearchCatalogManager.Get()->GetQueryHelper(pSearchQueryHelper.GetAddressOf());
```

### 2. Convert AQS to SQL

```c#
pSearchQueryHelper.Get()->GenerateSQLFromUserQuery(...);
```

### 3. Connect to `OLE DB`

```c#
// Use official C# package instead of the raw COM interfaces.
using System.Data.OleDb;

using var connection = new OleDbConnection(connectionString);
connection.Open();

using car command = new OleDbCommand(sqlString, connection);

while (WDSResults.Read())
{
    // col 0 is our path in display format
    Console.WriteLine("{0}", WDSResults.GetString(0));
}
```