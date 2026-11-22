## Windows x64 build

Install Visual Studio with .NET desktop development tools and the .NET Framework 4.8 targeting pack. Check out the desired release tag or the develop branch.

1. Open **steam-idle Source/steam-idle.sln**. Build **Release | Any CPU**.
2. Open **Source/IdleMasterExtended.sln**, restore NuGet packages and build the same configuration.
3. Find the complete application in **Source/IdleMasterExtended/bin/Release**. The post-build step copies the helper and the native Windows x64 Steam DLL and organizes the satellite resource assemblies in **Languages**.

## Check a candidate

Extract the published ZIP into an empty directory. Check for both executables, IdleMasterExtended.exe.config, HtmlAgilityPack.dll, Steamworks.NET.dll, steam_api64.dll and Languages. Use the SHA-256 on the release page to verify the download.

With Steam open, check the transition from Starting to Currently in-game. Pause, resume, switch modes and inspect Diagnostics. During a temporary Steam Community outage the saved session should survive. Only a live Steam account with eligible games can verify actual card drops.
