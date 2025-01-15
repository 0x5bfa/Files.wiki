## Overview

There're 4 ways to execute querying storage objects:

Interface|Introduction|Remarks
---|---|---
`IDesktopSearch`|Prior to Windows XP|Deprecated.
`ISearchQueryHelper` + OLE DB|Windows XP onwards|Deprecated.
`ISearchQueryHelper` + ADO (ActiveX Data Objects)|Windows XP onwards|Legacy.
`ISearchFolderItemFactory`|Windows 7|Preferred.

We're going to query storage objects with various query syntaxes in C# but more native-like using `ISearchFolderItemFactory`, like how File Explorer executes file search.

