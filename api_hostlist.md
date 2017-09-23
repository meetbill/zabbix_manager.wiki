## 获取机器列表
### 使用方法
```
#zabbix_api host_list  --hostgroupid "Linux servers"  --table
#zabbix_api host_list  --hostgroupid 2  --table
```
--hostgroupid 可以使用主机组名，也可以使用主机组ID
### 使用场景

用于测试`--hostid`/`--hostgroupid`参数使用