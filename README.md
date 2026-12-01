# LanHatch · Windows 配对工具 / Windows Pairing Tool

在同一可信局域网里，从已装 LanHatch 预览版的 iPhone 发送文件到 Windows，或从手机浏览电脑共享文件夹。Windows 端使用系统文件共享（SMB）。

Use the LanHatch iPhone preview to send files to a Windows PC and browse its shared folders on the same trusted local network. LanHatch uses Windows File Sharing (SMB).

[中文配置](#中文配置) · [English setup](#english-setup) · [所有版本 / All releases](https://github.com/luyz599-git/lanhatch-downloads/releases)

## 下载 / Download

当前 Windows 配对工具为 **0.1.0 预览版**。在电脑打开「设置 → 系统 → 关于」，查看「系统类型」后选择文件。

The current Windows pairing tool is **0.1.0 Preview**. On the PC, open **Settings → System → About** and check **System type**.

| Windows 系统类型 / System type | 下载 / Download |
| --- | --- |
| x64（Intel 或 AMD） | [LanHatch-Windows-x64.exe](https://github.com/luyz599-git/lanhatch-downloads/releases/download/windows-preview-v0.1.0/LanHatch-Windows-x64.exe) |
| ARM64 | [LanHatch-Windows-arm64.exe](https://github.com/luyz599-git/lanhatch-downloads/releases/download/windows-preview-v0.1.0/LanHatch-Windows-arm64.exe) |
| SHA-256 校验值 / Checksums | [SHA256SUMS.txt](https://github.com/luyz599-git/lanhatch-downloads/releases/download/windows-preview-v0.1.0/SHA256SUMS.txt) |

这版 EXE 尚未做 Windows 代码签名。请从上方链接下载。在下载文件所在目录打开 PowerShell，执行下列命令，比较输出的哈希和校验文件。ARM64 电脑换成对应文件名。

The preview EXEs are unsigned. Download from the links above. Open PowerShell in the download folder and compare the command output with the published checksum. Substitute the ARM64 filename for an ARM64 PC.

~~~powershell
Get-FileHash .\LanHatch-Windows-x64.exe -Algorithm SHA256
~~~

## 中文配置

### 扫码配对

1. 让 iPhone 和电脑接入同一个家里或办公室的可信路由器。电脑可以用网线。Windows 连接应为「专用网络」，并启用「文件和打印机共享」。
2. 在电脑新建专用收件文件夹，例如 `D:\LanHatch`。把下载的 EXE 复制进去，再从该文件夹双击运行。Windows 请求管理员授权时，核对文件来源、文件名和校验值后确认。
3. 核对工具显示的文件夹、共享名和授权账号。若列出多个局域网地址，选择 iPhone 所在的网络。工具提示新建共享时，输入 `Y` 并按 Enter。浏览器打开本地二维码页面。
4. 在 iPhone 的 LanHatch 中打开「添加位置 → 扫描电脑配对码」。扫码后填写页面所示 Windows 账号的密码，点「验证并保存」。iPhone 询问本地网络权限时点「允许」。
5. 用「照片 → 分享 → LanHatch」发一张照片，在 Windows 收件文件夹确认。也可以回到 LanHatch 打开一个电脑上的文件。配对完成后可以关闭工具和二维码页面。传输时让电脑保持在线。

工具新建共享时，只对确认的账号授予共享读写并启用 SMB 加密。复用已有共享时，工具会检查共享权限。Windows 文件夹本身的安全权限仍然生效。二维码记录电脑地址、共享名和账号等配对信息，密码在手机上输入。

### 手动设置

1. 在 Windows「设置 → 网络和 Internet」打开当前 Wi-Fi 或以太网的连接属性。在可信网络中选择「专用网络」。再从开始菜单搜索「高级共享设置」，在「专用网络」下启用「文件和打印机共享」，保留密码保护共享。
2. 右键专用收件文件夹。Windows 11 可通过「显示更多选项 → 授予访问权限 → 特定人员」选择一个带密码的 Windows 账号并授予读取和写入。在「属性 → 共享」查看实际共享名。
3. 在 Windows「设置 → 网络和 Internet」中打开当前 Wi-Fi 或以太网连接的属性，找到 IPv4 地址。假设地址是 `192.168.1.23`，在 LanHatch 四个数字格填 `192`、`168`、`1`、`23`。共享名填 Windows 公布的名称，例如 `LanHatch`。`D:\LanHatch` 是该文件夹在电脑上的本地路径。
4. 输入获准访问的账号和账号密码，点「验证并保存」。Windows 本地账号可以用 `电脑名\用户名` 形式填写。

### 常见问题

- **只记得 PIN。** Windows Hello PIN 用于解锁电脑。连接共享要填获准访问的 Windows 账号密码。如果只用 PIN，请电脑管理员给收件文件夹指定一个有密码的 Windows 本地账号，再手动添加位置。
- **没有二维码或连接超时。** 确认 Windows 处于专用网络、文件共享已启用、电脑没有休眠。访客 Wi-Fi 可能会隔离同一网络中的设备。在 iPhone「设置 → 隐私与安全性 → 本地网络」确认 LanHatch 已获许可。电脑地址变化后重新扫码或编辑位置。
- **能浏览，传不上去。** 核对同一个账号同时拥有 Windows「共享」和「安全」里的写权限。
- **准备停止共享。** 在 Windows 收件文件夹的共享设置里停止共享。
- **从手机发下载链接。** 在「设置 → 电脑怎么设置」点「分享下载链接到电脑」。还没连接时，首页及「添加位置」页也有电脑设置入口。

[Microsoft 文件共享说明](https://support.microsoft.com/zh-cn/windows/experience/connectivity-networking/file-sharing-over-a-network-in-windows)

## English setup

### Pair with a QR code

1. Connect your iPhone and PC to the same trusted home or office router. The PC can use Ethernet. On Windows, use a **Private network** with **File and printer sharing** enabled.
2. Create a dedicated transfer folder, such as `D:\LanHatch`. Copy the downloaded EXE into that folder and run it there. If Windows prompts for administrator approval, verify the download source, filename, and checksum before proceeding.
3. Check the folder, share name, and authorized account. If several local addresses are listed, choose the network your iPhone uses. If asked to create a share, type `Y` and press Enter. Your browser opens a local pairing page.
4. On your iPhone, open **LanHatch → Add Location → Scan PC Pairing Code**. Scan the QR code, enter the Windows password for the account shown, and tap **Verify and Save**. Tap **Allow** if iPhone requests local network access.
5. Send a picture using **Photos → Share → LanHatch**, then check the Windows folder. You can also return to LanHatch and open a file from the PC. Close the tool and pairing page after pairing, and keep the PC online for transfers.

New shares use SMB encryption and grant read and write access to the authorized account. The tool checks existing share permissions before reusing a share. Windows folder security permissions still apply. The QR code carries pairing details including the address, share name, and account. Enter the password on the iPhone.

### Set up manually

1. In **Settings → Network & internet**, open the current Wi-Fi or Ethernet connection properties and choose **Private** on a trusted network. Search the Start menu for **Advanced sharing settings**, enable **File and printer sharing** under **Private networks**, and keep password-protected sharing enabled.
2. Right-click the transfer folder. In Windows 11, use **Show more options → Give access to → Specific people**. Select a password-protected account and grant read/write access. Check **Properties → Sharing** for the actual share name.
3. In Windows **Settings → Network & internet**, open the current Wi-Fi or Ethernet connection properties and find its IPv4 address. For `192.168.1.23`, enter `192`, `168`, `1`, and `23` in the four LanHatch fields. Enter the share name Windows lists, such as `LanHatch`. The Windows folder path stays on the PC.
4. Enter the authorized account and its password, then tap **Verify and Save**. For a local account, you can use `PCNAME\username`.

### Troubleshooting

- **Only have a PIN.** Windows Hello uses the PIN to unlock the PC. SMB uses the authorized account's password. Ask the PC administrator to assign a password-protected local Windows account to the transfer folder, then add the location manually.
- **No QR code or the connection times out.** Check the Private network profile, File and printer sharing, and whether the PC is awake. Guest Wi-Fi may isolate devices. On your iPhone, allow LanHatch under **Settings → Privacy & Security → Local Network**. Scan again or edit the location if the PC address changes.
- **Files are visible but sending fails.** The same Windows account needs write access under both **Sharing** and **Security** for the transfer folder.
- **Stop sharing.** Use the folder's Windows sharing settings to stop the share.
- **Send the download link to the PC.** In LanHatch, open **Settings → Set up your PC → Share Download Link to PC**. The guide is also available from the welcome screen and **Add Location**.

[Microsoft Windows file-sharing guide](https://support.microsoft.com/en-us/windows/experience/connectivity-networking/file-sharing-over-a-network-in-windows)
