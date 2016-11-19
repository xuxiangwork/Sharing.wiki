在安装 redis 时，看到将 redis 配置成 service 系统服务后，采用 `service redisd start` 命令启动；  
在安装 mariadb 时，看到利用 `systemctl start mariadb` 命令启动 mariadb。  
于是乎想 `systemctl start redis` 是否可以启动 redis，验证时可以的。  
那么 `systemclt` 与 `service` 的区别是什么？  
网上查询得到的答案是: **`systemctl` 是 `service` 和 `chkconfig` 的替代命令**。

下面看看区别：  

| 任务  | 旧指令  | 新指令 |
| :------------ |:---------------| :-----|
| 检查服务状态        | service redisd status          | systemctl status redis               |
| 启动某服务          | service redisd start           | systemclt start redis                |
| 停止某服务          | service redisd stop            | systemclt stop redis                 |
| 重启某服务          | service redisd restart         | systemctl restart redis              |
| 使某服务自动启动     | chkconfig --level 3 redisd on  | systemctl enable redis               |
| 使某服务不自动启动   | chkconfig --level 3 redisd off | systemctl disable redis              |
| 加入自动义服务      | chkconfig --add test            | systemctl load test.service         |
| 加入自动义服务      | chkconfig --del test            | 停掉应用，删除相应的配置文件           |
| 显示所有已启动的服务 | chkconfig --list               | systemctl list-units --type=service  |