## Overview

There're 4 ways to execute querying storage objects:

Interface|Accessibility|Remarks
---|---|---
`IDesktopSearch`|Prior to Windows XP|Deprecated.
`ISearchQueryHelper` + OLE DB|Windows XP onwards|Deprecated.
`ISearchQueryHelper` + ADO (ActiveX Data Objects)|Windows XP onwards|Legacy.
`ISearchFolderItemFactory`|Windows 7 onwards|Preferred.

We're going to query storage objects with various query syntaxes in C# but more native-like using `ISearchFolderItemFactory`, like how File Explorer executes file search.

## Initialization

```c#
ComPtr<IShellItemArray> pSearchScope = ...; // Represents `FOLDERID_DocumentsLibrary`, for example.

ComPtr<ISearchFolderItemFactory> pSearchFolderItemFactory = default;
pSearchFolderItemFactory.CoCreateInstance(CLSCTX.CLSCTX_INPROC_SERVER);

pSearchFolderItemFactory.Get()->SetScope(pSearchScope.Get());
pSearchFolderItemFactory.Get()->SetDisplayName("Search Results");
```

## Set query object from AQS or NQS string

```c#
ComPtr<IQueryParserManager> pQueryParserManager = default;
ComPtr<IQueryParser> pQueryParser = default;
ComPtr<ICondition> pCondition = default;

pQueryParserManager.CoCreateInstance(CLSCTX.CLSCTX_INPROC_SERVER);
pQueryParserManager.Get()->CreateLoadedParser("SystemIndex", LOCALE_USER_DEFAULT, IID.IID_IQueryParser, pQueryParser.GetAddressOf());
pQueryParser.Get()->Parse(L"name:example AND size:>100", null, pCondition.GetAddressOf());

pSearchFolderItemFactory.Get()->SetCondition(pCondition.Get());
```

## Enumerate results

```c#
ComPtr<IShellItem> pSearchResultsFolder = default;

pSearchFolderItemFactory.Get()->GetShellItem(IID_IID.IShellItem, pSearchResultsFolder.GetAddressOf());


```

