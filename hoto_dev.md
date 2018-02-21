## 如何进行二次开发

<!-- vim-markdown-toc GFM -->
* [1 二次开发须知](#1-二次开发须知)
* [2 使用](#2-使用)
    * [2.1 导入 zabbix_api 模块](#21-导入-zabbix_api-模块)
    * [2.2 使用 zabbix_api](#22-使用-zabbix_api)
    * [2.3 获取 Zabbix server 中的异常监控项列表](#23-获取-zabbix-server-中的异常监控项列表)
    * [2.4 生成主机名和 IP 字典](#24-生成主机名和-ip-字典)
* [3 注意](#3-注意)
    * [3.1 工作路径](#31-工作路径)

<!-- vim-markdown-toc -->
### 1 二次开发须知
进行二次开发是需要了解 `Python` 基础知识，同时需要熟悉 `zabbix_api` 使用
### 2 使用
#### 2.1 导入 zabbix_api 模块
```
import os  
import sys
root_path = os.path.split(os.path.realpath(__file__))[0]
os.chdir(root_path)
sys.path.insert(0,'/opt/ZabbixTool/lib_zabbix/')
sys.path.insert(0,'/opt/ZabbixTool/lib_zabbix/w_lib/')
```
#### 2.2 使用 zabbix_api 

下面是使用 zabbix_api 输出异常监控项的例子，同时可以通过修改 `/opt/ZabbixTool/lib_zabbix/zabbix_api.py` 中函数的返回值，进而返回不同的内容

```
#!/usr/bin/python
#coding=utf8
import os
import sys 
root_path = os.path.split(os.path.realpath(__file__))[0]
os.chdir(root_path)
sys.path.insert(0,'/opt/ZabbixTool/lib_zabbix/')
sys.path.insert(0,'/opt/ZabbixTool/lib_zabbix/w_lib/')

from zabbix_api import zabbix_api
zabbix=zabbix_api(output=False)
issues_dict=zabbix.issues()                                                                                                                         
print issues_dict
```
#### 2.3 获取 Zabbix server 中的异常监控项列表

```
from zabbix_api import zabbix_api
zabbix=zabbix_api(output=False)
issues_dict=zabbix.issues()
print issues_dict
```
注:获取到的`issues_dict`是个字典，可以通过以下方法显示的优美点
```
import json
print json.dumps(issues_dict,indent=4)
```
返回值为
```
{
    "主机名1": [
        "异常监控项1的key", 
        "异常监控项2的key", 
        "异常监控项3的key", 
    ], 
    "主机名2": [
        "异常监控项1的key", 
        "异常监控项2的key", 
    ]
}
```

`注意`:如果没有异常则返回 0
#### 2.4 生成主机名和 IP 字典

Zabbix 中对监控主机是以主机名作为标识的，主机名和 host_id 一样都是唯一的，但有的第三方监控平台是以 IP 作为标识的话，则需要生成主机名与 IP 的对应关系

可以通过如下方法生成字典
```
host_list=zabbix.host_list()
hostname_ip={}
for host in host_list:
    # host[0]---hostid ,host[1]---hostname,host[2]---hostip
    hostid=host[0]
    hostname=host[1]                                                                                                 
    hostip=host[2]
    hostname_ip[hostname]=hostip
print json.dumps(hostname_ip,indent=4)
```

### 3 注意
#### 3.1 工作路径
程序中导入 zabbix_api 时，工作目录会切换为 `/opt/ZabbixTool/lib_zabbix` 路径

获取配置和导出文件时建议使用绝对路径

可以查看实例 [zabbix_tool](https://github.com/BillWang139967/zabbix_manager/wiki/zabbix_tool)