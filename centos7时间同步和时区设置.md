# 怎么同步时间？
## 安装ntp服务的软件包
`yum install ntp`
## 启动ntp服务
`service ntpd restart`
## 将系统时区改为上海时间 (亦即CST时区)
`ln -sf /usr/share/zoneinfo/Asia/Shanghai /etc/localtime`
## 查看时间是否正确
执行date命令即可。
