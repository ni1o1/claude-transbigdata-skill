# 数据获取功能

## API 密钥配置

```python
import os
import transbigdata as tbd

# 密钥从环境变量读取，不要写死在代码里
# 高德: https://lbs.amap.com 注册获取 Web服务 API Key
# Mapbox: https://www.mapbox.com 注册获取 token
tbd.set_mapboxtoken(os.environ['MAPBOX_TOKEN'])
```

## 核心函数

### `getbusdata(city, keywords, accurate=True, timeout=20)`
获取公交线路和站点数据（WGS84），返回 `(line, stop)`。

```python
line, stop = tbd.getbusdata(city='深圳', keywords=['M433'], accurate=True)
line, stop = tbd.getbusdata(city='深圳', keywords=['M433', '1', '地铁1号线'], accurate=False)
```

### `getadmin(keyword, ak, jscode=None, subdistricts=True, timeout=20)`
获取行政区划边界（WGS84），返回 `(admin, districts)`。

```python
admin, districts = tbd.getadmin(keyword='深圳', ak='your_amap_key', subdistricts=True)
admin, districts = tbd.getadmin(keyword='440300', ak='your_amap_key')  # 按行政代码
```

### `get_isochrone_amap(lon, lat, reachtime, ak, mode=2, timeout=20)`
高德等时圈（公交可达范围）。`mode`: 0=公交, 1=地铁, 2=公交+地铁。返回 GeoDataFrame。

### `get_isochrone_mapbox(lon, lat, reachtime, mode='driving', timeout=20)`
Mapbox等时圈。`mode`: `driving`, `walking`, `cycling`。需先 `set_mapboxtoken()`。

## 完整示例

```python
import matplotlib.pyplot as plt
import transbigdata as tbd

# 获取公交线路
line, stop = tbd.getbusdata(city='深圳', keywords=['地铁1号线'], accurate=True)
assert len(line) > 0 and len(stop) > 0, "未获取到线路/站点：检查城市名与关键词"
assert line.crs is None or line.crs.to_epsg() == 4326, "返回坐标应为 WGS84"

fig, ax = plt.subplots(figsize=(12, 8))
bounds = line.total_bounds
bounds = [bounds[0]-0.05, bounds[1]-0.05, bounds[2]+0.05, bounds[3]+0.05]
tbd.plot_map(plt, bounds, zoom=12, style=4)
line.plot(ax=ax, color='blue', linewidth=3)
stop.plot(ax=ax, color='red', markersize=50)
plt.show()

# 等时圈分析
iso_15 = tbd.get_isochrone_amap(114.05, 22.55, 15, ak='your_key', mode=2)
iso_30 = tbd.get_isochrone_amap(114.05, 22.55, 30, ak='your_key', mode=2)
```

## 使用建议

- `accurate=True` 精确匹配，`False` 模糊匹配
- 建议缓存获取的数据，避免重复请求
- 注意 API 调用频率限制，批量获取时添加延时
- `getbusdata` / `getadmin` 返回 WGS84；`get_isochrone_amap` 结果要与 WGS84 图层叠加时先核对坐标系
