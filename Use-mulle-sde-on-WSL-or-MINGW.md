# *WORK IN PROGRESS* 
WSL and MINGW can be superslow or acceptably fast. WSL comes in two version, 1 and 2. Version 2, the default is super-slow when accessing NTFS volumes, where as Version 1 is reasonably performant. You can switch between versions with the `wsl.exe --set-version` command. At the time of
writing it is still unclear, how to set this up the best way:

| Environment | Sources | Stash  | Dependency  | mulle-sde craft speed                 |
|-------------|---------|--------|-------------|---------------------------------------|
|   MINGW     |  NTFS   |  NTFS  |  NTFS       | slow, script speed is bothersome slow |    
|   WSL v1    |  ext4   |  ext4  |  ext4       | Unknown     |
|   WSL v1    |  ext4   |  ext4  |  NTFS       | Unknown     |
|   WSL v1    |  ext4   |  NTFS  |  ext4       | Unknown     |
|   WSL v1    |  ext4   |  NTFS  |  NTFS       | Unknown     |
|   WSL v1    |  NTFS   |  ext4  |  ext4       | Unknown     |
|   WSL v1    |  NTFS   |  ext4  |  NTFS       | Unknown     |
|   WSL v1    |  NTFS   |  NTFS  |  ext4       | Unknown     |
|   WSL v1    |  NTFS   |  NTFS  |  NTFS       | mediocre    |
|   WSL v2    |  ext4   |  ext4  |  ext4       | Unknown     |
|   WSL v2    |  ext4   |  ext4  |  NTFS       | Unknown     |
|   WSL v2    |  ext4   |  NTFS  |  ext4       | Unknown     |
|   WSL v2    |  ext4   |  NTFS  |  NTFS       | Unknown     |
|   WSL v2    |  NTFS   |  ext4  |  ext4       | Unknown     |
|   WSL v2    |  NTFS   |  ext4  |  NTFS       | Unknown     |
|   WSL v2    |  NTFS   |  NTFS  |  ext4       | Unknown     |
|   WSL v2    |  NTFS   |  NTFS  |  NTFS       | super slow  |



## Get Visual Studio VC Environment variables

