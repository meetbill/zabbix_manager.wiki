## 二次开发注意事项
### 工作路径
程序中导入 zabbix_api 时，工作目录会切换为 `/opt/ZabbixTool/lib_zabbix` 路径
```
from zabbix_api import zabbix_api
```