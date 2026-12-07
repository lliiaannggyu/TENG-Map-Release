# 腕图 TENG Map

Wear OS 手表上的离线地图与导航应用。**本仓库只发布安装包，不包含源码。**

## 下载

最新版本见 [Releases](https://github.com/lliiaannggyu/TENG-Map-Release/releases/latest)，直接下载 `TengMap-x.y.z.apk`。

## 安装

```bash
adb install -r TengMap-2.8.0.apk
```

手表开了「通过 WLAN 调试」的话，`adb connect <手表IP>:5555` 之后同样可以装。

## 说明

- 适用 Android 8.0（API 26）及以上的 Wear OS 设备
- 首次启动需要激活码
- 离线地图需在应用内下载对应区域的数据包
- **3D 建筑**：地图倾斜后建筑物会立起来，底部「3D」按钮切换，双指上下滑可连续调俯仰角
- 设置里可在「经典 / 极光 / 谷歌」三套界面之间切换
