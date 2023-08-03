> 关于 `application/config/cloudlog.php` 的信息

# 基础

配置文件 `application/config/cloudlog.php` 用于设置 Cloudlog 可能需要的任何固定配置选项，配置中的少量选项将随着时间的推移转移到此文件。

## 配置项
* `$config['show_time']` - 这控制未登录的用户是否可以查看 QSO 时间，默认值设置为 false。
* `$config['measurement_base']` -  这允许您设置用于显示方位角的测量单位，默认值为英里，但是，您可以设置`K`公里和`N`海里。
* `$config['qso_date_format']` - 更改此设置允许您更改显示的日期格式，这使用 PHP date（） 格式，有关详细信息，请参阅文件中的注释。
* `$config['qso_auto_qth']` - 将其设置为 TRUE 允许在创建新 QSO 时根据人员的位置预先填充 QTH 定位器。OSM的Nominatim API正用于此目的
## 从网址中移除 `index.php`
要删除 URL 中的  `index.php`  (使用 Apache 和 mod_rewrite) 您必须将示例文件重命名`.htaccess.sample` 为 `.htaccess` in the 在服务器根目录
Y您还必须将配置文件中的 `application/config/config.php`更改为 `$config['index_page'] = '';`

| URL | 配置 | 示例网址 |
|-----|--------|----------|
| 默认 | `$config['index_page'] = 'index.php';` | [https://cloudlog.example.com/index.php/logbook](#) |
| 重写 | `$config['index_page'] = '';` | [https://cloudlog.example.com/logbook](#) |