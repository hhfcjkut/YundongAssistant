# 界面分工

| 页面 | 职责 |
| --- | --- |
| `MainActivity` | 首页；登录状态与功能入口 |
| `AccountInfoActivity` | 账号信息展示与导入 |
| `QrLoginActivity` | 扫码登录 |
| `PasswordLoginActivity` | 密码登录 |
| `FeatureActivity` | 功能主页面：路线选择、参数入口、开始/停止、数据图表 |
| `DrawActivity` | 在地图上绘制/保存路线 |
| `ParamsActivity` | 跑步参数表单与保存 |
| `FaceContractActivity` | 人脸相关页面 |
| `GeeTestActivity` | 验证码页面 |

## 界面组件

- `ChartView`：折线图/网格/坐标轴绘制，支持多条曲线与单位。
- `MapWebView`：地图 WebView 容器。
- `TileFetch`：地图瓦片读取与本地缓存。
