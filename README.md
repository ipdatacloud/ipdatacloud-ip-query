# IP 地址查询 · IP数据云

基于 **IP数据云** IP归属地查询的免费查询API接口。输入 IPv4 / IPv6 地址，即可查看该 IP 的大洲、国家、省市、运营商、经纬度、时区等归属地数据。接口免 API Key，打开即可查询。

**免费IP归属地查询API在线试用：https://ipdatacloud.github.io/ipdatacloud-ip-query/**

[访问 IP数据云官网](https://www.ipdatacloud.com/?utm-source=github\&utm-keyword=?5756)

## 一、这个仓库是什么

一个**打开就能用的API查询工具**，不是 SDK，也不是需要构建的前端工程。

- **免 Key**：查询走免费接口 `https://app.ipdatacloud.com/v2/mcp_query?source=githup&ip=xxx.xxx.xxx.xxx`，用 `source` 标识来源，不需要注册或申请 Key。
- **面向开发者**：既能快速查一个 IP 的归属地，也可作为接入接口的最小调用参照，页内附 cURL / JavaScript / Python 三种示例与一键复制。
- **数据边界**：IP 归属地是网络注册与路由层面的推断结果，不代表设备物理位置；区域编码、海拔、气象站、时区等字段为区域级参考值。
- **零构建**：`IP地址在线查询API` 内联了全部 HTML / CSS / JavaScript，可直接托管在任意静态站点。

## 二、IP地址在线查询API功能

| 区域     | 说明                                                                                                 |
| -------- | ---------------------------------------------------------------------------------------------------- |
| 查询框   | 支持 IPv4 / IPv6，输入时实时提示格式是否正确；提供示例 IP 一键填入                                   |
| 查询结果 | 成功时IP、版本、归属地、经纬度、状态码等IP数据 |
| 字段说明 | 接口字段的类型、含义与示例值                                     |
| 示例代码 | cURL / JavaScript / Python 三种 GET 调用示例，附 POST 等价写法，支持一键复制                         |

结果区覆盖四种状态，全部由真实查询流程驱动，无需手动切换：

| 状态   | 触发条件                                                         | 展示内容                               |
| ------ | ---------------------------------------------------------------- | -------------------------------------- |
| 空态   | 页面初始加载、尚未发起查询                                       | 引导插画与使用提示                     |
| 加载态 | 已提交合法 IP，等待接口响应                                      | 加载提示与字段骨架屏                   |
| 成功态 | 接口返回`code` 为 0 且 `data` 为对象                             | 概览条、非空字段分组卡、响应 JSON      |
| 错误态 | IP 格式不合法、接口返回失败状态码、HTTP 错误、请求超时或网络异常 | 错误标题、接口`msg` 原文与对应排查建议 |

*错误态依据 `msg` 内容区分「参数绑定失败」「source 不合法」「IP 格式错误」等情况，给出不同的排查提示。*

## 三、运行

### 直接打开

双击 `IP地址在线查询API` 即可直接查询。`file://` 协议下浏览器同源策略可能阻止跨域请求，**查询功能建议用下面两种方式**。

### 本地静态服务器

```bash
cd ipdatacloud-ip-query
python -m http.server 8080
```

访问 `http://localhost:8080`。不需要 `npm install`，没有构建步骤。

### 静态站点 / GitHub Pages

纯静态页面，可部署到任意静态托管或 GitHub Pages（`Settings` → `Pages` → `Deploy from a branch` → 选择 `main` / `/root`）。接口为 HTTPS 地址，页面部署在 HTTPS 站点时可直接发起跨域请求，无需额外配置代理。

## 四、接口

完整接口规格——请求路径、参数表、19 个返回字段、错误响应、跨域与限频约束、cURL / JavaScript / Python 最小调用——见 [API.md](API.md)。

这里把接口参数集中在 `IP地址在线查询API` 底部 `<script>` 的 `API_CONFIG`：

```js
const API_CONFIG = {
  endpoint: 'https://app.ipdatacloud.com/v2/mcp_query',
  source: 'githup',
  ip: 8.8.8.8
  timeoutMs: 8000
};
```

| 配置项      | 作用                                         |
| ----------- | -------------------------------------------- |
| `endpoint`  | 接口完整地址，请求与示例代码均以此为基准     |
| `source`    | 请求来源标识，本仓库固定`githup`             |
| `timeoutMs` | 请求超时（毫秒），超时后自动中断并进入错误态 |

用 `URLSearchParams` 把 `ip` 与 `source` 拼成查询字符串，以 GET 发起请求；响应以 `code` 判定成功（0 成功、非 0 失败），失败时直接展示 `msg`；`data` 为 `null` 时按缺省兜底。渲染时跳过空字符串字段，结果卡、字段说明表与响应 JSON 折叠区均不展示空值。官网跳转链接另有统一配置常量 `OFFICIAL_SITE`，顶部标签与页脚都读取它。

## 五、字段口径

`data` 返回固定字段，值均为字符串。部分字段返回空字符串是数据覆盖范围的正常结果，`code` 仍为 0，不代表接口错误；`district`、`street`、`country_english`、`area_code`、`elevation`、`weather_station`、`city_code` 在多数 IP 上为空。

需要区县、街道等更细字段与更高定位精度时，可在 [IP数据云官网](https://www.ipdatacloud.com/?utm-source=github\&utm-keyword=?5756) 查看商业接口与套餐。

## 六、限制与注意事项

1. **协议**：接口为 HTTPS 地址，可直接调用，无需代理转发。
2. **跨域**：响应携带 `Access-Control-Allow-Origin: *`，`OPTIONS` 预检返回 204；GET 为简单请求可直接读取，POST JSON 在浏览器内会触发预检，请改用 GET 或由服务端转发。
3. **`source` 取值**：固定使用 `githup`，填写其他值接口直接返回错误。
4. **限频**：调用频率按接口配额控制，高频调用请自行加节流与重试策略。
5. **数据精度**：归属地、经纬度、海拔、气象站、时区等均为区域级推断或参考值，不代表设备物理位置，不适用于精确定位场景。
6. **接口地址**：`API_CONFIG.endpoint` 是接口唯一配置点，替换地址后请求参数、字段渲染与四态逻辑均无需改动。

## 七、相关链接

- 授权说明 [LICENSE.md](LICENSE.md)
- 接口文档 [API.md](API.md)
- 带 API Key 的商业接口（六类产品字段、城市 / 区县 / 街道三级定位）[ipdatacloud-api 仓库](https://github.com/ipdatacloud/ipdatacloud-api)
- 离线库形态 [ipdatacloud-offline 仓库](https://github.com/ipdatacloud/ipdatacloud-offline)
- [IP数据云官网](https://www.ipdatacloud.com/?utm-source=github\&utm-keyword=?5756)

## 版权与商标

© 2026 江苏舍恩伯格信息科技有限公司 · IP数据云

「IP数据云」名称与商标归权利人所有，不随本接口代码授权使用。本接口查询结果由 IP数据云 自有数据提供，不含第三方数据依赖。代码许可、数据授权边界与安全报告渠道见 [LICENSE.md](LICENSE.md)。

