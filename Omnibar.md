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
        <controls:OmnibarInputBox
            ActiveIcon="Path filled accented"
            InactiveIcon="Path"
            SuggestionItemTemplate=""
            Text="{x:Bind ViewModel.PathText, Mode=TwoWay}">
            <controls:BreadcrumbBar ItemsSource="{x:Bind ViewModel.Breadcrumbs, Mode=TwoWay}" />
        </controls:OmnibarInputBox>
        <!--  Palette  -->
        <controls:OmnibarInputBox
            ActiveIcon="Palette accented"
            InactiveIcon="Palette"
            SuggestionItemTemplate=""
            Text="{x:Bind ViewModel.PaletteText, Mode=TwoWay}">
            <controls:BreadcrumbBar ItemsSource="{x:Bind ViewModel.Breadcrumbs, Mode=TwoWay}" />
        </controls:OmnibarInputBox>
        <!--  Search  -->
        <controls:OmnibarInputBox
            ActiveIcon="Search filled accented"
            InactiveIcon="Search"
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
[GeneratedDependencyProperty]
public require partial FrameworkElement Header { get; set; }

[GeneratedDependencyProperty]
public require partial FrameworkElement Footer { get; set; }

[GeneratedDependencyProperty]
public require partial IList InputBoxes { get; set; }

[GeneratedDependencyProperty]
public require partial OmnibarInputBox CurrentInputBox { get; set; }

[GeneratedDependencyProperty]
public require partial bool IsInputMode { get; set; }
```

**OmnibarInputBox**

```c#
```