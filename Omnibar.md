## Definition

```c#
public partial class Omnibar : Control {}
public partial class OmnibarInputBox : Control {}
```

## Usage

When the Path input box is active and then unfocused, path breadcrumb will be shown.

```xml
<controls:Omnibar>

    <controls:Omnibar.Header>
        <StackPanel>
            <Button ... /> <!--  Backward  -->
            <Button ... /> <!--  Forward  -->
            <Button ... /> <!--  Up  -->
            <Button ... /> <!--  Refresh  -->
        </StackPanel>
    </controls:Omnibar.Header>

    <controls:Omnibar.InputBoxes>

        <!--  Path  -->
        <controls:OmnibarInputBox Text="{x:Bind ViewModel.PathText, Mode=TwoWay}">

            <controls:OmnibarInputBox.IconOnFocused>
                <controls:ThemedIcon Style="{StaticResource App.ThemedIcons.Path}" IsFilled="True" />
            </controls:OmnibarInputBox.IconOnFocused>
            <controls:OmnibarInputBox.IconOnUnfocused>
                <controls:ThemedIcon Style="{StaticResource App.ThemedIcons.Path}" />
            </controls:OmnibarInputBox.IconOnUnfocused>
            <controls:OmnibarInputBox.SuggestionItemTemplate>
                <DataTemplate x:DataType="item:OmnibarSuggestionItem">
                    ...
                </DataTemplate>
            </controls:OmnibarInputBox.SuggestionItemTemplate>

            <controls:OmnibarInputBox.ContentOnUnfocused>
                <controls:BreadcrumbBar ItemsSource="{x:Bind ViewModel.Breadcrumbs, Mode=TwoWay}" />
            </controls:OmnibarInputBox.ContentOnUnfocused>

        </controls:OmnibarInputBox>

        <!--  Palette  -->
        <controls:OmnibarInputBox
            IconOnFocused=""
            IconOnUnfocused=""
            SuggestionItemTemplate=""
            Text="{x:Bind ViewModel.PaletteText, Mode=TwoWay}">

            <controls:OmnibarInputBox.ContentOnUnfocused>
                <controls:BreadcrumbBar ItemsSource="{x:Bind ViewModel.Breadcrumbs, Mode=TwoWay}" />
            </controls:OmnibarInputBox.ContentOnUnfocused>

        </controls:OmnibarInputBox>

        <!--  Search  -->
        <controls:OmnibarInputBox
            ContentOnUnfocused=""
            IconOnFocused=""
            IconOnUnfocused=""
            SuggestionItemTemplate=""
            Text="{x:Bind ViewModel.SearchText, Mode=TwoWay}"
            Tokens="{x:Bind ViewModel.SearchTokens, Mode=TwoWay}">
            <controls:OmnibarInputBox.Footer>
                <Button ... /> <!--  Search Options  -->
            </controls:OmnibarInputBox.Footer>
        </controls:OmnibarInputBox>

    </controls:Omnibar.InputBoxes>

    <controls:Omnibar.Footer>
        <StackPanel>
            <Button ... /> <!--  Status Center  -->
        </StackPanel>
    </controls:Omnibar.Footer>

</controls:Omnibar>
```

## Implementation

**Omnibar**

```c#
[GDP] public require partial FrameworkElement Header { get; set; }
[GDP] public require partial FrameworkElement Footer { get; set; }
[GDP] public require partial IList<OmnibarInputBox> InputBoxes { get; set; }
[GDP] public require partial bool AnyIsActive { get; set; }
[GDP] public require partial OmnibarInputBox ActiveInputBox { get; set; }
```

**OmnibarInputBox**

```c#
[GDP] public require partial FrameworkElement Content { get; set; } // Shown when unfocused, if set.
[GDP] public require partial bool IsActive { get; set; }
[GDP] public require partial FrameworkElement Footer { get; set; }
[GDP] public require partial FrameworkElement ActiveIcon { get; set; }
[GDP] public require partial FrameworkElement InactiveIcon { get; set; }
[GDP] public require partial DataTemplate SuggestionItemTemplate { get; set; }
[GDP] public require partial string Text { get; set; }
[GDP] public require partial IList<RichToken> Tokens { get; set; }
```