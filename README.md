# TPTRoot - Samsung Tizen Phone Temp Root

| 设备 | OS | 内核 | 漏洞利用链 | 实现 |
|------|-----|------|:--:|----|
| Z1 (SM-Z130H) | Tizen 2.3/2.4 | 3.10.17 (2016) | DirtyCow | ✅ |
| Z2 (SM-Z200F) | Tizen 2.4/3.0 | 3.10.x (2015) |  | ❌ |
| Z3 (SM-Z300H) | Tizen 2.4/3.0 | 3.10.x (2015) |  | ❌ |
| Z4 (SM-Z400F) | Tizen 3.0 | 4.4.x (2017) |  | ❌ |

---

## 前置条件

1. 安装 Samsung USB 驱动
2. 下载 `sdb` (Samsung Debug Bridge) 放入 `bin/`:
   * 从 Tizen Studio SDK: `C:\tizen-studio\tools\sdb.exe`
   * 或从 [developer.samsung.com](https://developer.samsung.com/tizen) 下载
3. 手机开启 **USB 调试** (`*#*#84936#*#*`)

---

## Root 步骤

### Windows
```batch
:: 检查设备是否连接
sdb devices
:: 推送 exploit
sdb push exploit /opt/usr/apps/tmp/exploit

:: 执行 DirtyCow
sdb shell "chmod +x /opt/usr/apps/tmp/exploit; /opt/usr/apps/tmp/exploit"

:: 验证 root
sdb shell "printf 'id\n' | /usr/bin/eeze_scanner"
```

**成功输出:** `uid=0(root)` = 已获取 root 权限。

## 编译

需 Tizen Studio SDK（arm-linux-gnueabi-gcc）:

```batch
arm-linux-gnueabi-gcc -nostdlib -static -std=c99 -Os -o drop src\drop.c
# 填充 drop 到 12480 字节 (eeze_scanner 大小)
arm-linux-gnueabi-gcc -nostdlib -static -std=c99 -o exploit src\exploit.c
```

## 注意事项

* **重启失效** — DirtyCow 写的是页缓存，重启后恢复原状。需重新执行
* **仅 ARMv7** — 二进制针对 32-bit ARM
* **仅限研究** — 仅供安全研究和教育用途

## 参考

* DirtyCow (CVE-2016-5195): Phil Oester
* Tizen 0-day: Amihai Neiderman (Black Hat USA 2017, 40 个 0-day)
* Tizen 手表漏洞: Dongsung Kim & Hyoung Kee Choi (DEF CON 26)
* ARM Linux syscall 表: Linux kernel 3.10 arch/arm/kernel/calls.S


---

## AI 生成声明

本项目由 AI 辅助完成

### 编译环境
- Tizen Studio SDK: arm-linux-gnueabi-gcc
- 目标: ARMv7 (32-bit), Linux kernel 3.10.17, Tizen 2.4

> 本项目源码、二进制和文档由 AI 生成。人工负责提供真机环境和验证结果。
