# 在 Windows 上运行 Linux 项目

WSL 让你在 Windows 上打开 Linux 终端。项目已经能在 [Windows 原生环境](./windows.md)运行时，可以直接[选择编程助手](./README.md)。

## 先检查是否已经装好

在 PowerShell 里运行 `wsl -l -v`。如果列表里已有发行版且 VERSION 为 2，打开该发行版，进入项目目录即可。没有发行版就按第 1 节安装。

- 只有访问 Windows 本地代理或使用 VPN 出现问题时，再看第 2 节的网络设置。
- 如果 Linux 终端误用 Windows 程序，看第 3 节。需要 `explorer.exe` 等程序时保留互操作。
- 修改设置前备份原文件。`wsl --shutdown` 会停止所有正在运行的发行版，先保存工作。

## 1. 安装

### 1.1 要求

- Windows 11（或 Win10 2004+/19041+），64 位。
- BIOS/UEFI 开启虚拟化：Intel VT-x / AMD SVM。任务管理器 → 性能 → CPU 显示"虚拟化: 已启用"。

### 1.2 安装默认发行版

在管理员 PowerShell 中运行下列命令。它会启用相关系统功能并安装默认发行版，按提示重启电脑。

```powershell
wsl --install
```

第一次打开 Ubuntu，按提示创建 Linux 用户并设置密码。输入密码时屏幕不会显示字符。

