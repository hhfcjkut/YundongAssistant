# 数据模型

## `Coord`（坐标转换）

支持的坐标系：

- `WGS84`
- `GCJ02`
- `BD09`

主要方法：

```java
Coord.normalize(...)
Coord.toGcj(...)
Coord.fromGcj(...)
Coord.wgs2gcj(...)
Coord.gcj2wgs(...)
Coord.gcj2bd(...)
Coord.bd2gcj(...)
```

## `RunConfig`（跑步配置）

保存于本地 `SharedPreferences`，字段包括：

| 字段 | 说明 |
| --- | --- |
| `coordSystem` | 坐标系 |
| `accuracy`、`altitude`、`heading`、`battery` | 定位/设备状态参数 |
| `accX/accY/accZ`、`gyroX/gyroY/gyroZ`、`magX/magY/magZ` | 传感器数值 |
| `heartRate`、`heartbeatEnabled`、`heartbeatSec`、`heartbeatLog` | 心率相关配置 |
| `autoFace`、`faceIntervalSec`、`facePhotoPath` | 人脸相关配置 |
| `humanize`、`humanizeAmp` | 轨迹平滑配置 |
| `fluct`、`FLUCT_KEYS` | 波动参数 |

方法：`load`、`save`、`normalize`、`paceString`、`strideMeters`、`getFluct`、`setFluct`、`hasStart`。

## `RouteStore`（路线存储）

- 本地保存多条路线，支持列表、选择、读取、删除。
- 方法示例：`list`、`load`、`save`、`remove`、`selected`、`setSelected`、`toJson`。

## `RunPolicy`（规则摘要）

从服务端规则解析出的只读配置字段，例如：

- 距离/时长：`maxRunTime`、`dayGoal`
- 打卡点：`fenceCount`、`fenceNames`、`faceCheckPointMin/Max`
- 人脸配置：`faceEnable`、`faceCheckValidTime`、`faceType`

仅描述结构，不包含解析代码和真实数据。
