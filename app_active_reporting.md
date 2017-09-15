## 获取 zabbix 信息主动上报到其他监控服务
### 场景
定时上报固定的监控项信息到已有的监控服务

### 设计思路
* 生成每台机器的监控列表(python /opt/ZabbixTool/main.py  create_config)
    ```
    [功能]
    (1)主机名_IP字典(根据host_list获取)
    (2)主机名_服务名列表(根据item_list获取)

    [说明]
    需要修改 /opt/ZabbixTool/main.py 的 application 名称以及生成的文件路径
    ```
* 启动定时程序时获取机器列表以及监控列表【读取配置文件】
* 获取异常主机列表和正常主机列表【zabbix issues 进行获取】
    * 异常主机
        获取异常监控项项和非异常监控项
    * 正常主机
        返回全部OK的信息
