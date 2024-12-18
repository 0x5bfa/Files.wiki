## Tab

```c#
// Add a new pane
NavigationManager.AddNewTab(new WindowsFolder("C:\\Windows"), moveToNewTab: true);
```
```c#
// Get the current tab
NavigationManager.GetCurrentTab();
```
```c#
// Save the open tabs to local
NavigationManager.SaveOpenTabs();
```

## Pane

```c#
// Add a new pane
NavigationManager.AddPane(tab, new WindowsFolder("C:\\Windows"));
```

## Misc

```c#
NavigationManager.OpenFileExternally();
```
