Xamstrap include an easy to use tab system. As shown in the [Quick start](https://github.com/veloxcore/Xamstrap/wiki/Quick-Start#how-to-use-custom-controls) you first need to add custom control tab to your page. You can add as many tab items you want.Below is the list of properties that are used to make tab page.

## Properties

**Tab Properties**

|Name|Use|
|:---|:--|
|`TabHeaderTextColor`|Used to specify tab header text color. The same color will be applied to selected tab indicator.|
|`TabHeaderBackgroundColor`|Used to specify background color to tab header.| 
|`IsFixedTab`|Used to make a fix tab page, where total screen size is equally divided between all tab headers and it will disable tab header scrolling.|

**Tab Item Properties**

|Name|Use|
|:---|:--|
|`Title`|Used to give tab header.|
|`IsSelected`|Used to specify default selected tab.|

In the sample below we have added 7 tab items to tab with tab header text color as black, tab header background color as white and specified tab 1 as default selected tab. To make scroll-able tab header specified IsFixedTab to false. In the figures below first image is an output form portrait mode and second is an output for landscape mode.

>In case of long tab header it will be truncated.

<kbd>
<img src="https://github.com/veloxcore/Xamstrap/blob/master/screenshots/Tab/Tab%20Portrait.png" width="300">
</kbd>
>Fig(1) Portrait View

<kbd>
<img src="https://github.com/veloxcore/Xamstrap/blob/master/screenshots/Tab/Tab%20Landscape.png" width="600">
</kbd>
>Fig(2) Landscape View.

**Sample Code**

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