## Overview

## Usage

### Cresting a new command

```c#
[RichCommand]
internal class NavigateBackAction : IAction {}
```

### Copy/Move action (example 1)

```c#
var folderView = App.GetCurrentTab().GetCurrentPane().FolderView;
var selectedItems = folderView.SelectedItems;
var statusCard = selectedItems.Count > 50 ? App.StatusCenter.AddCard(StatusCenterCardType.Prepare) : null;
folderView.RefreshCutMode();

ConcurrentBag<IStorable> targetItems;

selectedItems.ParallelForEachAsync(async item =>
{
    if (isCopyOperation && item.Storable is ICopyableStorable)
    {
        targetItems.Add(item.Storable);
    }
    else if(!isCopyOperation && item.Storable is IMoveableStorable)
    {
        targetItems.Add(item.Storable);
        item.SetCutMode(true);
    }
});
```

## Source generator

### RichCommandAttribute

```c#
[AttributeUsage(AttributeTargets.Class, AllowMultiple = false, Inherited = false)]
public sealed class RichCommandAttribute : Attribute {}
```

```c#
// CommandManager.g.cs
namespace global::Files.App.Data
{
    internal partial class CommandManager
    {
        public IRichCommand NavigateBack { get; } = new ActionCommand(CommandCodes.NavigateBack, new NavigateBackAction());
    }

    internal partial struct CommandCodes
    {
        internal CommandCodes NavigateBack = "NavigateBack";
    }
}
```