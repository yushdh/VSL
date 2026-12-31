# VSL · Minecraft Java 版启动器

[下载 Windows 独立版](https://github.com/yushdh/VSL/releases/latest/download/VSL.exe)　·　[下载 VS Code 插件](https://github.com/yushdh/VSL/releases/latest/download/VSL.vsix)　·　[全部版本](https://github.com/yushdh/VSL/releases)

## v0.4.0

### 选择一个版本下载

- **VSL.exe**：Windows 10/11 x64 独立版。无需安装 VS Code，首次运行会自动解包。此版本没有发布者代码签名。
- **VSL.vsix**：VS Code 桌面版扩展。按 Ctrl+Shift+X → … → 从 VSIX 安装，选择下载的文件。按 F1 搜索 VSL。
- GitHub 自动生成的 Source code 压缩包仅含本仓库的说明文档，不是安装包。

### 好友联机

在 VSL 的「联机」页创建设备账号，首次通过 ID 互加好友。双方使用相同游戏版本并保持 VSL 在线。房主进入单人世界后点「邀请」，好友点「接受邀请」。原版 1.21.8、1.21.9、1.21.10、26.1.2 和 26.4.1 可尝试自动开放和标题页加入。其他版本可能需要手动开放局域网。

**注意**：邀请会通过游戏的局域网功能共享世界，同一网络中的其他玩家也可能加入。请只在可信网络使用，退出世界才会停止 LAN 共享。设备账号仅在本机保存，不提供云端找回，也不替代微软账号。好友消息通过公共 MQTT 服务加密传递，联机使用公共 PeerJS、STUN 和 WebRTC，对端及公共服务可能看到网络地址。受限网络可能需要另行配置 TURN。未完成真实异地双机游戏验证。

需要匹配版本的 Java 和合法的 Minecraft 游戏使用权。微软登录需要自行提供获准访问 Minecraft 服务的公用客户端 ID。仅使用可信的游戏与模组。非官方项目，与 Mojang 或 Microsoft 无隶属关系。

### SHA-256

- VSL.vsix：`49d82a906c6a04dcfc02d228c94e7b8df2601d79b24ca4511990a1fbf20b8f8e`
- VSL.exe：`4c3f6009b69e348f9fd9fabc5be5674318187faf49152cb449b9963b84fe6da5`
