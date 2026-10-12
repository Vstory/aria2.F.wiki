# RPC 远程控制

让 aria2 常驻运行、把自己变成一个下载服务，由别的程序调度：桌面 GUI、浏览器扩展、脚本、手机上的下载器。

## 三种接口

| 接口 | 路径 | 说明 |
|---|---|---|
| JSON-RPC over HTTP | `/jsonrpc` | 基于 JSON-RPC 2.0，支持 POST 与 GET（JSONP） |
| JSON-RPC over WebSocket | `ws://主机:端口/jsonrpc`（加密时 `wss://`） | 方法签名与响应格式同 HTTP 版，另外支持服务端主动推送通知（这是 aria2 的扩展） |
| XML-RPC over HTTP | `/rpc` | 功能与 JSON-RPC 基本相同 |

限制：字符编码必须是 UTF-8；JSON-RPC 不支持浮点数；**HTTP 方式不支持通知**（通知只在 WebSocket 上推送）。

## 启用

```bash
aria2c --enable-rpc --rpc-listen-port=6800 --rpc-secret=你的口令
```

| 需求 | 加什么 |
|---|---|
| 只让本机连（默认） | 什么都不加，默认只监听回环地址 |
| 让同网段的其他设备连 | `--rpc-listen-all=true` |
| 加密（https / wss） | `--rpc-secure=true --rpc-certificate=<证书>`，再按证书形态决定要不要加 `--rpc-private-key`：PKCS12（`.p12`，**导入密码必须为空**）不给私钥，PEM 必须同时给 `--rpc-private-key` |
| 允许浏览器跨域调用 | `--rpc-allow-origin-all=true` |
| 大请求（例如上传大种子） | `--rpc-max-request-size=<SIZE>`，默认 2M |
| 常驻后台 | 加 `--daemon`，配合 `-l` 写日志 |

**务必设 `--rpc-secret`**。不设口令又监听所有网卡，等于把下载器敞开给同网段任何人 —— 对方可以用 `aria2.addUri` 往你机器上写文件、也可以用 `aria2.shutdown` 关掉它。

手机与电脑同网时，客户端填 `http://<电脑的局域网 IP>:6800/jsonrpc`；同一台设备上用 `http://127.0.0.1:6800/jsonrpc`。

## 口令怎么带

每个方法调用的**第一个参数**是口令，加 `token:` 前缀：

```
aria2.addUri("token:$$secret$$", ["http://example.org/file"])
```

这个参数会在请求被处理前摘掉。两点例外：

- `system.multicall`：它自己**不带** token，而是每个嵌套调用各带各的
- `system.listMethods` 与 `system.listNotifications`：免口令（只返回方法名，不改动任何东西）

`--rpc-secret` 没设时，只要第一个参数是以 `token:` 开头的字符串，一样会被摘掉 —— 所以客户端代码可以统一按「带 token」写。

口令校验被刻意设计成**至少耗掉一定时间**以抵御暴力破解，因此批量调用（Batch 或 `system.multicall`）比逐条调用划算得多。

如果你现在用的是 `--rpc-user` / `--rpc-passwd`（HTTP Basic 认证），那两个选项已被标注将来移除，启动时会打弃用警告 —— 迁移方法见[常见问题](常见问题)里的「启动时提示 `--rpc-user option will be deprecated`」一节。

## 术语

**GID**：每个下载的唯一标识，aria2 内部是 64 位值，RPC 里表示为 **16 位十六进制字符串**（如 `2089b05ecca3d829`）。可以用 `--gid` 手工指定。按 GID 查询时**可以只给前缀**，只要该前缀在当前任务里唯一。

## 方法清单

### 添加任务

| 方法 | 作用 |
|---|---|
| `aria2.addUri([secret], uris[, options[, position]])` | 添加下载。`uris` 是数组，多个地址应指向同一资源（混指不同资源会导致下载损坏或失败）；Magnet 只能给一个元素。`position` 是从 0 开始的插入位置，省略则追加到队尾。返回新任务的 GID |
| `aria2.addTorrent([secret], torrent[, uris[, options[, position]]])` | 上传 `.torrent` 添加任务；`torrent` 是 base64 编码的文件内容。可再给 `uris` 补充来源（HTTP/FTP 镜像或 Magnet） |
| `aria2.addMetalink([secret], metalink[, options[, position]]])` | 上传 `.metalink` 添加任务；`metalink` 同样为 base64 |

