## 查看机器指定挂载点使用情况
### 使用
 
zabbix_api dev_hosts_device  挂载点目录

不加挂载点目录时默认输出 `/` 目录的使用情况

```
[root@meetbill zabbix_manager]# zabbix_api dev_hosts_device /home --table
zabbix_manager:[1.3.04]
zabbix version:[3.0.6]
+---------------+-------------+--------+----------+----------+-------------+
| hostname      | ip          | use_p  | total    | use      | available   |
+---------------+-------------+--------+----------+----------+-------------+
| ceshi1        | 10.20.155.2 | -1     | -1       | -1       | available   |
| ceshi2        | 10.20.155.2 | 1.71 % | 73.95 GB | 1.26 GB  | Unavailable |
| ceshi3        | 10.20.155.2 | 0.04 % | 73.95 GB | 32.31 MB | available   |
| ceshi4        | 10.20.155.2 | 0.04 % | 73.95 GB | 32.41 MB | available   |
| ceshi5        | 172.17.0.1  | 7.84 % | 73.95 GB | 5.79 GB  | available   |
| Zabbix server | 127.0.0.1   | -1     | -1       | -1       | Unknown     |
+---------------+-------------+--------+----------+----------+-------------+
sum:  6
```
> * 未启用 agent 监控或者监控的 agent 上没有要查询的挂载目录时返回 `-1`
> * agent 第一次启动时，server 获取 agent 挂载目录的 total 默认是 1 小时检测一遍，所以会有一段时间 `total` 的值显示为 0