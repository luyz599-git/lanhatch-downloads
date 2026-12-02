# LanHatch · Windows 配对工具 / Windows Pairing Tool

在同一可信局域网里，从已装 LanHatch 预览版的 iPhone 发送文件到 Windows，或从手机浏览电脑共享文件夹。Windows 端使用系统文件共享（SMB）。

Use the LanHatch iPhone preview to send files to a Windows PC and browse its shared folders on the same trusted local network. LanHatch uses Windows File Sharing (SMB).

[中文配置](#中文配置) · [English setup](#english-setup) · [所有版本 / All releases](https://github.com/luyz599-git/lanhatch-downloads/releases)

## 下载 / Download

当前 Windows 配对工具为 **0.1.1 预览版**。在电脑按 **Win + R**，输入 `ms-settings:about` 后按 Enter，直接打开「系统 → 关于（系统信息）」。在「设备规格」里找「系统类型」，按下面的表选择。

The current Windows pairing tool is **0.1.1 Preview**. On the PC, press **Win + R**, type `ms-settings:about`, then press Enter. Under **Device specifications** on the **About** page, find **System type** and match it to the table below.

| Windows 系统类型 / System type | 下载 / Download |
| --- | --- |
| 64 位操作系统，基于 x64 的处理器 / x64-based processor | [LanHatch-Windows-x64.exe](https://github.com/luyz599-git/lanhatch-downloads/releases/download/windows-preview-v0.1.1/LanHatch-Windows-x64.exe) |
| 64 位操作系统，基于 ARM 的处理器 / ARM-based processor | [LanHatch-Windows-arm64.exe](https://github.com/luyz599-git/lanhatch-downloads/releases/download/windows-preview-v0.1.1/LanHatch-Windows-arm64.exe) |
| SHA-256 校验值 / Checksums | [SHA256SUMS.txt](https://github.com/luyz599-git/lanhatch-downloads/releases/download/windows-preview-v0.1.1/SHA256SUMS.txt) |

32 位 x86 版 Windows 无对应 EXE。仅看到「64 位」时，再看同一行写的是 x64 还是 ARM。 [微软系统类型说明](https://support.microsoft.com/zh-cn/windows/experience/compatibility/32-bit-and-64-bit-windows-frequently-asked-questions)

32-bit x86 Windows has no matching EXE. If you see only “64-bit,” also check the processor type on the same line. [Microsoft system type guide](https://support.microsoft.com/en-us/windows/experience/compatibility/32-bit-and-64-bit-windows-frequently-asked-questions)

这版 EXE 尚未做 Windows 代码签名。请从上方链接下载。在下载文件所在目录打开 PowerShell，执行下列命令，比较输出的哈希和校验文件。ARM64 电脑换成对应文件名。

The preview EXEs are unsigned. Download from the links above. Open PowerShell in the download folder and compare the command output with the published checksum. Substitute the ARM64 filename for an ARM64 PC.

~~~powershell
Get-FileHash .\LanHatch-Windows-x64.exe -Algorithm SHA256
~~~

## 中文配置

### 扫码配对

1. 让 iPhone 和电脑接入同一个家里或办公室的可信路由器。电脑可以用网线。Windows 连接应为「专用网络」，并启用「文件和打印机共享」。
2. 在电脑新建专用收件文件夹，例如 `D:\LanHatch`。把下载的 EXE 复制进去，再从该文件夹双击运行。Windows 请求管理员授权时，核对文件来源、文件名和校验值后确认。
3. 双击一次。用户帐户控制弹窗出现后点「是」。如有多个可用地址，按提示选择与 iPhone 连接同一个路由器的网卡。新建共享时核对文件夹、共享名和授权账号，再点「是」。工具会打开本地二维码页面。
4. 在 iPhone 的 LanHatch 中打开「添加位置 → 扫描电脑配对码」。扫码后填写页面所示 Windows 账号的密码，点「验证并保存」。iPhone 询问本地网络权限时点「允许」。
5. 用「照片 → 分享 → LanHatch」发一张照片，在 Windows 收件文件夹确认。也可以回到 LanHatch 打开一个电脑上的文件。配对完成后可以关闭工具和二维码页面。传输时让电脑保持在线。

工具新建共享时，只对确认的账号授予共享读写并启用 SMB 加密。复用已有共享时，工具会检查共享权限。Windows 文件夹本身的安全权限仍然生效。二维码记录电脑地址、共享名和账号等配对信息，密码在手机上输入。

### 手动设置

1. 在 Windows 11 打开「设置 → 网络和 Internet」。Wi-Fi 点当前连接旁的「属性」，网线点「以太网」。信任该网络时，在「网络配置文件类型」选「专用网络」。再到「网络和 Internet → 高级网络设置 → 高级共享设置」，或在设置里搜索「管理高级共享设置」。在「专用网络」启用「文件和打印机共享」，在「所有网络」保留密码保护共享。Windows 10 可从「网络和 Internet → 状态 → 共享选项」进入共享设置。
2. 右键专用收件文件夹。Windows 11 可通过「显示更多选项 → 授予访问权限 → 特定人员」选择一个带密码的 Windows 账号并授予读取和写入。到文件夹的「属性 → 共享」看「网络路径」，例如 `\\PC\LanHatch` 的共享名就是 `LanHatch`。也可按 Win + E，在资源管理器地址栏输入 `\\localhost` 查看这台电脑公布的共享。
3. 在上述 Wi-Fi「属性」或「以太网」页向下找「IPv4 地址」。也可以按 Win + R，输入 `cmd`，再运行 `ipconfig`，看正在使用的 Wi-Fi 或以太网下面的 IPv4 地址。假设地址是 `192.168.1.23`，在 LanHatch 四个数字格填 `192`、`168`、`1`、`23`。共享名填 Windows 公布的名称，例如 `LanHatch`。`D:\LanHatch` 是该文件夹在电脑上的本地路径。
4. 输入获准访问的账号和账号密码，点「验证并保存」。Windows 本地账号可以用 `电脑名\用户名` 形式填写。

### 常见问题

- **只记得 PIN。** Windows Hello PIN 用于解锁电脑。连接共享要填获准访问的 Windows 账号密码。如果只用 PIN，请电脑管理员给收件文件夹指定一个有密码的 Windows 本地账号，再手动添加位置。
- **没有二维码或连接超时。** 确认 Windows 处于专用网络、文件共享已启用、电脑没有休眠。访客 Wi-Fi 可能会隔离同一网络中的设备。在 iPhone「设置 → 隐私与安全性 → 本地网络」确认 LanHatch 已获许可。电脑地址变化后重新扫码或编辑位置。
- **能浏览，传不上去。** 核对同一个账号同时拥有 Windows「共享」和「安全」里的写权限。
- **准备停止共享。** 在 Windows 收件文件夹的共享设置里停止共享。
- **从手机发下载链接。** 在「设置 → 电脑怎么设置」点「分享下载链接到电脑」。还没连接时，首页及「添加位置」页也有电脑设置入口。

[微软网络设置](https://support.microsoft.com/zh-cn/windows/experience/connectivity-networking/essential-network-settings-and-tasks-in-windows) · [ipconfig](https://learn.microsoft.com/zh-cn/windows-server/administration/windows-commands/ipconfig) · [Microsoft 文件共享说明](https://support.microsoft.com/zh-cn/windows/experience/connectivity-networking/file-sharing-over-a-network-in-windows)

## English setup

### Pair with a QR code

1. Connect your iPhone and PC to the same trusted home or office router. The PC can use Ethernet. On Windows, use a **Private network** with **File and printer sharing** enabled.
2. Create a dedicated transfer folder, such as `D:\LanHatch`. Copy the downloaded EXE into that folder and run it there. If Windows prompts for administrator approval, verify the download source, filename, and checksum before proceeding.
3. Double-click the EXE once. Choose **Yes** in User Account Control. If several local addresses are available, select the adapter connected to the same router as your iPhone. For a new share, review the folder, share name, and authorized account, then choose **Yes**. Your browser opens a local pairing page.
4. On your iPhone, open **LanHatch → Add Location → Scan PC Pairing Code**. Scan the QR code, enter the Windows password for the account shown, and tap **Verify and Save**. Tap **Allow** if iPhone requests local network access.
5. Send a picture using **Photos → Share → LanHatch**, then check the Windows folder. You can also return to LanHatch and open a file from the PC. Close the tool and pairing page after pairing, and keep the PC online for transfers.

New shares use SMB encryption and grant read and write access to the authorized account. The tool checks existing share permissions before reusing a share. Windows folder security permissions still apply. The QR code carries pairing details including the address, share name, and account. Enter the password on the iPhone.

### Set up manually

1. On Windows 11, open **Settings → Network & internet**. Select **Properties** beside the connected Wi-Fi network, or **Ethernet** for a wired connection. On a trusted network, choose **Private** under **Network profile type**. Go to **Network & internet → Advanced network settings → Advanced sharing settings**, or search Settings for **Manage advanced sharing settings**. Under **Private networks**, enable **File and printer sharing**. Under **All networks**, keep password-protected sharing enabled. On Windows 10, open **Network & internet → Status → Sharing options**.
2. Right-click the transfer folder. In Windows 11, use **Show more options → Give access to → Specific people**. Select a password-protected account and grant read/write access. Check **Properties → Sharing → Network Path**. In `\\PC\LanHatch`, the share name is `LanHatch`. You can also open File Explorer with **Win + E** and enter `\\localhost` in the address bar to list local shares.
3. Scroll down in connected Wi-Fi **Properties** or **Ethernet** to find **IPv4 address**. Or press **Win + R**, enter `cmd`, run `ipconfig`, and read the IPv4 address under the active Wi-Fi or Ethernet adapter. For `192.168.1.23`, enter `192`, `168`, `1`, and `23` in the four LanHatch fields. Enter the share name Windows lists, such as `LanHatch`. The Windows folder path stays on the PC.
4. Enter the authorized account and its password, then tap **Verify and Save**. For a local account, you can use `PCNAME\username`.

### Troubleshooting

- **Only have a PIN.** Windows Hello uses the PIN to unlock the PC. SMB uses the authorized account's password. Ask the PC administrator to assign a password-protected local Windows account to the transfer folder, then add the location manually.
- **No QR code or the connection times out.** Check the Private network profile, File and printer sharing, and whether the PC is awake. Guest Wi-Fi may isolate devices. On your iPhone, allow LanHatch under **Settings → Privacy & Security → Local Network**. Scan again or edit the location if the PC address changes.
- **Files are visible but sending fails.** The same Windows account needs write access under both **Sharing** and **Security** for the transfer folder.
- **Stop sharing.** Use the folder's Windows sharing settings to stop the share.
- **Send the download link to the PC.** In LanHatch, open **Settings → Set up your PC → Share Download Link to PC**. The guide is also available from the welcome screen and **Add Location**.

[Microsoft network settings](https://support.microsoft.com/en-us/windows/experience/connectivity-networking/essential-network-settings-and-tasks-in-windows) · [ipconfig](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/ipconfig) · [Microsoft Windows file-sharing guide](https://support.microsoft.com/en-us/windows/experience/connectivity-networking/file-sharing-over-a-network-in-windows)
