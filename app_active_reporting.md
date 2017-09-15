## 获取 zabbix 信息主动上报到其他监控服务
### 场景
定时上报固定的监控项信息到已有的监控服务

### 设计思路
* 生成每台机器的监控列表(python /opt/ZabbixTool/main.py  create_config)
    ```
    [功能]
    (1)主机名_IP字典(根据host_list获取)【已OK】
    (2)主机名_服务名列表(根据item_list获取)【已Ok】

    [说明]
    需要修改 /opt/ZabbixTool/main.py 的 application 名称以及生成的文件路径
    ```
