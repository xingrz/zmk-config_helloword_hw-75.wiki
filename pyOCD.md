## 安装

```sh
pip3 install pyocd              # 安装 pyOCD 命令
pyocd pack install stm32f103    # 安装 STM32F103 支持包 (Keyboard)
pyocd pack install stm32f405    # 安装 STM32F405 支持包 (Dynamic)
```

## 烧录

#### Keyboard

```sh
pyocd load -t stm32f103cb hw75_keyboard-zmk.hex
```

#### Dynamic

```sh
pyocd load -t stm32f405rg hw75_dynamic-zmk.hex
```

## 查看日志

> 注意: 需要构建时增加 `-DCONFIG_ZMK_RTT_LOGGING=y` 参数

#### Keyboard

```sh
pyocd rtt -t stm32f103cb
```

#### Dynamic

```sh
pyocd rtt -t stm32f405rg
```
