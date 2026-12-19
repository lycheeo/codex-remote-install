# 本机安装步骤

适用于用户明确要求在当前电脑安装或管理 Codex Remote 的场景。用户本人决定安装选项、登录、配对和授权。

## 安装

1. 判断本机系统、架构和 Codex 桌面端安装情况。已有连接器时先查状态，处于正常连接时无需重复安装。需要更新时优先使用连接器自带的「检查更新」。
2. 只下载本机对应的 **1.2.0** 发行包到当前用户新建的临时目录，按下面的 SHA-256 校验。不要执行远程脚本。下载失败、版本不符、校验失败或系统拦截时停止，告诉用户实际原因。仅在本机以普通用户权限操作，不关闭系统安全设置。
3. **先把下方的日常用法发到当前对话。** 如果安装器要求退出 Codex，让用户保存工作后自行退出。不要结束进程或修改桌面启动配置。安装器会独立等待。
4. 从本机打开安装窗口，传入 `--assistant`，让用户能选择登录时启动与安装本机技能。保留文件及其安全属性，等安装窗口关闭后再清理本次创建的临时目录。
5. 登录网页、核对验证词和允许访问都留给用户。不要读取、传输或代填配对码、浏览器凭据或系统凭据。打开安装窗口只代表安装开始。仅在本机查询得到 `online` 时报告已连接。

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

## 留在对话里的用法

告诉用户当前实际进度，然后用几句话说明以下操作。

> 以后在这个对话里说「查看连接状态」「暂停远程」或「恢复远程」就行。暂停会断开网页访问，保留配对和桌面任务。关掉这个对话不会断开连接。也可以在 Mac 菜单栏或 Windows 托盘点 Codex Remote 操作。

用户想继续 ChatGPT 对话时，说明如何在网页左上角切换。旧版升级后需要本人在 Mac 菜单栏或 Windows 托盘的 Codex Remote 中勾选「允许访问 ChatGPT 对话」。不要代为授权。

如果选择了本机技能，新对话也可以识别这些操作。用户未启用技能时，请告诉用户如何在菜单里勾选「允许 Codex 管理连接」。如果技能暂时未被发现，可重新打开 Codex。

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

把最后一个参数换成 `pause` 或 `resume` 可以暂停或恢复。只有用户明确要求时才用 `login-on`、`login-off` 或 `update` 更改登录启动或检查更新。

状态中的 `online` 表示已连接，`paused` 表示已暂停，`stopped` 表示连接器已退出，`waiting` 表示等待用户正常退出 Codex，`unpaired` 表示需要用户在菜单里连接电脑。不要把「关闭远程」理解为解绑或卸载。

## 常见问题

- 没有自动打开配对网页时，从菜单栏或托盘打开 Codex Remote，选择「打开网页」。也可以登录[配对页](https://ai.macio.stream/?connect=1)，输入连接器显示的配对码。配对码 5 分钟内有效。
- 连接器只在登录当前系统用户后启动。若系统另有登录项许可，请在系统设置中本人确认。远程期间请保持电脑唤醒、联网，并让 Codex 和连接器运行。
- 连接器在已配对且在线时检查更新。连接器会核验发行签名和文件校验值，有远程用户、活动任务或排队消息时会推迟切换。

## 移除连接器

先在菜单里解除配对，关闭「登录时启动」和「允许 Codex 管理连接」，然后退出连接器。若要删除程序，请先保存工作并正常退出 Codex。Mac 将个人应用程序目录里的 Codex Remote 移至废纸篓。Windows 删除当前用户程序目录下的 Codex Remote 文件夹和开始菜单里的同名快捷方式。本机连接数据与对话数据分开存放。不要删除 Codex 的数据目录。
