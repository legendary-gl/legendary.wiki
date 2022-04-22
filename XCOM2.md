By default launching XCOM2 with Legendary will do the same as with launching it with the Epic Store Launcher : it will actually launch the 2K Launcher.  
But the 2K Launcher will require the installation of the Epic Store Launcher on your system to finally be able to launch the game itself.
To work around this problem and be able to play your XCOM2 game with Legendary you will need to add :  

`--override-exe Binaries/Win64/XCom2.exe`  
 
To your Legendary command, by example on window 10 :  
`legendary.exe launch theappname --override-exe Binaries/Win64/XCom2.exe`   

(With theappname being the xcom2 application name as seen when you list your game in Legendary with a `legendary.exe list` command )