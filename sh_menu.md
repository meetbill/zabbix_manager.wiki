此工具与zabbix_api命令搭配使用
日常工作时有些命令是重复性操作，可以将这些日常重复使用的命令写成脚本放在zabbix_manager/ZabbixTool/sh_menu/Function目录中

## 操作方法
* (1)将日常需要调用zabbix_api命令的脚本放在zabbix_manager/ZabbixTool/sh_menu/Function目录中
* (2)执行zabbix_manager/ZabbixTool/main.sh -c 进行手动更新菜单
* (3)执行zabbix_manager/ZabbixTool/main.sh 进行日常管理

是不是更简单了哈 