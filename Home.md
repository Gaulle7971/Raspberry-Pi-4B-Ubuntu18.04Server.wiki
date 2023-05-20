Welcome to the Raspberry-Pi-4B-Ubuntu18.04Server wiki!
ROS移植问题：

【1】ROS节点运行在.launch文件里；

【2】然后再考虑src文件夹里的工作包问题；

【3】==先注释，排查问题所在；==
树莓派安装：1804.server版本，需要安装ubuntu-desktop可视化界面：包括 
# 移植步骤

【1】ubuntu1804.server.raspi4.mg文件烧录SD卡
https://blog.csdn.net/Ai_Smith/article/details/110557447
出现start4.elf is not compatible问题：start4.elf和fixup4.dat
https://blog.csdn.net/JifengZ9/article/details/124314080
之后显示器会无显示：修改config.txt文件
https://blog.csdn.net/weixin_44575660/article/details/107992824

【2】连wifi，直接修改/etc/betplan/50-cloud-init.yaml文件；==注意冒号后有空格==
https://blog.csdn.net/qq_30613365/article/details/120739069
ifconfig看是否安装成功；查询ip

【3】安装ssh,远程操控
https://blog.csdn.net/future_ai/article/details/81701744?ops_request_misc=%257B%2522request%255Fid%2522%253A%2522167799024916800197029885%2522%252C%2522scm%2522%253A%252220140713.130102334..%2522%257D&request_id=167799024916800197029885&biz_id=0&utm_medium=distribute.pc_search_result.none-task-blog-2~all~top_positive~default-1-81701744-null-null.142^v73^insert_down4,201^v4^add_ask,239^v2^insert_chatgpt&utm_term=ubuntu%E5%AE%89%E8%A3%85ssh&spm=1018.2226.3001.4187

【4】更换源，sudo vim /etc/apt/sources.list，换成清华源，把https的s去掉,改成ubuntu-ports
https://blog.csdn.net/qq_35451572/article/details/79516563?ops_request_misc=%257B%2522request%255Fid%2522%253A%2522167797746016800184118843%2522%252C%2522scm%2522%253A%252220140713.130102334..%2522%257D&request_id=167797746016800184118843&biz_id=0&utm_medium=distribute.pc_search_result.none-task-blog-2~all~top_positive~default-1-79516563-null-null.142^v73^insert_down4,201^v4^add_ask,239^v2^insert_chatgpt&utm_term=ubuntu%E6%8D%A2%E6%BA%90&spm=1018.2226.3001.4187
时间同步：$ sudo timedatectl set-timezone Asia/Shanghai

【5】静态ip配置，sudo vim /etc/dhcpcd.conf
https://blog.csdn.net/Ai_Smith/article/details/110557447
sudo vim /etc/netplan/50-icloud-yaml
把render：NetworkManager去掉；
配置wifi的ip网址，把version：2放在最后；
安装openssh-server

【6】安装ros-melodic
https://blog.csdn.net/fur_pikachu/article/details/127985057?ops_request_misc=&request_id=&biz_id=102&utm_term=ubuntu1804%20server%20%E5%AE%89%E8%A3%85ros&utm_medium=distribute.pc_search_result.none-task-blog-2~all~sobaiduweb~default-1-127985057.142^v73^insert_down4,201^v4^add_ask,239^v2^insert_chatgpt&spm=1018.2226.3001.4187 用清华源，换ROS软件源
出现sudo: unable to resolve host ubuntu: Connection timed out：
https://blog.csdn.net/qq_18649781/article/details/86381759
直接下载ros包：
https://blog.csdn.net/qq_30267617/article/details/115028689
设置环境变量，测试：
https://blog.csdn.net/hxj0323/article/details/121215992
roscore
rosrun turtlesim turtlesim_node
rosrun turtlesim tutle_tel

【7】移植ROS程序
	catkin_make
	source devel/setup.bash
	修改.launch文件
	roslaunch airbearing airbearing.launch
	引脚配置：
https://blog.csdn.net/Sanmmul/article/details/124149772

【7.1】树莓派ubuntu串口调试：
使用minicom测试：minicom -D /dev/ttyAMA0 -b 115200
sudo chmod 777 .dev.ttyAMA0（编辑cmdline=nobtcmd.txt文件，把console=ttyAMA0（或者serial0）,115200语句删除，不用每次设置最高权限，一劳永逸）

sudo ps -e |grep ssh;

【8】出现catkin_make未安装catkin的错误：
source一下即可解决；
