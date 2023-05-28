Fallout: New Vegas will not launch unless a specific registry key exists. To run the game simply create an empty key in `HKEY_CLASSES_ROOT` via the registry editor and name it `com.epicgames.launcher`:  
![2023-05-28_22-55-29_OeXV7h](https://github.com/derrod/legendary/assets/3123295/e723f902-b63a-4803-b99b-6179af732e44)

## Other methods
### Windows

Create a file named `falloutnv.reg` with the following content:
```reg
Windows Registry Editor Version 5.00

[HKEY_CLASSES_ROOT\com.epicgames.launcher]


```
Then double-click that file to update the registry.

#### Linux/Mac

Manually amend the following text to the `user.reg` file in your Wine prefix:
```reg
[HKEY_CLASSES_ROOT\com.epicgames.launcher]

```