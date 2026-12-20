# Codex Remote 1.4.0

适用于已登录 Codex 的 macOS 13+ 和 Windows 10/11 x64。连接原电脑后，登录 Remote 的用户可在该电脑的 Codex 权限范围内操作项目、文件和任务。请只配对自己的账号。

## 交给本机 Codex

用户从网页发来本版指令后，在当前普通用户下完成以下流程。指令已明确要求安装后台和插件、登录时启动时，直接执行授权内的步骤，无需再逐项询问。遵守系统、沙箱和组织审批。遇到阻止、校验不符、权限不足时停下，说明原因和下一步。不要关闭安全保护、代替用户确认配对或强制退出 Codex。

1. 只处理本机。检查平台和桌面是否已安装。先看下方「管理」的路径，已有 App 版或已配对的旧版时保留原状，不自动升级。不要安装第二套服务。若本机仅缺插件且已有本版后台，使用下方修复方式。
2. 从本页的固定版本下载适合当前平台的 ZIP 到新的临时目录。按字节数和 SHA-256 核对，再解压到空目录，保留系统防护。一次下载已包含本机插件和运行脚本。不要另查插件市场、另写常驻脚本或读取浏览器凭据。
3. 在解压目录执行下方对应命令。本次关联编号取自用户刚发的指令，仅允许一个标准 UUID。将编号作为独立参数传入，禁止拼接命令。用户手动安装时省去 `--link` 和编号。只补装插件时改为 `--plugin-only`，不改变配对、登录项和连接状态。
4. 读取一行 JSON 结果。安装进程返回后即可清除本次临时下载。超时或状态不明时，先按「管理」查一次状态，不要重复执行。不要输出关联编号、配对码、验证词、密钥、路径或用户资料。成功时只报结果和下一步，不重复说明安装细节。无需等待用户完成配对。

### macOS

[Remote-macOS.zip](https://github.com/lycheeo/codex-remote-install/releases/download/v1.4.0/Remote-macOS.zip)　367925 字节

```text
0ac312ae25c413e56385e4a16ed64fd8b1aaa28e53b841a66c204061ed6feade
```

用 `shasum -a 256`、`stat -f %z` 核对，用 `ditto -x -k` 解压。优先使用桌面自带的 Node.js，找不到时使用本机受信任的 Node.js 22.16 或更高版本。下面的 `intent` 为本次关联编号。

```sh
(
  set -eu
  for node in "/Applications/ChatGPT.app/Contents/Resources/cua_node/bin/node" "/Applications/Codex.app/Contents/Resources/cua_node/bin/node" "$HOME/Applications/ChatGPT.app/Contents/Resources/cua_node/bin/node" "$HOME/Applications/Codex.app/Contents/Resources/cua_node/bin/node" /opt/homebrew/bin/node /usr/local/bin/node; do
    if [ -x "$node" ]; then
      exec "$node" ./install.mjs --link "$intent"
    fi
  done
  echo '需要 Node.js 22.16 或更新版本。' >&2
  exit 1
)
```

### Windows x64

[Remote-Windows.zip](https://github.com/lycheeo/codex-remote-install/releases/download/v1.4.0/Remote-Windows.zip)　35574815 字节

```text
4bc6c0748313c9b8c0e51f8c9fcaf04739411869707ffb6fddb618ef5fe95da6
```

用 PowerShell 的 `Get-FileHash -Algorithm SHA256`、`(Get-Item -LiteralPath $zip).Length` 核对，用 `Expand-Archive` 解压。使用系统自带的 .NET Framework 4.8 和包内 Node.js。两个本机辅助程序尚未完成 Authenticode 发行签名。下面的 `$intent` 为本次关联编号。

```powershell
& '.\runtime\node.exe' '.\install.mjs' --link $intent
```

### 按实际结果回复

- 仅 `installed:true` 且 `plugin:ready` 时回复「Codex Remote 已安装。你可以在『插件 → Codex Remote』查看。」成功补装只说明插件状态。
- `waiting` 时补充「请保存工作并正常退出 Codex。它会自动重开，随后回到原网页完成配对。」无需重启电脑。
- `pair` 时补充「请返回网页，点『确认是我的电脑』，核对账号和验证词后在这台电脑上允许连接。」网页会自动进入工作区。
- `starting` 或 `reconnecting` 只查一次状态，再按实际情况给出下一步。只有 `online` 才能说已连接。`paused` 保留原选择。
- 仅 `login:true` 可说「登录系统后自动启动」。若系统未批准，提示在系统中检查登录启动权限。仅在 `plugin:ready` 时介绍详情页的「允许远程连接」开关。插件未就绪说明「后台已安装，可以先完成配对。插件暂未就绪。」保留已有插件和配置。
- 如果安装失败，只说明在哪一步和一个具体解决办法。`legacy_installed` 表示保留了旧版。不要手删目录。如用户明确要从旧版重新体验，先在本机完成旧连接器及插件的卸载和解绑，确认正常后再装本版。不要删除 Codex 或用户项目。

## 管理

Mac 在 `~/Library/Application Support/Codex Remote/app` 执行 `./runtime/node ./manager.mjs --control status`。Windows 在 `%LOCALAPPDATA%\Programs\Codex Remote\app` 执行 `& '.\runtime\node.exe' '.\manager.mjs' --control status`。仅根据本人要求把最后一个参数改为 `pause`、`resume`、`login-off`、`login-on` 或 `uninstall`。暂停保留配对，退出登录只结束浏览器会话。卸载需本人确认，若离线先恢复网络并核实解绑。

原网页关闭且连接仍在等待确认时，用相同的运行时执行 `manager.mjs --background-open` 在本机浏览器重新打开确认页。配对过期时回到网页重新复制指令。仅核对本人发起的请求，两边账号和验证词要一致。
