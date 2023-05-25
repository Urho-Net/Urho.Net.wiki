on mobile Android and iOS devices , Urho.Net interacts directly with the Mono runtime .\
Xamarin is not part of the game in any way.\
Which means that each deployed game (both iOS and Android) contains the Mono runtime.\
You can read more about it in https://www.mono-project.com/docs/advanced/embedding/. \
Urho.Net is using the original clean vanilla runtime located in https://github.com/dotnet/runtime

## Building the Mono Runtime for Android
### On Linux and Mac
Open Terminal window , go to the Urho.Net folder\
`./Source/script/build_install_urhonet_android_mono_runtime.sh`\
This will clone and download the runtime repository and will build both the Runtime and the  Base Class Library\
It will overwrite the old binaries and Assemblies\
Please note it might take some time to build , depends on your host machine.

### On Windows 
T.B.D.

## Building the Mono Runtime for iOS
### On Mac only
Open Terminal window , go to the Urho.Net folder\
`./Source/script/build_install_urhonet_ios_mono_runtime.sh`\
This will clone and download the runtime repository and will build both the Runtime and the  Base Class Library\
It will overwrite the old binaries and Assemblies\
Please note it might take some time to build , depends on your host machine.
