## Definition

This is specifically designed and implemented for Files App Home page and corresponds with HomeFolder class.

```c#
public partial class HomeFolderView : IFolderView {}
```

## Usage

```c#
// General usage
var view = new HomeFolderView();

// Default FolderBrowser contains HomeFolderView
var browser = new FolderBrowser() { Folder = new HomeFolder(); };
```

## Implementation

```c#

```
