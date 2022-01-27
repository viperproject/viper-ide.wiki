# Settings: Paths

This block of settings groups the paths to the most important external tools. All paths can be specified individually for each operating system. Only the setting that matches the running operating system is used. Alternatively the paths can also be provided as a string.
- **viperToolsPath**: The path of the Viper Tools folder. This path is only used if build version `Local` is set. Otherwise, the Viper Tools will be installed to `<VSCode Installation>/User/globalStorage/viper-admin.viper` where `<VSCode Installation>` corresponds to `~/Library/Application Support/Code` (on macOS), `c:\Users\<user>\AppData\Roaming\Code` (on Windows), and `~/.config/Code` (on Linux).
- **z3Executable**: The path to the z3 executable.
- **boogieExecutable**: The path to the boogie executable.

Default Settings:
```
"viperSettings.paths": {
  "v": "674a514867b1",
  "viperToolsPath": {
    "windows": "%APPDATA%\\Viper\\",
    "linux": "$HOME/.config/Viper",
    "mac": "$HOME/Library/Application Support/Viper"
  },
  "z3Executable": {
    "windows": "$viperTools$/z3/bin/z3.exe",
    "linux": "$viperTools$/z3/bin/z3",
    "mac": "$viperTools$/z3/bin/z3"
  },
  "boogieExecutable": {
    "windows": "$viperTools$/boogie/Binaries/Boogie.exe",
    "linux": "$viperTools$/boogie/Binaries/Boogie.exe",
    "mac": "$viperTools$/boogie/Binaries/Boogie"
  }
}
```