# Codex Remote 1.4.1

适用于已登录 Codex 的 macOS 13+ 和 Windows 10/11 x64。连接原电脑后，登录 Remote 的用户可在该电脑的 Codex 权限范围内操作项目、文件和任务。请只配对自己的账号。

## 连接电脑

首次安装请从[网页连接页](https://ai.macio.stream/?connect=1)下载压缩包，按[四步说明](./README.md)完成安装和配对。

## 保留配对升级

Windows 1.4.0 后台版升级到 1.4.1，请使用原系统用户，等当前任务结束，按[已配对的电脑手动升级](./README.md#已配对的电脑手动升级)操作。安装包沿用本机已有配对。完成后在网页打开原设备。已配对的设备若出现新的配对请求，先停止，核对原设备和本机状态。

## 发行包校验与维护

下方是原始发行包的校验资料。网页下载的压缩包另含双击安装入口，文件大小和摘要与原始发行包不同。

1. 检查当前电脑的系统和 Codex 桌面端。已有连接器时先按「管理」核实状态，保留原有配对、暂停选择和登录设置。
2. 按字节数和 SHA-256 校验原始发行包，解压到新的空目录。使用当前普通用户，遵守系统和组织的审批要求。
3. 仅在本人要求安装时，在解压目录使用对应平台的命令。只修复插件时，在 `install.mjs` 后加 `--plugin-only`，不改变配对、登录项和连接状态。
4. 读取一行 JSON 结果。超时或状态不明时先核对状态，避免重复操作。配对由本人在网页和原电脑上确认，保留配对码、验证词和私密信息在本机。

### macOS

[Remote-macOS.zip](https://github.com/lycheeo/codex-remote-install/releases/download/v1.4.1/Remote-macOS.zip)　372774 字节

```text
b921e06d909bf9ba53775fa9bab3b29dba3ef4a768c0dfc5839e9eef1c6c9449
```

用 `shasum -a 256`、`stat -f %z` 核对，用 `ditto -x -k` 解压。优先使用桌面自带的 Node.js，找不到时使用本机受信任的 Node.js 22.16 或更高版本。

```sh
(
  set -eu
  for node in "/Applications/ChatGPT.app/Contents/Resources/cua_node/bin/node" "/Applications/Codex.app/Contents/Resources/cua_node/bin/node" "$HOME/Applications/ChatGPT.app/Contents/Resources/cua_node/bin/node" "$HOME/Applications/Codex.app/Contents/Resources/cua_node/bin/node" /opt/homebrew/bin/node /usr/local/bin/node; do
    if [ -x "$node" ]; then
      exec "$node" ./install.mjs
    fi
  done
  echo '需要 Node.js 22.16 或更新版本。' >&2
  exit 1
)
```

### Windows x64

[Remote-Windows.zip](https://github.com/lycheeo/codex-remote-install/releases/download/v1.4.1/Remote-Windows.zip)　35580685 字节

```text
8182957c249a270f32e34bc3afbf568373c9a4c41cb3b0e89cc24114200b13a0
```

用 PowerShell 的 `Get-FileHash -Algorithm SHA256`、`(Get-Item -LiteralPath $zip).Length` 核对，用 `Expand-Archive` 解压。使用系统自带的 .NET Framework 4.8 和包内 Node.js。两个本机辅助程序尚未完成 Authenticode 发行签名。

```powershell
& '.\runtime\node.exe' '.\install.mjs'
```

### 按实际结果回复

- 仅 `installed:true` 且 `plugin:ready` 时回复「Codex Remote 已安装。你可以在『插件 → Codex Remote』查看。」成功补装只说明插件状态。
- `waiting` 时补充「请保存工作并正常退出 Codex，等待它自动重开。」首次安装随后在网页配对；保留配对升级后，在网页打开原设备。
- `pair` 时补充「请返回网页，点『确认是我的电脑』，核对账号和验证词后在这台电脑上允许连接。」网页会自动进入工作区。
- `starting` 或 `reconnecting` 只查一次状态，再按实际情况给出下一步。若回执含 `upgraded:true`，提示稍后在原账号打开原设备。只有 `online` 才能说已连接。`paused` 保留原选择。
- 仅 `login:true` 可说「登录系统后自动启动」。若系统未批准，提示在系统中检查登录启动权限。仅在 `plugin:ready` 时介绍详情页的「允许远程连接」开关。插件未就绪说明「后台已安装，可以先完成配对。插件暂未就绪。」保留已有插件和配置。
- 如果安装失败，只说明在哪一步和一个具体解决办法。`legacy_installed` 表示保留了旧版。不要手删目录。如用户明确要从旧版重新体验，先在本机完成旧连接器及插件的卸载和解绑，确认正常后再装本版。不要删除 Codex 或用户项目。

## 管理

Mac 在 `~/Library/Application Support/Codex Remote/app` 执行 `./runtime/node ./manager.mjs --control status`。Windows 在 `%LOCALAPPDATA%\Programs\Codex Remote\app` 执行 `& '.\runtime\node.exe' '.\manager.mjs' --control status`。仅根据本人要求把最后一个参数改为 `pause`、`resume`、`login-off`、`login-on` 或 `uninstall`。暂停保留配对，退出登录只结束浏览器会话。卸载需本人确认，若离线先恢复网络并核实解绑。

原网页关闭且连接仍在等待确认时，用相同的运行时执行 `manager.mjs --background-open` 在本机浏览器重新打开确认页。如果已确认配对过期且本人明确要求重新配对，请使用同一运行时执行 `manager.mjs --background-pair`，再检查状态。不要在暂停或已配对时重新发起。仅核对本人发起的请求，两边账号和验证词要一致。
