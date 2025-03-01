## Definition

```c#

```

## Usage

```c#

```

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

    columnFolderView = new ColumnFolderView(folder);
    ColumnsGrid.ColumnDefinitions.Add(new() { Width = new(...) });
    columnFolderView.SetValue(Grid.ColumnProperty, ColumnsGrid.ColumnDefinitions.Count - 1);
    ColumnsGrid.Children.Add(columnFolderView);
}
```
