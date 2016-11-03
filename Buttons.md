Xamstrap includes a large numbers of classes to create different types of buttons.Use any of the available button classes to quickly create a styled button.

## Button Styles
Use any of the available button style classes like btn-default, btn-primary, btn-success, btn-info, btn-warning, btn-danger,btn-link to quickly create a styled button.

<img src="https://github.com/veloxcore/Xamstrap/blob/master/screenshots/Buttons/Button%20Styles.png" width="300">

      <Button Text="Default"  Attached:ResponsiveProperty.Class="btn-default"></Button>
      <Button Text="Primary"  Attached:ResponsiveProperty.Class="btn-primary"></Button>
      <Button Text="Success"  Attached:ResponsiveProperty.Class="btn-success"></Button>
      <Button Text="Info"     Attached:ResponsiveProperty.Class="btn-info"></Button>
      <Button Text="Warning"  Attached:ResponsiveProperty.Class="btn-warning"></Button>
      <Button Text="Danger"   Attached:ResponsiveProperty.Class="btn-danger"></Button>
      <Button Text="Link"     Attached:ResponsiveProperty.Class="btn-link"></Button>

## Button Size
Different size of button are created using button size classes btn-xs, btn-sm, btn-md, btn-lg. In case of buttons only the height of buttons are calculated by this classes, width of the buttons must be provided using WidthRequest.

<img src="https://github.com/veloxcore/Xamstrap/blob/master/screenshots/Buttons/Button%20sizes.png" width="300">

      <Button Text="Extra Small" Attached:ResponsiveProperty.Class="btn-xs"></Button>
      <Button Text="Small" Attached:ResponsiveProperty.Class="btn-sm"></Button>
      <Button Text="Medium" Attached:ResponsiveProperty.Class="btn-md"></Button>
      <Button Text="Large" Attached:ResponsiveProperty.Class="btn-lg"></Button>

## Button Size With Style
Different size of button are created using button size classes btn-xs, btn-sm, btn-md, btn-lg and button style classes are added in-order to make different size of buttons with different styles.  

<img src="https://github.com/veloxcore/Xamstrap/blob/master/screenshots/Buttons/Button%20size%20with%20style.png" width="300">

      <Button Text="Extra Small" Attached:ResponsiveProperty.Class="btn-xs btn-primary"></Button>
      <Button Text="Small" Attached:ResponsiveProperty.Class="btn-sm btn-success"></Button>
      <Button Text="Medium" Attached:ResponsiveProperty.Class="btn-md btn-info"></Button>
      <Button Text="Large" Attached:ResponsiveProperty.Class="btn-lg btn-danger"></Button>

## Button Group
btn-group class is used to create a button group.Button's background color must be required in-order to btn-group to work perfectly.

<img src="https://github.com/veloxcore/Xamstrap/blob/master/screenshots/Buttons/Button%20Group.png" width="300">

      <Control:Div Attached:ResponsiveProperty.Class="btn-group">
        <Button Text="Button 1" Attached:ResponsiveProperty.Class="btn-primary"></Button>
        <Button Text="Button 2" Attached:ResponsiveProperty.Class="btn-primary"></Button>
        <Button Text="Button 3" Attached:ResponsiveProperty.Class="btn-primary"></Button>
      </Control:Div>

## Button Group Justified
btn-group-justified class is used to create a button group justified.It will divide equal space among all the button and arrange button side-by-side.Button's background color must be required in-order to btn-group to work perfectly.

<img src="https://github.com/veloxcore/Xamstrap/blob/master/screenshots/Buttons/Button%20Justified.png" width="300">

      <Control:Div Attached:ResponsiveProperty.Class="btn-group-justified" Margin="0,0,0,10">
        <Button Text="Button 1" Attached:ResponsiveProperty.Class="btn-primary"></Button>
        <Button Text="Button 2" Attached:ResponsiveProperty.Class="btn-primary"></Button>
        <Button Text="Button 3" Attached:ResponsiveProperty.Class="btn-primary"></Button>
      </Control:Div>