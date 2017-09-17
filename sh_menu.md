## zabbix_menu 使用
此工具与 zabbix_api 命令搭配使用

日常工作时有些命令是重复性操作，可以将这些日常重复使用的命令写成脚本放在 `/opt/ZabbixTool/sh_menu/Function/` 目录中

## 1 操作方法
* (1)将日常需要调用 zabbix_api 命令的脚本放在`/opt/ZabbixTool/sh_menu/Function/`目录中
* (2)执行 `zabbix_menu` 就可以执行自己定义好的命令咯

是不是更简单了哈 
## 2 使用

输入`zabbix_menu`就可以看到如下界面
```
You can choose followed options:

---------------------------------

   1. + hostgroup
   2. + host
   3. * issues.sh
   4. + item
   5. + template

---------------------------------

   h Help    
   x Exit    

Input your choice: 
```

> * 输入 1 会进入 hostgroup 菜单，hostgroup 是关于 hostgroup 的脚本组合
> * 输入 3 就会执行 issues.sh 脚本
> * 输入 x 会退出 zabbix_menu
> * 如果进入到下级菜单中 输入 b 会返回到主菜单

[shell_menu 传送门](https://github.com/BillWang139967/shell_menu)