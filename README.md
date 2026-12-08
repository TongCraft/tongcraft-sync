# TongCraft Sync

[![Release](https://img.shields.io/github/v/release/TongCraft/tongcraft-sync?style=flat&color=9C89B8&label=Release&sort=semver&cacheSeconds=300)](https://github.com/TongCraft/tongcraft-sync/releases/latest)
[![CI](https://img.shields.io/github/actions/workflow/status/TongCraft/tongcraft-sync/ci.yml?branch=main&style=flat&label=CI&logo=githubactions)](https://github.com/TongCraft/tongcraft-sync/actions/workflows/ci.yml)
[![Downloads](https://img.shields.io/github/downloads/TongCraft/tongcraft-sync/total?style=flat&color=F4A7B9&label=Downloads)](https://github.com/TongCraft/tongcraft-sync/releases)
[![License](https://img.shields.io/github/license/TongCraft/tongcraft-sync?style=flat&color=8AC6D1)](LICENSE)

![Minecraft](https://img.shields.io/badge/Minecraft-26.2-62B47A?style=flat)
![Fabric](https://img.shields.io/badge/Fabric-Client-DBB88D?style=flat)
![Java](https://img.shields.io/badge/Java-25%2B-E8A87C?style=flat)
![Node.js](https://img.shields.io/badge/Node.js-24.13%2B-93C572?style=flat&logo=nodedotjs)

在游戏里共享 Litematica 投影，通过独立服务同步，**游戏服务器无需安装模组或插件**。

- 共享蓝图、坐标、旋转、镜像和子区域设置，兼容投影打印机。
- 每个人独立控制显示、隐藏和个人别名。
- 统一管理本地和共享投影，显示未同步、已同步、本地修改及操作状态；可撤回共享并保留本地，或撤回后删除投影。
- 正版账号直接登录，游戏内管理成员和投影。
- 游戏内浏览 TongCraft 投影素材库、校验下载蓝图并直接放置本地投影；已加入成员可领取一次性网页上传链接。

## 开始使用

从 [Releases](https://github.com/TongCraft/tongcraft-sync/releases/latest) 下载不带 `-sources` 的 JAR，放进客户端 `mods`。

依赖：Fabric Loader **0.19.5+**、Fabric API、Litematica **0.28.8+**、MaLiLib **0.29.6+**，均需适配 **26.2**。Mod Menu 和 Litematica Printer 可选。

进入服务器后按 **H** → 连接设置 → 填写同步服务地址 → 点击“正版登录”。首次通过正版验证会自动注册为普通成员，无需邀请码。

**导入蓝图**只创建并选中本地投影，不需要登录同步服务。先在 Litematica 中调整位置和放置设置，完成后点击列表中的投影名称，通过菜单中的**发布此投影**确认发布，再同步给其他成员。打印机需自行开启。

按 **H** 打开投影管理，本地放置立即出现在列表中。点击已同步投影名称打开操作菜单后，“取消同步（保留本地）”会从所有成员的共享列表撤回，自己保留可调整的本地投影；“取消同步并删除”还会删除本地放置。未同步投影可直接“删除本地投影”。这些删除操作保留 `.litematic` 文件，撤回共享需要创建者或管理员权限。

## 部署同步服务

推荐使用 [Cloudflare 部署](cloudflare/README.md)：Worker + SQLite Durable Object 处理成员和实时同步，R2 保存游戏内共享的蓝图；默认地址 `https://sync.weiuou.top`。正式站点 `https://tongcraft.github.io/schematics/` 用同步服务的成员身份开通网页上传。

也可以自行部署原来的 Node 服务。复制 `.env.example` 为 `.env`，填写管理员正版 UUID 和同步域名；域名指向主机并开放 80 / 443：

```sh
docker compose up -d --build
```

Windows 本机测试：`./start-sync-local.ps1`，游戏内同步地址填 `http://127.0.0.1:8787`。多人使用需部署可访问的 HTTPS 服务。

## 开发与发布

本地开发与 coding agent 贡献先看 [本地检查指南](docs/LOCAL_CHECKS.md)；仓库内的 [AGENTS.md](AGENTS.md) 按任务指派版本移植、改动审查和提交前检查三个 Skill，并提供代码入口和验收要求。Skill 位于 `.agents/skills/`，工具未自动发现时可按 AGENTS.md 链接直接读取。

```sh
node scripts/doctor.mjs --profile client
node scripts/check.mjs --profile client
node scripts/check.mjs --profile port
```

`client` 检查环境、构建和实际 JAR；`port` 还启动离线测试客户端。服务端检查使用 `node scripts/check.mjs --profile services`。每次结果、日志和截图保存在被忽略的 `.checks/` 目录；本地 Cloudflare 测试无需登录或部署自己的 Cloudflare。

```sh
./gradlew :client:build
npm --prefix service ci
npm --prefix service test
```

Windows 可用 `./build-client.ps1` 构建。代码、依赖或部署文件更新后，CI 通过才自动发布；仅改文档不发 tag。提交信息加 `[skip release]` 可跳过发布，也可在 Actions 手动勾选发布。Release 附有 JAR 与 SHA-256 校验文件。

客户端集成测试需使用 JDK 26，运行 `./gradlew :client:runClientGameTest`。设置环境变量 `TONGCRAFT_RENDER_ONLY=1` 后运行同一任务，可在独立客户端中测试跨区块投影的隐藏画面；测试检查静止视角下绘制区块归零，并保存隐藏前后截图。该环境变量仅在测试源码中使用，发布 JAR 不包含测试代码。

[详细指南](docs/GUIDE.md) · [下载模组](https://github.com/TongCraft/tongcraft-sync/releases/latest) · [反馈问题](https://github.com/TongCraft/tongcraft-sync/issues)
