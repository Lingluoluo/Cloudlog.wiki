使用HamQTH（免费）或QRZ XML订阅服务（付费）进行呼号查找。

## 设置

### QRZ
如果您购买了 QRZ XML 订阅，则可以通过执行以下操作来配置 Cloudlog 以使用它

在 `/application/config/config.php` 更新以下内容

```php
$config['callbook'] = "qrz";
$config['qrz_username'] = "";
$config['qrz_password'] = "";
$config['use_fullname'] = true;
```

用户名和密码是您用于登录 QRZ 的用户名和密码。<br>
**注意:** 请勿在密码中使用符号“#”，使用时将其删除。

**注意:** 如果要获取全名（名字和姓氏）并将其存储在数据库中，请设置 $config['use_fullname'} = true，如上所示。

**注意:** 即使您没有购买订阅，QRZ 也会通过 XML 接口返回以下字段......

* 名``<fname>``
* 城市 ``<addr2>``
* 州 (仅限美国) ``<state>``
* 国家/地区 ``<country>``

...足以在日志中填充几个字段！但是，您可以执行的查找次数可能会受到限制，尽管这可能仅适用于网页，而不适用于 XML 界面（未经证实 - 在撰写本文时，我在过去 246 小时内最多进行了 24 次查找，没有订阅！

# HamQTH
如果要使用 HamQTH，则需要配置以下项

在 `/application/config/config.php` 更新以下内容

```php
$config['callbook'] = "hamqth";
$config['hamqth_username'] = "";
$config['hamqth_password'] = "";
$config['use_fullname'] = true;
```

用户名和密码是您用于登录hamqth的用户名和密码。

**注意:** 如果要获取全名（名字和姓氏）并将其存储在数据库中，请设置 $config['use_fullname'} = true，如上所示。