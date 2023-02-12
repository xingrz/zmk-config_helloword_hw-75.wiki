本固件都需要配合特定偏移值的 Bootloader 使用。下面罗列一些常见的 Bootloader 及兼容情况。

## Keyboard

| Bootloader | 更新方式 | 固件格式 | 偏移值 | 兼容 | 备注 |
| ---------- | ---- | ---- | ---- | ---- | ---- |
| [keeb.pro](https://docs.keeb.pro/#/kb/HelloWorld75?id=bootloader) | 虚拟磁盘 | `.uf2` | `0x4000` | ✓ | |
| [stm32-dfu-bootloader](https://github.com/xingrz/stm32-dfu-bootloader/releases/latest) | DFU | `.hex` | `0x4000` | ✓ | 注意是 `helloword_16k.hex` |
| [YDKB UF2-BL](https://ydkb.io/help/#/keyboards/hw75) | 虚拟磁盘 | `.uf2` | `0x4000` | ✓ | Xikii × YDKB 所使用的 BL |
| 杰哥升级助手 | 升级助手 | `.bin` | `0x7000` | × | 三叶虫 (wow) 一期出厂预装，需要更换 |
| 稚晖君 HID-BL | HID | / | / | × | Xikii 出厂预装，需要更换 |
| 花间小酌 | 虚拟磁盘 | `.bin` | `0x70000` | × | |

## Dynamic

| Bootloader | 更新方式 | 固件格式 | 偏移值 | 兼容 | 备注 |
| ---------- | ---- | ---- | ---- | ---- | ---- |
| [tinyuf2](https://github.com/xingrz/tinyuf2/releases/latest) | 虚拟磁盘 | `.uf2` | `0x10000` | ✓ | |
| 杰哥升级助手 | 升级助手 | `.bin` | `0x10000` | ✓ | 三叶虫 (wow) 一期出厂预装 (但是有 BUG)<br>需要更新 20230209 之后的版本 |
| 花间小酌 | 虚拟磁盘 | `.bin` | `0x10000` | ✓ | |