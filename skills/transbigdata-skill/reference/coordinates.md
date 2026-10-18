# 坐标转换功能

## 先判来源，再转换

| 来源 | 坐标系 | 处理 |
|------|--------|------|
| GPS 设备、OpenStreetMap、原始轨迹 | WGS84 | 不需要转换 |
| 高德、腾讯 | GCJ-02（火星坐标） | `gcj02towgs84` |
| 百度网页/API | BD-09 | `bd09towgs84` |
| 百度墨卡托 | BD-09MC | `bd09mctobd09` → `bd09towgs84` |

**顺序**：先转成 WGS84，再做栅格化、距离计算或与其他图层叠加。

## 转换函数

```python
import transbigdata as tbd

# WGS84 ↔ GCJ02
lon_gcj, lat_gcj = tbd.wgs84togcj02(lon, lat)
lon_wgs, lat_wgs = tbd.gcj02towgs84(lon, lat)

# WGS84 ↔ BD09
lon_bd, lat_bd = tbd.wgs84tobd09(lon, lat)
lon_wgs, lat_wgs = tbd.bd09towgs84(lon, lat)

# GCJ02 ↔ BD09
lon_bd, lat_bd = tbd.gcj02tobd09(lon, lat)
lon_gcj, lat_gcj = tbd.bd09togcj02(lon, lat)

# BD09MC → BD09
lon_bd, lat_bd = tbd.bd09mctobd09(x, y)
```

函数支持 pandas Series，可直接批量转换：

```python
# 保留原始列，便于追溯；不要直接覆盖
data['lon_wgs'], data['lat_wgs'] = tbd.gcj02towgs84(data['lon'], data['lat'])
```

## GeoDataFrame 批量转换

```python
gdf_wgs84 = tbd.transform_shape(gdf_gcj02, method=tbd.gcj02towgs84)
```

## 完成判据

```python
shift = tbd.getdistance(data['lon'], data['lat'],
                        data['lon_wgs'], data['lat_wgs'])
assert shift.between(10, 5000).mean() > 0.9, "偏移异常：检查来源或转换方向"
```

- 中位偏移接近 0：数据可能本来就是 WGS84，或转换没有真正生效
- 偏移超过 5 公里：转换方向反了，或来源判断错了
- 参考量级：深圳 GCJ-02 → WGS84 约 600 米；BD-09 → WGS84 约 1200 米

## 三条陷阱

1. **境外坐标不要用**：这些函数没有“是否在中国境内”的保护，对境外坐标调用也会平移数公里。
2. **只转一次**：对已转换的数据再转一次会再偏移数百米；`gcj02towgs84` 是近似逆变换，来回转换有米级残差。
3. **不要半转半不转**：同一个分析里所有图层必须使用同一 CRS；先统一坐标系，再栅格化。

## 距离计算

```python
# WGS84 坐标下两点球面距离（米）
distance = tbd.getdistance(lon1, lat1, lon2, lat2)

# 向量化
data['distance'] = tbd.getdistance(data['slon'], data['slat'], data['elon'], data['elat'])
```
