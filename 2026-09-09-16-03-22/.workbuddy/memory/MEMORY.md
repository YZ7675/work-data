# 项目长期记忆

## 01 的台式机配置（2026-09-09 采集）
- CPU：Intel Core i5-14600KF（6P+8E，20 线程）
- GPU：AMD Radeon RX 6650 XT 8GB（驱动 32.0.12033.5029）
- 内存：KingBank DDR5 32GB（2×16GB，4800MHz JEDEC，**未开 XMP**）
- 硬盘：致钛 TiPlus7100 1TB NVMe；C: 200G（常剩 ~55G，偏紧）/ D: 754G
- 系统：Windows 10 专业版 22H2（19045）；分辨率 2560×1440
- 魔兽世界：装在 D:\战网\wow\World of Warcraft；**只玩怀旧服（客户端含 _classic_/_classic_era_/_classic_titan_，无正式服 _retail_）**
- 用途：电商（淘宝儿童塑料桌椅）+ 游戏（魔兽）

## 环境技术备注
- 本机 PowerShell 工具 stdout 无回显 → 用 Set-Content 写文件 + Read 工具读取
- wmic.exe / reg.exe 在程序黑名单，不可用
- node.exe（managed 22.22.2）是可靠的信息采集通道（os 模块可拿 CPU/RAM）
- 显卡/磁盘/系统信息可经 PowerShell Get-CimInstance 写文件后读取
