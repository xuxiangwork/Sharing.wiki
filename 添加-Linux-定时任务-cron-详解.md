#循环定时任务
Linux 系统上，有许多循环执行的例行性工作，这些循环执行的例行性工作调度则是由 cron (crond) 这个系统服务来控制。用户也可以通过 cron 添加自定义的例行性工作。
#解读 cron 条目
用户自定义的例行性工作是一行行的 cron 条目。一条 cron 条目一般是由两部分组成：时间、命令。
> \* * * * * php /path/to/artisan schedule:run 1>> /dev/null 2>&1  

上述是执行 Laravel 的任务调度。该 cron 将会每分钟调度 Laravel 的命令调度器。
> 0 1 * * * source /home/work/.bash_profile && cd /home/work/app/program && php artisan program:test >> /home/work/logs/program/test.log 2>&1  

上述 cron 条目是每天的凌晨1点，执行执行生效.bash_profile 文件，并转到 program 目录然后执行 php artisan program:test 命令。将执行的日志写入到test.log 中。
##时间
每条 cron 条目开始都是五个时间字段控制。用于说明命令的执行周期与时间点。
```C++
# 文件格式说明
#  ——分钟（0 - 59）
# |  ——小时（0 - 23）
# | |  ——日（1 - 31）
# | | |  ——月（1 - 12）
# | | | |  ——星期（0 - 7，星期日=0或7）
# | | | | |
# * * * * * 被执行的命令
```
由上可看到 `0 1 * * * source /home/work/.bash_profile` 的含义是每天凌晨1点0分执行 source 的命令。  
时间格式的书写中，有一些特殊的辅助字符，如下表所示：  

| 特殊字符 | 代表含义 |  
| :---------------: |:---------------|  
| *（星号）| 代表任何时刻都接受的意思！举例来说，范例一内那个日、月、周都是 * ， 就代表着『不论何月、何日的礼拜几的 12:00 都执行后续指令』的意思！|  
|,（逗号）|代表分隔时段的意思。举例来说，如果要下达的工作是 3:00 与 6:00 时，就会是：0 3,6 * * * command 时间参数还是有五栏，不过第二栏是 3,6 ，代表 3 与 6 都适用！|  
|-（减号）|代表一段时间范围内，举例来说， 8 点到 12 点之间的每小时的 20 分都进行一项工作：20 8-12 * * * command 仔细看到第二栏变成 8-12 喔！代表 8,9,10,11,12 都适用的意思！|  
|/n（斜线）|那个 n 代表数字，亦即是『每隔 n 单位间隔』的意思，例如每五分钟进行一次，则：*/5 * * * * command 很简单吧！用 * 与 /5 来搭配，也可以写成 0-59/5 ，相同意思！|

##命令中的输出日志
`1>> /dev/null 2>&1` 这个表示是啥意思？
> /dev/null ：代表空设备文件,丢弃一切写入其中的数据（但是报告写入成功）  
\>  ：代表重定向到哪里，例如：echo "123" > /home/123.txt  
1  ：表示stdout标准输出，系统默认值是1，所以">/dev/null"等同于"1>/dev/null"  
2  ：表示stderr标准错误  
&  ：表示等同于的意思，2>&1，表示2的输出重定向等同于1  

每条任务调度执行完毕，系统都会将任务输出信息通过电子邮件的形式发送给当前系统用户，这样日积月累，日志信息会非常大，可能会影响系统的正常运行，因此，将每条任务进行重定向处理非常重要。将输出结果重定向到 `/dev/null` 起到获取日志输出的作用。  
`/dev/null 2>&1` 表示先将标准输出重定向到/dev/null，然后将标准错误重定向到标准输出，由于标准输出已经重定向到了/dev/null，因此标准错误也会重定向到/dev/null，这样日志输出问题就解决了。
#定时任务的编写  
用户自定义的例行性工作采用 `crontab` 编写。  
**语法**
> crontab [ -u username] [-l|-e|-r]  

**参数**
> -u:只有 root 才能进行这个任务，即帮其他用户新建/删除 corntab 工作调度；  
-e:编辑 crontab 的工作内容；  
-l:查阅 crontab 的工作内容；  
-r:删除所有的 crontab 的工作内容，若仅要删除一项，请用 -e 去编辑。  

```php
范例一：用 dmtsai 的身份在每天的 12:00 发信给自己
[dmtsai@www ~]$ crontab -e
# 此时会进入 vi 的编辑画面让您编辑工作！注意到，每项工作都是一行。
0 12 * * * mail dmtsai -s "at 12:00" < /home/dmtsai/.bashrc
#分 时 日 月 周 |<==============指令串========================>|

[dmtsai@www ~]$ crontab -l
59 23 1 5 * mail kiki < /home/dmtsai/lover.txt
*/5 * * * * /home/dmtsai/test.sh
30 16 * * 5 mail friend@his.server.name < /home/dmtsai/friend.txt
# 注意，若仅想要移除一项工作而已的话，必须要用 crontab -e 去编辑～
# 如果想要全部的工作都移除，才使用 crontab -r 喔！
[dmtsai@www ~]$ crontab -r
[dmtsai@www ~]$ crontab -l
no crontab for dmtsai
```

---
参考  
[1]: [鸟哥的私房菜](http://cn.linux.vbird.org/linux_basic/linux_basic.php)  
[2]: [crontab 定时任务](http://linuxtools-rst.readthedocs.io/zh_CN/latest/tool/crontab.html)