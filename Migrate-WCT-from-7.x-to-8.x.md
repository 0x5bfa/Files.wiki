# Summary

This inventory compares Windows Community Toolkit 7.x components with stable [8.2.251219](https://github.com/CommunityToolkit/Windows/releases/tag/v8.2.251219), the latest stable release. A ported component may still require code changes: package IDs and namespaces changed, and some APIs were reworked. See the [official migration guide](https://github.com/CommunityToolkit/Windows/wiki/Migration-Guide-from-v7-to-v8) before upgrading.

For UWP, use CommunityToolkit.Uwp.* packages; for Windows App SDK, use CommunityToolkit.WinUI.* packages. Both use CommunityToolkit.WinUI.* namespaces.

Statuses describe availability in the stable 8.2 packages; they do not guarantee source compatibility, behavior parity, or support on every Uno Platform target. Avoid mixing 7.x and 8.x UI packages because shared toolkit dependencies can conflict.

## Compatibility

- ❌: Discontinued or superseded by a platform API.
- ✅: Ported to an 8.x package.
- 🧪: Replacement is available only as an experiment in WCT Labs.
- ⚡️: Newly introduced in 8.x.
- ♻️: Ported with a renamed, moved, or materially changed implementation.
- ⚠️: Not available in stable 8.2.251219.

### Animations

Name|Status|Remarks
---|:-:|---
AnimationBuilder|✅|Available in the 8.x Animations package.
AnimationSet, AnimationDictionary, AnimationScope|✅|Ported.
Explicit and implicit animations|✅|Ported. Uno support is partial; see the platform caveat in the migration guide.
ImplicitAnimationSet|✅|Ported for UWP and WinUI. Not supported on Uno Platform.
Connected animations|✅|Ported for UWP and WinUI. Not supported on Uno Platform.
Typed, custom, and keyframe animations|✅|Ported, including scalar, vector, color, quaternion, and composition animation types.
Animation activities, actions, storyboard extensions, and ItemsReorderAnimation|✅|Ported.
Effect animations|♻️|Still available, but moved to the CommunityToolkit.WinUI.Media / CommunityToolkit.Uwp.Media packages and namespaces. See [Media package contents](https://www.nuget.org/packages/CommunityToolkit.WinUI.Media/).
Attached-shadow animations|⚡️|New in 8.x; includes animations for attached-shadow properties.
Lottie API|♻️|Use the separate [CommunityToolkit.WinUI.Lottie](https://www.nuget.org/packages/CommunityToolkit.WinUI.Lottie/) or CommunityToolkit.Uwp.Lottie package; see [Lottie-Windows](https://github.com/CommunityToolkit/Lottie-Windows).

### Controls

This table tracks user-facing controls; associated item types, helper classes, and event arguments are grouped with their parent control.

Name|Status|Remarks
---|:-:|---
AdaptiveGridView|❌|Superseded by [UniformGridLayout](https://learn.microsoft.com/en-us/windows/apps/design/controls/items-repeater#uniformgridlayout) used with [ItemsRepeater](https://learn.microsoft.com/en-us/windows/apps/design/controls/items-repeater).
BladeView / BladeItem|⚠️|Not in stable 8.2. Porting request [#89](https://github.com/CommunityToolkit/Windows/issues/89) remains in the backlog.
CameraPreview|✅|Ported in 8.0: [documentation](https://learn.microsoft.com/en-us/dotnet/communitytoolkit/windows/camerapreview/).
Carousel / CarouselItem / CarouselPanel|⚠️|Not included in stable 8.2.
ColorPicker|✅|Ported in 8.1: [documentation](https://learn.microsoft.com/en-us/dotnet/communitytoolkit/windows/colorpicker/).
ColorPickerButton|✅|Ported with ColorPicker in 8.1.
ConstrainedBox|✅|Ported in 8.0: [documentation](https://learn.microsoft.com/en-us/dotnet/communitytoolkit/windows/primitives/constrainedbox).
ContentSizer|⚡️|New in 8.0.
DataGrid|⚠️|Not included in the 8.x core packages. The [migration guide](https://github.com/CommunityToolkit/Windows/wiki/Migration-Guide-from-v7-to-v8) says the 7.x DataGrid can safely remain alongside 8.x packages; WCT Labs has an experimental DataTable.
DockPanel|✅|Ported in 8.0: [documentation](https://learn.microsoft.com/en-us/dotnet/communitytoolkit/windows/primitives/dockpanel).
DropShadowPanel|❌|Replaced by [AttachedCardShadow or AttachedDropShadow](https://learn.microsoft.com/en-us/dotnet/communitytoolkit/windows/extensions/attachedshadows).
EqualPanel|⚡️|New in 8.x.
Expander|❌|Use the [WinUI Expander](https://learn.microsoft.com/en-us/windows/apps/design/controls/expander).
Eyedropper / EyedropperToolButton|⚠️|Not included in the stable 8.2 controls API.
FluentColorPalette|✅|Ported.
GridSplitter|♻️|Ported in 8.0 with a rewritten implementation: [documentation](https://learn.microsoft.com/en-us/dotnet/communitytoolkit/windows/sizers/gridsplitter/).
HamburgerMenu|❌|Superseded by [NavigationView](https://learn.microsoft.com/en-us/windows/apps/design/controls/navigationview).
HeaderedContentControl|✅|Ported in 8.0: [documentation](https://learn.microsoft.com/en-us/dotnet/communitytoolkit/windows/headeredcontrols/headeredcontentcontrol/).
HeaderedItemsControl|♻️|Ported in 8.0. Orientation was removed; customize ItemsPanel instead. Use the new ItemsPresenter.Header and ItemsPresenter.Footer properties.
HeaderedTextBlock|❌|Use HeaderedContentControl with a TextBlock as its content.
HeaderedTreeView|⚡️|New in 8.0.
ImageCropper|✅|Ported in 8.0: [documentation](https://learn.microsoft.com/en-us/dotnet/communitytoolkit/windows/imagecropper/).
ImageEx|⚠️|No equivalent control is included in stable 8.2.
InAppNotification|❌|Replaced by StackedNotificationsBehavior over the platform InfoBar control.
InfiniteCanvas|⚠️|Not included in stable 8.2.
LayoutTransformControl|✅|Ported in 8.0: [documentation](https://learn.microsoft.com/en-us/dotnet/communitytoolkit/windows/layouttransformcontrol/).
ListDetailsView|⚠️|Not included in stable 8.2.
Loading|⚠️|Not included in stable 8.2.
MarkdownTextBlock|🧪|The 7.x implementation is not in the 8.x core packages. WCT Labs has a Markdig-based replacement available through its preview feed.
Menu|❌|Superseded by the platform [MenuBar](https://learn.microsoft.com/en-us/windows/apps/design/controls/menus).
MetadataControl|✅|Ported in 8.0: [documentation](https://learn.microsoft.com/en-us/dotnet/communitytoolkit/windows/metadatacontrol/).
OrbitView|⚠️|Not included in stable 8.2.
PropertySizer|⚡️|New in 8.0.
PullToRefreshListView|❌|Superseded by the platform [RefreshContainer](https://learn.microsoft.com/en-us/windows/apps/design/controls/pull-to-refresh).
RadialGauge|✅|Ported in 8.0: [documentation](https://learn.microsoft.com/en-us/dotnet/communitytoolkit/windows/radialgauge/).
RadialProgressBar|❌|Use the platform [ProgressRing](https://learn.microsoft.com/en-us/windows/apps/design/controls/progress-controls) with IsIndeterminate set to False.
RangeSelector|✅|Ported in 8.0: [documentation](https://learn.microsoft.com/en-us/dotnet/communitytoolkit/windows/rangeselector/).
RemoteDevicePicker|⚠️|Not included in stable 8.2.
RichSuggestBox|✅|Ported in 8.0: [documentation](https://learn.microsoft.com/en-us/dotnet/communitytoolkit/windows/richsuggestbox/).
RotatorTile|⚠️|Not included in stable 8.2.
ScrollHeader|❌|Use [FadeHeaderBehavior, QuickReturnHeaderBehavior, or StickyHeaderBehavior](https://learn.microsoft.com/en-us/dotnet/communitytoolkit/windows/behaviors/headerbehaviors). In 8.x attach the behavior to the header element, rather than its parent.
Segmented / SegmentedItem|⚡️|New in 8.0.
SettingsCard|⚡️|New in 8.0.
SettingsExpander|⚡️|New in 8.0.
SlidableListItem|❌|Superseded by the platform [SwipeControl](https://learn.microsoft.com/en-us/windows/apps/design/controls/swipe).
StaggeredLayout|✅|Ported in 8.0: [documentation](https://learn.microsoft.com/en-us/dotnet/communitytoolkit/windows/primitives/staggeredlayout).
StaggeredPanel|✅|Ported in 8.0: [documentation](https://learn.microsoft.com/en-us/dotnet/communitytoolkit/windows/primitives/staggeredpanel).
SwitchPresenter|♻️|Ported with a new v2 implementation: [documentation](https://learn.microsoft.com/en-us/dotnet/communitytoolkit/windows/primitives/switchpresenter).
TabbedCommandBar|✅|Ported in 8.1: [documentation](https://learn.microsoft.com/en-us/dotnet/communitytoolkit/windows/tabbedcommandbar/).
TabView|❌|Superseded by the platform [TabView](https://learn.microsoft.com/en-us/windows/apps/design/controls/tab-view).
TextToolbar|⚠️|Not included in stable 8.2.
TileControl|⚠️|Not included in stable 8.2.
TokenizingTextBox|✅|Ported in 8.0: [documentation](https://learn.microsoft.com/en-us/dotnet/communitytoolkit/windows/tokenizingtextbox/).
UniformGrid|✅|Ported in 8.0: [documentation](https://learn.microsoft.com/en-us/dotnet/communitytoolkit/windows/primitives/uniformgrid).
WrapLayout|✅|Ported in 8.0: [documentation](https://learn.microsoft.com/en-us/dotnet/communitytoolkit/windows/primitives/wraplayout).
WrapPanel|✅|Ported in 8.0: [documentation](https://learn.microsoft.com/en-us/dotnet/communitytoolkit/windows/primitives/wrappanel).

### Converters

Name|Status|Remarks
---|:-:|---
BoolNegationConverter|✅|
BoolToObjectConverter|✅|
BoolToVisibilityConverter|✅|
CollectionVisibilityConverter|✅|
ColorToDisplayNameConverter|✅|
DoubleToObjectConverter|✅|
DoubleToVisibilityConverter|✅|
EmptyCollectionToObjectConverter|✅|
EmptyObjectToObjectConverter|✅|
EmptyStringToObjectConverter|✅|
FileSizeToFriendlyStringConverter|✅|
FormatStringConverter|♻️|Ported as IFormattableToStringConverter in 8.x.
RemoteSystemKindToSymbolConverter|⚠️|Not included in the stable 8.2 Converters API.
ResourceNameToResourceStringConverter|✅|
StringFormatConverter|✅|
StringVisibilityConverter|✅|
SwitchConverter|⚡️|New in 8.2.
TaskResultConverter|✅|
TypeToObjectConverter|✅|
VisibilityToBoolConverter|✅|

## API References

| Area | 7.x API | 8.2 API |
| --- | --- | --- |
| Animations | [CommunityToolkit.WinUI.UI.Animations](https://learn.microsoft.com/en-us/dotnet/api/communitytoolkit.winui.ui.animations?view=win-comm-toolkit-dotnet-7.0) | [CommunityToolkit.WinUI.Animations](https://learn.microsoft.com/en-us/dotnet/api/communitytoolkit.winui.animations?view=win-comm-toolkit-dotnet-8.2) |
| Controls | [CommunityToolkit.WinUI.UI.Controls](https://learn.microsoft.com/en-us/dotnet/api/communitytoolkit.winui.ui.controls?view=win-comm-toolkit-dotnet-7.0) | [CommunityToolkit.WinUI.Controls](https://learn.microsoft.com/en-us/dotnet/api/communitytoolkit.winui.controls?view=win-comm-toolkit-dotnet-8.2) |
| Converters | [CommunityToolkit.WinUI.UI.Converters](https://learn.microsoft.com/en-us/dotnet/api/communitytoolkit.winui.ui.converters?view=win-comm-toolkit-dotnet-7.0) | [CommunityToolkit.WinUI.Converters](https://learn.microsoft.com/en-us/dotnet/api/communitytoolkit.winui.converters?view=win-comm-toolkit-dotnet-8.2) |
