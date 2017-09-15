# item 查询
## item_get
* 使用
   ```
   zabbix_api item_get host_id
   eg:zabbix_api item_get 10084
   ```
* 功能：
   ```
   获取某 host 的所有 item 列表
   ```
## item_list
* 使用
    ``` 
    zabbix_api item_list 10084 "CPU"
    zabbix_api item_list 10084 "CPU,Filesystems"
    ```
* 功能
    ```
    获取某台主机特定 application 的 item
    ```