### 问题1：安装完成后无法打开首页，Nginx报502错误。<br>
原因：系统开启了selinux<br>
解决：在系统中执行
<code>
setenforce 0
</code>
