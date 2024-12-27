## Definition

```c#
public partial class FilePreviewPresenter : Control {}
```
```c#
public interface IFilePreviewPresenterPrimitive : FrameworkElement {}
```

## Usage

```xml
<controls:FilePreviewPresenter ItemsSource="{x:Bind SelectedItems, Mode=OneWay}" />
```

## Implementation

```xml
<DataTemplate TargetType="controls:FilePreviewPresenter">
    <ContentPresenter /> <!--  Presenter  -->
</DataTemplate>
```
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
        PreviewPresenterType.Combined when CombinedFilePreview.TryCreate(newValue, out presenter) => presenter,
        PreviewPresenterType.PDF when PdfFilePreview.TryCreate(newValue, out presenter) => presenter,
        PreviewPresenterType.HTML when HtmlFilePreview.TryCreate(newValue, out presenter) => presenter,
        PreviewPresenterType.Image when ImageFilePreview.TryCreate(newValue, out presenter) => presenter,
        PreviewPresenterType.Video when VideoFilePreview.TryCreate(newValue, out presenter) => presenter,
        PreviewPresenterType.Markdown when MarkdownFilePreview.TryCreate(newValue, out presenter) => presenter,
#if WINDOWS
        _ when ShellFilePreview.TryCreate(newValue, out presenter) => presenter,
#endif
        _ => null,
    };

    if (presenter is not null)
        IsPreviewing = UpdatePreviewPresenter(presenter);

    IsPreviewing?.Invoke(this, new() { IsPreviewing = IsPreviewing });
}
```
```c#
public FrameworkElement? static IFilePreviewPresenterPrimitive.TryCreate(IEnumerable<IStorable> storables)
{
    return null;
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