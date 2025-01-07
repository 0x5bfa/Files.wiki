# Migrate WCT from 7.x to 8.x

Bla bla bla.

## Compatibility

### Controls

Name|Status|Remarks
---|:-:|---
AdaptiveGridView|❌|Superseded by [UniformGridLayout](https://learn.microsoft.com/en-us/windows/apps/design/controls/items-repeater#uniformgridlayout) for ItemsRepeater in WinUI.
BladeView|⚠️|For more info, visit [the tracking ticket](https://github.com/CommunityToolkit/Windows/issues/89).
CameraPreview|✅|Ported to [CameraPreview](https://learn.microsoft.com/en-us/dotnet/communitytoolkit/windows/camerapreview/) in 8.0.
Carousel|⚠️|
ColorPicker|✅|Ported to [ColorPicker](https://learn.microsoft.com/en-us/dotnet/communitytoolkit/windows/colorpicker/) in 8.1.
ConstrainedBox|⚠️|
DataGrid|❌<br/>🧪|Since the loc of this control reached approximately 30k, we're working on a lightweight control, DataTable, in WCT Labs.
DockPanel|✅|
DropShadowPanel|❌|Superseded by our own Attached Shadows in the Extensions and Media package.
Expander|❌|Superseded by Microsoft.UI.Xaml.Controls.Expander in WinUI.
Eyedropper|⚠️|
GridSplitter|✅|Ported to [GridSplitter](https://learn.microsoft.com/en-us/dotnet/communitytoolkit/windows/sizers/gridsplitter) in 8.0.
HeaderedContentControl|✅|Ported to [HeaderedContentControl](https://learn.microsoft.com/en-us/dotnet/communitytoolkit/windows/headeredcontrols/headeredcontentcontrol) in 8.0.
HeaderedItemsControl|✅|Ported to [HeaderedItemsControl](https://learn.microsoft.com/en-us/dotnet/communitytoolkit/windows/headeredcontrols/headereditemscontrol) in 8.0.
HeaderedTextBlock|❌|Superseded by HeaderedContentControl.
HeaderedTreeView|⚡️|Newly introduced to 8.0.
ImageCropper|✅|Ported to [ImageCropper](https://learn.microsoft.com/en-us/dotnet/communitytoolkit/windows/imagecropper/) in 8.0.
ImageEx|⚠️|
InAppNotification|❌|Superseded by the StackedNotificationsBehavior in our Behaviors package to build on top of the platform InfoBar control.
InfiniteCanvas|⚠️|
LayoutTransformControl|✅|Ported to [LayoutTransformControl](https://learn.microsoft.com/en-us/dotnet/communitytoolkit/windows/layouttransformcontrol/) in 8.0.
Loading|⚠️|
MarkdownTextBlock|♻️<br/>🧪|Since the parser of markdown was our own implementation and it was hard for us to maintain, we decided to discontinue the support of this control from 7.x. One of the community members has implemented a new MarkdownTextBlock that utilizes Markdig parser in Labs.
ListDetailsView|⚠️|
MetadataControl|✅|Ported to [MetadataControl](https://learn.microsoft.com/en-us/dotnet/communitytoolkit/windows/metadatacontrol/) in 8.0.
OrbitView|⚠️|
RadialGauge|✅|Ported to [RadialGauge](https://learn.microsoft.com/en-us/dotnet/communitytoolkit/windows/radialgauge/) in 8.0. in 8.0.
RangeSelector|✅|Ported to [RangeSelector](https://learn.microsoft.com/en-us/dotnet/communitytoolkit/windows/rangeselector/) in 8.0.
RemoteDevicePicker|⚠️|
RichSuggestBox|✅|Ported to [RichSuggestBox](https://learn.microsoft.com/en-us/dotnet/communitytoolkit/windows/richsuggestbox/) in 8.0.
RotatorTile|⚠️|
StaggeredLayout|✅|Ported to StaggeredLayout in 8.0.
StaggeredPanel|✅|Ported to StaggeredPanel in 8.0.
SwitchPresenter|♻️|Superseded by a new implementation, namely SwitchPresenter v2.
TabbedCommandBar|✅|Ported to [TabbedCommandBar](https://learn.microsoft.com/en-us/dotnet/communitytoolkit/windows/tabbedcommandbar/) in 8.1.
TextToolbar|⚠️|
TileControl|⚠️|
TokenizingTextBox|✅|Ported to [TokenizingTextBox](https://learn.microsoft.com/en-us/dotnet/communitytoolkit/windows/tokenizingtextbox/) in 8.0.
UniformGrid|✅|Ported to UniformGrid in 8.0.
WrapLayout|✅|Ported to WrapLayout in 8.0.
WrapPanel|✅|Ported to WrapPanel in 8.0.

❌: Discontinued
✅: Already ported
🧪: Experimenting
⚡️: Newly added
♻️: Internal implementation was changed
⚠️: Not yet ported