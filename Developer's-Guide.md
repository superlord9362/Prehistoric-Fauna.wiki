## Execute-Build.ps1: _(Automated Project Initialization, Build, Deploy, and Launch)_

Included in the repository is the PowerShell automation script: `Execute-Build.ps1` ([View in repository](https://github.com/superlord9362/Prehistoric-Fauna/blob/master/Execute-Build.ps1)). Example usage of the script is provided on this page. Please report any problems with the script to [@AWBuchanan7](https://github.com/AWBuchanan7).

This script has not been tested with PowerShell Core on non-Windows systems. If nothing else, you would definitely need to alter the directories hardcoded in the script such as your `.minecraft` location. 

_Note: this requires you to have enabled the running of PowerShell scripts on your machine. See [here](https://superuser.com/questions/106360/how-to-enable-execution-of-powershell-scripts) for more info about how to do so._

***

This will run the gradle steps `gradlew setupDecompWorkspace` and, on a success, it will continue to run `gradlew eclipse` as well:
```
> ./Execute-Build.ps1 -Init
```

***

Without any flags (such as `-Init`) the script will run `gradlew build`, and build the repository:
```
> ./Execute-Build.ps1
```

***

You can also set the flags `-Deploy` and `-RunLauncher` to trigger the script to automatically place the built Prehistoric Fauna `.jar` file in your `.minecraft/mods` directory and start up the Minecraft launcher when complete:
```
> ./Execute-Build.ps1 -Deploy -RunLauncher
```