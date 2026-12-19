# Codex Remote

在另一台电脑或手机上打开浏览器，接手原电脑的 Codex 工作区。也可以切到 ChatGPT，在已有的对话里继续聊。

[登录 Codex Remote](https://ai.macio.stream/) · [下载连接器](https://github.com/lycheeo/codex-remote-install/releases/latest)

## 让 Codex 帮你安装

在要连接的电脑上登录 Codex，新建一个对话，把下面这句话发给它。

```text
请按 https://github.com/lycheeo/codex-remote-install 的说明，校验并安装 Codex Remote，配对由我确认，重启前请把以后怎么查状态、暂停和恢复远程访问写在这个对话里。
```

Codex 会按[安装步骤](INSTALL.md)选择版本、下载并校验文件，打开安装窗口。勾选「让本机 Codex 管理连接」，确认安装。如果提示重启 Codex，请保存工作后正常退出，连接器会重新打开桌面。

在自动打开的网页上登录受邀账号，核对电脑、账号和验证词。确认两端一致后，在本机允许访问。确认授权后，这个账号可读写 Codex 项目、发送任务、查看和接续 ChatGPT 对话、下载可用文件。请只配对自己的电脑。

## 继续 ChatGPT 对话

在网页左上角点「Codex」，选择「ChatGPT」。选中一条普通聊天或 Work 对话就能继续发消息。右上角有回形针时，点开即可下载桌面提供的附件原件。

已配对的电脑升级后，原来的授权保持不变。先在 Mac 菜单栏或 Windows 托盘打开 Codex Remote，勾选「允许访问 ChatGPT 对话」。取消勾选就会关闭所有浏览器对这台电脑上 ChatGPT 的访问，不影响 Codex。

## 以后怎么用

保留刚才的对话。下次直接对本机 Codex 说「查看连接状态」「暂停远程」或「恢复远程」。暂停会断开网页访问，配对和桌面任务保留。关闭对话后，连接器继续在后台运行。

也可以从 Mac 菜单栏或 Windows 系统托盘打开 **Codex Remote**，管理登录启动、自动更新和配对。要彻底取消网页访问，选择「解除配对」。

## 自己安装

- [macOS 13 及以上版本](https://github.com/lycheeo/codex-remote-install/releases/download/v1.2.0/Remote-macOS.zip)（Apple 芯片或 Intel）。解压后双击 **Codex Remote**。优先用桌面端附带的 Node.js，缺少时需要 22.16 或更新版本。
- [Windows x64](https://github.com/lycheeo/codex-remote-install/releases/download/v1.2.0/Remote-Windows.exe)（需要 .NET Framework 4.8）。直接运行安装程序，已包含 Node.js。

试用版 1.2.0，仅对受邀账号开放远程连接。安装包有[校验值](https://github.com/lycheeo/codex-remote-install/releases/download/v1.2.0/SHA256SUMS.txt)，尚未完成系统发行签名。遇到系统拦截请停止安装，保留安全设置。

只需在运行 Codex 的电脑上安装一次。远程使用时这台电脑需要已登录系统、保持唤醒并联网。浏览器所在的设备无需安装。

[常见问题和移除方法](INSTALL.md#移除连接器)
