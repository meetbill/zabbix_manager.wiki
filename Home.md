监控组件体系
```
########    ###    ########  ########  #### ##     ## 
     ##    ## ##   ##     ## ##     ##  ##   ##   ##  
    ##    ##   ##  ##     ## ##     ##  ##    ## ##   
   ##    ##     ## ########  ########   ##     ###    
  ##     ######### ##     ## ##     ##  ##    ## ##   
 ##      ##     ## ##     ## ##     ##  ##   ##   ##  
######## ##     ## ########  ########  #### ##     ## 
```


> * 【部署server】 [zabbix_docker化安装](https://github.com/BillWang139967/zabbix_install/wiki/docker)
> * 【部署agent】[批量化工具X_batch](https://github.com/BillWang139967/xbatch)
> * 【管理zabbix server】[zabbix_manager](https://github.com/BillWang139967/zabbix_manager)

目录

* 使用前阅读
  * [说明](https://github.com/BillWang139967/zabbix_manager/wiki/introduction)
  * [安装及配置](https://github.com/BillWang139967/zabbix_manager/wiki/install)
* zabbix_manager
  * zabbix_api 使用
    * [运行及帮助](https://github.com/BillWang139967/zabbix_manager/wiki/api_use)
    * [hostgroup 管理](https://github.com/BillWang139967/zabbix_manager/wiki/api_hostgroup)
    * [host 管理](https://github.com/BillWang139967/zabbix_manager/wiki/api_host)
    * [host 查询(测试 `--hostid`/`--hostgroupid` 使用)](https://github.com/BillWang139967/zabbix_manager/wiki/api_hostlist)
    * [用户管理](https://github.com/BillWang139967/zabbix_manager/wiki/api_user)
    * [报警方式管理](https://github.com/BillWang139967/zabbix_manager/wiki/api_mediatype)
    * [template 管理](https://github.com/BillWang139967/zabbix_manager/wiki/api_template)
    * [action 管理](https://github.com/BillWang139967/zabbix_manager/wiki/api_action)
    * [切换zabbix机器](https://github.com/BillWang139967/zabbix_manager/wiki/api_alter)
    * [application 查询(根据application导出报表时使用)](https://github.com/BillWang139967/zabbix_manager/wiki/api_application)
    * [item 查询](https://github.com/BillWang139967/zabbix_manager/wiki/api_item)  
  * zabbix_menu
    * [zabbix_menu 使用](https://github.com/BillWang139967/zabbix_manager/wiki/sh_menu)
  * zabbix_tool
    * [zabbix_tool 使用](https://github.com/BillWang139967/zabbix_manager/wiki/zabbix_tool)
* 应用场景
  * 配置
    * [zabbix 安装后一键配置](https://github.com/BillWang139967/zabbix_manager/wiki/app_config)
  * 报表
    * [zabbix 日常使用报表(根据item名字模糊查询)](https://github.com/BillWang139967/zabbix_manager/wiki/app_report)
    * [zabbix 日常使用报表(根据application名字进行特定搜索)](https://github.com/BillWang139967/zabbix_manager/wiki/app_report_app)
    * [zabbix 日常使用报表(根据 item key 的正则表达式进行特定搜索)【新】](https://github.com/BillWang139967/zabbix_manager/wiki/app_report_key)
    * [zabbix 可用性报表](https://github.com/BillWang139967/zabbix_manager/wiki/app_report_available)
  * 巡检
    * [查看最近问题](https://github.com/BillWang139967/zabbix_manager/wiki/app_issues)
    * [查看机器状态列表(内存/CPU/机器链接状态)](https://github.com/BillWang139967/zabbix_manager/wiki/dev_hosts_info)
    * [查看机器指定挂载点使用情况(/使用率/总空间/使用量/机器链接状态)](https://github.com/BillWang139967/zabbix_manager/wiki/dev_hosts_device)
  * [预估mysql使用空间](https://github.com/BillWang139967/zabbix_manager/wiki/app_mysql)
  * 二次开发
    * [日常使用报表二次开发](https://github.com/BillWang139967/zabbix_manager/wiki/sec_dev)
    * [获取 zabbix 信息主动上报到其他监控服务](https://github.com/BillWang139967/zabbix_manager/wiki/app_active_reporting)
* 拓展阅读
  * [zabbix_manager 中使用的 python 奇淫技巧](https://github.com/BillWang139967/zabbix_manager/wiki/python_skill)
  * [如何进行二次开发](https://github.com/BillWang139967/zabbix_manager/wiki/hoto_dev)
* 待做事项及更新列表
  * [todo](https://github.com/BillWang139967/zabbix_manager/wiki/todo)
  * [更新列表](https://github.com/BillWang139967/zabbix_manager/wiki/update_list)
