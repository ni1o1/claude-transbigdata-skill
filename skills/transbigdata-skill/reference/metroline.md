# 公交地铁网络功能

`pip install transbigdata networkx geopandas`

## 地铁网络建模

### `metro_network(line, stop, transfertime=5)`
构建地铁网络图。`line` 需含 `linename, speed, stoptime`。返回 NetworkX 图。

### `get_shortest_path(G, stop, ostation, dstation)`
最短路径查询，返回站点名列表。

### `get_k_shortest_paths(G, stop, ostation, dstation, k=3)`
K条最短路径。

### `get_path_traveltime(G, path)`
路径耗时（分钟）。

### `split_subwayline(line, stop)`
按站点分割地铁线路为线段。

## 公交 GPS 处理

### `busgps_arriveinfo(bus_gps, line, stop, col, stopbuffer=200, mintime=300)`
从公交GPS识别到站/离站时间。`col=['id', 'time', 'lon', 'lat']`。

### `busgps_onewaytime(arrive_info, start, end, col)`
计算单程运行时间。

## 完整示例

```python
import geopandas as gpd
import transbigdata as tbd

# 构建网络
line = gpd.read_file('metro_lines.shp')
stop = gpd.read_file('metro_stops.shp')
G = tbd.metro_network(line, stop, transfertime=5)

# 查询路径
path = tbd.get_shortest_path(G, stop, ostation='福田', dstation='罗湖')
assert len(path) > 0, "未找到路径：检查站名是否与 stop 表一致"
time = tbd.get_path_traveltime(G, path)
assert time == time, "耗时为 NaN：检查线路 speed/stoptime 字段"
print(f"路径: {' → '.join(path)}，耗时 {time:.1f} 分钟")

# 多条路径
paths = tbd.get_k_shortest_paths(G, stop, ostation='福田', dstation='罗湖', k=3)
for i, p in enumerate(paths, 1):
    t = tbd.get_path_traveltime(G, p)
    print(f"方案{i}: {' → '.join(p)}，{t:.1f} 分钟")
```

## 使用建议

- `transfertime` 通常 3-5 分钟
- `stopbuffer` 根据站点密度调整，通常 100-200 米
- 可用 `getbusdata()` 获取公交线路站点数据
- `line` 必须含 `linename, speed, stoptime`；缺字段时先补齐再建网
