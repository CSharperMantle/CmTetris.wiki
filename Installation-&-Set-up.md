## 1. Download pre-built artifacts
### Requirements
* .NET Framework 4.6.1 ([link to Microsoft](https://dotnet.microsoft.com/download/dotnet-framework/net461))

### Steps
1. Go to [Actions](https://github.com/CSharperMantle/CmTetris/actions) page and find the latest *tagged* build (such as [.NET Framework #38](https://github.com/CSharperMantle/CmTetris/actions/runs/598990285)).
2. Download the **built-artifacts** at the bottom of the page.
3. Extract the zip file and enjoy.

## 2. Download from Release files

*Currently WIP.*

## 3. Build from source.
### Requirements
* Visual Studio 2017 or above ([link to Microsoft](https://visualstudio.microsoft.com/vs/))
* .NET Framework 4.6.1 (see above for link)
* Internet connection (as we need to restore NuGet packages)

### Steps
1. Go to [Tags](https://github.com/CSharperMantle/CmTetris/releases) page and download the source code zip file or check it out manually.
2. Open the solution file with Visual Studio.
3. Restore NuGet packages at **Tools** -> **NuGet Package Manager** -> **Manage NuGet Packages for Solution...** and click **Restore** on the top right of the package viewer when a yellow bar pops up. This will install all dependencies [as described in README.md](https://github.com/CSharperMantle/CmTetris#dependencies).
4. Go to **Build** -> **Batch Build...** and select your desired projects to **Build**. Remember that a tag only guarantees the availability of the tagged project, that is to say, for example, [`tetriminify-1.1.0.0`](https://github.com/CSharperMantle/CmTetris/releases/tag/tetriminify-1.1.0.0) only promises that `Tetriminify 1.1.0.0` is available to use but not `Periotris` and `SimpleTetris` regardless of their version numbers.
5. Check the subfolders for each project in the solution folder for built files.

## Support
Get stuck? Don't know how to makr it run? If you come across *any* problems please leave an [issue](https://github.com/CSharperMantle/CmTetris/issues). I am always happy to solve them for you.

*Happy reacting with CmTetris!*