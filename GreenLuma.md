GreenLuma 又被叫做 "小绿人"，是一款外网的库存解锁工具。
## 功能介绍
```
GreenLuma 2023 Features:
Unlock not owned games
Unlock not owned DLC
Low Violence bypass
Unlock Stats and Achievements in not owned games (Locally saved only)
Use Steam Cloud in not owned games
Create cracked dedicated online servers in some games (Mainly hlds and srcds)
Denuvo Support (If app ownership ticket (Decrypted + Encrypted) is available)
SteamStub Support (If app ownership ticket (Decrypted) is available)
LumaCEG plugin support
Family Sharing restrictions bypass
Region lock bypass
Stealth mode
Support for x64 and x86 games
Support for official Steam client

Stealth mode features:
Unlock not owned Games
Unlock not owned DLC
Low Violence bypass
Use Steam Cloud in not owned games
Family Sharing restrictions bypass
Region lock bypass

Installation (Steam):
1. Backup the original bin\x64launcher.exe.
2. Copy GreenLuma2023_Files, GreenLuma_2020_x86.dll, GreenLuma_2020_x64.dll, GreenLumaSettings_2023.exe, DLLInjector.exe and DLLInjector.ini to your Steam folder and x64launcher.exe to the bin folder.
3. Start Steam with DLLInjector.exe.

Installation (Steam) Stealth mode:
1. Copy User32.dll to your Steam folder.
2. Start Steam.
3. User32.dll and the AppList folder can be deleted after logging in for additional stealth.
4. If games or DLC is not unlocked copy DeleteSteamAppCache.exe to your Steam folder, run it and delete it afterwards.

Installation (Steam) Stealth mode from any folder:
1. Copy GreenLuma_2020_x86.dll, GreenLumaSettings_2023.exe, DLLInjector.exe and DLLInjector.ini to any folder on your PC.
2. Use GreenLumaSettings_2023.exe to set the full paths to Steam.exe and GreenLuma_2020_x86.dll and to enable stealth mode.
3. Start Steam with DLLInjector.exe.

Installation (Dedicated server):
1. Copy GreenLuma_2020_x86.dll, GreenLuma_2020_x64.dll, GreenLumaSettings_2023.exe, DLLInjector.exe and DLLInjector.ini to your Server folder.
2. Use GreenLumaSettings_2023.exe to enable server mode.
3. Start the server with DLLInjector.exe.
```

## 具体使用方式
### 初始化配置
* 默认 手动注入方式 `NormalMode`  

![image](https://github.com/pjy612/SteamManifestCache/assets/4072526/b21f0b97-da2a-40f2-b6ae-d167fe19093e)  
一般新安装的需要对 `DLLInjector` 工具进行手动配置。 
双击启动 `GreenLumaSettings_2023.exe`   
![image](https://github.com/pjy612/SteamManifestCache/assets/4072526/d27d9421-b54b-4a2f-b9b4-d4471342e7cd)  
选 2 并回车 配置 Steam.exe 和 GreenLuma dll  
配置 Steam.exe 的全路径  
![image](https://github.com/pjy612/SteamManifestCache/assets/4072526/47a1077f-137a-4622-a801-cfb3ceb07192)  
可以自己手动录入 也可以 偷懒直接把 Steam.exe 拖进来  
![image](https://github.com/pjy612/SteamManifestCache/assets/4072526/5d985295-c049-42e6-9be1-e285b087b32c)  
接着是 让配置 `GreenLuma_2020_x86.dll` 的全路径，一样操作    
![image](https://github.com/pjy612/SteamManifestCache/assets/4072526/67a07e5c-d50c-4f46-924e-736dc92b1e9c)  
然后，就配置好。对 你没看错，GL 手动注入部分就配置好了。  
双击 `DLLInjector.exe` 启动Steam 并 注入GL，可能会让你 选择 是使用 现有的 AppList 还是 重构 AppList，自行按需选择。  
**注意事项：DLLInjector 只能在 Steam 关闭 和 DLLInjector 没运行的时候使用！不然会有警告提示！**  
  
* 隐身模式 自动注入方式 `StealthMode`  

将 `StealthMode` 下的 `User32.dll` 复制到 Steam 的目录。  
![image](https://github.com/pjy612/SteamManifestCache/assets/4072526/db686aa1-e2b0-417f-b655-fccc5c5e8942)  
然后，就配置好。对 你没看错，GL 隐身模式注入部分就配置好了。   
重新启动 Steam，GL就会开始工作。  

### 游戏解锁 和 DLC 解锁
接下来就是配置要解锁什么游戏或DLC，这里 和 SteamTools 原理一致。  
不过 SteamTools 是将游戏或DLC进行拖拽。   
而 GreenLuma 是 将 要解锁的 列表 用 数字.txt 的形式 存放在 `AppList` 目录中。  
* NormalMode 模式  

  AppList 位于 DLLInjector.exe 所在的目录。
* StealthMode 模式  

  AppList 位于 Steam 所在的目录。  

内容如下图所示：  
![image](https://github.com/pjy612/SteamManifestCache/assets/4072526/415cd4a3-079a-47d6-96cc-d381dbd2f3a9)  
格式很简单，但是配置很麻烦。  
一个 txt 文件里面配置 **一个** 要解锁的 game 或 DLC 的 id。 id 来源参考 [App 游戏](https://github.com/pjy612/SteamManifestCache/wiki/App)  
一般可以在 steamdb 里面 查询 DLC 列表。   
**注1:一个txt文件里面只能放一个id,而且最多只能放不超过200个txt,多了超过的部分将不生效**  
**注2:txt的序号必须连续，跳号会导致steam无法启动或解锁失效** 

### 游戏解锁下载 和 DLC资源下载
可以参考  [SteamTools 的 解锁下载 部分](https://github.com/pjy612/SteamManifestCache/wiki/SteamTools#%E8%A7%A3%E9%94%81%E4%B8%8B%E8%BD%BD-%E5%8A%9F%E8%83%BD%E7%9A%84%E4%BD%BF%E7%94%A8%E6%96%B9%E5%BC%8F)   
和上面 `解锁游戏` 操作一致 ，区别就是 要额外将 depotId 添加到 AppList 里面。  
这样 启动后的 Steam 会认为 你拥有添加的 内容包，去尝试 检索 清单 并用密钥解锁后 下载资源。  
参考 [密钥](https://github.com/pjy612/SteamManifestCache/wiki/DecryptionKey) 和 [清单](https://github.com/pjy612/SteamManifestCache/wiki/Manifest) wiki 配置必要的项目。

### 添加新游戏时 steam 不可见
新版steam中GL入库的游戏不会直接显示在库中，但是可以使用 `steam://install/appid` 触发安装。  
[入库工具 提示 入库成功后，为什么重启Steam后，Steam 中不显示 入库的游戏？](https://github.com/pjy612/SteamManifestCache/discussions/7)