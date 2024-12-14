## `FolderBrowser`

This isn't part of Files Toolkit because this encapsulates expected folder views only.

In Files, FolderBrowser instance is associated to TabBarItem.

```c#
// Sample: Instantiating this:
var browser = FolderBrowser() { Folder = new HomeFolder() };
MainPageViewModel.CurrentTabItem.AddPaneAt(browser, index: -1);

// Sample: Accessing it
FolderBrowser browser = MainPageViewModel.CurrentTabItem.GetPaneAt(index: -1);
browser.ViewMode = (FolderViewMode)"Tiles";
```
```c#
[GeneratedDP] public /**/ RootFolder { get; set; }    // IFolder
[GeneratedDP] public /**/ Items { get; }              // Getter only
[GeneratedDP] public /**/ ViewMode { get; set; }
[GeneratedDP] public /**/ SelectedItems { get; set; }
[GeneratedDP] public /**/ ThumbnailSize { get; set; }
[GeneratedDP] public /**/ GroupById { get; set; }     // i.e. System.Audio.Format
[GeneratedDP] public /**/ SortById { get; set; }      // i.e. System.Audio.Format
[GeneratedDP] public /**/ SortDirection { get; set; } // i.e. Ascending
[GeneratedDP] public /**/ ItemSpacing { get; set; }
[GeneratedDP] public /**/ FolderViewSettings { get; } // Getter only
```
```xml
<FolderBrowser
    RootFolder="..."
    Items="..."
    ViewMode="..."
    SelectedItems="..."
    ThumbnailSize="..."
    GroupById="..."
    SortById="..."
    SortDirection="..."
    ItemSpacing="..."
    FolderViewSettings="..." />
```
```xml
<toolkit:SwitchPresenter
    TargetType="controls:FolderViewMode"
    Value="{x:Bind ViewMode, Mode=TwoWay}">
    <toolkit:Case Value="Tree">
        <controls:TreeFolderView
            RootFolder="{x:Bind RootFolder, Mode=TwoWay}"
            Items="{x:Bind Items, Mode=TwoWay}"
            SelectedItems="{x:Bind SelectedItems, Mode=TwoWay}"
            ThumbnailSize="{x:ThumbnailSize, Mode=TwoWay}"
            GroupById="{x:Bind GroupById, Mode=TwoWay}"
            FolderViewSettings="{x:Bind ViewModel.FolderViewSettings, Mode=TwoWay}" ... />
    </toolkit:Case>
    <toolkit:Case Value="SideBySide">
        <controls:SideBySideFolderView ... />
    </toolkit:Case>
    <toolkit:Case Value="Grid">
        <controls:GridFolderView ... />
    </toolkit:Case>
    <toolkit:Case Value="List">
        <controls:ListFolderView ... />
    </toolkit:Case>
    <toolkit:Case Value="Content">
        <controls:ContentFolderView ... />
    </toolkit:Case>
    <toolkit:Case Value="Tiles">
        <controls:TilesFolderView ... />
    </toolkit:Case>
    <toolkit:Case Value="Columns">
        <controls:ColumnsFolderView ... />
    </toolkit:Case>
    <toolkit:Case Value="Details">
        <controls:DetailsFolderView ... />
    </toolkit:Case>
    <toolkit:Case Value="Gallery">
        <controls:GalleryFolderView ... />
    </toolkit:Case>
    <toolkit:Case Value="Home">
        <controls:HomeFolderView ... />
    </toolkit:Case>
</toolkit:SwitchPresenter>
```

## `FolderViewMode`

This is not a enum but a string struct that can compared between its instances since user of these controls can add their own view modes.

```c#
public readonly struct FolderViewMode : IEquatable<FolderViewMode>
{
    string _value;

    // Operator overloads
}
```

## `IDefaultFolderViewSettings`

This represents storable-dependent view settings, which can be instantiated through IFolderViewSettingsProvider implemented in each storable.

