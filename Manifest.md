Manifest 清单 一般指 depot 内容对应的资源清单。  
清单 会以 `{depotid}_{manifestId}.manifest` 的命名形式存放于 Steam 的 `depotcache` 目录内。  
在 Steam 需要对游戏进行下载和纠错时，会访问 当前 需要下载的 app 的 depot 列表中 每个 depot 当前关联的最新 manifest。  
游戏每次更新迭代的时候，清单都会更新，用来区分 各个游戏版本中 各个 depot 的不同。  
所以 一般看到 清单不可用 或 游戏内容处于加密状态 基本就是 `密钥缺失` 或 `清单不是最新`。  

Steam 要根据清单 对内容进行 下载的话 就需要 [DecryptionKey 解锁密钥](DecryptionKey)    
密钥 会分别在 解析清单 和 下载资源时用到。  

如何查看当前所拥有的 清单是否是最新的，可以通过 steamdb 来快速查看。  
例如
地址：https://steamdb.info/app/1627720/depots/?branch=public
![image](https://github.com/pjy612/SteamManifestCache/assets/4072526/e4d50fd3-d660-40f1-b51d-e40265e44629)   
当前需要的最新清单 就是 `1627721_6414528620246400900.manifest` 其中 6414528620246400900 是 `manifestId`

