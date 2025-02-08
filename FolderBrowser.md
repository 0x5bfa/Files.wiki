## Definition

This user control contains multiple folder views and displays one of them at a time and manages backward/forward navigation stack. Since this is a *browsable* view within Files app, this control also inherits IAppBrowsable interface to provide i.e. display path, thumbnail, etc.

```c#
public sealed partial class FolderBrowser : UserControl, IAppBrowsable, IDisposable {}
```

## Usage

**Display a folder view**

```c#
// Instantiating with various types of folders
var browser = FolderBrowser() { Folder = new HomeFolder() };
browser =     FolderBrowser() { Folder = new WindowsFolder("Shell:ThisPC") }; // parse-able paths only
browser =     FolderBrowser() { Folder = new TagsFolder(tagId) };

// Add a new tab with a new browser instance
App.GetCurrentWindow().AddNewTab(browser, focus: true);

// Add a new pane with a new browser instance
App.GetCurrentWindow().GetCurrentTab().AddNewPane(browser, focus: true);
```

**Navigate back/forward/up**

```c#
public record struct FolderBrowserNavigationStack(BitmapImage thumbnail, string displayPath, string parsablePath);

// In FolderBrowser class
public readonly ObservableCollection<FolderBrowserNavigationStack> BackwardNavigationStack { get; }
public readonly ObservableCollection<FolderBrowserNavigationStack> ForwardNavigationStack { get; }
public FolderBrowserNavigationStack CurrentNavigation { get; }
```

```c#
var browser = App.GetCurrentWindow().GetCurrentTab().GetCurrentPane() as FolderBrowser;

if (browser.CanNavigateBack())
    browser.NavigateBack();

if (browser.CanNavigateUp())
    browser.NavigateUp();
```

## Using a specific view

```c#
public FolderBrowser()
{
    // Subscribe events from various views
    DetailsFolderView.VisibleColumnsChanged += DetailsFolderView_VisibleColumnsChanged;
    TreeFolderView.Loading += TreeFolderView_Loading;
}

public void DetailsFolderView_VisibleColumnsChanged(object? sender, DetailsViewColumnsChangedEventArgs e)
{
    if (e.AddColumn is null)
       return;

    // Save this change to database of either Windows or ours
}

public void TreeFolderView_Loading(object? sender, TreeViewFolderLoadingEventArgs e)
{
    if (e.RootFolder is null)
        rerun;

    // set bool value if folder should be expanded or not to each folder
    foreach (var folder in e.Folders)
    {
        var expanded = ...();
        e.Database[folder] = expanded;
    }

    e.Handled = true;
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
