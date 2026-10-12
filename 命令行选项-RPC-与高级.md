# 命令行选项 · RPC 与高级

本章对应官方手册里的 RPC Options 与 Advanced Options 两组。

> 默认值取自官方手册。RPC 的协议细节、方法清单与调用示例见[官方手册 RPC INTERFACE 章](https://aria2.github.io/manual/en/html/aria2c.html#rpc-interface)。
> 其余选项见[基础与传输](命令行选项-基础与传输)、[BitTorrent 与 Metalink](命令行选项-BitTorrent-与-Metalink)。

## RPC 选项（14）

| 选项 | 说明 | 默认 |
|---|---|---|
| `--enable-rpc [true\|false]` | 开启 JSON-RPC/XML-RPC 服务；官方强烈建议同时设 `--rpc-secret` | false |
| `--rpc-listen-port=<PORT>` | RPC 监听端口（1024–65535） | 6800 |
| `--rpc-listen-all [true\|false]` | 监听所有网卡；false 时只监听本地回环 | false |
| `--rpc-secret=<TOKEN>` | RPC 授权口令（推荐用法：客户端以 `token:<口令>` 作为首个参数） | — |
| `--rpc-allow-origin-all [true\|false]` | 响应里加 `Access-Control-Allow-Origin: *`（浏览器跨域用） | false |
| `--rpc-max-request-size=<SIZE>` | RPC 请求大小上限，超出断开 | 2M |
| `--rpc-secure [true\|false]` | RPC 走 SSL/TLS，客户端要改用 https / wss | false |
| `--rpc-certificate=<FILE>` | RPC 服务端证书：PKCS12（.p12/.pfx）或 PEM。**不给 `--rpc-private-key` 时按 PKCS12 解析（导入密码必须为空）**；给了私钥则两者都按 PEM 加载 | — |
| `--rpc-private-key=<FILE>` | RPC 服务端私钥（已解密的 PEM）。给了它，`--rpc-certificate` 就按 PEM 加载 | — |
| `--rpc-save-upload-metadata [true\|false]` | 把通过 RPC 上传的种子/元数据存到 `--dir`（文件名是元数据的 SHA-1） | false |
| `--rpc-user=<USER>` | JSON-RPC/XML-RPC 用户名；**已标注将来弃用，启动时会打警告**，改用 `--rpc-secret` | — |
| `--rpc-passwd=<PASSWD>` | RPC 密码；同上（这两个构成 HTTP Basic 认证，正被 token 机制取代） | — |
| `--pause [true\|false]` | 通过 RPC 添加的任务默认为暂停状态（仅在 `--enable-rpc=true` 时有效） | false |
| `--pause-metadata [true\|false]` | 因下载元数据而产生的后续任务默认暂停（如先下 `.torrent` 再下内容） | false |

## 高级选项（62）

### 文件与磁盘

| 选项 | 说明 | 默认 |
|---|---|---|
| `--allow-overwrite [true\|false]` | 没有控制文件时覆盖已存在文件、从头下载 | false |
| `--auto-file-renaming [true\|false]` | 同名文件已存在时自动改名（追加 `.1`、`.2`…，上限 9999） | true |
| `--allow-piece-length-change [true\|false]` | 分片长度与控制文件不一致时是否继续（继续会丢部分进度） | false |
| `--file-allocation=<METHOD>` | 文件空间分配方式：`none` / `prealloc` / `falloc` / `trunc` | prealloc |
| `--no-file-allocation-limit=<SIZE>` | 小于该尺寸的文件不预分配 | 5M |
| `--disk-cache=<SIZE>` | 磁盘缓存大小，`0` 关闭（缓存数据在内存中，最多占该值） | 16M |
| `--enable-mmap [true\|false]` | 用 mmap 映射文件（文件空间未预分配时可能无效） | false |
| `--max-mmap-limit=<SIZE>` | 启用 mmap 的文件大小上限（按单个下载内文件总和计） | 9223372036854775807 |
| `--rlimit-nofile=<NUM>` | 打开文件描述符的软上限（系统支持且不超过硬上限时生效） | — |
| `--remove-control-file [true\|false]` | 下载前删除控制文件；配合 `--allow-overwrite=true` 即强制从头下 | false |

### 续传与重试

| 选项 | 说明 | 默认 |
|---|---|---|
| `--always-resume [true\|false]` | 总是尝试续传；无法续传时直接失败（false 时会在必要时从头下） | true |
| `--max-resume-failure-tries=<N>` | `--always-resume=false` 时，连续遇到多少个不支持续传的来源就从头下；`0` 表示一律从头 | 0 |
| `--hash-check-only [true\|false]` | 用 `-V` 校验后无论是否完成都中止 | false |
| `--realtime-chunk-checksum [true\|false]` | 提供分片校验和时，边下边校验 | true |
| `--conditional-get [true\|false]` | 只在远端文件比本地新时才下载（仅 HTTP(S)） | false |

### 速度与并发

| 选项 | 说明 | 默认 |
|---|---|---|
| `--max-overall-download-limit=<SPEED>` | 所有任务的下载总限速，`0` 不限 | 0 |
| `--max-download-limit=<SPEED>` | 每个任务的下载限速，`0` 不限 | 0 |
| `--optimize-concurrent-downloads [true\|false\|<A>:<B>]` | 按实测带宽自动调整并发数，可给形如 `A:B` 的参数 | false |
| `--piece-length=<LENGTH>` | HTTP/FTP 下载的分片长度（所有切分都落在该长度的整数倍上） | 1M |
| `--socket-recv-buffer-size=<SIZE>` | socket 接收缓冲区上限，`0` 关闭 | 0 |

### 会话与控制

| 选项 | 说明 | 默认 |
|---|---|---|
| `--save-session=<FILE>` | 退出时把错误/未完成的任务写入文件，下次用 `-i` 读回 | — |
| `--save-session-interval=<SEC>` | 每隔该秒数保存一次会话，`0` 只在退出时保存 | 0 |
| `--force-save [true\|false]` | 已完成或被移除的任务也写入会话文件 | false |
| `--save-not-found [true\|false]` | 服务器上不存在的任务也写入会话文件 | true |
| `--auto-save-interval=<SEC>` | 每隔该秒数保存控制文件；`0` 表示只在停止时保存 | 60 |
| `--gid=<GID>` | 手动指定 GID（16 位十六进制字符串，不可有多余前导零） | — |
| `--stop=<SEC>` | 运行该秒数后自动退出，`0` 关闭 | 0 |
| `--stop-with-process=<PID>` | 指定进程不存在时退出（便于随父进程一起结束） | — |
| `-D, --daemon [true\|false]` | 以守护进程运行（工作目录变为 `/`，标准流重定向到 /dev/null） | false |
| `--keep-unfinished-download-result [true\|false]` | 未完成任务的记录不被 `--max-download-result` 挤掉 | false |
| `--max-download-result=<NUM>` | 内存中保留的下载结果条数（完成/出错/移除） | 1000 |

### 输出与日志

| 选项 | 说明 | 默认 |
|---|---|---|
| `-q, --quiet [true\|false]` | 静默模式，不输出控制台内容 | false |
| `--show-console-readout [true\|false]` | 显示控制台进度 | true |
| `--summary-interval=<SEC>` | 进度摘要输出间隔，`0` 抑制输出 | 60 |
| `--truncate-console-readout [true\|false]` | 把进度压缩到一行内 | true |
| `-Z, --force-sequential [true\|false]` | 命令行里的地址依次、各自独立会话下载（像传统下载工具） | false |
| `--download-result=<OPT>` | 结果摘要格式：`default`（GID/状态/平均速度/路径）、`full`、`hide` | default |
| `--human-readable [true\|false]` | 大小与速度用人类可读单位（如 1.2Ki、3.4Mi） | true |
| `--enable-color [true\|false]` | 终端彩色输出 | true |
| `--stderr [true\|false]` | 把本该输出到 stdout 的内容改到 stderr | false |
| `--log-level=<LEVEL>` | 文件日志级别：debug / info / notice / warn / error | debug |
| `--console-log-level=<LEVEL>` | 控制台日志级别 | notice |
| `--content-disposition-default-utf8 [true\|false]` | `Content-Disposition` 的引号字符串按 UTF-8 而非 ISO-8859-1 解释（不适用于 `filename*`） | false |

### 网络与协议

| 选项 | 说明 | 默认 |
|---|---|---|
| `--async-dns [true\|false]` | 异步 DNS 解析 | true |
| `--async-dns-server=<IPADDRESS>[,...]` | 异步解析用的 DNS 服务器；不给则读 `/etc/resolv.conf` | — |
| `--disable-ipv6 [true\|false]` | 禁用 IPv6（应对 AAAA 查询很慢的坏 DNS） | false |
| `-P, --parameterized-uri [true\|false]` | 启用参数化地址写法 | false |
| `--interface=<INTERFACE>` | 绑定网卡（可写网卡名、IP 或主机名） | — |
| `--multiple-interface=<INTERFACES>` | 绑定多个网卡，请求分摊在各网卡上（链路聚合） | — |
| `--min-tls-version=<VERSION>` | 允许的最低 TLS 版本：TLSv1.1 / TLSv1.2 / TLSv1.3 | TLSv1.2 |
| `--dscp=<DSCP>` | 设置 BT 流量的 DSCP 值（QoS 用） | — |

### 事件钩子与其余

| 选项 | 说明 | 默认 |
|---|---|---|
| `--on-download-start=<COMMAND>` | 下载开始时执行 | — |
| `--on-download-pause=<COMMAND>` | 下载暂停时执行 | — |
| `--on-download-complete=<COMMAND>` | 下载完成时执行 | — |
| `--on-download-stop=<COMMAND>` | 下载停止（含出错）时执行；具体结果可用下面两个选项覆盖 | — |
| `--on-download-error=<COMMAND>` | 下载因错误中止时执行 | — |
| `--on-bt-download-complete=<COMMAND>` | BT 下载完成且做种结束时执行（区别于 `--on-download-complete`） | — |
| `--conf-path=<PATH>` | 指定配置文件路径 | `$HOME/.aria2/aria2.conf` |
| `--no-conf [true\|false]` | 不读配置文件 | false |
| `--deferred-input [true\|false]` | `-i` 指定的文件不一次读完，按需逐行读取 | false |
| `-v, --version` | 打印版本、版权与编译配置后退出 | — |

## 常用项展开

### 会话保存：让重启不丢任务

```bash
# 启动：读入上次的会话，同时把新会话写回同一文件
aria2c --save-session=/path/session.txt --input-file=/path/session.txt \
       --save-session-interval=30 --enable-rpc --rpc-secret=pass
```

要点：

- `--save-session` 只写「错误/未完成」的任务，`--force-save=true` 才会把已完成的一起写进去
- `--save-session-interval` 定期落盘，防进程被杀时丢进度；`0` 只在退出时写
- 想让它作为常驻服务跑，配合 `--daemon` 与日志文件 `-l`，再用 `-i` 恢复

### 事件钩子

下载完成后自动执行命令（例如通知、改权限、挪文件）：

```bash
aria2c --on-download-complete=/usr/local/bin/after-download.sh https://example.org/file.iso
```

- 回调脚本可从环境变量里拿到相关信息（具体变量见官方手册的 Event Hook 小节）
- `--on-download-stop` 是「任何形式的停止」，`--on-download-complete` / `--on-download-error` 针对具体结果覆盖它
- BT 特有：`--on-bt-download-complete` 在做种结束后触发，`--on-download-complete` 在数据下完就触发

### 文件分配：为什么刚开始像卡住

默认 `--file-allocation=prealloc`，要先把整份文件的磁盘空间占好才开始下。几十 GB 的种子在前几分钟只显示「分配中」，这是正常的。

- ext4 / xfs / btrfs：改 `--file-allocation=falloc` 更快
- 机械盘或空间紧张：`--file-allocation=none`，牺牲一点碎片整理换即时开始
- 小文件不受影响：`--no-file-allocation-limit` 默认 5M

### 参数化地址：一次写一批

```bash
aria2c -P "http://host/image[000-100].png"
aria2c -P "http://{sv1,sv2,sv3}/foo.iso"
aria2c -P "http://host/image[A-Z].png"
```

方括号里可以是数字区间（支持步长，如 `[1-100:10]`）、字母区间，花括号里是并列选项。适合按规律取名的一批文件。

### 自动调并发

```bash
aria2c --optimize-concurrent-downloads=true --max-concurrent-downloads=8 "https://example.org/big.iso"
```

aria2 会根据前几次实测速度自动调整并发数。带宽独享、任务多时有用；带宽已经吃满时意义不大。

### 降低日志噪音

```bash
aria2c --console-log-level=warn --log-level=warn --summary-interval=0 \
       --download-result=hide -l /var/log/aria2.log "https://example.org/file.iso"
```

- 脚本里调用并想完全静默：`-q`
- 想保留 stdout 干净但看到进度：`--stderr=true`
- 输出要进管道：`--show-console-readout=false`，只留结果行
