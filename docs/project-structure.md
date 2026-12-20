# 项目结构

## 基本信息

| 项 | 值 |
| --- | --- |
| 包名 | `com.yundong.helper` |
| 应用名 | 运动助手 |
| 版本 | 0.12.0（versionCode 20） |
| 语言/平台 | Java / Android |
| DEX 数量 | 1 |

## 权限

- `android.permission.INTERNET`
- `android.permission.ACCESS_FINE_LOCATION`
- `android.permission.ACCESS_COARSE_LOCATION`

## 页面（Activities）

- `MainActivity`：首页
- `AccountInfoActivity`：账号信息
- `QrLoginActivity`：扫码登录
- `PasswordLoginActivity`：密码登录
- `FeatureActivity`：功能/跑步主页面
- `DrawActivity`：路线绘制
- `ParamsActivity`：参数设置
- `FaceContractActivity`：人脸相关页面
- `GeeTestActivity`：验证码页面

## 客户端结构（仅低危部分）

```text
com.yundong.helper
├── 页面层
│   ├── MainActivity / FeatureActivity
│   ├── AccountInfoActivity
│   ├── QrLoginActivity / PasswordLoginActivity
│   ├── DrawActivity / ParamsActivity
│   └── FaceContractActivity / GeeTestActivity
├── 路线与地图
│   ├── RoutePlanner      路线规划
│   ├── RoadSnap          路网吸附
│   ├── RouteHumanizer    轨迹平滑/拟人化
│   ├── RouteStore        路线保存与读取
│   ├── TileFetch         地图瓦片读取
│   ├── MapWebView        地图容器
│   └── ChartView         数据图表
├── 数据模型与配置
│   ├── Coord             坐标系转换
│   ├── RunConfig         跑步参数
│   └── RunPolicy         跑步规则（结构摘要）
└── 其它
    └── RunEngine         跑步执行引擎（仅列角色）
```

服务端协议、签名、设备指纹、登录态存储、检测/风控、人脸验证与提交细节不在公开范围。
