# Headless Examples
Examples of using WPF-MediaKit headless - without GUI, e.g. as a service.

## Play Sounds
```c#
static void Main(string[] args)
{
    _player = new MediaUriPlayer();
    _player.EnsureThread(ApartmentState.MTA);
    _player.Dispatcher.BeginInvoke(new Action(() =>
    {
        _player.Source = new Uri("[MyUri]"); // mp3, wma, m3u, ...
        _player.Play();
    }));
    Console.ReadKey();
}
```

### Grab Screenshots