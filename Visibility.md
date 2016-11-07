Xamstrap include wide rage of classes that can help to show and hide elements based on screen size.


| :arrow_down: Class / Screen Size :arrow_right: | (xs) Extra Small | (sm) Small | (md) Medium | (lg) Large | (xl) Extra Large |
|:---------------------:|:----------------:|:----------:|:-----------:|:----------:|:----------------:|
|`hidden-xs`|:white_check_mark:|:negative_squared_cross_mark:|:negative_squared_cross_mark:|:negative_squared_cross_mark:|:negative_squared_cross_mark:|
|`hidden-sm`|:negative_squared_cross_mark:|:white_check_mark:|:negative_squared_cross_mark:|:negative_squared_cross_mark:|:negative_squared_cross_mark:|
|`hidden-md`|:negative_squared_cross_mark:|:negative_squared_cross_mark:|:white_check_mark:|:negative_squared_cross_mark:|:negative_squared_cross_mark:|
|`hidden-lg`|:negative_squared_cross_mark:|:negative_squared_cross_mark:|:negative_squared_cross_mark:|:white_check_mark:|:negative_squared_cross_mark:|
|`hidden-xl`|:negative_squared_cross_mark:|:negative_squared_cross_mark:|:negative_squared_cross_mark:|:negative_squared_cross_mark:|:white_check_mark:|

:white_check_mark: Hidden | :negative_squared_cross_mark: Visible 

As shown in the above table `Control:Div` marked with particular class will be hidden in that screen size and visible in all other screen size.In the sample below when a div marked with `hidden-sm`, it will be hidden for small screen size and visible for all other screen sizes.

**Sample Code**

    <Control:Div Attached:ResponsiveProperty.Class="hidden-sm">
          <Label Text="I will be hidden in sm(small) screen size."></Label>
    </Control:Div>