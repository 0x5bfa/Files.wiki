## Definition

```c#
public partial class Omnibar : Control {}
```

## Usage

```xml
```

## Implementation

```xml
<Omnibar>

    <Omnibar.Header>
        <StackPanel>
            <Button ... /> <!--  Backward  -->
            <Button ... /> <!--  Forward  -->
        </StackPanel>
    </Omnibar.Header>

    <Omnibar.Input>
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
    </Omnibar.Input>

    <Omnibar.Footer>
        <StackPanel>
            <Button ... /> <!--  Status Center  -->
        </StackPanel>
    </Omnibar.Footer>

</Omnibar>
```

