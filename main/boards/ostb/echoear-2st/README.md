# OSTB EchoEar 2ST (喵伴 2 代复刻板)

一石二鸟（OSTB）EchoEar 2ST 的开源小智板型适配。基于乐鑫官方 `espressif/esp-vocat` 精简，
仅保留这块板上实际存在的硬件。

## 硬件

- MCU: ESP32-S3, 16MB Flash (QIO), 内封 8MB Octal PSRAM
- 屏幕: ST77916, 360x360 圆形 QSPI LCD
- 触摸: CST816S (I2C 0x15, 中断 GPIO)
- 音频: ES8311 + ES7210, 16kHz 全双工, 硬件 AEC (1 麦 + 1 回放参考)
- 无: BMI270 IMU、摄像头、电量计、SD 卡、电容触摸按键、电源控制、PCB 版本检测

## GPIO

| 功能 | 引脚 |
|---|---|
| LCD PCLK / CS / RST / BL | 8 / 3 / 9 / 41 |
| LCD DATA0~3 | 4 / 5 / 6 / 7 |
| Codec I2C SDA / SCL | 12 / 11 |
| I2S MCLK / BCLK / WS | 10 / 15 / 16 |
| I2S DOUT / DIN | 14 / 13 |
| PA 使能 | 18 |
| 触摸中断 | 42 |
| Boot 按键 | 0 |

## 编译

```bash
python scripts/build.py ostb/echoear-2st --language zh-CN --wake-word nihaoxiaozhi
```

如果直接用 `idf.py menuconfig`，在 `Xiaozhi Assistant -> Board Type` 选择
`OSTB EchoEar 2ST` 后，Kconfig 会自动把显示风格锁定为 `Emote animation style`，
并把资源切到 `360_360 + emoji_large` 的 Vocat/喵伴猫脸 EAF 动画。
不要再选 `Enable default message style`，否则会走小智默认表情。

可直接检查生成配置：

```bash
grep -E "CONFIG_USE_EMOTE_MESSAGE_STYLE|CONFIG_FLASH_EXPRESSION_ASSETS|CONFIG_MMAP_FILE_NAME_LENGTH" sdkconfig
```

正确结果应包含：

```text
CONFIG_USE_EMOTE_MESSAGE_STYLE=y
CONFIG_FLASH_EXPRESSION_ASSETS=y
CONFIG_MMAP_FILE_NAME_LENGTH=32
```

## 烧录注意

该板原厂分区表为单 `factory`（无 OTA）。开源项目默认生成带 OTA 的分区表，
烧录时请整片写入 `merged-binary.bin`（0x0 起），确保 bootloader/分区表/应用配套。
