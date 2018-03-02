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

### 问题4：第一次在客户端执行agent上报时间太长。<br>
原因：服务器端的配置管理>密钥管理>ssh password中设置的密码与客户机密码不相同<br>
解决方法：<br>
可以忽略，只有第一次上报时间长，以后不会发生这样的问题<br>
或修改客户机或服务器的密码，使其一致<br>

### 问题5：ansbile、shell、部署等任务失败。<br>
原因：ssh免密登录未成功设置<br>
解决方法：<br>
参写使用说明<br>
或在服务器端执行,进行验证<br>
<code>ssh 客户端ip</code>


### 问题6：自动或手动安装时安装失败。<br>
原因：外部资源无法下载<br>
解决方法：<br>
请确认yum、pypi、npm等资源可用<br>
如果node 编译时NPM包卡住，请在安装脚本autho_install.sh的47-49行，或server_install.sh的75-77行替换成如下代码<br>
/usr/bin/npm install -g cnpm --registry=https://registry.npm.taobao.org<br>
/usr/bin/cnpm install --production<br>
/usr/bin/cnpm install forever -g