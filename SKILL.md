---
name: devctl
version: 1.0.0
description: >
  局域网设备控制（root 设备远程操作）。当用户要求操作手机/远程设备时触发：
  执行命令、内存读写搜索、UI 文本修改、文件传输、日志拉取、进程/应用管理、
  前台应用定位、热更新接收端。控制端 CLI 跑在 iSH，接收端 agent 以 root 常驻。
  本 skill 的核心价值是安全红线——防止 LLM 在设备上"干坏事"（写坏系统、
  误改配置、破坏目标应用）。触发词：devctl、改内存、改文本、搜内存、远程操作手机、
  息屏/亮屏、重启应用、前台应用。
user-invocable: true
---

# devctl — 远程设备操作与安全准则

## 架构

```
控制端 (iSH, LLM 调用) → devctl CLI → TCP:5556 → agent (root 常驻, 被控端)
```

- 仓库: https://github.com/menghuanshiguang/devctl (CLI + agent + Magisk 模块)
- 设备: `devctl devices` / `devctl add <name> --type android --host <IP> --token devctl` / `devctl ping <name>`

## 🚨 铁律（硬性安全红线，违反 = 设备软重启/系统损坏/用户信任崩塌）

1. **绝不写系统进程内存**：system_server、zygote、surfaceflinger、systemui 等系统进程
   只允许只读。**实测教训**：写 system_server 0x02000000 内存导致 Android 软重启。
2. **绝不改系统级配置**：Magisk 设置、DenyList、系统属性 (setprop)、SELinux、
   LSPosed 等——用户明确禁止"自己想着改系统"，任何系统级改动必须先征求用户同意。
3. **内存写前必须先读原值并记录**：mem_write 前先 mem_read 看内容，写后验证，
   保留原值随时可回滚。绝不盲写。
4. **只做等长替换**：字符串/数值替换必须字节数一致（如 qq.com→163.com 都是 6 字节）。
   不等长替换会破坏对象结构导致崩溃。
5. **目标进程限定**：只操作用户指定的 app 进程；不确定目标时先 `devctl cur` 确认前台应用。
6. **危险操作先说明风险**：hook、代码 patch、批量写、杀进程——执行前一句话告知风险，
   用户确认后再做；用户说"不要乱来/危险"时必须立即停止并退回安全操作。
7. **hook/patch 必须自动到期脱离**：ptrace 类操作设时限（如 30 秒），结束后 detach，
   不留驻留痕迹。

## 纪律（每天踩过的坑）

1. **每次操作前实时获取前台应用**：`devctl cur phone`（dumpsys），**禁止凭记忆使用
   之前会话的 pid/包名**——用户明确要求每次实时获取。
2. 命令失败先查日志：`devctl ops phone --tail 20`（agent 操作审计）、
   `cat /data/local/devctl/agent.log`（agent 运行日志），再重试。
3. 批量写前先用 `devctl find` 保存结果并检查 count 是否合理（异常大 = 搜错模式）。
4. 游戏/应用重启后内存地址全部失效（堆地址动态），必须重新定位，不沿用旧地址。
5. iSH 环境限制：frida Python 客户端不可用（musl 缺 glibc 符号 `__res_nclose`）；
   Go 编译必须 `-p 1`（模拟环境并发崩溃）。

## 标准操作流程

### 定位前台应用
```bash
devctl cur phone   # → 保存当前前台包名+pid 到 ~/.devctl/cur.json
```

### UI 文本修改（等长替换，已验证成功案例：MT 管理器 qq.com→163.com）
```bash
# 1. 搜目标字符串 hex（如 qq.com = 71712e636f6d）
devctl run phone mem_search <pid> hex <hex> 50
# 2. 检查命中地址上下文（确认是真字符串而非巧合）
devctl run phone mem_read <pid> <addr> 48
# 3. find 保存 + writeall 批量等长替换（163.com = 3136332e636f6d）
devctl find phone <pid> --type hex --value <旧hex>
devctl writeall --type hex --value <新hex>
# 4. 验证：重搜新值 + 页面重绘（切页/滚动）后生效，无需重启
```

### 数值搜索/修改（fov 案例方法论）
```bash
# 搜索：用"非特殊值"避开常量干扰（90°=π/2 有 139 个常量，91° 干净）
devctl find phone <pid> --type f32 --value 91
# 用户操作使值变化 → 过滤
devctl find phone <pid> --filter changed
# 收敛后先读原值再写
devctl run phone mem_read <pid> <addr> 4
devctl run phone mem_write <pid> <addr> f32 120
```

### 文件/日志/应用
```bash
devctl run phone shell "cmd"          # 任意命令（root）
devctl run phone pull/push <路径>      # 文件传输 (≤50MB base64)
devctl logcat phone --filter TAG      # 实时日志
devctl run phone install <apk路径>     # 安装应用
devctl run phone extract <pkg> <目录>  # 提取 apk
devctl ops phone --tail 20            # 操作审计
devctl update phone <新二进制>         # 热更新 agent（无需重启设备）
```

### 前台应用操作
```bash
devctl run phone shell "am force-stop <pkg> && monkey -p <pkg> -c android.intent.category.LAUNCHER 1"
devctl run phone shell "input keyevent 26"   # 息屏/亮屏
```

## 已验证边界（诚实记录，避免重复踩坑）

- **MCBE fov**：设置值 = 度数 f32（非弧度），"搜当前度数→调+1→changed→定位"有效；
  代码固化（AOB patch）不可行——so 代码段嵌大量字面量池（对齐命中是数据，
  UDF patch 不崩游戏 = 死代码），真指令用寄存器偏移无法模式搜索。
- **MT 管理器文本修改**：13 处 qq.com 等长替换成功，UI 重绘即生效。
- **iSH 限制**：frida 客户端不可用（musl）；Go 编译 -p 1；process_vm_readv 在 iSH
  模拟环境不可用（function not implemented），内存功能必须实机验证。
- **agent 能力清单**：shell / apps / install / extract / push / pull / logcat /
  sysinfo / mem_read / mem_write / mem_search(含??通配+all/code区域) / mem_refs /
  mem_patch(库) / hook(ptrace 文件检测过滤) / mem_pid / ops。
