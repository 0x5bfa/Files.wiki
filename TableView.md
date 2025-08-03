## Usage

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

## Requirements

- [ ] Double-click to fit the column