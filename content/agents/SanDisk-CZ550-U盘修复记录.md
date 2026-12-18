# 闪迪 CZ550 从 64 MB 恢复到 64 GB 的排查与修复记录

我的闪迪 CZ550 是一只标称 64 GB 的 U 盘，以前在上面安装过 Linux。一天从 U 盘启动时，电脑识别不到它。回到 Windows，资源管理器里虽然出现了 D 盘，点进去却打不开，也无法格式化，容量只显示 64 MB。

这次实际经历了两个阶段。重新插入 U 盘后，Windows 才恢复识别完整容量。之后，用管理员 PowerShell 重建了分区并格式化，U 盘恢复为可读写的 D 盘。下面按实际发生的顺序记录，也给出可以照着操作的命令。

## 一、先判断 64 MB 是分区容量还是整盘容量

资源管理器主要显示已挂载的卷。看到 D 盘只有 64 MB 时，先别急着格式化，打开「磁盘管理」看下半部分左侧的整盘容量。可以按 **Win + X → 磁盘管理**，也可以按 **Win + R**，输入 `diskmgmt.msc` 并回车。

也可以在 PowerShell 中查看：

```powershell
Get-Disk |
    Format-Table Number,FriendlyName,BusType,Size,PartitionStyle,OperationalStatus

Get-Partition |
    Format-Table DiskNumber,PartitionNumber,DriveLetter,Size,Type
```

第一条看物理磁盘，第二条看每块盘上的分区。第一次检查结果如下。

| 检查项 | 实际结果 |
| --- | --- |
| USB 磁盘名称 | SanDisk heera |
| 磁盘编号 | 1 |
| 整盘容量 | 67,108,864 字节，即 64 MiB |
| 分区 | 一个 FAT16 分区，占用 64 MiB |
| 盘符 | D: |

这次连整盘都只上报了 64 MiB。此时 Windows 无法通过分区或格式化操作访问其余空间。如果你的结果是整盘有几十 GB，只有某个分区显示 64 MB，则可以直接检查其余空间是不是旧 Linux 分区或未分配空间。

## 二、重新插拔，再看整盘容量

最初尝试通过 Windows 重启这只 USB 磁盘设备，系统返回「拒绝访问」。之后拔下 U 盘重新插入，Windows 的识别结果变了。遇到同样情况，可以换一个电脑自带的 USB 口直插，再在磁盘管理中选 **操作 → 重新扫描磁盘**。

| 检查项 | 重新插入后的实际结果 |
| --- | --- |
| USB 磁盘名称 | USB Sandisk 3.2Gen1 |
| 整盘容量 | 61,504,880,640 字节，约 57.28 GiB |
| 分区表 | GPT |
| 旧分区 | 一个约 476 MiB 的系统分区，以及一个约 56.8 GiB 的未知类型分区 |
| 盘符 | 两个旧分区均无盘符 |

此时资源管理器看不到可打开的 U 盘，但磁盘管理已经能看到整块盘。磁盘管理负责显示物理磁盘和分区，资源管理器则需要 Windows 能识别并挂载的卷。

这里的精确容量来自本机的实际检测。64 GB 是产品标称，57.28 GiB 是把这次读取到的字节数按 1024 进制换算的结果。

如果换口或者换一台电脑后，整盘始终只有 64 MiB、显示 0 字节或「无媒体」，下面的分区操作无法恢复完整容量。这时应考虑 U 盘本身的故障和保修。若盘里有要保留的文件，到这里先停止写入。

## 三、重新建卷之前，认准物理磁盘

以下步骤把 U 盘恢复成普通存储盘，旧 Linux 分区及其数据会被清除。本次原先的数据无需保留。

按 **Win + X → 终端（管理员）**，接受权限提示，切换到 PowerShell。先核对磁盘：

```powershell
Get-Disk |
    Format-Table Number,FriendlyName,BusType,Size,PartitionStyle,IsBoot,IsSystem
```

这台电脑上，目标盘当时是 **磁盘 1**，名称为 **USB Sandisk 3.2Gen1**，总线为 **USB**，容量为 **61,504,880,640 字节**，`IsBoot` 和 `IsSystem` 都是 `False`。另一块是有 C 盘的 NVMe 系统盘。

