## Definition

```c#
public partial class FilePreviewer : Control {}
```

## Usage

```xml
<FilePreviewer File="{x:Bind SelectedItems, Mode=OneWay}" />
```

## Extendability

If you want to use your own custom previewer for a certain file type, you can override the previewer update method as below.

```c#
public override void OnFilePropertyChanged(IFile oldValue, IFile newValue)
{
    if (...)
    {
        UpdatePreviewPresenter(new YourPreviewer());
        return;
    }

    base.OnFilePropertyChanged(oldValue, newValue);
}
```