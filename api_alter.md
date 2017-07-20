## 切换zabbix机器
### 查看zabbix_tool配置的zabbix机器
zabbix_api 默认连接[zabbixserver]的机器信息
--profile 不加参数时，会输出可支持的后选项
```
[root@Linux ~]# zabbix_api --profile
1.2.2
['zabbixserver', 'bendi', 'server31', 'server128', 'server156']
```
### 切换zabbix机器

默认连接zabbixserver的机器信息，如果想连接[bendi]的机器，无需频繁修改配置文件，只需要在命令后加上--profile bendi，指定新的配置就可以了
```
[root@meetbill ~]#zabbix_api host_get --profile bendi
1.2.3
[HostID] [HostName] [ip] [Status] [Available] [templates] 
[10084] [Zabbix server] [127.0.0.1] [Disabled] [Unknown] [Template App Zabbix Server,Template OS Linux,] 
sum:  1
```