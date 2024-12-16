## Definition

```c#
public partial class SidebarView : Control {}
```

## Usage

```xml
<SidebarView
    DisplayMode=""
    IsPaneOpen=""
    OpenPaneLength=""
    SelectedItem="">

    <SidebarView.MenuItems>
        <SidebarItem Text="Home" />
        <SidebarGroupItem Text="Pinned">
            ...
        </SidebarGroupItem>
    </SidebarView.MenuItems>

    <SidebarView.FooterItems>
        <SidebarItem Text="Settings" />
    </SidebarView.FooterItems>

    <SidebarView.Content>
        <Grid>
            <Toolbar />
            <!--  One or two FolderBrowser here  -->
            <DetailsPane />
            <TerminalView />
        </Grid>
    </SidebarView.Content>

</SidebarView>
```
