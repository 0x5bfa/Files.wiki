## Add a new tab

```c#
NavigationManager.AddNewTab(new WindowsFolder("C:\\Windows"), moveToNewTab: true);
```

## Get a tab

```c#
NavigationManager.GetCurrentTab();
```
```c#
NavigationManager.TryGetTab(index: 0);
```

## Save open tabs

```c#
NavigationManager.SaveOpenTabs();
```

## Open a new pane

```c#
NavigationManager.AddPane(tab, new WindowsFolder("C:\\Windows"));
```

## Open a file

```c#
NavigationManager.OpenFileExternally();
```
