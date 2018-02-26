# Basic Examples

## `DvdPlayerElement`

```xml
<WPFMediaKit:DvdPlayerElement
    x:Name="dvdPlayer"
    Stretch="Fill"
    Volume="1"
    PlayOnInsert="true"
    LoadedBehavior="Play"
/>
```
```c#
var player = new DvdPlayerElement();
player.BeginInit();
player.PlayOnInsert = true;
player.DvdDirectory = new Uri(@"d:\VIDEO_TS");
player.EndInit();
panel.Children.Add(player);
```

## VideoCaptureElement (aka Webcam control)

```c#
<WPFMediaKit:VideoCaptureElement
    x:Name="videoCapElement"
    LoadedBehavior="Play"
    DesiredPixelWidth="320"
    DesiredPixelHeight="240"
    Stretch="Fill"
    VideoCaptureSource="{Binding Path=CaptureDeviceName}"
    FPS="30"
/>
```

## Clone video to another element
... or how to display one video in multiple elements at the same time. (See also [this answer](https://github.com/Sascha-L/WPF-MediaKit/issues/72#issuecomment-368341178) in Issues.)
```xml
<WPFMediaKit:VideoCaptureElement
    x:Name="myCamera"
    LoadedBehavior="Play"
    DesiredPixelWidth="1280"
    DesiredPixelHeight="960"
    Stretch="Fill"
    VideoCaptureSource="{Binding Path=CaptureDeviceName}"
    FPS="30"
/>
<ContentControl x:Name="myCameraCloneWrap" />
```
... and code: 
```c#
myCameraCloneWrap.Content = myCamera.CloneD3DRenderer();
```