## zabbix_manager 实践
目录

* 使用前阅读
  * [说明](https://github.com/BillWang139967/zabbix_manager/wiki/introduction)
  * [Zabbix 基本概念](https://github.com/BillWang139967/zabbix_manager/wiki/zabbix_concept)
  * [安装及配置](https://github.com/BillWang139967/zabbix_manager/wiki/install)
* Zabbix_manager
  * Zabbix_api 使用
    * [运行及帮助](https://github.com/BillWang139967/zabbix_manager/wiki/api_use)
    * [Hostgroup 管理](https://github.com/BillWang139967/zabbix_manager/wiki/api_hostgroup)
    * [Host 管理](https://github.com/BillWang139967/zabbix_manager/wiki/api_host)
    * [Host 查询(测试 `--hostid`/`--hostgroupid` 使用)](https://github.com/BillWang139967/zabbix_manager/wiki/api_hostlist)
    * [用户管理](https://github.com/BillWang139967/zabbix_manager/wiki/api_user)
    * [报警方式管理](https://github.com/BillWang139967/zabbix_manager/wiki/api_mediatype)
    * [Template 管理](https://github.com/BillWang139967/zabbix_manager/wiki/api_template)
    * [Action 管理](https://github.com/BillWang139967/zabbix_manager/wiki/api_action)
    * [切换 Zabbix 机器](https://github.com/BillWang139967/zabbix_manager/wiki/api_alter)
    * [Application 查询(根据 Application 导出报表时使用)](https://github.com/BillWang139967/zabbix_manager/wiki/api_application)
    * [Item 查询](https://github.com/BillWang139967/zabbix_manager/wiki/api_item)  
  * Zabbix_menu(shell 调用 zabbix_api 进行方便管理)
    * [Zabbix_menu 使用](https://github.com/BillWang139967/zabbix_manager/wiki/sh_menu)
  * Zabbix_tool(python 调用 zabbix_api 进行二次开发)
    * [Zabbix_tool 使用](https://github.com/BillWang139967/zabbix_manager/wiki/zabbix_tool)
* 应用场景
  * 配置
    * [Zabbix 安装后一键配置](https://github.com/BillWang139967/zabbix_manager/wiki/app_config)
  * 报表
    * [Zabbix 日常使用报表(根据 item 名字模糊查询)](https://github.com/BillWang139967/zabbix_manager/wiki/app_report)
    * [Zabbix 日常使用报表(根据 application 名字进行特定搜索)](https://github.com/BillWang139967/zabbix_manager/wiki/app_report_app)
    * [Zabbix 日常使用报表(根据 item key 的正则表达式进行特定搜索)【新】](https://github.com/BillWang139967/zabbix_manager/wiki/app_report_key)
    * [Zabbix 可用性报表](https://github.com/BillWang139967/zabbix_manager/wiki/app_report_available)
  * 巡检
    * [查看最近问题](https://github.com/BillWang139967/zabbix_manager/wiki/app_issues)
    * [查看机器状态列表(内存/CPU/机器链接状态)](https://github.com/BillWang139967/zabbix_manager/wiki/dev_hosts_info)
    * [查看机器指定挂载点使用情况(/使用率/总空间/使用量/机器链接状态)](https://github.com/BillWang139967/zabbix_manager/wiki/dev_hosts_device)
  * [预估 MySQL 使用空间](https://github.com/BillWang139967/zabbix_manager/wiki/app_mysql)
  * 二次开发
    * [如何进行二次开发(Zabbix_manager 与其他项目进行对接)](https://github.com/BillWang139967/zabbix_manager/wiki/hoto_dev)
    * [日常使用报表二次开发](https://github.com/BillWang139967/zabbix_manager/wiki/sec_dev)
    * [获取 Zabbix 信息主动上报到其他监控服务](https://github.com/BillWang139967/zabbix_manager/wiki/app_active_reporting)
* 拓展阅读
  * [Zabbix_manager 中使用的 python 奇淫技巧](https://github.com/BillWang139967/zabbix_manager/wiki/python_skill)
  * [相关项目链接](https://github.com/BillWang139967/zabbix_manager/wiki/link)
  * See at [share.zabbix.com](https://share.zabbix.com/dir-libraries/zabbix-manager)
* 待做事项及更新列表
  * [Todo](https://github.com/BillWang139967/zabbix_manager/wiki/todo)
  * [更新列表](https://github.com/BillWang139967/zabbix_manager/wiki/update_list)

**遇到问题可以扫描`Z小秘`加入 Zabbix 开源社区群进行讨论**
![zabbix](https://github.com/BillWang139967/zabbix_manager/blob/master/images/wiki/zabbix_community.png)
