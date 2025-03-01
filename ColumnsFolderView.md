## Implementation

```xml
<UserControl ...>

    <Grid x:Name="ColumnsGrid" />

</UserControl>
```

```c#
public IReadonlyCollection<IColumnFolderView> Columns { get; }
public event NewColumnAdded;

public ColumnsFolderView()
{
    InitializeComponents();

    // Add the first column
    AddColumn(CurrentRootFolder);
}

private void AddColumn(IFolder folder)
{
    if (ColumnsGrid.Children.Count != 0)
    {
        // Add a sizer
    }

    // Add a column
}
```

## Manipulation

```c#
private void ColumnsFolderView_ColumnAdded(object? sender, ColumnsFolderViewColumnAddedEventArgs e)
{
    if (e.Column)
    {}
}
```
