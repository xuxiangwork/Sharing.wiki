服务器的时间对于记录请求和数据库操作时间具有重要意义，对于一些如数据库备份的操作，时间尤为重要，需要避开白天业务繁忙时间进行。
# 修改时区
```C
# cp /etc/localtime /etc/localtime.bak
# ln -svf /usr/share/zoneinfo/Asia/Shanghai /etc/localtime
```
# 修改为中国的东八区
```C
# vi /etc/sysconfig/clock
ZONE="Asia/Shanghai"
UTC=false
ARC=false
```
# 与时间服务器同步
```C
ntpdate 0.centos.pool.ntp.org
```