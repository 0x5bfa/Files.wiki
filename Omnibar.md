## Definition

```c#
public partial class Omnibar : Control {}
```

## Usage

When the Path input box is active and then unfocused, path breadcrumb will be shown.

```xml
<Omnibar>

    <Omnibar.Header>
        <StackPanel>
            <Button ... /> <!--  Backward  -->
            <Button ... /> <!--  Forward  -->
        </StackPanel>
    </Omnibar.Header>

    <Omnibar.InputBoxes>
        <OmnibarInputBox UnfocusedIcon="" InactiveIcon="" FocusedIcon="" SuggestionItemTemplate="" Text=""> <!--  Path  -->
            <BreadcrumbBar ItemsSource="" HideFirstItem="" />
        </OmnibarInputBox> 
        <OmnibarInputBox
            Icon=""
            SuggestionItemTemplate=""
            Text="" /> <!--  Palette  -->
        <OmnibarInputBox
            Icon=""
            FooterButtons=""
            SuggestionItemTemplate=""
            Text=""
            Tokens="" /> <!--  Search  -->
    </Omnibar.InputBoxes>

    <Omnibar.Footer>
        <StackPanel>
            <Button ... /> <!--  Status Center  -->
        </StackPanel>
    </Omnibar.Footer>

</Omnibar>
```

## Implementation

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
