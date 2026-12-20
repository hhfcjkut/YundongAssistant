# 通用接口

以下为客户端内部通用接口的签名抽象，不包含服务端协议、地址、签名或凭证。

## 坐标与路线

```java
// Coord
double[] toGcj(double lat, double lng, String from);
double[] fromGcj(double lat, double lng, String to);

// RoutePlanner
double distance(...);
double length(List<double[]> points);
List<double[]> planAuto(...);
List<double[]> planDrawing(...);
double[] pointAt(...);

// RouteStore
List<String> list();
List<double[]> load(String name);
void save(String name, List<double[]> points);
void remove(String name);
```

## 路网吸附与轨迹平滑

```java
// RoadSnap
... planCircle(...);
... planLoop(...);
... planTwo(...);
List<double[]> snap(...);

// RouteHumanizer
List<double[]> humanize(List<double[]> points, ...);
```

## 图表 `ChartView`

```java
void init(...);
void setData(...);
void clearData();
```

## 参数存储 `RunConfig`

```java
static RunConfig load(Context ctx);
void save(Context ctx);
void normalize();
String paceString(double ...);
double strideMeters();
```