```c#
public class WindowsFolderViewSettings :
    IDefaultFolderViewSettings,
    IColumnsFolderViewSettings,
    IDetailsFolderViewSettings,
    ITreeFolderViewSettings,
    ISideBySideViewSettings,
    IHomeFolderViewSettings {}

// IDefaultFolderViewSettings
public List<FolderViewMode> GetAvailableViewModes();
public string GetSortById();
public string GetGroupedById();
public FolderViewSortDirection GetSortDirection();
public uint GetItemSpacing();
public uint GetThumbnailSize();

// IColumnsFolderViewSettings
public uint GetColumnWidth(IFolder folder);

// IDetailsFolderViewSettings
public ObservableCollection<ITableViewColumn> DetailsViewAvailableColumns { get; }
public ObservableCollection<ITableViewColumn> DetailsViewVisibleColumns { get; }

// ITreeFolderViewSettings
public bool GetIfFolderIsExpanded(IFolder folder);

// ISideBySideFolderViewSettings
public bool SideBySideTreeViewIsEnabled();

// IHomeFolderViewSettings
public FolderViewMode GetHomeGroupViewMode(string propertyId);
```

## `IFolderView`

Defines what folder view has to expose. This basically should work as expected just by passing an IFolder object.

```xml
<!--  Default template  -->
<Grid>

    <SemanticZoom>
        <SemanticZoom.ZoomedInView>
            <ListView x:Name="ZoomedInListView" />
        </SemanticZoom.ZoomedInView>
        <SemanticZoom.ZoomedOutView>
            <ListView x:Name="ZoomedOutListView" />
        </SemanticZoom.ZoomedOutView>
    </SemanticZoom>

    <TextBlock Margin="0,120,0,0" Text="{x:Bind EmptyText, Mode=OneWay}" />

    <TeachingTip CloseButtonContent="" PreferredPlacement="Auto" Subtitle="" />

    <Canvas>
        <RectanglarSelectionVisual Target="{x:Bind ZoomedInListView}" />
    </Canvas>

</Grid>
```

```c#
// Properties
[GeneratedDP] public /**/ RootFolder { get; set; }
[GeneratedDP] public /**/ Items { get; set; }
[GeneratedDP] public /**/ SelectedItems { get; set; }
[GeneratedDP] public /**/ ThumbnailSize { get; set; }
[GeneratedDP] public /**/ Spacing { get; set; }
[GeneratedDP] public /**/ GroupById { get; set; }
[GeneratedDP] public /**/ SortById { get; set; }
[GeneratedDP] public /**/ SortDirection { get; set; }

// Methods
public bool ScrollTo(IStorable storable);
public bool ScrollTo(char c);
public bool ScrollToTop();
public bool ScrollToBottom();
public bool FocusSelectedItems();
public bool SelectItem(IStorable storable);
public bool DeselectedItem(IStorable storable);
public bool StartRenaming();
public bool ReloadThumbnail();

// Events
public event ItemDoubleClicked;
public event ItemClicked;
public event ItemMiddleClicked;
public event ItemRightClicked;
```

## `DetailsFolderView : IDetailsFolderView`

```c#
// Events
public event VisibleColumnAdded;
```

## `GridFolderView : IGridFolderView`

_None_

## `ListFolderView : IGridFolderView`

_None_

## `TilesFolderView : IGridFolderView`

_None_

## `ContentFolderView : IGridFolderView`

_None_

## `ColumnsFolderView : IColumnsFolderView`

```c#
// Properties
public IReadonlyCollection<IColumnFolderView> Columns { get; set; }

// Events
public event NewColumnAdded;
```

## `TreeFolderView : ITreeFolderView`

```c#
// Events
public event FolderExpanded;
public event FolderCollapsed;
```

## `GalleryFolderView : IGalleryFolderView`

_None_

## `HomeFolderView : HomeFolderView`

