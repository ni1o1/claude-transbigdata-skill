# 栅格化功能

## 前置条件：统一到 WGS84

`area_to_params` 的 bounds 是 WGS84，`GPS_to_grid` 不会检查输入坐标系。
高德/腾讯（GCJ-02）或百度（BD-09）数据必须先按 `coordinates.md` 转成 WGS84，再进入本节。

## 三种栅格，返回形状不同

- **rect**：默认，矩形；`GPS_to_grid` 返回 `(LONCOL, LATCOL)` 两列
- **hexa**：六边形；返回 `(H1, H2, H3)` 三列
- **tri**：三角形；返回 `(H1, H2, H3)` 三列

聚合时必须按对应列 groupby；不能假设所有方法都返回两列。

## 核心函数

### `area_to_params(location, accuracy=500, method='rect')`
根据研究区域生成栅格参数。
- `location`: `[lon_min, lat_min, lon_max, lat_max]`（WGS84）或 GeoDataFrame
- `accuracy`: 栅格边长，单位是**米**；内部会换算成经纬度步长
- 返回栅格参数字典

```python
params = tbd.area_to_params(bounds, accuracy=500)
params = tbd.area_to_params(gdf, accuracy=500, method='rect')
```

### `area_to_grid(location, accuracy=500, method='rect')`
生成栅格 GeoDataFrame，返回 `(grid, params)`。用于出图，也用于取得有效栅格索引范围。

```python
grid, params = tbd.area_to_grid(bounds, accuracy=500, method='rect')
grid, params = tbd.area_to_grid(gdf, accuracy=500, method='hexa')
```

### `GPS_to_grid(lon, lat, params)`
将经纬度映射到栅格 ID。`rect` 返回两列，`hexa`/`tri` 返回三列。

**越界点不会变成 `NaN`**：会得到负索引或超出网格范围的索引。必须用 `grid` 的索引范围显式检查，不能只查空值。

```python
data['LONCOL'], data['LATCOL'] = tbd.GPS_to_grid(data['lon'], data['lat'], params)
```

### `grid_to_centre(gridid, params)`
根据栅格 ID 获取中心坐标，返回 `(lon, lat)`。

```python
data['HBLON'], data['HBLAT'] = tbd.grid_to_centre([data['LONCOL'], data['LATCOL']], params)
```

### `grid_to_polygon(gridid, params)`
根据栅格 ID 生成几何多边形；传入的列数必须与 `GPS_to_grid` 返回的一致。

```python
data['geometry'] = tbd.grid_to_polygon([data['LONCOL'], data['LATCOL']], params)
gdf = gpd.GeoDataFrame(data, geometry='geometry', crs='EPSG:4326')
```

### `grid_to_area(grid_data, area_gdf, params)`
将栅格数据映射到行政区域等地理多边形。

### `grid_params_optimize(data, initialparams, col, optmethod='centerdist', sample=0)`
优化栅格参数。
- 参数名是 `initialparams`（不是 `params`），优化方法是 `optmethod`（不是 `method`）
- `optmethod`: `centerdist`（最小化到中心距离）、`gini`（分布均匀性）、`gridscount`（栅格数量）
- `sample` 是抽样后的**行数**（整数），不是比例；`sample=0` 表示不抽样。超过 50 万行时传 `sample=int(len(data) * 0.01)`

## Geohash 编码

```python
# 编码（precision: 6≈1.2km, 7≈150m, 8≈38m）
data['geohash'] = tbd.geohash_encode(data['lon'], data['lat'], precision=6)

# 解码
data['lon'], data['lat'] = tbd.geohash_decode(data['geohash'])

# 生成栅格几何
data['geometry'] = tbd.geohash_togrid(data['geohash'])
```

## 完整示例（rect，含验证）

```python
import pandas as pd
import geopandas as gpd
import transbigdata as tbd

# 1. 坐标已确认是 WGS84
data = pd.read_csv('gps.csv')
bounds = [113.75, 22.4, 114.62, 22.86]

# 2. 生成栅格；用 area_to_grid 同时拿到有效索引范围
grid, params = tbd.area_to_grid(bounds, accuracy=500, method='rect')

# 3. 映射
data['LONCOL'], data['LATCOL'] = tbd.GPS_to_grid(data['lon'], data['lat'], params)

# 4. 越界检查：越界点是负索引/超大索引，不是 NaN
outside = (~data['LONCOL'].between(grid['LONCOL'].min(), grid['LONCOL'].max()) |
           ~data['LATCOL'].between(grid['LATCOL'].min(), grid['LATCOL'].max()))
assert not outside.any(), f"{outside.sum()} 个点在研究区栅格外，先 clean_outofbounds"

# 5. 聚合；总数必须守恒
grid_count = data.groupby(['LONCOL', 'LATCOL']).size().reset_index(name='count')
assert grid_count['count'].sum() == len(data), "聚合丢失了记录"

# 6. 出图
grid_count['geometry'] = tbd.grid_to_polygon(
    [grid_count['LONCOL'], grid_count['LATCOL']], params)
gdf = gpd.GeoDataFrame(grid_count, geometry='geometry', crs='EPSG:4326')
gdf.plot(column='count', cmap='YlOrRd', legend=True)
```

## 六边形示例（三列 ID）

```python
params = tbd.area_to_params(bounds, accuracy=500, method='hexa')
data['H1'], data['H2'], data['H3'] = tbd.GPS_to_grid(data['lon'], data['lat'], params)

agg = data.groupby(['H1', 'H2', 'H3']).size().reset_index(name='count')
assert agg['count'].sum() == len(data), "聚合丢失了记录"

agg['geometry'] = tbd.grid_to_polygon([agg['H1'], agg['H2'], agg['H3']], params)
gdf = gpd.GeoDataFrame(agg, geometry='geometry', crs='EPSG:4326')
```

## 使用建议

- **500 米**：城市交通/出租车/共享单车热点（默认推荐）
- **1 公里**：区域宏观分析、跨城市比较
- 优先矩形栅格 `method='rect'`；需要各向同性邻域时再用六边形
- 超过 50 万行：先抽样优化参数，再处理全量
