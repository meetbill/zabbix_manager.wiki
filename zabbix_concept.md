## zabbix 基本概念

### zabbix 结构

![zabbix 结构](https://github.com/BillWang139967/zabbix_manager/blob/master/images/wiki/zabbix_structure.jpg)

zabbix 里面有很多机器, 我们对他们分组之后，就有一个groupid, 里面有n多机器, 每个机器都会有一个 hostid, 每台机器会有很多监控项目, 每个监控项目, 都会有一个 item_id。

需要注意的是不同主机之间，相同的监控项目, item_id也是不一样的. 比如A机器有监控内存item_id为1, B机器也有监控内存, 那么它的id可能是2, 不再可能是1了. 弄清楚这些之后, 后面我们回获取数据都是围绕这几个id来的.