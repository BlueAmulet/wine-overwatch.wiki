## Setup
### Q. I'm getting error message ____!
A. [Shit Overwatch Says](https://github.com/gamax92/wine-overwatch/wiki/Shit-Overwatch-Says)

### Q. Overwatch just updated and now it won't run / ___ is broken / has issue ___!
A. Chances are we already know and are looking into it. Monitor the [issue tracker](https://github.com/gamax92/wine-overwatch/issues) for any updates.

### Q. Will this work on macOS?
A. No, for two main reasons:  
\- The anti-debugger ntdll hooks, needed to make Overwatch run at all, are currently only implemented on Linux. You could make a macOS implementation of them, but:  
\- Overwatch running under Wine D3D11 needs at least OpenGL 4.3, preferably 4.5+. macOS is (likely permanently) stuck at OpenGL 4.1.  
Making Wine-Overwatch run on macOS would require a macOS implementation of the hooks *and* making Wine D3D11 function with just OpenGL 4.1.

## Once it's running
### Q. Why does Overwatch run so badly?
A. Wine D3D11 isn't very optimized yet, so it's not going to run great, regardless of hardware.

Overwatch being so optimized and CPU-light works out really well here, since Wine D3D11 isn't very optimized and very CPU-heavy, making it "balance out".

### Q. How do I improve performance?
A:

* Wine D3D11 is very CPU bound, so try to reduce any unneeded CPU usage.
  * You may want to close bnet after launching Overwatch, it wants a ton of CPU for some reason.
* Disabling WM compositing can help performance
* Running Overwatch off of an SSD is highly recommended (on Windows too)
* Turn down in-game settings (duh).
  * Don't trust the main menu for performance information. It's capped at 60FPS, and not representative of an actual match.

### Q. Why are so many of my textures black?
A. Update to Wine-Overwatch 2.12 (or above)

### Q. I'm trying to debug something and need to filter out all of the d3d noise
A. `WINEDEBUG=fixme-d3d11,err-d3d11,fixme-dxgi,fixme-d3d,err-d3d,fixme-d3d_shader`

## Other
### Q. Why doesn't Wine rewrite D3D10/11 into Vulkan instead of OpenGL?
A. A lot of reasons, including: Vulkan not yet existing in mid-2015, less GPU support, and much more complicated.

### Q. Why doesn't Overwatch use Vulkan?
A. Because Titan started development in 2007 (Vulkan didn't exist), Overwatch started development as a reuse of those assets in 2014 (Vulkan didn't exist), was announced at BlizzCon 2014 (Vulkan didn't exist), had a private beta to iron out bugs 2015-2016 (Vulkan had been announced), and finally released in May 2016 (Vulkan had only been released for 3 months).