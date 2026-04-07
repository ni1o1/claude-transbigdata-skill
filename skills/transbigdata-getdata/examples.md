# TransBigData 数据获取 — 完整示例

## 公交线路可视化

```python
import matplotlib.pyplot as plt
import transbigdata as tbd

line, stop = tbd.getbusdata(city='深圳', keywords=['地铁1号线'], accurate=True)
assert len(line) > 0, "API返回空结果，请检查网络连接和关键词"

fig, ax = plt.subplots(figsize=(12, 8))
bounds = line.total_bounds
bounds = [bounds[0]-0.05, bounds[1]-0.05, bounds[2]+0.05, bounds[3]+0.05]
tbd.plot_map(plt, bounds, zoom=12, style=4)
line.plot(ax=ax, color='blue', linewidth=3, label='线路')
stop.plot(ax=ax, color='red', markersize=50, label='站点')
plt.legend()
plt.title('深圳地铁1号线')
plt.show()
```

## 多级等时圈分析

```python
import matplotlib.pyplot as plt
import transbigdata as tbd

center_lon, center_lat = 114.05, 22.55  # 福田CBD

iso_15 = tbd.get_isochrone_amap(center_lon, center_lat, 15, ak='your_key', mode=2)
iso_30 = tbd.get_isochrone_amap(center_lon, center_lat, 30, ak='your_key', mode=2)
iso_45 = tbd.get_isochrone_amap(center_lon, center_lat, 45, ak='your_key', mode=2)

fig, ax = plt.subplots(figsize=(12, 10))
bounds = iso_45.total_bounds
bounds = [bounds[0]-0.05, bounds[1]-0.05, bounds[2]+0.05, bounds[3]+0.05]
tbd.plot_map(plt, bounds, zoom=11, style=4)
for iso, color, label in [(iso_45, 'blue', '45min'), (iso_30, 'green', '30min'), (iso_15, 'red', '15min')]:
    iso.plot(ax=ax, alpha=0.4, color=color, label=label)
ax.scatter([center_lon], [center_lat], c='black', s=100, zorder=5, label='起点')
plt.legend()
plt.title('公交等时圈分析')
plt.show()
```
