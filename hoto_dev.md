## 如何进行二次开发
### 1 二次开发须知
进行二次开发是需要了解 `python` 基础知识，同时需要熟悉 `zabbix_api` 使用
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

```
from zabbix_api import zabbix_api
zabbix=zabbix_api(output=False)
issues_dict=zabbix.issues()
print issues_dict
```