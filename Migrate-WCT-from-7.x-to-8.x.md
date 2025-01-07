# Migrate WCT from 7.x to 8.x

Bla bla bla.

## Compatibility

### Controls

Name|Status|Remarks
---|:-:|---
AdaptiveGridView|♻️|Superseded by [UniformGridLayout](https://learn.microsoft.com/en-us/windows/apps/design/controls/items-repeater#uniformgridlayout) for ItemsRepeater in WinUI.
BladeView|⚠️|For more info, visit [the tracking ticket](https://github.com/CommunityToolkit/Windows/issues/89).
CameraPreview|✅|Ported to [CameraPreview](https://learn.microsoft.com/en-us/dotnet/communitytoolkit/windows/camerapreview/) in 8.0.
Carousel|⚠️|?
ColorPicker|✅|Ported to [ColorPicker](https://learn.microsoft.com/en-us/dotnet/communitytoolkit/windows/colorpicker/) in 8.1.
ConstrainedBox|?|?
DataGrid|❌|Since the loc of this control reached approximately 30k, we're working on a lightweight control,DataTable, in WCT Labs.
DockPanel|✅|?
DropShadowPanel|♻️|Superseded by our own Attached Shadows in the Extensions and Media package.
Expander|♻️|Superseded by Microsoft.UI.Xaml.Controls.Expander in WinUI.
Eyedropper|⚠️|?
GridSplitter|✅|Ported to [GridSplitter](https://learn.microsoft.com/en-us/dotnet/communitytoolkit/windows/sizers/gridsplitter) in 8.0.
HeaderedContentControl|✅|Ported to HeaderedContentControl in 8.0.
HeaderedItemsControl|✅|Ported to HeaderedItemsControl in 8.0.
HeaderedTextBlock|❌|Superseded by HeaderedContentControl.
HeaderedTreeView|⚡️|Newly introduced to 8.0.
ImageCropper|✅|
ImageEx|⚠️|
InAppNotification|⚠️|
InfiniteCanvas|⚠️|
LayoutTransformControl|✅|
Loading|⚠️|
MarkdownTextBlock|⚠️|
ListDetailsView|⚠️|
MetadataControl|✅|
OrbitView|⚠️|
RadialGauge|✅|
RangeSelector|✅|
RemoteDevicePicker|⚠️|
RichSuggestBox||
RotatorTile|⚠️|
StaggeredLayout|⚠️|
StaggeredPanel|⚠️|
SwitchPresenter|✅|
TabbedCommandBar|✅|
TextToolbar|⚠️|
TileControl|⚠️|
TokenizingTextBox|✅|
UniformGrid|⚠️|
WrapLayout|⚠️|
WrapPanel|⚠️|


❌: Discontinued
✅: Already ported
🧪: Experiment
⚡️: Newly added
♻️: Superseded
⚠️: Not yet ported