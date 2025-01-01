## Definition

```c#
public partial class Omnibar : Control {}
public partial class OmnibarInputBox : Control {}
```

## Usage

When the Path input box is active and then unfocused, path breadcrumb will be shown.

```xml
<controls:Omnibar CurrentActiveMode="{x:Bind ViewModel.CurrentActiveMode, Mode=OneWay}">

    <controls:Omnibar.Header>
        <StackPanel>
            <Button ... /> <!--  Backward  -->
            <Button ... /> <!--  Forward  -->
            <Button ... /> <!--  Up  -->
            <Button ... /> <!--  Refresh  -->
        </StackPanel>
    </controls:Omnibar.Header>

    <controls:Omnibar.Modes>

        <!--  Path  -->
        <controls:OmnibarMode Text="{x:Bind ViewModel.PathText, Mode=TwoWay}">

            <controls:OmnibarMode.IconOnActive>
                <controls:ThemedIcon Style="{StaticResource App.ThemedIcons.Path}" IsFilled="True" />
            </controls:OmnibarMode.IconOnActive>
            <controls:OmnibarMode.IconOnInactive>
                <controls:ThemedIcon Style="{StaticResource App.ThemedIcons.Path}" />
            </controls:OmnibarMode.IconOnInactive>
            <controls:OmnibarMode.SuggestionItemTemplate>
                <DataTemplate x:DataType="item:OmnibarSuggestionItem">
                    ...
                </DataTemplate>
            </controls:OmnibarMode.SuggestionItemTemplate>

            <controls:OmnibarMode.ContentOnInactive>
                <controls:BreadcrumbBar ItemsSource="{x:Bind ViewModel.Breadcrumbs, Mode=TwoWay}" />
            </controls:OmnibarMode.ContentOnInActive>

        </controls:OmnibarMode>

        <!--  Palette  -->
        <controls:OmnibarMode Text="{x:Bind ViewModel.PaletteText, Mode=TwoWay}">

            <controls:OmnibarMode.IconOnActive>
                <controls:ThemedIcon Style="{StaticResource App.ThemedIcons.Palette}" IsFilled="True" />
            </controls:OmnibarMode.IconOnActive>
            <controls:OmnibarMode.IconOnInactive>
                <controls:ThemedIcon Style="{StaticResource App.ThemedIcons.Palette}" />
            </controls:OmnibarMode.IconOnInactive>
            <controls:OmnibarMode.SuggestionItemTemplate>
                <DataTemplate x:DataType="item:OmnibarSuggestionItem">
                    ...
                </DataTemplate>
            </controls:OmnibarMode.SuggestionItemTemplate>

            <controls:OmnibarMode.ContentOnInactive>
                <controls:BreadcrumbBar ItemsSource="{x:Bind ViewModel.Breadcrumbs, Mode=TwoWay}" />
            </controls:OmnibarMode.ContentOnInactive>

        </controls:OmnibarMode>

        <!--  Search  -->
        <controls:OmnibarMode
            Text="{x:Bind ViewModel.SearchText, Mode=TwoWay}"
            Tokens="{x:Bind ViewModel.SearchTokens, Mode=TwoWay}">

            <controls:OmnibarMode.IconOnActive>
                <controls:ThemedIcon Style="{StaticResource App.ThemedIcons.Search}" IsFilled="True" />
            </controls:OmnibarMode.IconOnActive>
            <controls:OmnibarMode.IconOnInactive>
                <controls:ThemedIcon Style="{StaticResource App.ThemedIcons.Search}" />
            </controls:OmnibarMode.IconOnInactive>
            <controls:OmnibarMode.SuggestionItemTemplate>
                <DataTemplate x:DataType="item:OmnibarSuggestionItem">
                    ...
                </DataTemplate>
            </controls:OmnibarMode.SuggestionItemTemplate>

            <controls:OmnibarMode.Footer>
                <Button ... /> <!--  Search Options  -->
            </controls:OmnibarMode.Footer>

        </controls:OmnibarMode>

    </controls:Omnibar.Modes>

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