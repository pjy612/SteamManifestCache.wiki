Steamless github上开源的 SteamStubDRM 解包脱壳工具，可以移除 Steam 的 DRM。  
**注：不是 移除D加密**  
## 使用方法

一般掌握最基础的使用方式即可：  
发现 不能运行的游戏，一般是 提示 

  + 错误:54  
  + Steam error 6:00000654321      
  ![image](https://github.com/pjy612/SteamManifestCache/assets/4072526/f93feae1-fb06-4c6e-a83e-0789d0be9535)  


遇到类似提示时，可以尝试使用 SteamLess 对 游戏的 exe 进行脱壳解包后，将 脱壳后的文件 改回原始名称后 尝试游玩游戏。  

* GUI模式 `Steamless`  
  运行 Steamless.exe 后，将 game.exe 拖拽到 `Select File To Unpack` 后，点 `Unpack File` 即可。
* CLI模式 `Steamless.CLI`  
  将 game.exe 拖拽到 Steamless.CLI.exe 即可。  

如果解包成功，之后将新生成的新的文件 `game.unpacked.exe`,将其名称改回 game.exe 即可尝试游玩游戏。  
至于原来的 game.exe 爱怎么处理怎么处理，改名删除都行。   

## 额外说明
一般 Unreal（虚幻引擎） 的游戏，会有两个 exe， 真实目标是 `***-Win64-Shipping.exe`。  
例如 `逸剑风云决` 根目录下的 JH.exe 并不能解包。
实际目标是 `Wandering_Sword\Binaries\Win64\JH-Win64-Shipping.exe`

