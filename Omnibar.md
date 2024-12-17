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
        </StackPanel>
    </Omnibar.Header>

    <Omnibar.InputBoxes>
        <!--  Path  -->
        <OmnibarInputBox
            x:Name="PathInputBox"
            UnfocusedIcon=""
            InactiveIcon=""
            ActiveIcon=""
            SuggestionItemTemplate="" Text="">
            <BreadcrumbBar ItemsSource="" HideFirstItem="" />
        </OmnibarInputBox>
        <!--  Palette  -->
        <OmnibarInputBox
            UnfocusedFallbackTarget="{x:Bind PathInputBox, Mode=OneWay}"
            InactiveIcon=""
            FocusedIcon=""
            SuggestionItemTemplate=""
            Text="" />
        <!--  Search  -->
        <OmnibarInputBox
            InactiveIcon=""
            FocusedIcon=""
            FooterButtons=""
            SuggestionItemTemplate=""
            Text=""
            Tokens="" />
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