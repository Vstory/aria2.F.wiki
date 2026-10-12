# aria2.F 使用文档

aria2 是轻量级的多协议、多来源命令行下载工具，支持 HTTP(S)、FTP、SFTP、BitTorrent 与 Metalink。它可以从多个来源、多个协议同时拉同一个文件，把带宽用满。

本站是它的**中文使用文档**：内容整理自官方手册（aria2c(1)）、项目 README 与官方技术笔记，并补上本 fork 的安装说明。本站没写到的细节，以官方原文为准 —— [官方手册（英文）](https://aria2.github.io/manual/en/html/)。

> 文档对应 aria2 1.37.0（跟随上游 master 构建）。

## 从哪里开始

| 你想做的事 | 看哪页 |
|---|---|
| 把它装上 | [下载与安装](下载与安装) |
| 先跑通第一个下载 | [快速上手](快速上手) |
| 查某个选项是什么意思 | [命令行选项 · 基础与传输](命令行选项-基础与传输)、[命令行选项 · BitTorrent 与 Metalink](命令行选项-BitTorrent-与-Metalink)、[命令行选项 · RPC 与高级](命令行选项-RPC-与高级) |
| 照着现成的例子抄命令 | [使用示例](使用示例) |
| 配置放哪、输入文件怎么写、`.aria2` 是什么 | [配置文件与文件布局](配置文件与文件布局) |
| 让下载器/浏览器扩展/脚本指挥它 | [RPC 远程控制](RPC-远程控制) |
| 在脚本里判断成败、用代理环境变量 | [退出码与环境变量](退出码与环境变量) |
| BitTorrent / Metalink / netrc / WebSocket 细节 | [特性与协议支持](特性与协议支持) |
| 跑不起来、报错 | [常见问题](常见问题) |
| 搞清版本号、许可、与上游的关系 | [关于本项目](关于本项目) |
| 写程序调用它、解析它的文件格式 | [开发者参考](开发者参考) |

## 文档覆盖范围

本站按官方文档的组织方式整理，官方四大块都有对应页面：

| 官方文档 | 本站对应 |
|---|---|
| aria2c(1) 的 SYNOPSIS / DESCRIPTION / EXAMPLE | 快速上手、使用示例 |
| aria2c(1) 的 OPTIONS（197 个选项） | 命令行选项三页（全部覆盖） |
| aria2c(1) 的 EXIT STATUS / ENVIRONMENT / FILES / MISC | 退出码与环境变量、配置文件与文件布局 |
| aria2c(1) 的 RPC INTERFACE | RPC 远程控制 |
| 项目 README（Features / BitTorrent / Metalink / netrc / WebSocket） | 特性与协议支持 |
| libaria2 与技术笔记 | 开发者参考 |

细节或版本差异以[官方手册（英文）](https://aria2.github.io/manual/en/html/)为准。

## 一屏速查

| 场景 | 命令 |
|---|---|
| 下载一个文件 | `aria2c https://example.org/file.iso` |
| 多连接加速 | `aria2c -x16 -s16 https://example.org/file.iso` |
| 断点续传 | `aria2c -c https://example.org/file.iso` |
| 指定目录与文件名 | `aria2c -d /data -o movie.mp4 "https://example.org/v?id=7"` |
| 批量下载（列表文件） | `aria2c -i urls.txt` |
| 下载 Magnet | `aria2c "magnet:?xt=urn:btih:..."` |
| 限制下载速度 | `aria2c --max-overall-download-limit=1M "https://example.org/file.iso"` |
| 后台常驻并开 RPC | `aria2c --enable-rpc --rpc-listen-all --rpc-secret=你的口令` |
| 需要认证的地址 | `aria2c --http-user=user --http-passwd=pass "https://example.org/file.iso"` |
| 只探测文件是否可下 | `aria2c --dry-run "https://example.org/file.iso"` |
| 两个来源同时下一份文件 | `aria2c "https://a.example.org/f.iso" "ftp://b.example.org/f.iso"` |

## 这个版本是什么

- **跟随上游**：本 fork 的源码与上游 `aria2/aria2` 的 master 逐字一致，只多了构建与发布用的 CI 文件
- **产物**：三个源码包 + Windows 32/64 位 + Android 四个架构（aarch64、armv7a、i686、x86_64）
- **唯一的源码改动**：`aria2c -v` 输出里多一行本 fork 的版权声明
- **发布方式**：手动触发构建，一版一页，标为预发布（因为它跟随 master 且带自建改动，不冒充官方发布）

细节见[关于本项目](关于本项目)。

## 许可

GNU 通用公共许可证第 2 版或更新版本（GPLv2 or later），与上游一致。
