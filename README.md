# Actions-OpenWrt
[](https://github.com/P3TERX/Actions-OpenWrt/blob/master/LICENSE)
![GitHub 星标](https://img.shields.io/github/stars/P3TERX/Actions-OpenWrt.svg?style=flat-square&label=星标&logo=github)
![GitHub 复刻](https://img.shields.io/github/forks/P3TERX/Actions-OpenWrt.svg?style=flat-square&label=复刻&logo=github)
一个使用 GitHub Actions 编译 OpenWrt 的模板

## 固件说明

### HinLink - H29K 固件编译

[![LEDE-HinLink_H29K-Builder](https://github.com/aaaol/OpenWrt/actions/workflows/LEDE-HinLink_H29K-Builder.yml/badge.svg)](https://github.com/aaaol/OpenWrt/actions/workflows/LEDE-HinLink_H29K-Builder.yml)

🌐 管理地址: 192.168.1.1

👤 用户名: root

🔒 密码: password

📒 WIFI：H29K

📒 密码：987654321

> ⚠️ 以上为固件初始凭据，刷入后请第一时间在「系统 → 管理权」中修改后台密码，并建议更换 WiFi 密码。

### 内置组件

| 分类 | 组件 |
| --- | --- |
| 容器 Docker | dockerd、docker CLI、luci-app-dockerman（Web 管理）、ttyd（Web 终端）、fuse-overlayfs（overlay 存储）；containerd/runc/tini 由依赖自动补齐 |
| 代理 | Passwall（luci-app-passwall） |
| 4G/5G 拨号 | QModem、QModem 短信（quectel-CM-5G）；通用 QMI WWAN 驱动（kmod-usb-net-qmi-wwan） |
| 网盘同步 | rclone（webui + ng） |
| 流量加速 | Turbo ACC（BBR CCA + 流量分流） |
| 动态域名 | DDNS（阿里云 / DNSPod） |
| 基础工具 | 防火墙、opkg、文件传输、Argon 主题、htop、jq、curl、unzip |
| USB 上网卡 | QMI WWAN / CDC-Ether / MBIM / NCM / RNDIS / 华为 CDC-NCM |

### 编译与刷写提示

- 本工程基于 coolsnowwolf/lede master，目标设备 HinLink H29K（RK3528，AIC8800S 无线）。
- Docker 镜像默认存放在路由器内置存储，容器较多时建议把 Docker 数据目录迁移到外置存储（U 盘 / NVMe），避免写满 eMMC。
- RK3528 机型刷机需使用 H29K 专用 Loader（H29K-Boot-Loader.bin），在 Maskrom 模式下线刷，固件为解压后的 img。
- 主板版本（V1.3 / V5）不同，固件不可混刷。


## 致谢
- [Microsoft Azure](https://azure.microsoft.com)
- [GitHub Actions](https://github.com/features/actions)
- [OpenWrt](https://github.com/openwrt/openwrt)
- [coolsnowwolf/lede](https://github.com/coolsnowwolf/lede)
- [Mikubill/transfer](https://github.com/Mikubill/transfer)
- [softprops/action-gh-release](https://github.com/softprops/action-gh-release)
- [Mattraks/delete-workflow-runs](https://github.com/Mattraks/delete-workflow-runs)
- [dev-drprasad/delete-older-releases](https://github.com/dev-drprasad/delete-older-releases)
- [peter-evans/repository-dispatch](https://github.com/peter-evans/repository-dispatch)
- [FUjr/QModem](https://github.com/FUjr/QModem)
- [aaaol/OpenWrt](https://github.com/aaaol/OpenWrt)
## 许可证
[MIT](https://github.com/P3TERX/Actions-OpenWrt/blob/main/LICENSE) © [**P3TERX**](https://p3terx.com)
---
