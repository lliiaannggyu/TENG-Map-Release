# 腕图 TENG Map

Wear OS 手表上的离线地图与导航应用。**本仓库只发布安装包，不包含源码。**

## 下载

最新版本见 [Releases](https://github.com/lliiaannggyu/TENG-Map-Release/releases/latest)，直接下载 `TengMap-x.y.z.apk`。

## 安装

```bash
adb install -r TengMap-2.9.0.apk
```

手表开了「通过 WLAN 调试」的话，`adb connect <手表IP>:5555` 之后同样可以装。

## 说明

- 适用 Android 8.0（API 26）及以上的 Wear OS 设备
- 首次启动需要激活码
- 离线地图需在应用内下载对应区域的数据包
- 设置里可在「经典 / 极光 / 谷歌」三套界面之间切换

## 3D 地图

底部「3D」按钮进入三维视图。由 [MapLibre Native](https://maplibre.org/) 渲染，不是把平面图倾斜：

- 建筑按 OSM 里的真实 `height` 挤出，8 m 的小楼和 300 m 的塔同比例
- 地面按 DEM 高程起伏，坡地城市（重庆、香港）能看出高差
- 双指上下滑调俯仰（0°–60°），左右扭转向，单指平移，捏合缩放
- **需要联网**：三维瓦片是现取的；断网或设备 GL 起不来时自动退回平面地图

### 数据来源

- 建筑、道路、水系：© [OpenStreetMap](https://www.openstreetmap.org/) 贡献者，ODbL，经 VersaTiles 公共实例分发
- 高程：© [Mapzen](https://www.mapzen.com/) / AWS Open Data Terrain Tiles（Terrarium 编码）

## 体积

约 28 MB，其中 25 MB 是两种 ABI 的 `libmaplibre.so`。手表存储紧张的话可以只用 arm64 版自行重打包。
