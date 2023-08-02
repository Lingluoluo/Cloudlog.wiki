备份部分允许您下载笔记和所有ADIF的副本，这将扩展到其他功能。

您可以自动执行 ADIF 备份和 Notes 备份。要通过 CRON 执行此操作，您需要生成一个只读 API 密钥并在URL中提供它。
```bash
# Backup ADIF for all station locations related to API-key (and user), every day at midnight
0 0 * * * curl --silent https://<URL-To-Cloudlog>/index.php/backup/adif/<APIKEY> &>/dev/null

# Backup NOTES for user related to API-key, every day at midnight
0 0 * * * curl --silent https://<URL-To-Cloudlog>/index.php/backup/notes/<APIKEY> &>/dev/null
```

如果要定期通过 cronjob 下载备份，可以使用以下 shell 脚本。它启动备份并在之后下载文件。将<API_KEY>和<CLOUDLOG_URL>替换为适当的值。

```sh
#!/bin/sh
API_KEY="<API_KEY>"
CLOUDLOG_URL="<CLOUDLOG_URL>"

ADIF_BACKUP_FILE=`wget -qO - $CLOUDLOG_URL/index.php/backup/adif/$API_KEY | grep "The backup of your log completed successfully" | sed -e "s#.*/backup/\(logbook_...._.._.._.._.._..\.adi\).*#\1#"`
echo "Downloading $ADIF_BACKUP_FILE."
wget -q $CLOUDLOG_URL/backup/$ADIF_BACKUP_FILE

NOTES_BACKUP_FILE=`wget -qO - $CLOUDLOG_URL/index.php/backup/notes/$API_KEY | grep "The backup of your notes completed successfully" | sed -e "s#.*/backup/\(notes_...._.._.._.._.._..\.xml\).*#\1#"`
echo "Downloading $NOTES_BACKUP_FILE."
wget -q $CLOUDLOG_URL/backup/$NOTES_BACKUP_FILE
exit 0
```