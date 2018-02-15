1、新建droplet
2、添加用户 useradd 用户名 -d 用户主目录 -m
3、ssh 权限设置 vim /etc/ssh/sshd_cofig 将root用户登入权限改为permissionroot no，添加指定用户：AllowUsers 用户名
	重启生效
4、开启bbr加速  cat >> /etc/sysctl.conf << EOF
		net.core.default_qdisc=fq
		net.ipv4.tcp_congestion_control=bbr
		EOF
		让bbr生效 sysctl -p
		检查 BBR 是否已正确开启 lsmod | grep bbr 如果出现 tcp_bbr 字样则说明没有问题
5、安装python: sudo apt install python,安装pip：sudo apt install python-pip
6、安装shadowsocks：sudo pip install shadowsocks
7、shadowsocks 配置文件 
{
  "server": "your-server",
  "server_port": 40002,
  "local_port": 1080,
  "password": "your-password",
  "timeout": 600,
  "method": "aes-256-cfb"
}
8、sudo ssserver -c shadowsocks.json -d start
