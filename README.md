# devctl-skill

LLM 使用 [devctl](https://github.com/menghuanshiguang/devctl) 远程控制 root 设备的技能规范。

核心内容：**安全红线**——防止 LLM 在设备上执行危险操作（写系统进程内存、改系统配置、破坏目标应用）。

- `SKILL.md`：技能定义（触发词、铁律、纪律、标准操作流程、已验证边界）
- 配套 CLI/agent：https://github.com/menghuanshiguang/devctl

## 铁律摘要

1. 绝不写系统进程内存（实测教训：写 system_server 导致软重启）
2. 绝不擅自改系统级配置（Magisk/DenyList/系统属性）
3. 内存写前必须先读原值，写后验证可回滚
4. 只做等长替换，不等长会破坏对象结构
5. 目标进程限定用户指定的 app
6. 危险操作先告知风险，用户确认后执行
7. hook/patch 自动到期脱离，不留驻留痕迹
