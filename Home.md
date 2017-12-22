安装：  
wget --no-check-certificate https://raw.githubusercontent.com/jkingben/shadowsocks_install/master/shadowsocksR.sh  
chmod +x shadowsocksR.sh  
./shadowsocksR.sh 2>&1 | tee shadowsocks.log  

一路回车结束，结束后用自己的文件配置替换/etc/shadowsocks.json

1. 启动：service shadowsocks start
1. 停止：service shadowsocks stop
1. 重启：service shadowsocks restart
1. 状态：service shadowsocks status

卸载方法：  
./shadowsocks.sh uninstall

日志文件在/var/log/shadowsocks