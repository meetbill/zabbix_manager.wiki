## zabbix_menu 使用
此工具与 zabbix_api 命令搭配使用

日常工作时有些命令是重复性操作，可以将这些日常重复使用的命令写成脚本放在 `/opt/ZabbixTool/sh_menu/Function/` 目录中

## 操作方法
* (1)将日常需要调用 zabbix_api 命令的脚本放在`/opt/ZabbixTool/sh_menu/Function/`目录中
* (2)执行 `zabbix_menu` 就可以执行自己定义好的命令咯

是不是更简单了哈 