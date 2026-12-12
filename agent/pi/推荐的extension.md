# 按任务选择 Pi 扩展

先选一次对话中最常遇到的问题。每行是一种选择，执行对应命令会安装第三方代码。扩展拥有与你相同的系统权限，安装前请检查来源和[可访问的数据](./Extension使用指南.md)。

| 想解决的问题 | 安装命令 | 如何确认生效 |
|---|---|---|
| 有多个可选方案，希望先向我提问 | `pi install npm:@juicesharp/rpiv-ask-user-question` | 请模型调用 `ask_user_question` 提供选项 |
| 长任务中看不出还剩哪些步骤 | `pi install npm:@juicesharp/rpiv-todo` | 让模型创建待办项，再用 `/todos` 查看 |
| 临时查一个问题，不打断主对话 | `pi install npm:@luxass/pi-btw` | 输入 `/btw 这个项目的入口文件在哪里？` |

安装后在可信项目里重新启动 `pi`。入门练习中的 `--no-extensions` 会关闭扩展自动发现，测试时请去掉它。若只想检查代码是否过度设计，可以先试[一次定向评审](../tool/ponytail.md)。

## 管理已装的扩展

在终端中按需选择一条命令。`pi config` 可以调整配置，`pi remove` 会移除指定包。

```bash
pi list
pi config
pi remove npm:@luxass/pi-btw
```

排查问题时，用 `pi -ne` 临时关闭扩展发现，再重复刚才的任务。问卷和待办面板需要交互界面。
