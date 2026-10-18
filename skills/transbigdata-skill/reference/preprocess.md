# 数据预处理功能

## 数据质量评估

### `data_summary(data, col, show_sample_duration=False, roundnum=4)`
输出数据记录数、车辆/设备数、时间范围、采样间隔分布。`col=['id', 'time']`。

### `sample_duration(data, col)`
计算每条记录与前一条的时间间隔，返回包含 `duration` 列的 DataFrame（秒）。

## 数据过滤

### `clean_outofbounds(data, bounds, col)`
矩形边界过滤。`bounds=[lon_min, lat_min, lon_max, lat_max]`，`col=['lon', 'lat']`。

### `clean_outofshape(data, shape, col, accuracy=500)`
多边形边界过滤。`shape` 为 GeoDataFrame。

## ID 重编号

### `id_reindex(data, col, timegap=7200, timecol, new=False, suffix='_new')`
时间间隔超过 `timegap`（秒）时分配新ID。

### `id_reindex_disgap(data, col, disgap=1000, suffix='_new')`
距离间隔超过 `disgap`（米）时分配新ID。

## 完整示例

```python
import pandas as pd
import transbigdata as tbd

data = pd.read_csv('gps_data.csv')
data['Time'] = pd.to_datetime(data['Time'])

# 质量检查
tbd.data_summary(data, col=['VehicleNum', 'Time'])

# 采样间隔
data = tbd.sample_duration(data, col=['VehicleNum', 'Time'])

# 边界过滤（bounds 必须是 WGS84，顺序 [lon_min, lat_min, lon_max, lat_max]）
bounds = [113.75, 22.4, 114.62, 22.86]
n0 = len(data)
data = tbd.clean_outofbounds(data, bounds=bounds, col=['Lng', 'Lat'])
print(f"边界过滤删除 {n0 - len(data)} 行（{(n0 - len(data)) / n0:.1%}）")
assert len(data) > 0, "过滤后为空：检查 bounds 顺序或坐标系"

# ID重编号（默认新增 VehicleNum_new 列；suffix=False 时覆盖原列）
data = tbd.id_reindex(data, col='VehicleNum', timegap=3600, timecol='Time')
assert data['VehicleNum_new'].nunique() >= data['VehicleNum'].nunique()
```

## 使用建议

- 先 `data_summary` 了解数据质量，再决定清洗策略
- 边界过滤: 先矩形快速过滤，再多边形精确过滤
- ID重编号: 出租车用时间间隔(2h)，手机信令用距离间隔
- `id_reindex` 会按新 ID 和 时间重新排序；需要保留原顺序时先加一列行号
