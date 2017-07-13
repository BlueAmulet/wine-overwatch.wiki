## Setup
### Q. Overwatch gives a popup saying "Game Initialization Failed!"
A. You're not running the game with Wine-Overwatch

### Q. Battle.net won't let me install Overwatch, saying "A 64-bit operating system is required."
A. You didn't build or install the multilib Wine correctly.

### Q. Overwatch just updated and now it won't run / ___ is broken / has issue ___!
A. Chances are we already know and are looking into it. Monitor the [issue tracker](https://github.com/gamax92/wine-overwatch/issues) for any updates.

## Once it's running
### Q. Why does Overwatch run so badly?
A. Wine D3D11 isn't very optimized yet, so it's not going to run great, regardless of hardware.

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

## PTR
### Q. Why *doesn't* the Overwatch PTR work?
A. Probably mscoree `CLRDebugging`, see issue [#17](https://github.com/gamax92/wine-overwatch/issues/17)

### Q. Why *does* the Overwatch PTR work?
A. Because it doesn't want CLRDebugging. Some PTR versions do, some PTR versions don't.

### Q. I work at Blizzard and want to fix the PTR, what do I need to do?
A. Make Overwatch gracefully handle `CLASS_E_CLASSNOTAVAILABLE` as a return value from CLRCreateInstance.  
Surely you can just turn off debugging if the needed class isn't there.