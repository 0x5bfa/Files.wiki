# Overview

```
public class IFolderViewSettings
{
    public FolderViewLayoutMode LayoutMode { get; set; }

    public bool IsSortEnabled { get; } // e.g., false in Home folder
    public FolderViewSortDirection SortDirection { get; set; }
    public IStorageProperty SortedColumn { get; set; }

    public bool IsGroupByEnabled { get; set; }
    public IStorageProperty GroupByProperty { get; set; }


}
```

```
    public IEnumerable<DetailsFolderViewColumn> GetVisibleColumns();
    public IEnumerable<DetailsFolderViewColumn> GetAvailableColumns();
    public 
```