## Requirements

Our usecase makes the implementation very complicated and it has to be very flexible supporting normal usecases expected in other applications. First, wehave no idea how many columns and what columns have to be shown until actually it becomes at runtime. That means we don't have a specific item model to bind.

- [ ] Hard-coded columns support
- [ ] Dynamic columns support
- [ ] Column double-click-to-fit support
- [ ] Column resizing support

## Usage

### 1. Hard-coded columns

```xml
<local:TableView
    Grid.Row="1"
    Margin="32,16"
    VerticalAlignment="Top">
    <local:TableView.Columns>
        <local:TableViewTextColumn Binding="Name" Header="Name" />
        <local:TableViewTextColumn Binding="DateUpdated" Header="Date updated" />
        <local:TableViewTextColumn Binding="Type" Header="Type" />
        <local:TableViewTextColumn Binding="Size" Header="Size" />
    </local:TableView.Columns>
    <local:TableView.View>
        <ListView
            wct:ListViewExtensions.AlternateColor="{ThemeResource ControlFillColorTertiaryBrush}"
            ItemContainerStyle="{StaticResource TableViewListViewItemStyle}"
            ItemsSource="{x:Bind ViewModel.Items, Mode=OneWay}"
            Style="{StaticResource TableViewListViewStyle}">
            <ListView.ItemTemplate>
                <DataTemplate x:DataType="local:ItemModel">
                    <local:TableViewRow HorizontalAlignment="Left" />
                </DataTemplate>
            </ListView.ItemTemplate>
        </ListView>
    </local:TableView.View>
</local:TableView>
```

### 2. Dynamic columns

