## Definition

```c#
public partial class FilePreviewer : Control {}
```
```c#
[GeneratedDependencyProperty]
public required partial IFile File { get; set; }

public virtual partial void OnFilePropertyChanged(IFile oldValue, IFile newValue)
{
    if (windowsPreviewHandlerExists)
        UpdatePreviewPresenter(new ShellFilePreviewer());
    else if (isPdf)
        UpdatePreviewPresenter(new PdfFilePreviewer());
    else if (isHtml)
        UpdatePreviewPresenter(new HtmlFilePreviewer());
    else if (isImage)
        UpdatePreviewPresenter(new ImageFilePreviewer());
    else if (isMarkdown)
        UpdatePreviewPresenter(new MarkdownFilePreviewer());
    else if (isVideo)
        UpdatePreviewPresenter(new VideoFilePreviewer());
}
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