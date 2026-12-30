# BearPi HarmonyOS IoT Lab

基于 **BearPi-HM_Nano（Hi3861 / OpenHarmony LiteOS-M）** 的 WiFi、Socket 与 MQTT 综合实验代码。

仓库包含 5 个可独立编译的示例，覆盖从设备联网到应用层通信的完整流程：

| 任务 | 示例 | 说明 |
| --- | --- | --- |
| 任务 1(a) | `D1_iot_wifi_ap` | 创建 WiFi 热点（AP 模式），启动 DHCP，并附带 UDP 回显服务 |
| 任务 1(b) | `D2_iot_wifi_sta_connect` | 扫描并连接指定 WiFi 热点（STA 模式），通过 DHCP 获取 IP |
| 任务 2(a) | `D3_iot_udp_client` | 创建 UDP 客户端，向服务端周期发送数据并接收回复 |
| 任务 2(b) | `D4_iot_tcp_server` | 创建 TCP 服务端，监听 8888 端口，接收客户端消息并回复固定内容 |
| 任务 3 | `D5_iot_mqtt` | 使用 Paho MQTT 客户端连接 Broker，订阅 `substopic`、发布 `pubtopic` |

## 目录结构

```text
.
├── README.md
└── sample/
    ├── BUILD.gn
    ├── D1_iot_wifi_ap/
    │   ├── BUILD.gn
    │   ├── README.md
    │   └── wifi_ap.c
    ├── D2_iot_wifi_sta_connect/
    │   ├── BUILD.gn
    │   ├── README.md
    │   └── wifi_sta_connect.c
    ├── D3_iot_udp_client/
    │   ├── BUILD.gn
    │   ├── README.md
    │   ├── udp_client_demo.c
    │   ├── include/wifi_connect.h
    │   └── src/wifi_connect.c
    ├── D4_iot_tcp_server/
    │   ├── BUILD.gn
    │   ├── README.md
    │   ├── tcp_server_demo.c
    │   ├── include/wifi_connect.h
    │   └── src/wifi_connect.c
    └── D5_iot_mqtt/
        ├── BUILD.gn
        ├── README.md
        ├── iot_mqtt.c
        ├── include/wifi_connect.h
        └── src/wifi_connect.c
```

`sample/` 对应 BearPi-HM_Nano 工程中的 `applications/BearPi/BearPi-HM_Nano/sample/` 目录；D3、D4、D5 中的 `wifi_connect.c/.h` 是公共的 WiFi STA 连接代码。

## 环境要求

- BearPi-HM_Nano 开发板（Hi3861）与 Type-C 数据线
- Ubuntu 虚拟机及 BearPi-HM_Nano 源码工程
- `gn`、`ninja`、`gcc_riscv32` 工具链
- Windows 端：HiBurn、串口调试助手
- 任务 2：SocketTool
- 任务 3：Mosquitto MQTT Broker、Eclipse Paho MQTT 客户端

## 快速开始

### 1. 拷贝示例

将 `sample/BUILD.gn` 与 `D1`～`D5` 五个目录复制到工程的：

```text
applications/BearPi/BearPi-HM_Nano/sample/
```

### 2. 选择要编译的任务

编辑 `sample/BUILD.gn` 的 `features` 列表，**每次只取消注释一个任务**，其余保持注释：

```gn
#"D1_iot_wifi_ap:wifi_ap",
#"D2_iot_wifi_sta_connect:wifi_sta_connect",
#"D3_iot_udp_client:udp_client",
#"D4_iot_tcp_server:tcp_server",
"D5_iot_mqtt:iot_mqtt",
```

当前仓库中的 `sample/BUILD.gn` 默认启用 `D5_iot_mqtt:iot_mqtt`。

### 3. 编译、烧录与查看日志

```bash
cd ~/ohos/bearpi-hm_nano
python build.py BearPi-HM_Nano
```

生成的固件位于：

```text
out/BearPi-HM_Nano/Hi3861_wifiiot_app_allinone.bin
```

使用 HiBurn 选择对应 COM 口，波特率 **921600**，加载上面的 `.bin` 文件，勾选 **Auto burn** 后点击 **Connect**，再按开发板 **RESET** 键开始烧录。烧录完成后断开 HiBurn，使用串口调试助手以 **115200** 波特率查看运行日志。

## 配置说明

示例中的热点、IP 均为演示用默认值，实际运行时需按自己的网络环境修改：

| 配置项 | 默认值 | 修改位置 |
| --- | --- | --- |
| 热点 SSID | `BearPi` | `D1_iot_wifi_ap/wifi_ap.c`、`D2_iot_wifi_sta_connect/wifi_sta_connect.c`、D3/D4/D5 主程序中的 `WifiConnect(...)` |
| 热点密码 | `sample1234` | 同上 |
| UDP 服务端地址 | `192.168.137.1:8888` | `D3_iot_udp_client/udp_client_demo.c` |
| TCP 监听端口 | `8888` | `D4_iot_tcp_server/tcp_server_demo.c` 中的 `_PROT_` |
| MQTT Broker | `192.168.137.1:1883` | `D5_iot_mqtt/iot_mqtt.c` 中的 `NetworkConnect(...)` |
| MQTT 主题 | 订阅 `substopic`，发布 `pubtopic` | `D5_iot_mqtt/iot_mqtt.c` |

测试前请确保开发板与电脑（或手机热点）处于同一局域网，并确认电脑防火墙允许 SocketTool / Mosquitto 的对应端口。

## 任务 3 的 MQTT 测试提示

1. 启动 Mosquitto，确认 `mosquitto.conf` 已开启监听并允许匿名访问（仅用于本地实验）。
2. 将 `D5_iot_mqtt/iot_mqtt.c` 中的 Broker 地址改为运行 Mosquitto 的电脑局域网 IP。
3. 打开 Paho，连接 `tcp://<电脑IP>:1883`，订阅 `pubtopic`。
4. 复位开发板，Paho 应收到 `message number N`。
5. 向 `substopic` 发布消息，开发板串口应打印 `Message arrived on topic substopic: ...`。

## 说明

- 代码基于 BearPi-HM_Nano 官方 WiFi / Socket / MQTT 示例整理，原文件头保留 Apache License 2.0 声明。
- 仓库中的密码、IP 与主题均为实验示例，请勿直接用于真实或公网环境。
