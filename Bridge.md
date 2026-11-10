# 聊天桥接与白名单

聊天桥接默认关闭。准备支持 RabbitCore Bridge v1 的 WebSocket 服务后，在世界目录的 `serverconfig/rabbitcore-bridge-server.toml` 中设置连接地址、令牌和服务器 ID，再执行 `/rabbitcore bridge reload`。

| 指令 | 用途 |
| --- | --- |
| `/rabbitcore bridge status` | 查看连接状态，需要权限等级 2 |
| `/rabbitcore bridge reload` | 重新读取配置，需要权限等级 2 |
| `/rabbitcore bridge reconnect` | 手动重连，需要权限等级 2 |
| `/rabbitcore bridge sound on`、`off`、`test` | 设置或测试个人提及音效 |
| `/rabbitcore bridge receive on`、`off` | 设置是否接收外部群聊消息 |

已安装 RabbitAuth 时，可另外开启群聊白名单管理。管理员需在服务端配置中明确指定群 ID、操作者 ID 和允许操作。

- [桥接配置、消息模板和协议](https://github.com/RabbitWorldTeam/RabbitCore/blob/master/docs/bridge.md)
- [群聊白名单权限与接口](https://github.com/RabbitWorldTeam/RabbitCore/blob/master/docs/whitelist-admin.md)
