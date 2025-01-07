# Migrate WCT from 7.x to 8.x

Bla bla bla.

## Compatibility

### Controls

Name|Status|Remarks
---|---|---
AdaptiveGridView|♻️ Superseded by WinUI|Superseded by [UniformGridLayout](https://learn.microsoft.com/en-us/windows/apps/design/controls/items-repeater#uniformgridlayout) for ItemsRepeater
BladeView|⚠️ Not yet ported (p:3)|For more info, visit [the tracking ticket](https://github.com/CommunityToolkit/Windows/issues/89).
CameraPreview|✅ Ported to 8.0|Ported to [CameraPreview](https://learn.microsoft.com/en-us/dotnet/communitytoolkit/windows/camerapreview/).
Carousel|?|?
ColorPicker|✅ Ported to 8.1|Ported to [ColorPicker](https://learn.microsoft.com/en-us/dotnet/communitytoolkit/windows/colorpicker/).
ConstrainedBox|?|?
DataGrid|❌ Discontinued|Since the loc of this control reached approximately 30k, we're working on a lightweight control,DataTable, in WCT Labs.
DockPanel|?|?
DropShadowPanel|♻️ Superseded|Superseded by our own Attached Shadows in the Extensions and Media package.
Expander|♻️ Superseded by WinUI|
Eyedropper|?|?

❌: Discontinued
✅: Already ported
🧪: Experimenting a new
♻️: Superseded
⚠️: Not yet ported