### 控制

| 方法 | 作用 |
|---|---|
| `aria2.remove([secret], gid)` | 移除任务（进行中的会先停） |
| `aria2.forceRemove([secret], gid)` | 同上，但不做优雅收尾 |
| `aria2.pause([secret], gid)` | 暂停，状态变 `paused` |
| `aria2.pauseAll([secret])` | 暂停所有活动/等待中的任务 |
| `aria2.forcePause([secret], gid)` | 强制暂停，不做收尾 |
| `aria2.forcePauseAll([secret])` | 强制暂停全部 |
| `aria2.unpause([secret], gid)` | 取消暂停，状态转回 `waiting` |
| `aria2.unpauseAll([secret])` | 取消暂停全部 |
| `aria2.changePosition([secret], gid, pos, how)` | 调整队列位置；`how` 取 `POS_SET` / `POS_CUR` / `POS_END` |
| `aria2.changeUri([secret], gid, fileIndex, delUris, addUris[, position])` | 增删某文件的来源地址 |
| `aria2.changeOption([secret], gid, options)` | 动态改单个任务的选项 |
| `aria2.changeGlobalOption([secret], options)` | 动态改全局选项 |

### 查询

| 方法 | 作用 |
|---|---|
| `aria2.tellStatus([secret], gid[, keys])` | 某个任务的进度；`keys` 可只取关心的字段 |
| `aria2.getUris([secret], gid)` | 该任务使用的地址列表 |
| `aria2.getFiles([secret], gid)` | 文件列表 |
| `aria2.getPeers([secret], gid)` | peer 列表（仅 BT） |
| `aria2.getServers([secret], gid)` | 当前连接的 HTTP(S)/FTP/SFTP 服务器 |
| `aria2.tellActive([secret], [keys])` | 活动中的任务 |
| `aria2.tellWaiting([secret], offset, num, [keys])` | 等待中（含暂停）的任务，带分页 |
| `aria2.tellStopped([secret], offset, num, [keys])` | 已结束的任务，带分页 |
| `aria2.getOption([secret], gid)` | 某任务的选项 |
| `aria2.getGlobalOption([secret])` | 全局选项 |
| `aria2.getGlobalStat([secret])` | 全局统计：总下载/上传速度等 |
| `aria2.getVersion([secret])` | 版本号与启用的功能列表 |
| `aria2.getSessionInfo([secret])` | 会话信息（含 `sessionId`） |

### 清理与退出

| 方法 | 作用 |
|---|---|
| `aria2.purgeDownloadResult([secret])` | 清空已完成/出错/已移除的结果记录以释放内存 |
| `aria2.removeDownloadResult([secret], gid)` | 移除单条结果记录 |
| `aria2.saveSession([secret])` | 立即把当前会话写入 `--save-session` 指定的文件 |
| `aria2.shutdown([secret])` | 优雅退出 |
| `aria2.forceShutdown([secret])` | 强制退出（不做收尾） |

### 系统

| 方法 | 作用 |
|---|---|
| `system.multicall(methods)` | 一次请求里打包多个调用（注意 token 的带法） |
| `system.listMethods()` | 列出全部可用方法，免口令 |
| `system.listNotifications()` | 列出全部可用通知，免口令 |

## 通知（仅 WebSocket）

| 通知 | 触发时机 |
|---|---|
| `aria2.onDownloadStart(event)` | 下载开始 |
| `aria2.onDownloadPause(event)` | 下载暂停 |
| `aria2.onDownloadStop(event)` | 下载被用户停止 |
| `aria2.onDownloadComplete(event)` | 下载完成（BT 任务在**数据下完**时就发，做种还在继续） |
| `aria2.onDownloadError(event)` | 因错误而停止 |
| `aria2.onBtDownloadComplete(event)` | BT 数据下完、但还在做种 |

## 任务选项怎么传

可用的选项与[输入文件](配置文件与文件布局)行尾那套完全一致（选项名**不带** `--`，值都是字符串）：

```json
{"split": "1", "http-proxy": "http://proxy/"}
```

