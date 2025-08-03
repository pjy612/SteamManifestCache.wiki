# 解锁状态细节
SteamTools 的 功能配置和开关 基本全部集成于 其悬浮窗  
总共有三种状态：   
解锁开启模式：![image](https://github.com/pjy612/SteamManifestCache/assets/4072526/bf503c0f-0af1-4ddc-84cf-57546d905135) 
![image](https://github.com/pjy612/SteamManifestCache/assets/4072526/9e32a612-0abc-4eb2-ab70-75189f8c7642)
    
原始正常模式：![image](https://github.com/pjy612/SteamManifestCache/assets/4072526/07c45fd8-85ac-43b7-94d1-bb78d53de8bd) 
![image](https://github.com/pjy612/SteamManifestCache/assets/4072526/00278c13-b529-40b5-b8df-da1205700a2b)
    
Steam未启动模式：![image](https://github.com/pjy612/SteamManifestCache/assets/4072526/98899f0c-6b63-4649-9a3b-8bbd27f6866f) 
![image](https://github.com/pjy612/SteamManifestCache/assets/4072526/5eb6d558-1bb2-4b4c-bd70-5762e8ca44a8)
  

专门列出来让一些眼神不太好的用户 好好观察其中区别。  
其中 只有 `解锁模式` 拥有 解锁游戏 和 授权D加密等 功能。  
`正常模式` 就是 正常开启 Steam 不会有功能介入。  
***
# SteamTools 启动时 弹出白色错误框

**把微星小飞机TMD关了！**  
**把微星小飞机TMD关了！**  
**把微星小飞机TMD关了！**  
***
# 简单功能介绍
![image](https://github.com/pjy612/SteamManifestCache/assets/4072526/e3ff1131-698a-4f1e-93a0-9a4775ed586f)  

* 在线登录：  
  + 使用解锁模式，重启Steam 
* 离线模式：  
  + 使用解锁模式，重启Steam并进入离线模式
* 授权游戏：  
  + 在当前账号拥有D加密权限并成功进入过一次游戏之后，可以使用该选项，填入要授权给其他用户玩的D加密appid进行授权。  
  + 可以在解锁模式开启时，切换到其他账号游玩该D加密游戏。（只要授权没有因为重启电脑或系统更新而失效）
* 解锁家庭监控：（不清楚是否还生效）
  + 强制将家庭监控设置为解锁状态
* 获取家庭监护（PIN）：（不清楚是否还生效）
  + 计算出家庭监控的PIN码，用于自行解锁

![image](https://github.com/pjy612/SteamManifestCache/assets/4072526/1a24448d-0a67-4f47-a22d-c7ab36426a0d)  
* 打开登录Steam
  + 重启Steam 到 登陆界面
* 不解锁启动Steam
  + 重启Steam 但是不进行解锁

***
# 解锁游戏 功能的使用方式
解锁的全部操作都基于`悬浮窗`，当悬浮窗处于`解锁模式`状态时，可以使用 `拖拽` 操作 进行 `手动解锁` 
* 拖拽 appid 解锁 游戏  
  + 拖拽 Steamdb 的 app 链接  
    ![image](https://github.com/pjy612/SteamManifestCache/assets/4072526/aa3e0c9e-2841-47e2-ba91-bc661f8fb928)
  + 拖拽 Steam 商店的 app 链接  
    ![image](https://github.com/pjy612/SteamManifestCache/assets/4072526/1c7ffa91-8990-46c3-9bc6-2984791f88bf)
  + 拖拽 Steam 商店 游戏的导航链接  
    ![image](https://github.com/pjy612/SteamManifestCache/assets/4072526/a12a45d7-8613-4550-a98e-55a25f4dcd67)
  + 拖拽 小黑盒 app 详情 链接  
    ![image](https://github.com/pjy612/SteamManifestCache/assets/4072526/5c7c48ee-b8a8-496c-8fdc-174d687574c7)
  + 拖拽 Steam 游戏库 未解锁的游戏  
    ![image](https://github.com/pjy612/SteamManifestCache/assets/4072526/44c700fb-8e5f-45a1-b698-c26a55f290e6)
  + **如果用户去拖拽 Steam 商店的那个购买按钮，然后说不能解锁，那他挺可怜的**  
    ![image](https://github.com/pjy612/SteamManifestCache/assets/4072526/3f21d99e-944d-440e-a91c-710c8cf527c7)

* 拖拽 dlc 列表（表格） 解锁 DLC    
  在 steamdb 页面 切到 dlc 选项卡，然后用鼠标框选 表格中需要解锁的 项目 将其拖拽到 悬浮窗   
  **PS. 请自行确认 相关DLC是否包含内容，含内容的DLC 需要密钥清单配合，盲目解锁会导致无法下载**  
  ![image](https://github.com/pjy612/SteamManifestCache/assets/4072526/3b768665-2c51-4716-aa4d-74113d569a29)  

* 拖拽 dlcid 列表文件 解锁 DLC  
  新建一个 txt 文件 里面放上 要解锁的 dlcid 一行一个  
  **PS. 请自行确认 相关DLC是否包含内容，含内容的DLC 需要密钥清单配合，盲目解锁会导致无法下载**  
  ![image](https://github.com/pjy612/SteamManifestCache/assets/4072526/93cbb3bb-8954-4056-be64-2833ad0da5d5)    
  ![image](https://github.com/pjy612/SteamManifestCache/assets/4072526/d1438963-b70c-47e0-9ae1-004d10901a56)    
  ![image](https://github.com/pjy612/SteamManifestCache/assets/4072526/de160eb1-d9ec-457d-a2f6-88c0a8f85146)  

***
# 解锁下载 功能的使用方式
由于 Steam 开启了清单请求代码的机制，导致目前并不能轻易获取资源清单  
所以 SteamTools 目前不支持自动下载的功能，但是 用户可以在 自备密钥和清单的场景下，添加对 `depot` 的解锁 实现解锁下载的目的  
在 steamdb 页面 切到 depot 选项卡，然后用鼠标框选 表格中需要解锁的 项目 将其拖拽到 悬浮窗   
![image](https://github.com/pjy612/SteamManifestCache/assets/4072526/449d1936-296a-438f-8666-eb062d7b49ac)  
![image](https://github.com/pjy612/SteamManifestCache/assets/4072526/358d7378-e506-452a-8919-4583ac67df31)  
然后 参考 **[密钥](DecryptionKey)** 和 **[清单](Manifest)** wiki 配置必要的项目
***
# 取消解锁 功能的使用方式
上述的 所有拖拽操作，在此之前 按住 左 Ctrl 再拖拽到 悬浮窗，就会看到 弹出 一个 额外控制面板，在上面操作即可。  
![image](https://github.com/pjy612/SteamManifestCache/assets/4072526/ad747bdb-0af8-41a2-8b35-89e4354a9b02)  
**PS. 1.8版本之后没有面板，直接提示 移除成功 或 需要移除的内容不存在**

# SteamTools 1.8 之后如何取消解锁
首先请回忆一下 要取消的游戏是通过什么方式解锁的  
* 自己拖拽入库的
* 通过第三方入库工具入库的
* steamui 的 云解锁

然后访问自己电脑的 `Steam\config\stplug-in` 目录  
* 自己拖拽 appid 入库的  
  打开 `Steamtools.lua` 看看，想取消的 appid 是否出现在里面，如果有则表示是通过拖拽解锁的。  
  那么 参考上述的 拖拽取消解锁。

* 云解锁  
  去云解锁上面移除游戏

* 通过第三方入库工具 或 拖拽解锁插件和清单 入库的  
  查看一下目录内的 lua 文件，删除之后重启 Steam 即可。  

  ~~SAI 生成的默认解锁配置 命名规则为 `SAI_游戏ID.st`  （如果游戏更新，Steam会正常提示，需要重新入库更新清单，清单对应的话，Steam 不用重启直接更新即可）   
  固定版本 的命名为 `游戏ID.st`  （不论游戏是否更新，Steam都不会提示更新，版本固定，需要更新则需要重新入库，并且重启Steam）  
  其他工具生成的 可能为 `游戏名称.st` `游戏ID.st`~~

PS.如果你又拖拽appid过，又用过入库工具或解锁插件，那么请你别在只挑了一个方案执行后，问 “为什么还在库里？” 这样会显得很脑瘫。



