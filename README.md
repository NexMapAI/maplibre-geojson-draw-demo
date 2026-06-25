# MapLibre GeoJSON Draw Demo

一个坐标录入弹窗 demo：用 MapLibre GL JS 展示地图，用 TerraDraw 绘制点、线、面，并实时导出 GeoJSON。

## Run

```bash
npm run dev
```

然后打开：

```text
http://127.0.0.1:5173/
```

也可以直接用任意静态服务器托管本目录。

## Notes

- MapLibre GL JS 版本固定为 `5.19.0`。
- TerraDraw 控件版本固定为 `@watergis/maplibre-gl-terradraw@1.13.2`。
- 页面通过 CDN 加载依赖，不需要本地安装包。
