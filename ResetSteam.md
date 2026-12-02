# 如何快速移除常用的解锁工具 还原Steam
### GreenLuma  
删除下列文件和文件夹 
```
  Steam\AppList  
  Steam\user32.dll
```

### SteamTools 1.8  
删除下列文件和文件夹  
```
  Steam\hid.dll  
  Steam\config\stplug-in  
  Steam\config\depotcache
  Steam\config\stUI   
  Steam\config\appdata.vdf  
  Steam\config\appdataX.vdf  
  Steam\appcache\httpcache
```
  
### SteamTools 1.8.18+  
删除下列文件和文件夹  
```
  Steam\XInput1_4.dll
  Steam\dwmapi.dll
  Steam\hid.dll
  Steam\config\stplug-in
  Steam\config\depotcache
  Steam\appcache\httpcache
```

### OpenSteamTool/Other 内核
删除下列文件和文件夹  
```
  Steam\XInput1_4.dll
  Steam\dwmapi.dll
  Steam\version.dll
  Steam\user32.dll
  Steam\wsock32.dll
  Steam\OpenSteamTool.dll
  Steam\[...]SteamTool.dll (自行找寻所用过的内核)
  Steam\bin\dwmapi.dll
  Steam\config\Kernel
  Steam\config\lua
  Steam\config\stplug-in
  Steam\config\depotcache
  Steam\appcache\httpcache
```