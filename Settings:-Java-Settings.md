# Settings: Java Settings

This block contains all settings for the Java Virtual Machine
- **javaBinary**: Path to the JAVA installation. If blank, Viper-IDE tries to locate it and issues a warning if not a unique one has been found.
- **customArguments**: The command line arguments used for starting the nailgun- or the Viper server.

Default Settings:
```
"viperSettings.javaSettings": 
{
  "v": "664a574862b1",
  "javaBinary": "",
  "customArguments": "-Xmx2048m -Xss16m -cp $backendPaths$"
}
```