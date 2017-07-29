### 问题1：安装完成后无法打开首页，Nginx报502错误。<br>
原因：系统开启了selinux<br>
解决方法：<br>
<code>setenforce 0</code><br>
<code>sed -i "s/SELINUX=enforcing/SELINUX=disabled/g" /etc/sysconfig/selinux</code><br>

### 问题2：关闭了selinux后，Nginx还报502错误。<br>
原因：gunicorn 关闭后未能正常删除pid文件<br>
解决方法：<br>
<code>service adminset stop</code><br>
<code>rm -rf /var/opt/adminset/pid/gunicorn.pid</code><br>
<code>service adminset start</code><br>