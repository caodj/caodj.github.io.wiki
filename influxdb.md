## influxdb时间
在cli中显示的时间修改为非时间戳格式

   * 启动cli时指定参数 `influx -precision rfc3339`  
   * 启动后终端中修改 `precision rfc3339`

## 常用操作

   * 显示当前数据库 `show database`
   * 显示当前所有表 `show measurements`