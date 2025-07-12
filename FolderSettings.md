# Overview

## IFolderViewSettings

```cs
public class IFolderViewSettings
{
    public FolderViewLayoutMode LayoutMode { get; set; }

    public bool IsSortEnabled { get; } // e.g., false in Home folder
    public FolderViewSortDirection SortDirection { get; set; }
    public IStorageProperty SortedColumn { get; set; }

    public bool IsGroupByEnabled { get; set; } // e.g., false in Home folder
    public IStorageProperty GroupByProperty { get; set; }

    public int IconSize { get; set; }
}
```

## IDetailsFolderViewSettings

```cs
public interface IDetailsFolderViewSettings
{
    public IEnumerable<DetailsFolderViewColumn> GetVisibleColumns();
    public IEnumerable<DetailsFolderViewColumn> GetAvailableColumns();
}
```