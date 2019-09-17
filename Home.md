来源https://github.com/iMeiji/shadowsocks_install/wiki

shadowsocksR 一键安装
<div class="markdown-body">
          <p><strong>本脚本适用环境：</strong><br>
系统支持：CentOS，Debian，Ubuntu<br>
内存要求：≥128M<br>
日期：2017 年 07 月 28 日</p>
<p><strong>关于本脚本：</strong><br>
一键安装 ShadowsocksR 服务端。<br>
<a href="https://github.com/iMeiji/shadowsocks_install/blob/master/shadowsocksR-wiki/ShadowsocksR%20%E5%8D%8F%E8%AE%AE%E6%8F%92%E4%BB%B6%E6%96%87%E6%A1%A3.md">ShadowsocksR 协议插件文档</a></p>
<p><strong>默认配置：</strong><br>
服务器端口：自己设定（如不设定，默认为 8989）<br>
密码：自己设定（如不设定，默认为 teddysun.com）<br>
加密方式：自己设定（如不设定，默认为 aes-256-cfb）<br>
协议（Protocol）：自己设定（如不设定，默认为 origin）<br>
混淆（obfs）：自己设定（如不设定，默认为 plain）</p>
<p><strong>客户端下载：</strong><br>
<a href="https://github.com/iMeiji/shadowsocks_install/releases/tag/0.13">https://github.com/iMeiji/shadowsocks_install/releases/tag/0.13</a></p>
<p><strong>使用方法：</strong><br>
使用root用户登录，运行以下命令：</p>
<pre><code>wget --no-check-certificate https://raw.githubusercontent.com/teddysun/shadowsocks_install/master/shadowsocksR.sh
chmod +x shadowsocksR.sh
./shadowsocksR.sh 2&gt;&amp;1 | tee shadowsocksR.log
</code></pre>
<p><strong>安装完成后，脚本提示如下：</strong></p>
<pre><code>Congratulations, ShadowsocksR server install completed!
Your Server IP        :your_server_ip
Your Server Port      :your_server_port
Your Password         :your_password
Your Protocol         :your_protocol
Your obfs             :your_obfs
Your Encryption Method:your_encryption_method

Welcome to visit:https://shadowsocks.be/9.html
Enjoy it!
</code></pre>
<p><strong>卸载方法：</strong><br>
使用 root 用户登录，运行命令：<code>./shadowsocksR.sh uninstall</code></p>
<p>安装完成后即已后台启动 ShadowsocksR ，运行：<code>/etc/init.d/shadowsocks status</code><br>
可以查看 ShadowsocksR 进程是否已经启动。<br>
本脚本安装完成后，已将 ShadowsocksR 自动加入开机自启动。</p>
<p><strong>使用命令：</strong><br>
启动：<code>/etc/init.d/shadowsocks start</code><br>
停止：<code>/etc/init.d/shadowsocks stop</code><br>
重启：<code>/etc/init.d/shadowsocks restart</code><br>
状态：<code>/etc/init.d/shadowsocks status</code></p>
<p>配置文件路径：<code>/etc/shadowsocks.json</code><br>
日志文件路径：<code>/var/log/shadowsocksr.log</code><br>
代码安装目录：<code>/usr/local/shadowsocks</code></p>
<p><strong>如果你想修改配置文件，请参考：</strong><br>
<a href="https://github.com/iMeiji/shadowsocks_install/blob/master/shadowsocksR-wiki/config.json.md">https://github.com/iMeiji/shadowsocks_install/blob/master/shadowsocksR-wiki/config.json.md</a></p>
<p><strong>注意事项：</strong><br>
本脚本没有对防火墙（IPv4 是 iptables，IPv6 是 ip6tables）进行任何设置。<br>
因此，在安装完毕，如果你发现连接不上，可以尝试更改防火墙设置或关闭防火墙。</p>
<p><strong>参考链接：</strong><br>
<a href="https://github.com/breakwa11/shadowsocks-rss">https://github.com/breakwa11/shadowsocks-rss</a><br>
<a href="https://shadowsocks.be/9.html" rel="nofollow">https://shadowsocks.be/9.html</a></p>