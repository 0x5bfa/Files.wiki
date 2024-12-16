## Definition

```c#
public partial class FilePreviewer : Control {}
```

## Usage

```xml
<FilePreviewer Files="{x:Bind SelectedItems, Mode=OneWay}" />
```

## Implementation

```c#
[GeneratedDependencyProperty]
public required partial IList<IFile> Files { get; set; }

public virtual partial void OnFilePropertyChanged(IList<IFile> oldValue, IList<IFile> newValue)
{
    if (windowsPreviewHandlerExists)
        UpdatePreviewPresenter(new ShellFilePreviewer(newValue)); // passes FrameworkElement
    else if (isPdf)
        UpdatePreviewPresenter(new PdfFilePreviewer(newValue));
    else if (isHtml)
        UpdatePreviewPresenter(new HtmlFilePreviewer(newValue));
    else if (isImage)
        UpdatePreviewPresenter(new ImageFilePreviewer(newValue));
    else if (isMarkdown)
        UpdatePreviewPresenter(new MarkdownFilePreviewer(newValue));
    else if (isVideo)
        UpdatePreviewPresenter(new VideoFilePreviewer(newValue));
}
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