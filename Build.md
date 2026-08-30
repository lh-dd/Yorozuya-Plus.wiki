**Requirements for build**
> Visual Studio 2026<br>
> Install components:<br>
> MSVC v141 - VS 2017 C++ x64/x86 build tools (v14.16)<br>
> C++ ATL for v141 build tools (x86 & x64)<br>
> C++ MFC for v141 build tools (x86 & x64) (for P7Lib)<br>
> Do not retarget sdk. (click ignore all)<br>

To prevent people loading old/random/incompatible dlls that could cause zone instability; there is a signature check.<br>
You can set the value in ModuleInterface.h > ADDON_SIGNATURE

