# 虚拟机取钥接力（仅在已有密钥缺失或失效时）

本流程只用于导出**本人账号**的微信聊天记录。目标是从隔离的 macOS 虚拟机中取得当前账号的数据库主密钥，再回到宿主机用 `wechat-mac-export` 离线解密快照。宿主机的 SIP、正在使用的官方微信和原有数据都不改。

## 先判断是否真的需要取钥

按顺序检查，能复用就不要重取：

1. 读取 `~/.config/wechat-mac-export/profile.json` 的 `key_file`。
2. 对本次新快照运行 `wechat-mac-export verify --snapshot <快照> --key-file <key_file> --handoff-dir <工作目录>`。
3. 退出码为 0 且所有数据库首页 HMAC 通过，直接继续例行导出，不启动虚拟机。
4. 只有密钥缺失、文件损坏、账号/数据代际变化或 HMAC 明确不匹配时，才进入本流程。

不要用“启动过虚拟机”当作取钥成功；唯一验收标准是候选密钥对当前快照中的消息库和联系人库通过 HMAC，随后完整导出通过逐页认证和 SQLite 检查。

## 安全边界

- 只处理自己的账号、自己的机器和自己的加密快照；不读取或导出他人数据，并遵守微信服务条款及当地法律。
- 宿主机保持 SIP 开启，不修改、不重签宿主 `/Applications/WeChat.app`。
- 只在虚拟机内关闭 SIP；虚拟机是隔离环境，不挂载宿主目录、不共享剪贴板、不共享音频输入。
- 密钥只保存为本地文件（推荐 32 字节二进制、`600`，目录 `700`），不打印、不写聊天、不提交 Git、不传给外部服务。
- 二维码只由本人在虚拟机窗口内扫描；不把二维码、聊天正文或密钥发给 Agent。
- 虚拟机里可以装官方同版本微信；旧版本可能在启动时写库，因此不要拿旧版在宿主机日常数据上试验。

## 已有虚拟机时先复用

本机 profile 的 `vm_path` / `vm_uuid` 指向已有的 UTM 虚拟机：

```text
vm_path: <profile.vm_path>          # 例如 WeChat-Round6.utm
vm_uuid: <profile.vm_uuid>
```

1. 确认 `vm_path` 存在，先用 `utmctl list`、`utmctl status <vm_uuid>` 或 UTM 界面查看状态；预期为 stopped/关机。
2. 若 UTM 库中没有该虚拟机，用 UTM 的“文件 → 打开”或双击 `.utm` 包导入，不要复制成另一个同名 VM。
3. 核对 `config.plist` 的 `Backend=Apple`、CPU/内存、磁盘和 UUID 与 profile 一致。
4. 通过 SSH 检查来宾 `csrutil status` 应为 `disabled`；宿主机另跑 `csrutil status`，必须仍为 `enabled`。
5. 已有密钥有效时到此为止，不登录、不扫码、不启动微信。

如果虚拟机损坏或不存在，才按下一节重建。

## 从零重建 macOS 虚拟机

1. 安装 UTM（`brew install --cask utm` 或官方安装包）。
2. 下载 Apple 官方 macOS IPSW；记录来源并校验下载完整性。
3. 在 UTM 用 Apple 后端新建 macOS VM：建议 4 核、8 GiB 内存、64 GiB 磁盘；关闭宿主目录共享、剪贴板共享和音频输入。
4. 首次从恢复模式启动，在虚拟机内的“实用工具 → 终端”执行：

   ```sh
   csrutil disable
   reboot
   ```

   只在虚拟机里执行。宿主机不动 SIP。重启后用 `csrutil status` 复核来宾为 `disabled`。
5. 在虚拟机中创建专用账号，启用“远程登录”（SSH），密码只保存在本机私有文件，不能使用宿主机密码。
6. 安装腾讯官方微信 4.2.0 安装包；先校验 `codesign --verify --deep --strict`、TeamIdentifier 和版本号，再复制到 `/Applications/WeChat.app`。不要修改或重签微信本体。
7. 启动前确认虚拟机为关机状态，避免改到半初始化磁盘。

## 准备本次加密快照并复制进来宾

宿主侧先按现有 `snapshot` 流程复制一份稳定快照，至少包含：

- 本人账号的 `db_storage/message/*.db` 及配对的 `-wal` / `-shm`
- `db_storage/contact/*.db`
- 账号目录结构和识别本人账号所需的元数据

然后：

1. 用 `tar`/`ditto` 把完整微信容器复制到虚拟机对应的 `~/Library/Containers/com.tencent.xinWeChat/...` 路径；保持目录结构，不用 Finder 拖拽改写文件。
2. 对复制前后的消息、联系人、会话数据库及 WAL/SHM 逐个比较 SHA-256。数量和哈希全部一致才算复制成功。
3. 记录本次快照的参考数据库路径；后面的候选密钥必须只对这份副本验证。
4. 启动虚拟机里的官方微信。若出现登录/扫码界面，写本机 `需要扫码.txt`，由本人在 UTM 窗口内完成；扫码可能把宿主机微信挤下线，完成后提醒本人重新登录。

## 取钥主路径：远程 LLDB 观察 PBKDF2

这是本机真实成功过的路径：虚拟机内起 `debugserver`，宿主机 LLDB 通过 SSH 端口转发连接，在 `CCKeyDerivationPBKDF` 设断点，读取候选密钥并用数据库首页 HMAC 验证。

### 1. 建立 SSH 端口转发

