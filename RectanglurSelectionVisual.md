## Definition



## Usage

```c#
private IEnumerable<ItemsControl> _Targets;
public IEnumerable<ItemsControl> Targets { get; set; }

public HomeFolderView()
{
    Targets =
    [
        QuickAccessFolderView.ItemsControl,
        DrivesFolderView.ItemsControl,
        FileTagsFolderView.ItemsControl,
        RecentFilesFolderView.ItemsControl,
    ];
}
```
```xml
<RectabglurSelectionVisual
    Targets="{x:Bind ItemsControls, Mode=OneWay}" />
```

## Implementation


```c#
[GDP] public /**/ IEnumerable<ItemsControl> Targets { get; set; }
```
