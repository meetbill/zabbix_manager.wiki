# zabbix_tool

<!-- vim-markdown-toc GFM -->
* [1 使用](#1-使用)
* [2 功能说明](#2-功能说明)
    * [2.1 create_config 生成所有主机特定应用名对应的 key 列表](#21-create_config-生成所有主机特定应用名对应的-key-列表)

<!-- vim-markdown-toc -->

zabbix_tool 是使用 python 直接调用 `zabbix_api`

## 1 使用
直接输入 `zabbix_tool` 时会输出可执行的函数列表

```
[root@meetbill ~]# zabbix_tool
Usage:
/usr/bin/zabbix_tool create_config
/usr/bin/zabbix_tool status
/usr/bin/zabbix_tool version
/usr/bin/zabbix_tool week_report
```
上面的几个方法主要是我自己需要用的，自己可以编写下自己需要的哈

## 2 功能说明
### 2.1 Create_config 生成所有主机特定应用名对应的 key 列表
应用场景：Zabbix 获取后的数据主动上报到第三方监控平台，并且每台机器上报的监控项在第三方平台上有固定格式名词和上报格式

程序调用流程
> * (1) 读取 /etc/zabbix_tool/zabbix_tool.ini 列表获取应用名列表机器输出文件位置
> * (2) 调用 zabbix_api 的 host_list 接口获取所有机器列表
> * (3) 依次对每台机器调用 zabbix_api 的 item_list 获取此机器对应 application 的 key 列表
> * (4) 以 python 字典的形式输出到配置文件中，默认输出到 `/etc/monit_config.py`

输出的文件包括以下字典
> * hostname_ip：key 为主机名，value 为 IP
> * hostname_key: key 为主机名，value 为对应主机的监控项 key 列表(特定 application)
> * service_key: key 为监控项的 key ， value 为监控项名称(根据监控项 key 生成的名字)
