## Definition

```c#
public partial class FilePreviewPresenter : Control {}
```

## Usage

```xml
<controls:FilePreviewPresenter ItemsSource="{x:Bind SelectedItems, Mode=OneWay}" />
```

## Implementation

```c#
[GDP] public required partial object ItemsSource { get; set; }
[GDP] public          partial bool   IsPreviewing { get; }

public event EventHandler IsPreviewing;

public virtual partial void OnFilePropertyChanged(object oldValue, object newValue)
{
    if (newValue is not IEnumerable<IStorable> storables)
        return;

    var type = this.GetPreviewPresenterType(storables);

    IFilePreviewPresenterPrimitive? presenter = type switch
    {
        PreviewPresenterType.Combined where CombinedFilePreview.TryCreate(newValue, out presenter) => presenter,
        PreviewPresenterType.PDF where PdfFilePreview.TryCreate(newValue, out presenter) => presenter,
        PreviewPresenterType.HTML where HtmlFilePreview.TryCreate(newValue, out presenter) => presenter,
        PreviewPresenterType.Image where ImageFilePreview.TryCreate(newValue, out presenter) => presenter,
        PreviewPresenterType.Video where VideoFilePreview.TryCreate(newValue, out presenter) => presenter,
        PreviewPresenterType.Markdown where MarkdownFilePreview.TryCreate(newValue, out presenter) => presenter,
#if WINDOWS
        _ where ShellFilePreview.TryCreate(newValue, out presenter) => presenter,
#endif
        _ => null,
    };

    if (presenter is not null)
        IsPreviewing = UpdatePreviewPresenter(presenter);

    IsPreviewing?.Invoke(this, new() { IsPreviewing = IsPreviewing });
}
```

## Extendability

If you want to use your own custom previewer for a certain file type, you can override the previewer update method as below.

```c#
public override void OnItemsSourcePropertyChanged(object oldValue, object newValue)
{
    if (...)
    {
        UpdatePreviewPresenter(new YourPreviewer());
        return;
    }

    base.OnFilePropertyChanged(oldValue, newValue);
}
```