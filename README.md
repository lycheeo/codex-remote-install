# Codex Remote

用浏览器接手自己电脑上的 Codex 工作区，继续对话、查看进度、上传和下载文件。只在运行 Codex 的电脑上安装一次。

[登录 Codex Remote](https://ai.macio.stream/) · [自己下载安装](#自己安装) · [配对遇到问题](INSTALL.md#配对遇到问题) · [停用与卸载](INSTALL.md#停用与卸载)

## 第一次连接

在要连接的电脑上登录 Codex 桌面端，**新建一个对话**，发给它这句话。

```text
请按 https://github.com/lycheeo/codex-remote-install/blob/main/INSTALL.md 校验并安装 Codex Remote。安装前先告诉我怎么配对、暂停、恢复和卸载。由我确认授权。
```

1. Codex 会按[安装步骤](INSTALL.md)校验安装包并打开安装窗口。点「安装并连接」。想以后用这个对话开关远程，保留「让本机 Codex 管理连接」的勾选。
2. 如果提示「等待 Codex 退出」，保存工作，完全退出 Codex，保留 Codex Remote。它会重新打开 Codex，并尝试在浏览器打开配对页。
3. 用受邀账号登录，核对电脑后点「确认是我的电脑」。核对电脑弹窗中的账号与网页上的验证词，确认无误再允许访问。菜单显示「已连接」后即可使用。

**没有弹出网页？** 在 Mac 顶部菜单栏点 Codex Remote，或在 Windows 右下角托盘右键点它（图标可能藏在 ∧ 里）。「未配对」就选「连接这台电脑」，「等待配对」就选「打开网页」。如果显示「连接失败」，点这行查看原因，此时还没有配对码。

## 以后怎么用

让电脑保持唤醒、联网，保持 Codex 和 Codex Remote 运行。换设备只需用浏览器登录同一账号。已授权的账号可以读写项目、发送任务、下载文件，并在左上角切换到 ChatGPT 继续对话。要单独开关 ChatGPT，在已连接的电脑菜单里勾选或取消「允许访问 ChatGPT 对话」。

开启本机管理后，可以在安装对话里说「查看连接状态」「暂停远程」或「恢复远程」。关闭对话不影响连接。要取消所有浏览器对这台电脑的访问，在连接器菜单选「解除配对」。不再使用时，按[卸载步骤](INSTALL.md#停用与卸载)关闭自启动并移除程序。

## 自己安装

- [macOS 13 及以上版本](https://github.com/lycheeo/codex-remote-install/releases/download/v1.2.0/Remote-macOS.zip)（Apple 芯片或 Intel）。解压后双击 **Codex Remote**。优先使用 Codex 自带的 Node.js，缺少时需 22.16 或更新版本。
- [Windows x64](https://github.com/lycheeo/codex-remote-install/releases/download/v1.2.0/Remote-Windows.exe)（需要 .NET Framework 4.8）。直接打开安装程序。

接着按上面的步骤完成配对。试用版 1.2.0 提供[文件校验值](https://github.com/lycheeo/codex-remote-install/releases/download/v1.2.0/SHA256SUMS.txt)，尚未完成系统发行签名。遇到系统拦截请停止安装，保留安全设置。
