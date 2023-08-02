![](https://www.magicbug.co.uk/wp-content/uploads/2020/05/cloudlog-api-page.png)

Cloudlog API 允许您通过第三方工具与 Cloudlog 交互，这可能是无线电、外部日志记录应用程序或程序，您可以根据需要生成两种类型的只读或读/写密钥。

您可以随时访问此部分并删除密钥以删除访问权限。

## API/QSO/

QSO 功能允许您通过 JSON 发送 ADIF QSO 字符串以导入 Cloudlog，重复检查是动态处理的，您可以一次发送多个 QSO。

```json
{
    "key":"YOUR_API_KEY",
    "station_profile_id":"Station Profile ID Number",
    "type":"adif",
    "string":"<call:5>N9EAT<band:4>70cm<mode:3>SSB<freq:10>432.166976<qso_date:8>20190616<time_on:6>170600<time_off:6>170600<rst_rcvd:2>59<rst_sent:2>55<qsl_rcvd:1>N<qsl_sent:1>N<country:24>United States Of America<gridsquare:4>EN42<sat_mode:3>U/V<sat_name:4>AO-7<prop_mode:3>SAT<name:5>Marty<eor>"
}
```

* station_profile_id - 这可以在编辑电台配置文件时找到，它是一个数字并显示在 URL 字符串中。

## API/Radio

### 标准无线电API调用

```javascript
{
   "key":"YOUR_API_KEY", 
   "radio":"FT-950",
   "frequency":14075,
   "mode":"SSB",
   "power": '', // Optional field defined in watts
   "timestamp":"2012/04/07 16:47"
}
```

### 卫星数据

```javascript
{
   "key":"YOUR_API_KEY",
   "radio":"SATPC32",
   "uplink_freq": "2400210000",
   "downlink_freq": "10489710000", 
   "uplink_mode": "SSB", 
   "downlink_mode": "SSB", 
   "satmode": "S/X", 
   "satname": "QO-100", 
   "power": '', // Optional field defined in watts
   "timestamp":"2012/04/07 16:47" 
}
```

### 无线电 API 调用 - Cloudlog v2
```javascript
{
    "key": "YOUR_API_KEY",          // API-Key
    "radio": "QO-100 Station",      // Name of the radio (used for assigning received data)
    "frequency": "2400170000",      // Frequency in Hz
    "mode": "SSB",                  // Mode
    "frequency_rx": "10489670000",  // Optional Rx frequency in Hz
    "mode_rx": "SSB",               // Optional Rx mode (not logged)
    "prop_mode": "SAT",             // Optional propagation mode
    "sat_name": "QO-100",           // Optional satellite name
    "power": "5",                   // Optional transmit power in Watts
}
```

## API/logbook_check_callsign

这允许您检查呼号是否在日志中

```javascript
{
    "key":"", // Cloudlog API Key
    "logbook_public_slug":"", // This is the Station Logbook Public Slug
    "band":"2m", // This is optional if you want to search satellite qsos only set the band as SAT
    "callsign":""
}
```

## API/logbook_check_grid

这允许您检查网格是否在日志中

```javascript
{
    "key":"", // Cloudlog API Key
    "logbook_public_slug":"", // This is the Station Logbook Public Slug
    "band":"2m", // This is optional if you want to search satellite qsos only set the band as SAT
    "grid":""
}
```

## API/statistics

返回将在仪表板上显示的活动配置文件统计信息

* 今天的 QSO
* 本月的 QSO
* 今年的 QSOs
* QSO总数

要通过 Cloudlog 的 V2 和公共访问（即未登录）进行此操作，您需要在 URL 中提供有效（例如只读）API 密钥。这只需要在 URL 上设置，例如：

[https://m0abc.cloudlog.co.uk/index.php/statistics/clPutYourApiKeyHere](https://m0abc.cloudlog.co.uk/index.php/statistics/clPutYourApiKeyHere)

## API/station_info

返回有关属于具有相应 API 密钥的用户的站点（日志位置）的信息:

```javascript:
[
{
station_id: "1",
station_profile_name: "JO30oo / DJ7NT",
station_gridsquare: "JO30OO",
station_callsign: "DJ7NT",
station_active: "1"
},
{
station_id: "2",
station_profile_name: "JO30oo / DO7INT",
station_gridsquare: "JO30OO",
station_callsign: "DO7INT",
station_active: null
}
]
```

要通过 Cloudlog 的 V2 和公共访问（即未登录）进行此操作，您需要在 URL 中提供有效（例如只读）API 密钥。这只需要在 URL 上设置，例如

[https://m0abc.cloudlog.co.uk/index.php/api/station_info/clPutYourApiKeyHere](https://m0abc.cloudlog.co.uk/index.php/api/station_info/clPutYourApiKeyHere)

## 旧版 XML 查询 API

Cloudlog 确实有一个可以查询数据库的 API 有关更多信息，请参阅其页面 [遗留的 XML API](https://github.com/magicbug/Cloudlog/wiki/Api-interface)