To compile with the Visual Studio Community Compiler you need a couple of environment variables set. You get those from the "Native Tools Command Prompt for VS". Just type `set > vars.txt`. Now feed this into the [convert-vcvars-to-shell.sh](https://gist.github.com/mulle-nat/8868f86227125f6eff14497da7baa6f1) conversion script to get **bash** variables. 
The result should look something like this:

``` sh
DevEnvDir="/mnt/c/Program Files/Microsoft Visual Studio/2022/Community/Common7/IDE/"
EXTERNAL_INCLUDE="/mnt/c/Program Files/Microsoft Visual Studio/2022/Community/VC/Tools/MSVC/14.34.31933/include:/mnt/c/Program Files/Microsoft Visual Studio/2022/Community/VC/Tools/MSVC/14.34.31933/ATLMFC/include:/mnt/c/Program Files/Microsoft Visual Studio/2022/Community/VC/Auxiliary/VS/include:/mnt/c/Program Files (x86)/Windows Kits/10/include/10.0.22000.0/ucrt:/mnt/c/Program Files (x86)/Windows Kits/10/include/10.0.22000.0/um:/mnt/c/Program Files (x86)/Windows Kits/10/include/10.0.22000.0/shared:/mnt/c/Program Files (x86)/Windows Kits/10/include/10.0.22000.0/winrt:/mnt/c/Program Files (x86)/Windows Kits/10/include/10.0.22000.0/cppwinrt:/mnt/c/Program Files (x86)/Windows Kits/NETFXSDK/4.8/include/um"
INCLUDE="/mnt/c/Program Files/Microsoft Visual Studio/2022/Community/VC/Tools/MSVC/14.34.31933/include:/mnt/c/Program Files/Microsoft Visual Studio/2022/Community/VC/Tools/MSVC/14.34.31933/ATLMFC/include:/mnt/c/Program Files/Microsoft Visual Studio/2022/Community/VC/Auxiliary/VS/include:/mnt/c/Program Files (x86)/Windows Kits/10/include/10.0.22000.0/ucrt:/mnt/c/Program Files (x86)/Windows Kits/10/include/10.0.22000.0/um:/mnt/c/Program Files (x86)/Windows Kits/10/include/10.0.22000.0/shared:/mnt/c/Program Files (x86)/Windows Kits/10/include/10.0.22000.0/winrt:/mnt/c/Program Files (x86)/Windows Kits/10/include/10.0.22000.0/cppwinrt:/mnt/c/Program Files (x86)/Windows Kits/NETFXSDK/4.8/include/um"
LIB="/mnt/c/Program Files/Microsoft Visual Studio/2022/Community/VC/Tools/MSVC/14.34.31933/ATLMFC/lib/x64:/mnt/c/Program Files/Microsoft Visual Studio/2022/Community/VC/Tools/MSVC/14.34.31933/lib/x64:/mnt/c/Program Files (x86)/Windows Kits/NETFXSDK/4.8/lib/um/x64:/mnt/c/Program Files (x86)/Windows Kits/10/lib/10.0.22000.0/ucrt/x64:/mnt/c/Program Files (x86)/Windows Kits/10/lib/10.0.22000.0/um/x64"
LIBPATH="/mnt/c/Program Files/Microsoft Visual Studio/2022/Community/VC/Tools/MSVC/14.34.31933/ATLMFC/lib/x64:/mnt/c/Program Files/Microsoft Visual Studio/2022/Community/VC/Tools/MSVC/14.34.31933/lib/x64:/mnt/c/Program Files/Microsoft Visual Studio/2022/Community/VC/Tools/MSVC/14.34.31933/lib/x86/store/references:/mnt/c/Program Files (x86)/Windows Kits/10/UnionMetadata/10.0.22000.0:/mnt/c/Program Files (x86)/Windows Kits/10/References/10.0.22000.0:/mnt/c/Windows/Microsoft.NET/Framework64/v4.0.30319"
PATH="/mnt/c/Program Files/Microsoft Visual Studio/2022/Community/VC/Tools/MSVC/14.34.31933/bin/HostX64/x64:/mnt/c/Program Files/Microsoft Visual Studio/2022/Community/Common7/IDE/VC/VCPackages:/mnt/c/Program Files/Microsoft Visual Studio/2022/Community/Common7/IDE/CommonExtensions/Microsoft/TestWindow:/mnt/c/Program Files/Microsoft Visual Studio/2022/Community/Common7/IDE/CommonExtensions/Microsoft/TeamFoundation/Team Explorer:/mnt/c/Program Files/Microsoft Visual Studio/2022/Community/MSBuild/Current/bin/Roslyn:/mnt/c/Program Files/Microsoft Visual Studio/2022/Community/Team Tools/Performance Tools/x64:/mnt/c/Program Files/Microsoft Visual Studio/2022/Community/Team Tools/Performance Tools:/mnt/c/Program Files (x86)/Microsoft SDKs/Windows/v10.0A/bin/NETFX 4.8 Tools/x64/:/mnt/c/Program Files (x86)/Windows Kits/10/bin/10.0.22000.0/x64:/mnt/c/Program Files (x86)/Windows Kits/10/bin/x64:/mnt/c/Program Files/Microsoft Visual Studio/2022/Community/MSBuild/Current/Bin/amd64:/mnt/c/Windows/Microsoft.NET/Framework64/v4.0.30319:/mnt/c/Program Files/Microsoft Visual Studio/2022/Community/Common7/IDE/:/mnt/c/Program Files/Microsoft Visual Studio/2022/Community/Common7/Tools/:/mnt/c/Windows/system32:/mnt/c/Windows:/mnt/c/Windows/System32/Wbem:/mnt/c/Windows/System32/WindowsPowerShell/v1.0/:/mnt/c/Windows/System32/OpenSSH/:/mnt/c/Program Files/Microsoft SQL Server/150/Tools/Binn/:/mnt/c/Program Files/Microsoft SQL Server/Client SDK/ODBC/170/Tools/Binn/:/mnt/c/Users/VM/AppData/Local/Microsoft/WindowsApps:/mnt/c/Program Files/Microsoft Visual Studio/2022/Community/Common7/IDE/CommonExtensions/Microsoft/CMake/CMake/bin:/mnt/c/Program Files/Microsoft Visual Studio/2022/Community/Common7/IDE/CommonExtensions/Microsoft/CMake/Ninja:/mnt/c/Program Files/Microsoft Visual Studio/2022/Community/Common7/IDE/VC/Linux/bin/ConnectionManagerExe:${PATH}"
VCIDEInstallDir="/mnt/c/Program Files/Microsoft Visual Studio/2022/Community/Common7/IDE/VC/"
VCINSTALLDIR="/mnt/c/Program Files/Microsoft Visual Studio/2022/Community/VC/"
VCToolsInstallDir="/mnt/c/Program Files/Microsoft Visual Studio/2022/Community/VC/Tools/MSVC/14.34.31933/"
VCToolsRedistDir="/mnt/c/Program Files/Microsoft Visual Studio/2022/Community/VC/Redist/MSVC/14.34.31931/"
VS170COMNTOOLS="/mnt/c/Program Files/Microsoft Visual Studio/2022/Community/Common7/Tools/"
VSINSTALLDIR="/mnt/c/Program Files/Microsoft Visual Studio/2022/Community/"
WindowsSDKLibVersion="10.0.22000.0/"
WindowsSDKVersion="10.0.22000.0/"
WindowsSDK_ExecutablePath_x64="/mnt/c/Program Files (x86)/Microsoft SDKs/Windows/v10.0A/bin/NETFX 4.8 Tools/x64/"
WindowsSDK_ExecutablePath_x86="/mnt/c/Program Files (x86)/Microsoft SDKs/Windows/v10.0A/bin/NETFX 4.8 Tools/"
```

The `PATH` variable should be part of your `.profile`. The other values should become part of the mulle-sde environment of your project.

## MINGW

Consider enabling [symlinks](https://www.joshkel.com/2018/01/18/symlinks-in-windows/) for MINGW. That can make your
life probably a little easier. So enable "Developer mode" in "Einstellungen/Datenschutz und Sicherheit/Für Entwickler". Put `MSYS=winsymlinks:nativestrict` into your `.profile`.




