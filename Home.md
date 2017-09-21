安装：
`wget --no-check-certificate https://raw.githubusercontent.com/teddysun/shadowsocks_install/master/shadowsocks.sh`
`chmod +x shadowsocks.sh`
`./shadowsocks.sh 2>&1 | tee shadowsocks.log`

一路回车结束，结束后用自己的文件配置替换/etc/shadowsocks.json

启动：service shadowsocks start
停止：service shadowsocks stop
重启：service shadowsocks restart
状态：service shadowsocks status

卸载方法：
./shadowsocks.sh uninstall