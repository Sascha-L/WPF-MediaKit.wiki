# Usage

## Performance, HW Acceleration
WPF-MediaKit comes with two video renderers (`VideoRendererType`): `VideoMixingRenderer9` (VMR9) and `EnhancedVideoRenderer` (EVR). In order to use graphics card HW acceleration, you have to:
1. Compile EVR from the C++ source in this project.
2. **Manually** set LAV codec to use DXVA. E.g. by `CodecTweakTool.exe`: _DirectShow Filters_ -> _LAV Video decoder_ -> _Hardware Acceleration_ set to DXVA2.

However, without DXVA, the VMR9 takes less CPU than EVR. (Patches to EVR code are welcome.). See also the issues [#24](https://github.com/Sascha-L/WPF-MediaKit/issues/24) and [#31](https://github.com/Sascha-L/WPF-MediaKit/issues/24).