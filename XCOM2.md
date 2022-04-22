By default XCOM 2 will launch the 2K Launcher, which will not recognise the game as being installed. Worse yet, even if it did it would try to run the Epic Launcher again. To work around it you can override the executable Legendary will launch via the config or command line:

#### Command line
`legendary launch 3be3c4d681bc46b3b8b26c5df3ae0a18 --override-exe Binaries/Win64/XCom2.exe`

#### Config
```ini
[3be3c4d681bc46b3b8b26c5df3ae0a18]
override_exe = Binaries/Win64/XCom2.exe
```
