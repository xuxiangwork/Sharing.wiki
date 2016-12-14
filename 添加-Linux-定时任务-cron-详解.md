#循环定时任务
Linux 系统上，有许多循环执行的例行性工作，这些循环执行的例行性工作调度则是由 cron (crond) 这个系统服务来控制。用户也可以通过 cron 添加自定义的例行性工作。
#解读 cron 条目
用户自定义的例行性工作是一行行的 cron 条目。一条 cron 条目一般是由三部分组成：时间、命令、日志。
> \* * * * * php /path/to/artisan schedule:run 1>> /dev/null 2>&1  

上述是执行 Laravel 的任务调度。该 cron 将会每分钟调度 Laravel 的命令调度器。
> 0 1 * * * source /home/work/.bash_profile && cd /home/work/app/program && php artisan program:test >> /home/work/logs/program/test.log 2>&1  

上述 cron 条目是每天的凌晨1点，执行执行生效.bash_profile 文件，并转到 program 目录然后执行 php artisan program:test 命令。将执行的日志写入到test.log 中。
