# Sbshell
# 🖥️界面预览
![image](https://github.com/user-attachments/assets/77932610-42d7-44cb-9b94-9e0938fa275b)

## 注意事项：
- 运行脚本如遇到缺少curl和bash，请自行安装后再运行脚本。
- 使用脚本需要root登录ssh，如普通用户登录再切换可能会有问题。
- 默认为禁用开机自启动，可在菜单中开启自启动，如果禁用自启动需要重启singbox。
- 默认后端、订阅、规则 需要在菜单中自行设置。
- 使用自建节点不需要订阅转换的用户，后端和订阅输入为空，规则使用自己的配置文件地址即可。
- 如果使用自己的配置文件需要注意tproxy配置文件中需要定义两个参数和脚本中一致：  
  入站中的tproxy监听端口必须为：`"listen_port": 7895,`，route模块必须添加mark标记：`"default_mark": 666,`
- 如果使用的pve-lxc容器，请开启特权模式，否则tun模式内核无法创建防火墙规则，建议使用正常的虚拟机。
- 面板自动更新优先配置文件定义，如果未定义则使用默认值Zephyruso面板
- 更新singbox后，请reboot下系统
- 常用命令中设置 sing-box 权限与服务的使用说明，新安装2.1.2的用户无需执行。之前版本用户升级脚本后如需切换1.12版本（更高）或1.11版本内核建议执行设置，1.12版本内核正式发布后也建议执行（免去卸载重新安装sbshell操作）

- 官方openwrt商店的singbox版本比较低，使用提供的配置请自行替换内核为1.11，或用自己的低版本配置文件。

debian卸载：  
sudo apt-get remove --purge -y sing-box sing-box-beta  
sudo rm -rf /etc/sing-box

openwrt卸载：  
opkg remove --purge sing-box  
rm -rf /etc/sing-box




