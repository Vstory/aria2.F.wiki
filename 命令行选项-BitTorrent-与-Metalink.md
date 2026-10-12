# 命令行选项 · BitTorrent 与 Metalink

本章对应官方手册里的 BitTorrent/Metalink、BitTorrent 专属、Metalink 专属三组选项。

> 表格的「默认」来自官方手册。做种、DHT、加密这类选项只在 BitTorrent 下载里生效。
> 其余选项见[基础与传输](命令行选项-基础与传输)、[RPC 与高级](命令行选项-RPC-与高级)。

## BitTorrent 与 Metalink 共用（2）

| 选项 | 说明 | 默认 |
|---|---|---|
| `--select-file=<INDEX>...` | 只下载指定序号的文件，序号可用 `-S` 查看；多个用逗号，如 `3,6` | 全部 |
| `-S, --show-files [true\|false]` | 打印 `.torrent` / `.meta4` / `.metalink` 里的文件清单后退出（`.torrent` 还会打印 infohash、分片长度等） | — |

## BitTorrent 专属（44）

### 传输与做种

| 选项 | 说明 | 默认 |
|---|---|---|
| `--seed-ratio=<RATIO>` | 做种到分享率达到该值为止；官方强烈建议不小于 1.0，`0.0` 表示不按比例停止 | 1.0 |
| `--seed-time=<MINUTES>` | 做种时长（分钟，可带小数）；`0` 表示下完不做种 | — |
| `-u, --max-upload-limit=<SPEED>` | 单个种子的上传限速，`0` 不限 | 0 |
| `--max-overall-upload-limit=<SPEED>` | 所有种子的上传总限速，`0` 不限 | 0 |
| `--bt-detach-seed-only [true\|false]` | 只做种的任务不占 `-j` 的并发名额 | false |
| `--bt-seed-unverified [true\|false]` | 不校验分片就直接做种已有文件 | false |
| `--bt-hash-check-seed [true\|false]` | `-V` 校验通过且文件完整时，继续做种 | true |
| `--bt-enable-hook-after-hash-check [true\|false]` | 校验通过后就允许触发钩子命令，不必等做种结束 | false |
| `--bt-stop-timeout=<SEC>` | 连续该秒数下载速度为 0 则停止，`0` 关闭 | 0 |

### 连接与 peer

| 选项 | 说明 | 默认 |
|---|---|---|
| `--listen-port=<PORT>...` | BT 的 TCP 监听端口，可写多个或区间，如 `6881,6885` / `6881-6999` | 6881-6999 |
| `--bt-max-peers=<NUM>` | 每个种子的最大 peer 数，`0` 不限 | 55 |
| `--bt-request-peer-speed-limit=<SPEED>` | 整种速度低于该值时临时增加 peer 数尝试提速 | 50K |
| `--bt-max-open-files=<NUM>` | 多文件种子全局最多同时打开的文件数 | 100 |
| `--bt-external-ip=<IPADDRESS>` | 对外报告的 IP（BT 与 DHT 用） | — |
| `--bt-enable-lpd [true\|false]` | 启用本地 peer 发现（私有种子不生效） | false |
| `--bt-lpd-interface=<INTERFACE>` | LPD 使用的网卡，可写网卡名或 IP | 系统默认 |
| `--enable-peer-exchange [true\|false]` | 启用 PEX（私有种子不生效） | true |
| `--bt-prioritize-piece=head[=<SIZE>],tail[=<SIZE>]` | 优先下载文件头尾的片，便于预览 | — |
| `--peer-id-prefix=<PEER_ID_PREFIX>` | peer id 前缀（共 20 字节，超出截断、不足补零） | `aria2-` |
| `--peer-agent=<PEER_AGENT>` | 扩展握手时报告的客户端版本串 | `aria2/主.次.补丁` |

### Tracker

| 选项 | 说明 | 默认 |
|---|---|---|
| `--bt-tracker=<URI>[,...]` | 追加 tracker，逗号分隔；不受 `--bt-exclude-tracker` 影响 | — |
| `--bt-exclude-tracker=<URI>[,...]` | 移除指定 tracker，`*` 表示全部移除 | — |
| `--bt-tracker-connect-timeout=<SEC>` | 连接 tracker 的超时秒数 | 60 |
| `--bt-tracker-timeout=<SEC>` | tracker 传输超时秒数 | 60 |
| `--bt-tracker-interval=<SEC>` | 强制 tracker 请求间隔，覆盖种子里的 interval | — |

### DHT

| 选项 | 说明 | 默认 |
|---|---|---|
| `--enable-dht [true\|false]` | 启用 IPv4 DHT（同时启用 UDP tracker；私有种子不生效） | true |
| `--enable-dht6 [true\|false]` | 启用 IPv6 DHT（需配合 `--dht-listen-port`） | false |
| `--dht-listen-port=<PORT>...` | DHT 与 UDP tracker 的监听端口，可写多个或区间 | 6881-6999 |
| `--dht-listen-addr6=<ADDR>` | IPv6 DHT 绑定的地址（应为全局单播地址） | — |
| `--dht-entry-point=<HOST>:<PORT>` | IPv4 DHT 入口节点 | — |
| `--dht-entry-point6=<HOST>:<PORT>` | IPv6 DHT 入口节点 | — |
| `--dht-file-path=<PATH>` | IPv4 DHT 路由表文件 | `$HOME/.aria2/dht.dat` |
| `--dht-file-path6=<PATH>` | IPv6 DHT 路由表文件 | `$HOME/.aria2/dht6.dat` |
| `--dht-message-timeout=<SEC>` | DHT 消息超时秒数 | 10 |

