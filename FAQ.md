### 问题1：安装完成后无法打开首页，Nginx报502错误。<br>
原因：系统开启了selinux<br>
解决方法：<br>
<code>setenforce 0</code><br>
<code>sed -i "s/SELINUX=enforcing/SELINUX=disabled/g" /etc/sysconfig/selinux</code><br>
