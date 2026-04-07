---
name: transbigdata-getdata
description: "使用 TransBigData 获取公共交通和地理数据。适用于获取公交/地铁线路及站点坐标、下载行政区划边界、计算公共交通等时圈等任务。Use when the user needs to fetch bus or metro route data, download administrative boundary GeoJSON, compute transit isochrones, or acquire geographic reference data using TransBigData."
---

# TransBigData 数据获取

## 安装

```bash
pip install transbigdata
```

## API 密钥配置

```python
import transbigdata as tbd

# 高德: 行政区划、等时圈 → https://lbs.amap.com 注册获取 Web服务 API Key
# Mapbox: 底图、驾车/步行等时圈
tbd.set_mapboxtoken('your_mapbox_token')
```

## 核心函数

### 获取公交数据 — `getbusdata()`

```python
line, stop = tbd.getbusdata(
    city='深圳',
    keywords=['M433'],
    accurate=True,       # False=模糊匹配多条线路
    timeout=20
)
# line: 线路 GeoDataFrame (WGS84), stop: 站点 GeoDataFrame (WGS84)
assert len(line) > 0, "未获取到线路数据，请检查城市名和关键词"
```

### 获取行政区划 — `getadmin()`

```python
admin, districts = tbd.getadmin(
    keyword='深圳',              # 或行政代码 '440300'
    ak='your_amap_key',
    subdistricts=True,
    timeout=20
)
# admin: 行政区边界 GeoDataFrame, districts: 下级区划 DataFrame
```

### 等时圈分析

```python
# 高德: 公交可达范围（中国城市）
isochrone = tbd.get_isochrone_amap(
    lon=114.05, lat=22.55,
    reachtime=30,              # 分钟
    ak='your_amap_key',
    mode=2,                    # 0=公交, 1=地铁, 2=公交+地铁
    timeout=20
)

# Mapbox: 驾车/步行/骑行
tbd.set_mapboxtoken('your_mapbox_token')
isochrone = tbd.get_isochrone_mapbox(
    lon=114.05, lat=22.55,
    reachtime=15,
    mode='driving',            # 'driving', 'walking', 'cycling'
    timeout=20
)
```

## 完整示例

详见 [examples.md](examples.md) — 包含公交线路可视化和多级等时圈分析的完整代码。

> **提示**: API 调用有频率限制，批量获取时建议缓存结果并添加 `time.sleep(0.5)` 延时。

## 参考文档

完整 API 文档: https://transbigdata.readthedocs.io/en/latest/getbusdata.html
