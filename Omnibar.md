## Definition

```c#
public partial class Omnibar : Control {}
public partial class OmnibarInputBox : Control {}
```

## Usage

When the Path input box is active and then unfocused, path breadcrumb will be shown.

```xml
<Omnibar>

    <Omnibar.Header>
        <StackPanel>
            <Button ... /> <!--  Backward  -->
            <Button ... /> <!--  Forward  -->
            <Button ... /> <!--  Up  -->
            <Button ... /> <!--  Refresh  -->
        </StackPanel>
    </Omnibar.Header>

    <Omnibar.InputBoxes>
        <!--  Path  -->
        <OmnibarInputBox
            ActiveIcon="Path filled accented"
            InactiveIcon="Path"
            SuggestionItemTemplate=""
            Text="{x:Bind ViewModel.PathText, Mode=TwoWay}">
            <BreadcrumbBar ItemsSource="{x:Bind ViewModel.Breadcrumbs, Mode=TwoWay}" />
        </OmnibarInputBox>
        <!--  Palette  -->
        <OmnibarInputBox
            ActiveIcon="Palette accented"
            InactiveIcon="Palette"
            SuggestionItemTemplate=""
            Text="{x:Bind ViewModel.PaletteText, Mode=TwoWay}">
            <BreadcrumbBar ItemsSource="{x:Bind ViewModel.Breadcrumbs, Mode=TwoWay}" />
        </OmnibarInputBox>
        <!--  Search  -->
        <OmnibarInputBox
            ActiveIcon="Search filled accented"
            InactiveIcon="Search"
            SuggestionItemTemplate=""
            Text="{x:Bind ViewModel.SearchText, Mode=TwoWay}"
            Tokens="{x:Bind ViewModel.SearchTokens, Mode=TwoWay}">
            <OmnibarInputBox.Footer>
                <Button .../> <!--  Search Options  -->
            </OmnibarInputBox.Footer>
        </OmnibarInputBox>
    </Omnibar.InputBoxes>

    <Omnibar.Footer>
        <StackPanel>
            <Button ... /> <!--  Status Center  -->
        </StackPanel>
    </Omnibar.Footer>

</Omnibar>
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