Welcome to the WPF MediaKit wiki!

**Examples:**

* DvdPlayerElement

>
    <WPFMediaKit:DvdPlayerElement
        x:Name="dvdPlayer"
        Stretch="Fill"
        Volume="1"
        PlayOnInsert="true"
        LoadedBehavior="Play"
        />

    var player = new DvdPlayerElement();
    player.BeginInit();
    player.PlayOnInsert = true;
    player.DvdDirectory = new Uri(@"d:\VIDEO_TS");
    player.EndInit();
    panel.Children.Add(player);

* VideoCaptureElement (aka Webcam control)

>
    <WPFMediaKit:VideoCaptureElement
         x:Name="videoCapElement"
         LoadedBehavior="Play"
         DesiredPixelWidth="320"
         DesiredPixelHeight="240"
         Stretch="Fill"
         VideoCaptureSource="{Binding Path=CaptureDeviceName}"
         FPS="30"
         />