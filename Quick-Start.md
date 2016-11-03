## Several quick start options are available:
* Download latest Xamstrap project and include Xamstrap project from the `src` into your project. Add reference as mentioned below:
  1. Xamstrap(Portable) - into portable project.
  2. Xamstrap(Portable) and Xamstrap.Droid - into android project.
  3. Xamstrap(Portable) and Xamstrap.iOS - into ios project. 
* Install Xamstrap with [Nuget](https://www.nuget.org/packages/Xamstrap/): `Install-Package Xamstrap -Pre`

## Configure Xamstrap
### iOS:
Add the following line inside `FinishedLaunching` method into `AppDelegate.cs`.

  `ResponsiveLabelRenderer obj;`

## How to use Xamstrap?