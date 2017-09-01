# Wine-Overwatch
wine-overwatch is a fork of [Wine-Staging](https://wine-staging.com/), maintaining a set of patches needed to run [Overwatch](https://playoverwatch.com/).

Andrew Wesie ([@awesie](https://github.com/awesie)) originally figured out the patches needed for Overwatch in [awesie/wine-overwatch](https://bitbucket.org/awesie/wine-overwatch/). This repo has those patches ported to the latest Wine-Staging, along with several fixes needed since then.

If you need help, come chat in freenode `#wine-overwatch`.

# Building
Overwatch is 64-bit, so you need a multiarch Wine.<sup>1</sup>  
If you have a multilib gcc installed, you can build it easily: https://wiki.winehq.org/Building_Wine#Shared_WoW64.  
If you're on Ubuntu, you'll need to create a chroot to build in: https://wiki.winehq.org/Building_Biarch_Wine_On_Ubuntu#Build_64-bit_Wine

If you can't or don't want to compile Wine yourself, Lutris maintains a precompiled version.  
You can use run Overwatch from within Lutris: https://lutris.net/games/overwatch  
Alternatively, use their precompiled Wine version separate from Lutris by getting the latest wine-overwatch tarball from https://lutris.net/files/runners/.

# Installation
Wine should be set to Win7 or higher to make Battle.net happy. `Overwatch.exe` needs to be set to WinXP to avoid random freezes ([#2](https://github.com/gamax92/wine-overwatch/issues/2)).
CSMT needs to be on to garner playable performance.

In-game, Killcams should be set to `Always Skip` to avoid a bug (see below)

# Remaining Known Issues
* Mei's ice wall causes serious screen whitening from many light sources.
  * Reliable trigger: the spawn room in the Training Area
* Very rarely the game will load to a black game world, and freeze upon quitting to the main menu. ([#24](https://github.com/gamax92/wine-overwatch/issues/24))
  * Killcams seem to exasperate this bug
  * Somehow caused by CSMT, disabling CSMT avoids the bug completely.
* Bastion's gun (on the default skin) becomes much too bright in certain areas. ([#19](https://github.com/gamax92/wine-overwatch/issues/19))
  * Reliable trigger: the outside area on Horizon Lunar Colony
* Roadhog's gun is very, very bright. This is probably related to Wine D3D11's super bright bloom everywhere. (Wine bug [43406](https://bugs.winehq.org/show_bug.cgi?id=43406))
* Golden weapons don't render. ([#27](https://github.com/gamax92/wine-overwatch/issues/27))
* Any other thing on [the issue tracker](https://github.com/gamax92/wine-overwatch/issues).

# Fixed issues
* Mouse gets defocused when respawning (including a Mercy res) or when receiving a Battle.net whisper.
  * [Fixed](https://github.com/gamax92/wine-overwatch/commit/4a60edb9501dbb8d7528fd720d925a7b9f8f0ae0) by an inverted comparison in FlashWindowEx
* Textures on Medium or High causes random black textures
  * Fixed by Wine-Staging 2.12

----
<sup>1</sup>: Overwatch can actually function with just a 64-bit install of Wine. However, Battle.net is 32-bit, so you need a multiarch Wine to be able to install *and* run the game.