### 加密

| 选项 | 说明 | 默认 |
|---|---|---|
| `--bt-min-crypto-level=plain\|arc4` | 允许的最低加密级别 | plain |
| `--bt-require-crypto [true\|false]` | 只接受混淆握手，拒绝明文 BT 握手 | false |
| `--bt-force-encryption [true\|false]` | 强制 payload 加密，等价于同时开 `--bt-require-crypto` 与 `--bt-min-crypto-level=arc4` | false |

### 元数据、文件与下载行为

| 选项 | 说明 | 默认 |
|---|---|---|
| `-T, --torrent-file=<TORRENT_FILE>` | `.torrent` 文件路径（也可以直接把文件写在命令行里） | — |
| `--follow-torrent=true\|false\|mem` | 下载到 `.torrent` 文件时是否自动跟进下载内容；`mem` 表示元数据只在内存中处理、不落盘 | true |
| `--bt-save-metadata [true\|false]` | 用 Magnet 时把元数据存成 `.torrent`（文件名为 info hash 的十六进制） | false |
| `--bt-load-saved-metadata [true\|false]` | 用 Magnet 时先尝试读本地保存的元数据，命中就不再走 DHT | false |
| `--bt-metadata-only [true\|false]` | 只下元数据，不下内容（仅 Magnet 有效） | false |
| `--bt-remove-unselected-file [true\|false]` | 下载完成后删除未被 `--select-file` 选中的文件 | false |
| `-O, --index-out=<INDEX>=<PATH>` | 指定某个序号文件的输出路径（相对 `--dir`） | — |

## Metalink 专属（9）

| 选项 | 说明 | 默认 |
|---|---|---|
| `-M, --metalink-file=<METALINK_FILE>` | `.meta4` / `.metalink` 文件路径，`-` 表示读标准输入 | — |
| `--follow-metalink=true\|false\|mem` | 下载到 Metalink 文件时是否自动跟进；`mem` 表示只在内存中处理 | true |
| `--metalink-base-uri=<URI>` | 解析本地 Metalink 里相对 URI 的基准地址 | — |
| `--metalink-version=<VERSION>` | 选择文件的版本 | — |
| `--metalink-language=<LANGUAGE>` | 选择文件的语言 | — |
| `--metalink-os=<OS>` | 选择文件对应的操作系统 | — |
| `--metalink-location=<LOCATION>[,...]` | 优先的服务器位置，如 `jp,us` | — |
| `--metalink-preferred-protocol=<PROTO>` | 优先协议：`http` / `https` / `ftp` / `none`（`none` 关闭该功能） | none |
| `--metalink-enable-unique-protocol [true\|false]` | 同一镜像有多个协议可用时，只挑一个 | true |

## 常用项展开

### 只看种子内容，别急着下

```bash
aria2c -S file.torrent            # 打印文件清单、infohash、分片长度
aria2c -S "magnet:?xt=urn:btih:..."   # 先看有哪些文件
```

磁力链接取下元数据后，`--select-file` 就能挑文件：

```bash
aria2c --select-file=1,3 "magnet:?xt=urn:btih:..."
```

配合 `-O` 还能改名：`-O 1=video.mp4`。

### 下完就停，别做种

```bash
aria2c --seed-time=0 file.torrent
```

反之想多传一会儿：`--seed-ratio=1.5` 或 `--seed-time=30`。BT 上传默认不限速（`-u 0`），挂机做种时建议给个上限，比如 `-u 500K`。

### 内网 / 无公网 IP

没有公网 IP 时 peer 连不进来，只能靠出站连接。可以：

- 开 DHT 与 PEX（默认开）增加 peer 来源：`--enable-dht=true --enable-peer-exchange=true`
- 指定 IPv6 DHT：`--enable-dht6=true --dht-listen-addr6=<你的 IPv6 地址>`
- 端口映射到 `--listen-port` 上，并检查防火墙是否放行该 TCP 端口与 DHT 的 UDP 端口

### tracker 列表维护

```bash
aria2c --bt-exclude-tracker="*" --bt-tracker="udp://tracker.example.org:6969/announce" file.torrent
```

这句先清掉种子自带的全部 tracker，再加自己的。做种/下载卡在「connecting to peers」时，常见原因就是种子里的 tracker 全挂了。

### 加密与私有种子

- 有些 ISP 会干扰明文 BT 流量，`--bt-force-encryption=true` 可让流量不可识别（对端不支持时连不上）
- 私有种子（private flag）会禁用 DHT / PEX / LPD，这是种子自己规定的，不是 bug

### Metalink 怎么选文件

Metalink 里往往列着同一份文件的多个版本、语言、平台与镜像。用这些选项筛选：

```bash
aria2c --metalink-file=linux.meta4 --metalink-os=Linux --metalink-language=en \
       --metalink-location=jp,us --metalink-preferred-protocol=https
```

Metalink 的分片校验和会被 aria2 用来边下边校验，所以这类下载天生能自愈坏块；想强制全量校验加 `-V`。