**下面的磁盘编号 1 只是这次的实际编号。** 在另一台电脑上操作或重新插拔后，都要重新确认型号、容量和编号。盘符 D: 不能用来确定清除命令的目标。

```powershell
$diskNumber = 1
Get-Partition -DiskNumber $diskNumber |
    Format-Table PartitionNumber,DriveLetter,Type,Size
```

## 四、清除旧分区，检查是否需要初始化

如果还有旧分区，并已确认数据可以全部清掉，运行：

```powershell
Clear-Disk -Number $diskNumber -RemoveData -RemoveOEM
```

如果盘上已经没有分区，跳过这条命令。执行后或遇到报错时，都可以重新读一下磁盘状态：

```powershell
Get-Disk -Number $diskNumber |
    Format-List Number,FriendlyName,Size,PartitionStyle,NumberOfPartitions
```

- 如果 `PartitionStyle` 是 `RAW`，说明需要初始化。本例用于普通存储盘，可以执行 `Initialize-Disk -Number $diskNumber -PartitionStyle MBR`。
- 如果已经是 `MBR` 或 `GPT`，而且 `NumberOfPartitions` 为 0，就可以直接创建分区。
- 如果仍有分区、磁盘消失或容量又不对，先复查目标盘和报错。尤其是在拔插 U 盘后，重新核对编号再继续。

**我第一次就停在了初始化这一步。** 清除旧分区后，我接着调用了 `Initialize-Disk`，Windows 返回「磁盘已初始化」，脚本因此停止。那次清除了旧分区，还没有新建分区，也没有格式化。之后复查时，这只 U 盘显示为 **MBR、无分区、在线**，所以最后成功的那次操作直接从创建分区开始。

在这期间，磁盘管理的建卷操作曾提示「请插入磁盘」。复查时，物理磁盘仍显示完整容量，但系统另外列出的 D: 还显示为 0 字节。最后通过明确指定已核对的 **物理磁盘编号** 建卷成功。那次弹窗的具体原因没有确定。

## 五、创建单一分区，快速格式化为 exFAT

在同一个管理员 PowerShell 窗口运行：

```powershell
$partition = New-Partition -DiskNumber $diskNumber -UseMaximumSize -AssignDriveLetter

Format-Volume -Partition $partition -FileSystem exFAT -NewFileSystemLabel 'SanDisk'
```

第一条命令使用全部可用空间创建一个分区，并让 Windows 自动分配盘符。第二条命令直接格式化上一条命令返回的分区，文件系统选 **exFAT**，卷名是 **SanDisk**。这里没有加 `-Full`，执行的是快速格式化。如果建分区就失败了，先处理该报错，再执行格式化。

想走图形界面，可以在磁盘管理中右键 U 盘黑色条下面的「未分配」区域，选择「新建简单卷」。卷大小用默认最大值，分配一个空闲盘符，文件系统选 exFAT，勾选「执行快速格式化」。完成后刷新资源管理器。

## 六、确认资源管理器能访问，实际读写一个文件

用 PowerShell 检查卷信息：

```powershell
Get-Volume -FileSystemLabel 'SanDisk' |
    Format-Table DriveLetter,FileSystem,HealthStatus,Size
```

这次新卷的结果是 **D:**、**exFAT**、**Healthy**，容量 **61,500,030,976 字节**。卷容量略小于物理磁盘容量。

最后，我往新卷里写了一个小文本文件，读回并核对内容，然后删除。手动验证时，可以在资源管理器打开新盘符，复制一个小文件进去，再从 U 盘打开它。测试文件能写入、打开并删除，就完成了基本读写验证。

这次没有做全盘容量测试，也没有确定最初只上报 64 MiB 的原因。如果以后再次出现只识别几十 MB、容量为 0 或反复掉盘，优先复查设备的整盘容量。如果目标仍是从 U 盘启动 Linux，需要重新制作启动盘，因为这次已经把它改成了普通 exFAT 存储盘。