想换发行版，先用 `wsl --list --online` 查名称，再按 [Microsoft 安装说明](https://learn.microsoft.com/en-us/windows/wsl/install)选择安装。遇到虚拟化报错看 5.1，下载卡住看 5.2。

### 1.3 验证安装

回到 PowerShell 运行 `wsl -l -v`。如果 Ubuntu 的版本仍是 1，先备份重要文件，再运行 `wsl --set-version Ubuntu 2` 转换。其他发行版请替换成列表里的实际名称。

打开 Linux 终端，运行 `uname -a`。能看到 Linux 内核信息，就可以[安装助手](./README.md)了。

### 1.4 `wsl --install` 报"无效的命令行选项"

系统太老，手动启用功能后重启（**管理员** PowerShell）：

```powershell
dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart
dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart
```

然后装 WSL2 内核更新包（搜"WSL2 Linux kernel update package for x64"），回到 1.3。

## 2. 可选的镜像网络

### 2.1 什么时候尝试

默认网络下，Linux 里的 `127.0.0.1` 通常指向 Linux 自己。如果代理只监听 Windows 本机地址，WSL 可能连不上。在支持镜像网络的 Windows 11 上可以尝试下面的配置，再验证代理和 VPN 是否正常。

### 2.2 配置

新建或编辑 `%USERPROFILE%\.wslconfig`（Windows 用户目录，管所有发行版）：

```ini
[wsl2]
networkingMode=mirrored
dnsTunneling=true
autoProxy=true
```

### 2.3 验证与恢复

保存所有 WSL 会话的工作，在 Windows PowerShell 中运行 `wsl --shutdown`。重新打开 Linux 终端，重试之前失败的下载或连接。需要代理时，在本机检查代理地址，分享日志前删掉凭据。

如果切换后出现端口冲突或 VPN 异常，恢复原来的 `.wslconfig`，再次关闭并启动 WSL。其他网络模式（如 `consomme`）和版本要求见 [Microsoft 的 WSL 配置说明](https://learn.microsoft.com/en-us/windows/wsl/wsl-config)。

## 3. 避免 Linux 误用 Windows 程序

### 3.1 先查命令来自哪里

在 Linux 终端运行 `type -a node npm git`。如果需要的工具都来自 Linux 目录，可以保持默认配置。如果命令指向 `/mnt/c/` 下的 Windows 安装目录，先确认 Linux 里也装了对应工具。

### 3.2 只调整命令搜索路径

用管理员权限编辑当前发行版的 `/etc/wsl.conf`。保留其他设置，已有 `[interop]` 段时只更新其中的选项。

```ini
[interop]
appendWindowsPath=false
```

这样 WSL 启动时不会自动把 Windows 的程序目录加到 Linux 的 `PATH` 中。仍可通过完整路径调用 Windows 程序。

### 3.3 何时关闭互操作

如果还需要禁止直接运行 Windows 程序，可在同一段添加 `enabled=false`。这会影响 `explorer.exe` 和部分编辑器集成。日常使用这些功能时保留默认值。

### 3.4 验证与恢复

保存工作后，在 PowerShell 中执行 `wsl --shutdown`，再打开 Linux 终端运行 `type -a node npm git`。确认实际使用的路径符合预期。若常用命令失效，恢复原配置并重启 WSL。

## 4. 日常操作

### 4.1 常用命令

| 命令 | 作用 |
| --- | --- |
| `wsl` / `wsl -d <名称>` | 进入默认 / 指定发行版 |
| `wsl -l -v` | 看发行版和状态 |
| `wsl --shutdown` | 关闭所有实例（**改任何配置后必做**） |
| `wsl --update` | 更新 WSL 内核 |
| `wsl --unregister <名称>` | 删除发行版（**清空数据**） |
| `wsl -u root -e bash -c '...'` | 免密执行 root 命令 |

### 4.2 文件互访

WSL 访问 Windows：C 盘是 `/mnt/c`。

```bash
ls /mnt/c/Users
cp /mnt/c/Users/ryan/Downloads/a.zip ~/
```

Windows 访问 WSL：资源管理器输入 `\\wsl.localhost\<发行版名>`，例如 `\\wsl.localhost\Ubuntu-26.04\home\ryanyu`。需要 WSL 正在运行，`wsl --shutdown` 后会断连。

- 跨 `/mnt/c` 读写比 `~/` 慢很多：代码放 `~/`，只拷要交换的文件。
- 别用 Windows 侧工具直接编辑 `~/` 里的文件，用 VS Code 的 Remote-WSL。

### 4.3 环境变量

选错位置是"改了没生效"的唯一原因。WSL 终端通常是交互式登录 shell，`~/.bashrc` 和 `~/.profile` 都会读，写 `~/.bashrc` 最省事。

| 位置 | 生效范围 | 时机 |
| --- | --- | --- |
| `export FOO=1` | 当前 shell | 立即，临时测试 |
| `~/.bashrc` | 当前用户 | 每次开交互式 shell（最常用） |
| `~/.profile` | 当前用户 | 登录时 |
| `/etc/environment` | 所有用户 | 登录时，**只能写 `KEY=VALUE`** |
| `/etc/profile.d/foo.sh` | 所有用户 | 登录时，可写逻辑和 `$PATH` |

```bash
# 追加到 ~/.bashrc 末尾
export EDITOR=vim
export PATH="$HOME/.local/bin:$PATH"   # 新路径放前面才优先
source ~/.bashrc
```

三个坑：

- `sudo` 不继承变量 → `sudo -E <命令>`；系统级写 `/etc/environment`。
- cron / systemd / `ssh host 'cmd'` 不走交互式 shell，读不到 `~/.bashrc`。
- `export PATH="$PATH:新路径"` 会把优先级搞反。

Windows 的 `PATH` 已在第 3 节关掉；其他变量要传用 `WSLENV`（`$env:WSLENV = "FOO/p"`），但多数项目各写各的更简单。

### 4.4 代理与 DNS

- 镜像模式 + `autoProxy=true`：`http_proxy`/`https_proxy`/`no_proxy` 自动注入发行版，不用手写。
- `sudo` 不继承代理：`sudo -E apt update`；`apt` 也可单独配 `/etc/apt/apt.conf.d/95proxy`：

  ```
  Acquire::http::Proxy "http://127.0.0.1:10808";
  Acquire::https::Proxy "http://127.0.0.1:10808";
  ```

- DNS 解析不了内网域名：先确认 `.wslconfig` 里有 `dnsTunneling=true`（已配）。还不行就 `generateResolvConf=false` 并自己维护 `/etc/resolv.conf`。
- Windows 侧改代理端口/开关后，在 Windows PowerShell 中执行 `wsl --shutdown` 再进才会重新镜像。

## 5. 排错

### 5.1 `HCS_E_HYPERV_NOT_INSTALLED`（"此计算机上未启用虚拟化"）

现象：下载安装都正常，创建虚拟机时失败，提示去运行 `wsl.exe --install --no-distribution`。**照着提示装 Windows 功能是无效的**，真实原因在 BIOS。

```powershell
(Get-CimInstance Win32_Processor).VMMonitorModeExtensions          # CPU 支持虚拟化
(Get-CimInstance Win32_Processor).VirtualizationFirmwareEnabled    # BIOS 交给了系统
(Get-CimInstance Win32_ComputerSystem).HypervisorPresent           # 有 Hypervisor 在跑
```

| 现象 | 结论 |
| --- | --- |
| `True` / `False` / `False` | **BIOS 里 SVM/VT-x 没开**，最常见 |
| `False` / `True` / `True` | **正常**：hypervisor 已接管，root partition 看不到原始扩展 |
| `True` / `True` / `True` | 已就绪，别再管虚拟化 |
| 都 `True` 仍报错 | Windows 功能或 VBS 冲突，见下 |
| 都 `False` | CPU/主板不支持，或厂商锁死 |

修复顺序不能颠倒：

1. 进 BIOS 开 SVM（AMD）/ VT-x（Intel）：ASUS AMI 一般在 `Advanced` → `CPU Configuration` → `SVM Mode` → `Enabled`，或 `Advanced` → `AMD CBS` → `CPU Common Options` → `SVM`。顺手开 `IOMMU`、`Above 4G Decoding`。
2. 重启回系统后确认 `VirtualizationFirmwareEnabled` 变 `True`，执行 `wsl --install --no-distribution`，**再重启一次**。
3. `wsl --set-default-version 2`，再装发行版。

仍失败按命中率排查：关掉内存完整性（内核隔离）→ 卸载 VMware/VirtualBox/安卓模拟器/国产安全驱动 → `wsl --update`。

> 案例：AMD Ryzen 7 5700X3D + ASUS AMI BIOS，Win11 26300，WSL 已装且默认版本为 2，装 Ubuntu-26.04 报此错。诊断 `True / False / False`，即 BIOS 未开 SVM，与 Windows 功能无关。

### 5.2 `WININET_E_INVALID_SERVER_RESPONSE` / 卡在"正在下载"

虚拟化已就绪（`VirtualizationFirmwareEnabled=True`、`HypervisorPresent=True`）但 `wsl -l -v` 说没有发行版——问题在**下载通道**，不在虚拟化。

判据（三条都命中即可确定是网络）：

```powershell
curl.exe -I -L "https://aka.ms/wslubuntu2604" | Select-String 'Location'   # 跳 bing.com 就是失败
Resolve-DnsName delivery.mp.microsoft.com                                  # 解析为空 = DNS 被污染
netsh winhttp show proxy                                                   # Direct = WinHTTP 无代理
```

WSL 下载器走 WinINet/WinHTTP，和浏览器不是一条网络栈，所以"浏览器能上网，`wsl --install` 下不动"很常见。

修复，按成功率排序：

1. **代理软件开 TUN 模式**（管理员），接管全部流量和 DNS，然后：
   ```powershell
   wsl --install -d Ubuntu-26.04 --no-launch
   ```
2. **给 WinHTTP 也配代理**（管理员），用完还原：
   ```powershell
   netsh winhttp set proxy 127.0.0.1:10808
   wsl --install -d Ubuntu-26.04 --no-launch
   netsh winhttp reset proxy
   ```
   端口要填代理软件的 **HTTP 入站**端口，填成 SOCKS 端口同样报这个错。查端口归属：
   ```powershell
   Get-NetTCPConnection -State Listen -LocalPort 10808,10809 |
     ForEach-Object { "port $($_.LocalPort) <- $((Get-Process -Id $_.OwningProcess).ProcessName)" }
   ```
3. **兜底：手动下载镜像再导入**，完全不依赖微软通道：
   ```powershell
   # 浏览器走代理下载 https://cdimages.ubuntu.com/ubuntu-wsl/<代号>/ 下的 rootfs.tar.gz
   # 26.04 = resolute，24.04 = noble
   wsl --import Ubuntu-26.04 D:\WSL\Ubuntu-26.04 <rootfs.tar.gz> --version 2
   wsl -d Ubuntu-26.04
   ```
   `--import` 出来的不在 `wsl --install` 列表里，首次启动是 root，需自己 `adduser`。

> 案例：`wsl --list --online` 能出列表，`wsl --install -d Ubuntu-26.04` 卡 10 分钟无进展；加 `--web-download` 报 `Wsl/InstallDistro/WININET_E_INVALID_SERVER_RESPONSE`；同时 `aka.ms/wslubuntu2604` 跳 bing.com、`delivery.mp.microsoft.com` 解析为空、WinHTTP 显示 Direct。根因是代理未覆盖 WinInet/WinHTTP。

### 5.3 其他

- `WSL 2 requires an update to its kernel component` → `wsl --update`，然后 `wsl --shutdown`。
- 安装卡 0% 或长时间无进展 → 先 `wsl -l -v`，没有发行版就是下载被卡，按 5.2 处理，不是"再等等"。
- 想换安装位置 → `wsl --export <名称> <tar>`，再 `wsl --import <名称> <目录> <tar>`；数据默认在 `%LOCALAPPDATA%\Packages\`。
- 配置改了不生效 → 十有八九漏了 `wsl --shutdown`。`.wslconfig` 管所有发行版，`/etc/wsl.conf` 只管当前发行版。
