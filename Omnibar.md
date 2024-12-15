## Definition

```c#
public partial class Omnibar : Control {}
```

## Usage

```xml
<Omnibar>

    <Omnibar.Header>
        <StackPanel>
            <Button ... /> <!--  Backward  -->
            <Button ... /> <!--  Forward  -->
        </StackPanel>
    </Omnibar.Header>

    <Omnibar.InputBox>
        <OmnibarItem
            Icon=""
            SuggestionItemTemplate="" /> <!--  Path  -->
        <OmnibarItem
            Icon=""
            SuggestionItemTemplate="" /> <!--  Palette  -->
        <OmnibarItem
            Icon=""
            FooterButtons=""
            SuggestionItemTemplate=""
            Tokens="" /> <!--  Search  -->
    </Omnibar.InputBox>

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
public require partial IList InputBox { get; set; }
```
