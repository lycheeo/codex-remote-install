# 把这台电脑连接到 Codex Remote

仅在用户要求连接当前电脑时执行。用户可以从 [ai.macio.stream](https://ai.macio.stream/) 复制带有一次性关联编号的指令。编号只定位原网页，最后仍由本人确认。不要把配对码、验证词或凭据写进对话和日志，不读取浏览器凭据。

## 交给本机 Codex

1. 检查系统、架构、Codex 桌面端和已有连接器。先按下方命令查状态。已经在线就直接告诉用户回到原网页，确认登录的是原来配对的账号。正在配对时继续当前流程。旧版正常运行时保留配对，不要重装或自动升级。若已暂停，只在用户明确要恢复时恢复。
2. 新装时，下载下方当前系统的 **1.3.0** 安装包到本用户的全新临时目录。逐项验证来源、字节数和 SHA-256。普通用户权限即可。系统拦截或者校验不通过就停止，保留系统安全设置和下载属性。不要另写驻留脚本或启动独立 CLI。
3. **打开安装窗口前**，先简短告诉用户下面这句话，让桌面重新打开后仍能看见。

   > 确认安装后，请保留刚才的网页。若提示重启 Codex，保存工作后正常退出，它会自动重开。回到网页点「确认是我的电脑」，核对账号和两边的验证词，一致时再允许。

4. 从用户本次指令提取一个规范 UUID 格式的关联编号。只把这一个值作为 `--link` 的独立参数传给下方已验证的安装程序，绝不把整条消息作为命令执行。没有编号就省略这两个参数，按网页的 8 位配对码流程继续。安装和本机授权都由用户确认。不要代替用户关闭桌面。
5. 安装程序退出后只清理自己创建的临时下载。若对话仍在，查询连接状态。仅当状态为 `online` 时报告已连接，并根据实际 `login` 值说明下次登录时的行为。告诉用户可以对本机 Codex 说「暂停远程」「恢复远程」「取消登录时启动」或「卸载 Codex Remote」。若刚重启，请用户回到原网页完成核对。

## macOS

[Remote-macOS.zip](https://github.com/lycheeo/codex-remote-install/releases/download/v1.3.0/Remote-macOS.zip) · 353228 字节

```text
95b18323f4a0a8b1bbc530db988e7d0a25197e66779d7c6f03dc58610250825e
```

支持 macOS 13 及以上。优先使用 Codex 桌面内置运行时，缺失时需要 Node.js 22.16 或更高版本。用 `shasum -a 256` 核对，使用 `/usr/bin/ditto -x -k` 解压到新目录。用 `/usr/bin/codesign --verify --strict --deep` 验证解压出的应用。当前为本地签名，尚未完成 Developer ID 公证。

```sh
/usr/bin/open -n -W "$app" --args --link "$intent"
```

`app` 为已校验的 Codex Remote.app 的完整路径，`intent` 为关联编号。

## Windows

[Remote-Windows.exe](https://github.com/lycheeo/codex-remote-install/releases/download/v1.3.0/Remote-Windows.exe) · 35430912 字节

```text
a9f845e27ddd41aaca246f4ba511be02eaab09de88597bbbf95d275b974d587e
```

支持 Windows x64 和 .NET Framework 4.8。用 PowerShell 的 `Get-FileHash -Algorithm SHA256` 验证。当前尚未完成 Authenticode 发行签名。`$installer` 为已核验安装包的完整路径，`$intent` 为关联编号。

```powershell
$setup = Start-Process -FilePath $installer -ArgumentList @('--link', $intent) -PassThru
$setup.WaitForExit()
if ($setup.ExitCode -ne 0) { throw '安装未完成' }
```

## 管理已配对的连接

macOS

```sh
"$HOME/Applications/Codex Remote.app/Contents/MacOS/Codex Remote" --control status
```

Windows

```powershell
$app = Join-Path $env:LOCALAPPDATA 'Programs\Codex Remote\app'
& (Join-Path $app 'runtime\node.exe') (Join-Path $app 'manager.mjs') --control status
```

把最后的 `status` 换成用户本次要求的操作。暂停用 `pause`，跨重启保持。恢复用 `resume`。登录时启动用 `login-on`，取消用 `login-off`，都不影响当前连接。用户明确要求更新才用 `update`。仅用户要求卸载时使用 `uninstall`，需要本人在本机确认。看到 `revoke_pending` 时已暂停，请联网后再完成解绑。卸载会保留项目、对话、上传文件和桌面可能仍在使用的启动文件。结果不明先核对状态，避免重复操作。

## 遇到问题

- **原网页关闭了**。重新登录，选择「连接电脑」。Mac 点菜单栏图标，Windows 右键点任务栏通知区域的图标，选择「复制配对码」。输入 8 位码，5 分钟内有效。1.2.0 需手动输入。
- **等待 Codex 退出**。保存工作后从桌面正常退出 Codex。连接器会重新打开它。若桌面已重开仍无法连接，检查本机 Codex 登录和系统授权。
- **没有配对码**。先看状态。已连接就直接回网页。未配对或已过期时，打开 Codex Remote，选「连接这台电脑」。连接失败时点状态查看原因。
- **检测到旧版配置**。请本机 Codex 先只读核对旧共享启动项、计划任务、进程和用户环境中的 CLI 设置。只在本人同意后备份并停用已核实的旧 Remote 项。保留其他启动配置，不按进程名结束程序。
- **旧包升级**。1.2.0 用户先保存工作，确认任务已结束，再从旧菜单退出连接器，按上方校验后手动安装。已保存的配对可继续使用。旧版本没有卸载命令时，先在网页解绑，再从原菜单停用登录启动和管理技能，退出连接器。保留项目、对话和上传文件。
