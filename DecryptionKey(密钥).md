DecryptionKey 一般被称为`解锁密钥` 简称为 `密钥`。  
`密钥`通常指Steam下载时用于解密清单和内容的一串 hex字符串，存放于 Steam 的 `config.vdf` 中。  
目录层级位于 `Steam/config/config.vdf`  
存放于 `depots` 节点之内 格式为  
```
"depots"
{
    "depotid"
    {
        "DecryptionKey" "密钥值"
    }
    "depotid"
    {
        "DecryptionKey" "密钥值"
    }
}
```  
每一个 `密钥` 对应解锁 一个 `depot` 的 所有清单和资源。  
`密钥` 和 `depot` 是 **一一对应** 的关系，所有 用户 相同 app(游戏) 内的相同 `depot` 的 `解锁密钥` 都是 **一样** 的。  
一个 游戏类 app 至少包含 一个 或 多个 `depot`。   
如果使用第三方工具解锁指定的 `depot` 就约等于 解锁了 app 对应 `depot` 的 下载权限。