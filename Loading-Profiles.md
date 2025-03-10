To see what profiles are available on your system, you can run `dotulous status` - This will tell you what profiles have been detected as well as what profile is currently loaded.

> [!CAUTION]  
> Profiles can run arbitrary commands under your user, and can load/unload files from anywhere in the system. 
> 
> **ALWAYS** audit profiles you don't trust, especially ones you download from online even if you believe it to be from a trustful source.

To load a new profile, you can run `dotulous load {profile}` where `{profile}` is the desired profile. It will unload any previously loaded profile, and then load your chosen one to the system.

If you want to unload all profiles and go back to a bare system, you can run `dotulous unload`.