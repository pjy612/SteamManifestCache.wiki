Depot 一般用来指代 游戏 包含的 内容。  
如果使用第三方工具对游戏解锁之后，发现游戏成功添加了，但运行又提示没有执行程序时。  
一般叫这种场景为 `空包`，表示下载功能失败，需要自己补齐需要的资源。  

游戏至少包含一个或多个depot，DLC不包含或包含一个或多个depot。  
每个 depot 对应 指定的 游戏资源。  
大多数 游戏 只有一个 depot，来存放其所有的游戏内容。  
部分多语言支持的游戏，可能除了游戏本体外，会有 额外的 depot 来存放 各种语言包。  
其他一些系列网游或者跨平台游戏，会有单独的 depot 来存放启动器。  
有的 游戏 会把 DLC 包含在游戏本体内，有的则会把 DLC 内容 用额外独立的 App 包含。 

至于游戏具体有那些 depot ，这种信息对玩家是不可见不直观的。  
目前需要依赖 第三方网站（steamdb） 或 在steam控制台(console tab)下使用命令 `app_info_print` 来查看。  
比如 `https://steamdb.info/app/{appid}/depots/`  

***

下面开始分别举例  
* **GNOSIA(1608290)** 仅有本体 无支持库 无DLC  
地址：https://steamdb.info/app/1608290/depots/  
![image](https://github.com/pjy612/SteamManifestCache/assets/4072526/62508d47-c0db-45bb-8fe1-05d3068f0556)  
可以看到 只有一个 depot 用来存放 游戏本体资源。

* **Lies of P 匹诺曹的谎言(1627720)** 含 支持库 集成型DLC   
地址：https://steamdb.info/app/1627720/depots/  
![image](https://github.com/pjy612/SteamManifestCache/assets/4072526/ad077eb7-4896-418e-8e44-8445a0c6a154)  
可以看到 除了 本体 1627721 ，还有 228989 和 228990 两个 游戏环境支持库。  
但是 并没有 看到 DLC 所对应的 depot。  
再看DLC  
地址：https://steamdb.info/app/1627720/dlc/  
![image](https://github.com/pjy612/SteamManifestCache/assets/4072526/9210af8c-dba6-4f19-9ebc-6b1214440792)  
有一个 豪华版  2325281  和一个 预购奖励  2325280 。  
但是这两个 DLC 都没有 对应的 depot，所以是 集成型DLC。  
只要获取到本体 就能直接使用第三方工具进行解锁和使用。  

* **Muse Dash(774171)** 含多环境本体 含带内容DLC  
地址：https://steamdb.info/app/774171/depot/  
![image](https://github.com/pjy612/SteamManifestCache/assets/4072526/b3e6cdd8-a5a3-4dda-93c2-1635c4ff4959)  
这个游戏 本体 有两个，分别针对不同的平台。774172 针对 windows，774173 针对苹果环境。  
这里多出个 计划通 1055810 的 DLC，虽然 容量为0kb，但这也是 带内容的DLC。  
可以看到 这个 DLC 对应的 depot 也是 1055810，并且直属于 **Muse Dash(774171)**   
如果要使用第三方工具解锁，理论上就也要获取到这个 depot 对应的 清单，让 steam 加入后才能正确解锁DLC。  
地址：https://steamdb.info/app/774171/dlc/  
![image](https://github.com/pjy612/SteamManifestCache/assets/4072526/8dc94f18-c7d4-46de-895e-0a8ec6a58b4a)

* **夜雀食堂(1584090)** 含多环境本体 额外DLC拓展包  
地址：https://steamdb.info/app/1584090/depot/  
![image](https://github.com/pjy612/SteamManifestCache/assets/4072526/cd476476-f964-4103-905a-7deb1eda772b)  
地址：https://steamdb.info/app/1584090/dlc/  
![image](https://github.com/pjy612/SteamManifestCache/assets/4072526/b1f28665-2bdd-4e00-9ff0-3084a90d09b7)  
可以看到 这个游戏明明 有很多的 DLC ，但是 本体 1584090 里面的 depot 列表 只包含两个环境的 本体 资源。  
和上面的 **Muse Dash(774171)** 不同，dlc 的 depot 并不直属于 本体 **夜雀食堂(1584090)**。
那些 DLC 内容又在哪里呢？  
随便挑一个扩展包看看 1838750 东方夜雀食堂DLC1扩展包 - 魔法森林&妖怪山  
地址：https://steamdb.info/app/1838750/depot/  
![image](https://github.com/pjy612/SteamManifestCache/assets/4072526/4636a0b7-fe92-4eda-a3ca-cf2f2963e10b)
1838750 这个 DLC 类型的 App 下面 有着另一个 depot 列表。  
意思就是 如果要 用第三方工具 完整解锁游戏下载的话， 要分别去上述 那些 DLC 类型的 App 里面，再分别 提取 它们拥有的 depot  
这些 dlc 内的 depot 全部都要 添加到解锁列表中，Steam 才会 认为 你拥有它们 并 尝试去下载。

### 关于额外DLC拓展包补充说明，SteamDb 后期对 页面进行了更新 显示更加清晰明了，目前展示如下：  
<img width="1004" height="763" alt="image" src="https://github.com/user-attachments/assets/d4fa4699-d79a-4586-a727-ec2c12352492" />

