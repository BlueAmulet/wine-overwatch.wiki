*this page completely unrelated to the subreddit of a similar name*

### "Game Initialization Failed!"
You're not running the game with wine-overwatch.

### "No compatible graphics hardware found. (0xE0070150)"
* Wine D3D11 is annoying. 
* If you're on an Nvidia card, install the proprietary Nvidia drivers.
* If you're on an AMD card, try the latest mesa and/or AMDGPU-PRO if possible.
* If you're on an Intel card, the game doesn't work at the moment ([#21](https://github.com/gamax92/wine-overwatch/issues/21)).

### 0xE696C954(1544) : Assertion Failed: 0xCA2A37BA  "0x811C9DC5"
Overwatch is trying to use `SO_RANDOMIZE_PORT`, Wine doesn't know what that is, so crashy it goes.

Update to wine-ow 2.12 commit [0f27126](https://github.com/gamax92/wine-overwatch/commit/0f27126df53274197479cb66112067adb7445378) or newer.

### fixme:mscoree:CLRCreateInstance not implemented for class {bacc578d-fbdd-48a4-969f-02d932b74634}
([CLRCreateInstance](https://docs.microsoft.com/en-us/dotnet/framework/unmanaged-api/hosting/clrcreateinstance-function) class [CLRDebugging](https://github.com/Microsoft/clrmd/blob/master/src/Microsoft.Diagnostics.Runtime/ICorDebug/ICorDebugHelpers.cs#L16))  
Something else fucked up earlier in the chain, OW seems to try to open this class if it crashes after it's initialized far enough.

CLRDebugging is complicated to implement, which is why it hasn't been.

### err:ntdll:RtlpWaitForCriticalSection section 0x1423b0970 "?" wait timed out in thread ____, blocked by ____, retrying (60 sec)
we dunno yet [#2](https://github.com/gamax92/wine-overwatch/issues/2). At least setting Wine to WinXP stops it.

### err:seh:setup_exception stack overflow 1568 bytes in thread 00d2 eip 000000007bc9f0c4 esp 0000000000130ff0 stack 0x130000-0x131000-0x230000
Why are you using an old version of Wine-Overwatch? Update to 2.11 or newer.

If you actually are on the latest version of wine-ow and are still getting an error like this, [open an issue](https://github.com/gamax92/wine-overwatch/issues/new).

### fixme:dbghelp_dwarf:dwarf2_parse_subprogram_block no range
`WINEDEBUG=fixme-dbghelp_dwarf`

----
## Things that aren't actually Overwatch
### wine client error:0: version mismatch ___/___.
You messed up your Wine install. Fix it.

### Battle.net says "A 64-bit operating system is required."
You didn't build and/or install a multilib Wine correctly. Overwatch technically works with a 64-bit only Wine install, but Battle.net doesn't.