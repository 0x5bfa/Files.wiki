## Trigger the context menu


![](https://i.sstatic.net/r7Z0N.png)

1. Register your app with `RegisterDragDrop`.
2. In the `IDropTarget.Drop` method:
    1. Obtain the `IShellFolder` interface for the drop path.
    2. Get the `IDropTarget` interface from this folder.
    3. Forward the `IDataObject` to the `DragEnter` and `Drop` methods.
    4. The `Drop` method will display the correct context menu.