`header` 与 `index-out` 在命令行上可以出现多次，而 JSON 对象的键必须唯一 —— 所以这两个选项的值可以传**数组**。

## 出错时的返回

- JSON-RPC：返回对象里 `code` 是错误码、`message` 是错误信息
- XML-RPC：`faultCode=1`、`faultString` 是错误信息

## 调用示例

### 加一个下载

```bash
curl -s http://127.0.0.1:6800/jsonrpc \
  -H 'Content-Type: application/json' \
  -d '{
        "jsonrpc": "2.0",
        "id": "1",
        "method": "aria2.addUri",
        "params": ["token:你的口令", ["https://example.org/file.iso"],
                   {"dir": "/data", "split": "8", "max-connection-per-server": "8"}]
      }'
```

返回形如 `{"id":"1","jsonrpc":"2.0","result":"2089b05ecca3d829"}` —— 这个 `result` 就是 GID。

### 查进度、看全局速度

```bash
curl -s http://127.0.0.1:6800/jsonrpc -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":"2","method":"aria2.tellStatus",
       "params":["token:你的口令","2089b05ecca3d829",
                 ["gid","status","totalLength","completedLength","downloadSpeed"]]}'

curl -s http://127.0.0.1:6800/jsonrpc -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":"3","method":"aria2.getGlobalStat","params":["token:你的口令"]}'
```

`tellStatus` 的 `status` 取值：`active`、`waiting`、`paused`、`error`、`complete`、`removed`。

### 打包多个调用

```bash
curl -s http://127.0.0.1:6800/jsonrpc -H 'Content-Type: application/json' \
  -d '{
        "jsonrpc": "2.0", "id": "4", "method": "system.multicall",
        "params": [[
          {"methodName": "aria2.addUri",
           "params": ["token:你的口令", ["https://a.example.org/1.iso"]]},
          {"methodName": "aria2.addUri",
           "params": ["token:你的口令", ["https://b.example.org/2.iso"]]}
        ]]
      }'
```

注意每个嵌套调用各自带 token，外层不带。

### Python

```python
import json, urllib.request

ENDPOINT = "http://127.0.0.1:6800/jsonrpc"
TOKEN = "你的口令"

def rpc(method, params=None):
    payload = {"jsonrpc": "2.0", "id": "py", "method": method,
               "params": [f"token:{TOKEN}"] + (params or [])}
    req = urllib.request.Request(ENDPOINT, json.dumps(payload).encode(),
                                {"Content-Type": "application/json"})
    with urllib.request.urlopen(req, timeout=10) as r:
        return json.load(r)["result"]

gid = rpc("aria2.addUri", [["https://example.org/file.iso"], {"dir": "/data"}])
print(rpc("aria2.tellStatus", [gid, ["status", "completedLength", "totalLength"]]))
print(rpc("aria2.getGlobalStat"))
```

### XML-RPC

请求发到 `/rpc`，体是 XML-RPC 格式的调用。多数语言的标准库都带 XML-RPC 客户端，方法名与参数顺序同 JSON-RPC，结构体用 `<struct>` 表达：

```xml
<struct>
  <member>
    <name>split</name>
    <value><string>1</string></value>
  </member>
  <member>
    <name>http-proxy</name>
    <value><string>http://proxy/</string></value>
  </member>
</struct>
```

### WebSocket 与通知

连 `ws://主机:端口/jsonrpc`（加密用 `wss://`），发 JSON-RPC 请求的方式与 HTTP 版一致；额外的好处是服务端会主动推通知过来，例如下载完成时收到：

```json
{"jsonrpc":"2.0","method":"aria2.onDownloadComplete","params":[{"gid":"2089b05ecca3d829"}]}
```

做常驻客户端时建议在 WebSocket 上收 `onDownloadComplete` / `onDownloadError`，而不是轮询 `tellActive`。

### 客户端现成的做法

大多数手机/桌面下载器与浏览器扩展都内置 aria2 RPC 配置项，填三样东西即可：RPC 地址、端口（默认 6800）、口令。地址填 `http://<主机>:6800/jsonrpc`；**同一台手机上**运行的客户端填 `http://127.0.0.1:6800/jsonrpc`。

Android 上让 aria2 常驻的注意点见[常见问题](常见问题)。
