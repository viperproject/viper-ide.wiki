# Settings: Paths

This block of settings groups the paths to the most important external tools. All paths can be specified individually for each operating system. Only the setting that matches the running operating system is used. Alternatively the paths can also be provided as a string.
- **viperToolsPath**: The path o the Viper Tools folder. If the folder does not exist, it can be created automatically by installing the Viper Tools.
- **z3Executable**: The path to the z3 executable.
- **boogieExecutable**: The path to the boogie executable.

Default Settings:
```
"viperSettings.paths": {
  "v": "664a574862b1",
  "viperToolsPath": {
    "windows": "%ProgramFiles%\\Viper\\",
    "linux": "/usr/local/Viper",
    "mac": "/usr/local/Viper"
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