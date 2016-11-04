Xamstrap include an easy to use tab system.By adding Tab Items to Tab it will create a Tab stracture.Also the default tab will be specified using IsSelected property.

> 1st image represent Portrait view and 2nd image represent Landscape view.

<img src="https://github.com/veloxcore/Xamstrap/blob/master/screenshots/Tab/Tab%20Portrait.png" width="300">
<img src="https://github.com/veloxcore/Xamstrap/blob/master/screenshots/Tab/Tab%20Landscape.png" width="600">

    <Control:Tab TabHeaderTextColor="Black" TabHeaderBackgroundColor="White" IsFixedTab="False" >
        <Control:Tab.TabItems>
            <Control:TabItem Title="Tab 1"  IsSelected="true">
                <Label Text="This is tab page 1.Slider finger over tab titles to scroll between different tab.Default selected tab will be specified by setting IsSelected to true." BackgroundColor="White" HorizontalOptions="Center" VerticalOptions="Center" FontSize="20" TextColor="Gray" Margin="10,0,0,0"></Label>
            </Control:TabItem>
            <Control:TabItem Title="Tab 2">
                <Label Text="This is tab page 2" BackgroundColor="White" HorizontalOptions="Center" VerticalOptions="Center" FontSize="20" TextColor="Gray"></Label>
            </Control:TabItem>
            <Control:TabItem Title="Tab 3">
                <Label Text="This is tab page 3" BackgroundColor="White" HorizontalOptions="Center" VerticalOptions="Center" FontSize="20" TextColor="Gray"></Label>
            </Control:TabItem>
            <Control:TabItem Title="Tab 4">
                <Label Text="This is tab page 4" BackgroundColor="White" HorizontalOptions="Center" VerticalOptions="Center" FontSize="20" TextColor="Gray"></Label>
            </Control:TabItem>
            <Control:TabItem Title="Tab 5" IsSelected="true">
                <Label Text="This is tab page 5" BackgroundColor="White" HorizontalOptions="Center" VerticalOptions="Center" FontSize="20" TextColor="Gray"></Label>
            </Control:TabItem>
            <Control:TabItem Title="Tab 6">
                <Label Text="This is tab page 6" BackgroundColor="White" HorizontalOptions="Center" VerticalOptions="Center" FontSize="20" TextColor="Gray"></Label>
            </Control:TabItem>
            <Control:TabItem Title="Tab 7 Long Title" >
                <Label Text="This is tab page 7 with long title." BackgroundColor="White" HorizontalOptions="Center" VerticalOptions="Center" FontSize="20" TextColor="Gray"></Label>
            </Control:TabItem>     
       </Control:Tab.TabItems>
    </Control:Tab>