使用只允许密码认证的独立 SSH 配置，密码从本机私有文件读取，不写入命令行参数、脚本或日志。例如把来宾 `50379` 转发到宿主机 `127.0.0.1:50379`。

### 2. 在来宾启动 debugserver

```sh
sudo /path/to/debugserver 127.0.0.1:50379 --waitfor=WeChat
```

`debugserver` 应来自本机 Xcode Command Line Tools；来宾 SIP 已关闭时才能用它附加官方微信。不要把宿主机官方微信改成调试签名。

### 3. 宿主机 LLDB 连接

在私有工作目录准备 `capture_lldb.py`（本机已有经过审阅的版本，可复用并替换其中的路径）。LLDB 命令顺序：

```text
target create "/Applications/WeChat.app/Contents/MacOS/WeChat"
command script import "/private/work/capture_lldb.py"
gdb-remote 127.0.0.1:50379
breakpoint set -n CCKeyDerivationPBKDF
breakpoint command add -F capture_lldb.on_pbkdf 1
continue
```

然后通过 SSH 在虚拟机启动微信：

```sh
open -a /Applications/WeChat.app
```

### 4. 回调如何判定成功

`capture_lldb.py` 只接受远程调试会话（`process.GetPluginName() == "gdb-remote"`），在断点处读取 arm64 参数寄存器：

- `x0`：PBKDF 算法，目标为 `2`（PBKDF2）
- `x1`：password/candidate 缓冲区地址
- `x2`：password 长度
- `x3`/`x4`：salt 地址/长度
- `x5`：PRF 算法
- `x6`：迭代次数

本机成功命中时的参数形状为：

```text
algorithm=2, password_len=32, salt_len=16, prf=5, rounds=256000
```

但**不要把参数形状当作成功标准**。读取到 32 字节候选（或 64 个十六进制字符）后，立即用与导出器一致的 SQLCipher KDF/HMAC 逻辑验证：

1. 取快照中至少一个 message 库和一个 contact 库的前 4096 字节；
2. 用候选密钥派生页面密钥并校验首页 HMAC；
3. 两个参考库都匹配，才把 32 字节二进制写入 `master.key`（新文件、`0600`、不覆盖）；
4. 成功后禁用断点，执行 `process detach`，关闭 LLDB。

候选值、聊天正文和联系人名都不写日志。失败时只记录 `callback_calls`、`candidates`、`matched_references` 这类计数。

### 5. 已踩过的坑

- 曾因对 KDF 参数过滤过窄，命中 242 次仍得到 0 个候选；最终成功的一次是 `2,32,16,5,256000`。以 HMAC 校验结果为准，不要只认某一个 PRF 值。
- 调试器卡住微信时，先 `process detach`，再结束 debugserver；不要直接反复重启微信。
- 合盖休眠会中断等待和调试；运行前用 `caffeinate -dims` 并保持开盖。
- 扫码登录可能挤掉宿主机微信；这是预期副作用，收尾时提醒本人重新登录。
- 从恢复模式启动时不要选 Macintosh HD 的普通继续按钮，否则会跳过恢复终端。

## 备用路径：来宾被动内存扫描

本机也尝试过在来宾内用扫描器枚举微信进程中的 32 字节候选，再在宿主侧做 HMAC 校验；该版本扫描结果为 0 个候选，因此不是当前首选。只有在 LLDB 路径不可用且已确认虚拟机和版本匹配时才尝试：

1. 在来宾内以只读方式扫描 `WeChat` 进程的内存；
2. 只输出候选的哈希或计数，不输出候选原文；
3. 把所有候选交给宿主私有脚本逐个做消息库+联系人库 HMAC；
4. 只有全部匹配才写出密钥。

不要为了让扫描“有结果”而放宽到打印大段进程内存，也不要把扫描器或结果上传。

## 密钥验收与交给导出器

```sh
test "$(wc -c < "$KEY_FILE")" -eq 32
test "$(stat -f '%Lp' "$KEY_FILE")" = "600"

"$CLI" verify --snapshot "$SNAPSHOT" --key-file "$KEY_FILE" --handoff-dir "$WORK"
```

要求：

- `verify` 退出码为 0；
- 所有库首页 HMAC 通过；
- 随后 `export` 逐页认证、WAL 恢复和 SQLite `quick_check` 全部通过；
- 导出完成后检查工作目录没有残留本次明文 SQLite 临时目录；
- 更新 `profile.json` 的 `key_file` 仅指向路径，不写密钥值。

失败时停在验证前，不覆盖任何旧知识库，不猜密钥，不把单库偶然通过当成成功。

## 收尾

1. LLDB `process detach` 并退出；结束 guest `debugserver`，确认虚拟机内无残留调试进程。
2. 关闭虚拟机，记录它原本的运行/关机状态并恢复；不要删除虚拟机，后续可能还要复用。
3. 检查宿主机 `csrutil status` 仍为 `enabled`，宿主官方微信哈希和签名未变。
4. 若扫码挤掉宿主微信，请本人重新登录。
5. 只汇报结果和统计，不汇报密钥值、候选、聊天正文或联系人名。

## 本机已验证实例

已验证实例：在 UTM 的 macOS 虚拟机中，远程 LLDB 命中 1 次、得到 1 个候选，候选同时对 message 和 contact 两个参考库通过 HMAC；随后由 `wechat-mac-export` 离线导出。复用已有脚本前应替换其中写死的路径、用户名、IP 和密码，并保持密钥与密码只在本机私有文件。
