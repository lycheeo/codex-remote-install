# 本机安装步骤

仅在用户明确要求安装或管理当前电脑上的 Codex Remote 时执行相应操作。安装选项、登录、配对和授权由用户本人确认。不要读取、转发或代填配对码、验证词或凭据。

## 安装

1. 核对系统、架构和 Codex 桌面端。已安装 Codex Remote 时先[查询状态](#管理已配对的连接)，按[菜单状态](#配对遇到问题)继续，避免重复安装。需要更新时优先用菜单里的「检查更新」。
2. 在当前用户的新临时目录下载本机对应的 **1.2.0** 发行包，按下方步骤校验。使用普通用户权限，保留文件安全属性。下载、版本、校验或系统安全检查失败时停止并说明原因，不运行远程脚本。
3. **打开安装窗口前**，把下面的操作留在当前对话里。只写本机适用的菜单位置。不要等到 Codex 重启后再说明。

   > 点「安装并连接」。如果提示等待 Codex 退出，请保存工作，完全退出 Codex，保留 Codex Remote。它会重开 Codex 并尝试打开配对网页。
   >
   > 在网页登录，点「确认是我的电脑」。核对本机弹窗里的账号和两边的验证词，一致才允许访问。网页没打开时，在连接器菜单查看状态。「等待配对」选「打开网页」，「未配对」选「连接这台电脑」，「连接失败」点这行看原因。
   >
   > 勾选「让本机 Codex 管理连接」后，回到这里说「查看连接状态」「暂停远程」或「恢复远程」即可。关掉对话不会断开连接。不再使用时，先在连接器菜单解除配对，再按网页「使用与卸载」的步骤移除。

4. 用下方对应方式传入 `--assistant` 打开安装窗口。不要强制退出 Codex 或修改桌面启动配置。等安装窗口关闭后再清理本次创建的临时目录。
5. 若对话仍在运行，查询连接状态并告诉用户下一步。只在查到 `online` 时报告「已连接」。仅启动安装程序时，应说明还需本人配对。

### macOS

[Remote-macOS.zip](https://github.com/lycheeo/codex-remote-install/releases/download/v1.2.0/Remote-macOS.zip) · 335679 字节

```text
a3890a2fc343145067b4ae8754d37de6d164931fb585ea3220bbdeff348cc40f
```

在 macOS 13 或更高版本使用系统工具 `shasum -a 256` 校验。通过后，用 `/usr/bin/ditto -x -k` 解压到新目录。用 `/usr/bin/codesign --verify --strict --deep` 检查 Codex Remote.app 的完整性。这是本地签名，尚无 Developer ID 公证。使用 `/usr/bin/open` 打开该应用，附加 `--args --assistant`。

### Windows

[Remote-Windows.exe](https://github.com/lycheeo/codex-remote-install/releases/download/v1.2.0/Remote-Windows.exe) · 35409408 字节

```text
317ad6683bd4a2feb53161798a5c907df071d0657565b5ee613a549f4ab2d4af
```

只适用于 Windows x64 和 .NET Framework 4.8。使用 PowerShell 的 `Get-FileHash -Algorithm SHA256` 校验。通过后使用 `Start-Process` 打开此文件，附加 `-ArgumentList '--assistant'`。试用版尚无 Authenticode 发行签名。

## 配对遇到问题

Mac 点顶部菜单栏的 **Codex Remote**。Windows 在右下角托盘右键点 **Codex Remote**，也可先点 ∧ 展开隐藏图标。找不到图标时，从 Mac 个人「应用程序」文件夹或 Windows 开始菜单打开已安装的 Codex Remote。

| 菜单状态和查询结果 | 下一步 |
| --- | --- |
| 连接器已退出 `stopped` | 从上面的位置重新打开 Codex Remote。 |
| 等待 Codex 退出 `waiting` | 保存工作，完全退出 Codex。不要退出连接器或手动重开 Codex。 |
| 未配对 `unpaired`、已解除配对 `revoked` | 点「连接这台电脑」。 |
| 等待配对 `pair` | 点「打开网页」。也可以登录[配对页](https://ai.macio.stream/?connect=1)，自行输入菜单里的 8 位配对码。5 分钟内有效，过期后重新点「连接这台电脑」。 |
| 连接失败 `error` | 点「连接失败」查看原因。先解决提示的问题，再选「连接这台电脑」。此时还没有可用的配对码。 |
| 已暂停 `paused` | 选「恢复远程访问」。如果变为「未配对」，再选「连接这台电脑」。 |
| 已连接 `online` | 保持电脑唤醒、联网，并让 Codex 和连接器运行。用浏览器登录同一账号即可。 |

提示「检测到其他桌面启动配置」时，只读核对 `CODEX_CLI_PATH` 和 `CODEX_APP_RUNTIME_CLI_PATH` 的来源、旧共享启动器和当前桌面版本。Windows 同时检查进程和用户环境。说明冲突来源即可，不自动清除配置、停用其他连接器或重启电脑。

## 管理已配对的连接

优先使用本机 `codex-remote-control` 技能。仅在明确授权的情况下执行状态变更，每次只做用户指定的动作。先查状态，变更后再查，没收到回执时不要重复执行。

macOS 查询命令

```sh
"$HOME/Applications/Codex Remote.app/Contents/MacOS/Codex Remote" --control status
```

Windows PowerShell 查询命令

```powershell
$app = Join-Path $env:LOCALAPPDATA 'Programs\Codex Remote\app'
& (Join-Path $app 'runtime\node.exe') (Join-Path $app 'manager.mjs') --control status
```

用户说「关闭远程」时只暂停，不解绑、不卸载。把最后一个参数换成 `pause` 或 `resume` 可以暂停或恢复。只有用户明确要求时才用 `login-on`、`login-off` 或 `update` 更改登录启动或检查更新。

技能未启用时，用户可以在菜单勾选「允许 Codex 管理连接」。菜单里的「允许访问 ChatGPT 对话」由用户本人决定，仅在已连接时可以更改。

## 停用与卸载

**暂时不用**，在连接器菜单选「暂停远程访问」。暂停会保留配对和正在运行的任务，重启后仍暂停。只想取消自启动，取消勾选「登录时启动」。

**不再使用**，在安装连接器的电脑上操作。

1. 已配对时，联网后选「解除配对」，等菜单显示「已解除配对」。如果电脑暂时离线，可先在网页「我的电脑」中对该电脑点「解绑」，恢复联网后再核对本机状态。未配对可跳过。
2. 取消勾选「登录时启动」和「允许 Codex 管理连接」。确认勾选已消失，选「退出连接器」。等任务结束，保存工作并正常退出 Codex。
3. 只移除 Codex Remote 程序和它的快捷方式。
   - **Mac** 在访达按 ⇧⌘G，输入 `~/Applications`，将 **Codex Remote.app** 移到废纸篓。在「系统设置 → 通用 → 登录项」核对它已停用。
   - **Windows** 按 Win + R 打开 `%LOCALAPPDATA%\Programs`，将 **Codex Remote** 文件夹移到回收站。再打开 `shell:programs` 和 `shell:startup`，只移除指向该程序的 Codex Remote 快捷方式。
4. 下次直接打开 Codex。无需删除对话、项目或登录信息。保留 `~/.codex` 和 `~/.macio-remote-pilot`，后者可能存有上传文件和项目。
