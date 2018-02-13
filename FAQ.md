### 问题1：安装完成后无法打开首页，Nginx报502错误。<br>
原因：系统开启了selinux<br>
解决方法：<br>
<code>setenforce 0</code><br>
<code>sed -i "s/SELINUX=enforcing/SELINUX=disabled/g" /etc/sysconfig/selinux</code><br>

### 问题2：系统运行一段时间以后重启服务，Nginx报502错误。<br>
原因：gunicorn 关闭后未能正常删除pid文件<br>
解决方法：<br>
<code>service adminset stop</code><br>
<code>rm -rf /var/opt/adminset/pid/gunicorn.pid</code><br>
<code>service adminset start</code><br>

### 问题3：定时任务不生效,部署任务卡住。<br>
原因：修改配置后celery服务未获得新得参数进行配置<br>
解决方法：<br>
任务编排-定时任务-后台管理中重启celery服务<br>
或在服务器上执行<br>
<code>service celery restart</code>
<code>service beat restart</code>