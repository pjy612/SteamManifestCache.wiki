# Lua 函数语法
## 仅 SteamTools 时期，最通用的函数和逻辑约定
```lua
--- 解锁App/Depot
--- addappid(appid/depotid, flag, key)
-- 参数:
--   id: integer        -- AppID/DepotID
--   flag: integer         -- 标志位(如 0/1) 通常 0:Depot 1:App [可省略，默认为 1 App]
--   key: string           -- DecryptionKey 字符串 [可省略，默认无密钥]
function addappid(appid, flag, key) end

--解锁App （二选一即可）
addappid(500)
addappid(500,1,"500 的 DecryptionKey 工坊密钥")

--解锁Depot
addappid(501,0,"501 的 DecryptionKey")

```
```lua
--- 固定清单版本 (目前函数 在新版Tools中疑似失效)
--- setManifestid(depotid, manifestId)
-- 参数:
--   depotid: integer      -- DepotID
--   manifestId: string    -- ManifestID(通常为字符串/数字串)
--   size: integer    -- ManifestSize 清单大小 (通常为字符串/数字串) [可省略，默认沿用最新清单Size] 
function setManifestid(depotid, manifestId, size) end

setManifestid(3764201,"5691830764668778509")
```

```lua
--- 解锁AppInfo（用于提前玩和修正 安装路径错误 的问题）
--- addtoken(appid, token)
-- 参数:
--   appid: integer        -- AppID
--   token: string         -- token 字符串
function addtoken(appid, token) end

addtoken(1468810,"2905683081384123386") -- 鬼谷八荒 存在厂家开启的令牌验证
```

```lua
--- 设置游戏所有权（目前函数自行设置无效，由 SteamTools 服务器统一控制下发）
--- setAppticket(AppID, ticket)
-- 参数:
--   AppID: integer        -- AppID
--   ticket: string        -- ticket 字符串
function setAppticket(AppID, ticket) end

setAppticket(appid,"ticket") -- 用于解决 SteamStub 造成的常见 error 6 和 错误54等问题
```