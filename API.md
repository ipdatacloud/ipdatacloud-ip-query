# IP 归属地查询接口

IP数据云 免费 IP 归属地查询接口，输入单个 IPv4 / IPv6 地址，返回大洲、国家、省市、区县、街道、运营商、ASN、经纬度、时区等归属地数据。免 API Key，用 `source` 标识请求来源。

## 一、基本信息

| 项            | 内容                                                       |
| ------------ | -------------------------------------------------------- |
| 接口名称         | IP 归属地查询                                                 |
| 请求路径         | `/v2/mcp_query`                                          |
| 完整地址         | `https://app.ipdatacloud.com/v2/mcp_query`               |
| 请求方法         | `GET` 或 `POST`（POST 支持 form 与 json）                      |
| Content-Type | `application/json` 或 `application/x-www-form-urlencoded` |
| 返回格式         | JSON，UTF-8                                               |
| 鉴权           | 免 API Key，`source` 为请求来源标识                               |

## 二、请求参数

| 参数名      | 类型     | 必填 | 说明                                                |
| -------- | ------ | -- | ------------------------------------------------- |
| `ip`     | string | 是  | 待查询的 IPv4 / IPv6 地址                               |
| `source` | string | 是  | 请求来源，支持 `githup` 与 `mcp_service`；本仓库固定使用 `githup` |

### 2.1 参数示例

POST JSON：

```json
{
  "ip": "8.8.8.8",
  "source": "githup"
}
```

POST 表单：

```
ip=8.8.8.8&source=githup
```

浏览器内直接查时，把同样的两个参数拼成查询字符串即可：

```
https://app.ipdatacloud.com/v2/mcp_query?source=githup&ip=8.8.8.8
```

## 三、响应结构

统一外层结构：

| 字段     | 类型     | 说明                      |
| ------ | ------ | ----------------------- |
| `code` | int    | 业务状态码，`200` 为成功，其余为失败   |
| `msg`  | string | 提示信息                    |
| `data` | object | 查询结果，字段值均为字符串；失败时该字段不返回 |

业务结果一律以 `code` 判断，`200` 成功、其余失败，不依赖 HTTP 状态码分支。失败响应只返回 `code` 与 `msg` 两个字段，不含 `data`。

### 3.1 成功示例

以下为 `8.8.8.8` 的真实返回：

```json
{
  "code": 200,
  "msg": "success",
  "data": {
    "ip": "8.8.8.8",
    "continent": "北美洲",
    "country": "美国",
    "country_english": "",
    "country_code": "US",
    "province": "California",
    "city": "Mountain View",
    "district": "",
    "area_code": "",
    "isp": "谷歌",
    "longitude": "-122.083847",
    "latitude": "37.386051",
    "elevation": "",
    "weather_station": "",
    "zip_code": "95025",
    "city_code": "",
    "asn": "AS15169",
    "street": "",
    "time_zone": "America/Los_Angeles"
  }
}
```

### 3.2 data 字段说明

| 字段                | 类型     | 说明                   |
| ----------------- | ------ | -------------------- |
| `ip`              | string | 查询的 IP（已规范化）         |
| `continent`       | string | 大洲                   |
| `country`         | string | 国家（中文）               |
| `country_english` | string | 国家（英文）               |
| `country_code`    | string | 国家代码                 |
| `province`        | string | 省份 / 州               |
| `city`            | string | 城市                   |
| `district`        | string | 区县                   |
| `area_code`       | string | 行政区划代码               |
| `isp`             | string | 运营商                  |
| `longitude`       | string | 经度                   |
| `latitude`        | string | 纬度                   |
| `elevation`       | string | 海拔                   |
| `weather_station` | string | 气象站编号                |
| `zip_code`        | string | 邮编                   |
| `city_code`       | string | 电话区号                 |
| `asn`             | string | ASN 编号，返回值自带 `AS` 前缀 |
| `street`          | string | 街道                   |
| `time_zone`       | string | 时区                   |

`data` 固定返回 19 个字段，值均为字符串。`district`、`street` 等字段在部分 IP 上返回空字符串，属数据覆盖范围的正常结果，`code` 仍为 200，写入侧按需做兜底。

## 四、错误响应

| 场景               | `code` | `msg` 示例                                                                                  |
| ---------------- | ------ | ----------------------------------------------------------------------------------------- |
| 参数绑定失败（缺 `ip` 等） | 500    | `绑定参数失败: Key: 'queryReq.Ip' Error:Field validation for 'Ip' failed on the 'required' tag` |
| `source` 不合法     | 500    | `source 参数不合法，仅支持 githup 或 mcp_service`                                                   |
| IP 格式错误          | 500    | `请输入正确的ip`                                                                                |

### 4.1 错误示例

```json
{
  "code": 500,
  "msg": "source 参数不合法，仅支持 githup 或 mcp_service"
}
```

失败响应只含 `code` 与 `msg`，不含 `data` 字段，客户端读 `data` 前先判 `code`，并做好 `data` 缺省的兜底。

## 五、调用方式

| 项    | 说明                                                                   |
| ---- | -------------------------------------------------------------------- |
| 协议   | HTTPS，页面与脚本均可直接调用，不需要代理转发                                            |
| POST | `application/json` 或 `application/x-www-form-urlencoded` 均可，两种格式参数相同 |
| GET  | 把 `ip`、`source` 拼成查询字符串，浏览器内可直接调用                                    |
| 限频   | 按接口配额控制，高频调用需在客户端自行节流与重试                                             |
| 空值   | 空字符串字段为正常返回，不代表接口错误                                                  |

## 六、最小调用

```bash
# GET
curl "https://app.ipdatacloud.com/v2/mcp_query?source=githup&ip=8.8.8.8"

# POST JSON
curl -X POST "https://app.ipdatacloud.com/v2/mcp_query" \
  -H "Content-Type: application/json" \
  -d '{"ip":"8.8.8.8","source":"githup"}'
```

```javascript
const params = new URLSearchParams({ source: 'githup', ip: '8.8.8.8' });
const res = await fetch('https://app.ipdatacloud.com/v2/mcp_query?' + params);
const { code, data, msg } = await res.json();
if (code === 200) console.log(data.country, data.province, data.city, data.asn);
else console.error('查询失败：', msg);
```

```python
import requests

resp = requests.get(
    "https://app.ipdatacloud.com/v2/mcp_query",
    params={"source": "githup", "ip": "8.8.8.8"},
    timeout=5,
)
result = resp.json()
if result.get("code") == 200:
    data = result["data"]
    print(data["country"], data["province"], data["city"], data["asn"])
else:
    print("查询失败：", result.get("msg"))
```

## 七、相关文档

- 授权说明见 [LICENSE.md](LICENSE.md)
- 页面与部署说明见 [README.md](README.md)
- 查询页本体见 [index.html](index.html)
- 带 API Key 的商业接口（六类产品字段、城市 / 区县 / 街道三级定位）见 [ipdatacloud-api 仓库](https://github.com/ipdatacloud/ipdatacloud-api)
- [IP数据云 官网](https://www.ipdatacloud.com/?utm-source=github\&utm-keyword=?5756)
