By default Bioshock 1 Remastered will launch the 2K Launcher, which will not recognise Bioshock 1 Remastered games as being installed. Worse yet, even if it did it would try to run the Epic Launcher again. To work around it you can override the executable Legendary will launch via the config or command line:

#### Command line
`legendary launch bc2c95c6ff564a16b26644f1d3ac3c55 --override-exe Build/FinalEpic/BioshockHD.exe`

#### Config
```ini
[bc2c95c6ff564a16b26644f1d3ac3c55]
override_exe = Build/FinalEpic/BioshockHD.exe
```