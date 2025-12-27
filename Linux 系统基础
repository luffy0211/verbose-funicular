Linux 系统基础通关大项目（全覆盖核心知识点，通关即达标）
✅ 项目名称：搭建「个人运维基础实训服务器」✅ 项目目标：从 0 搭建一台可用的 Linux 服务器，全覆盖 Linux 基础核心操作（目录 / 文件、权限、用户、进程、网络、软件安装、日志、定时任务），做完即掌握运维岗必备 Linux 基础，对标岗位「系统基础」要求✅ 环境要求：1 台虚拟机（CentOS 7 64 位，无图形化界面，内存 2G+，硬盘 20G+），全程命令行操作，禁止图形化点击✅ 通关标准：所有任务独立完成，命令无报错，结果符合要求，能说清每一步操作的目的
前置准备（开局第一步，必须做好）
安装 CentOS 7，安装时选择「最小化安装」（只装系统核心，无多余软件，贴合运维实战）
开机后默认用 root 用户登录（初始密码自己设置，牢记）
核心要求：全程用命令行，所有操作记录到文本笔记（后续可整理成运维手册）
第一模块：系统初始化配置（基础中的基础，运维第一步）
任务 1：修改主机名，永久生效
操作要求：将主机名改为 ops-training-01
核心命令提示：hostnamectl
验证：重启后执行hostname，输出ops-training-01
任务 2：配置静态 IP，确保能上网
操作要求：IP 设为192.168.100.100，子网掩码255.255.255.0，网关192.168.100.1，DNS223.5.5.5（阿里云 DNS）
核心目录：/etc/sysconfig/network-scripts/（网卡配置文件，文件名通常是 ifcfg-ens33）
验证：ping www.baidu.com能通，ip addr查看 IP 正确
任务 3：关闭防火墙 + 禁用开机自启（学习环境简化，生产环境谨慎）
操作要求：关闭 firewalld 防火墙，禁止开机启动
核心命令提示：systemctl
验证：systemctl status firewalld显示 inactive
任务 4：关闭 SELinux（学习环境简化，生产环境按需配置）
操作要求：永久关闭 SELinux，立即生效
核心文件：/etc/selinux/config
验证：getenforce输出 Disabled
第二模块：目录与文件操作（运维日常高频，必须熟练）
任务 1：目录创建与切换（层级目录实战）
操作要求：在 /root 目录下创建层级目录 /root/ops/work/logs、/root/ops/backup、/root/ops/app，一次性创建多级目录
核心命令：mkdir（带参数实现多级创建）
验证：ls -R /root/ops能看到所有子目录
任务 2：文件创建与内容编辑（vim 必练）
操作要求 1：在/root/ops/work下创建文件test.txt，用 vim 写入内容「Linux 运维基础通关项目 - 柳女侠认证」
操作要求 2：编辑test.txt，在末尾追加一行「日期：202X-XX-XX 主机名：ops-training-01」
核心命令：touch、vim（i 插入、:w 保存、:q 退出、:wq 保存退出）
验证：cat test.txt能看到完整内容
任务 3：文件复制、移动与删除（实战场景）
操作要求 1：将test.txt复制到/root/ops/backup目录，并重命名为test_bak.txt
操作要求 2：将/root/ops/work/test.txt移动到/root/ops/logs目录
操作要求 3：在/root/ops/backup创建空文件del.txt，然后删除该文件（练习删除操作，谨慎用 rm -rf）
核心命令：cp、mv、rm
验证：对应目录下能找到目标文件，del.txt已删除
任务 4：文件内容查看与筛选（日志查询基础）
操作要求 1：查看/root/ops/logs/test.txt的全部内容，查看前 2 行、后 1 行内容
操作要求 2：筛选文件中包含「柳女侠」的行，显示行号
操作要求 3：查看系统日志/var/log/messages，筛选包含「kernel」的内容，实时监控该日志（模拟运维实时看日志）
核心命令：cat、head、tail（-f 参数）、grep（-n 参数）
验证：筛选结果准确，实时日志能动态刷新
任务 5：文件查找（实战刚需）
操作要求 1：在/root目录下查找所有后缀为.txt的文件
操作要求 2：在/etc目录下查找名为passwd的文件，显示完整路径
核心命令：find
验证：找到对应文件，路径准确
第三模块：权限与用户管理（运维核心，保障系统安全）
任务 1：文件权限修改（rwx 必懂）
操作要求 1：查看/root/ops/logs/test.txt的权限（显示属主、属组、权限码）
操作要求 2：将该文件权限改为「属主可读可写可执行，属组可读可执行，其他用户只读」（权限码 754）
操作要求 3：将文件属主改为testuser（先创建用户），属组改为testgroup
核心命令：ls -l、chmod、chown
验证：ls -l查看权限、属主、属组符合要求
任务 2：用户与组创建（运维日常）
操作要求 1：创建用户组testgroup，创建用户testuser，并加入testgroup组
操作要求 2：给testuser设置密码，切换到testuser登录，再切回 root
操作要求 3：给testuser配置 sudo 权限（无需密码执行所有命令）
核心命令：groupadd、useradd、passwd、su、visudo
验证：id testuser能看到所属组，testuser执行sudo ls /root无权限报错
任务 3：特殊权限练习（了解即可，生产常用）
操作要求：给/root/ops/work目录设置粘滞位（防止普通用户删除他人文件）
核心命令：chmod +t
验证：ls -ld /root/ops/work权限末尾显示t
第四模块：进程与服务管理（运维保障核心，解决服务宕机）
任务 1：进程查看与管理（排查服务问题必备）
操作要求 1：查看当前系统所有进程，按 CPU 使用率排序，查看指定进程（比如 bash）
操作要求 2：模拟创建后台进程（执行nohup ping www.baidu.com > /root/ops/logs/ping.log &），找到该进程 PID，杀死该进程
核心命令：top、ps -ef、grep、kill
验证：能找到目标进程，杀死后ps查不到该进程
任务 2：系统服务管理（运维高频，启停服务）
操作要求 1：安装 Nginx 服务（先做准备），查看 Nginx 服务状态
操作要求 2：启动 Nginx，设置开机自启，重启 Nginx，停止 Nginx
操作要求 3：查看 Nginx 服务的监听端口，验证服务是否可用
核心命令：systemctl（status/start/enable/restart/stop）、ss -tulnp
验证：服务状态正常，开机自启配置生效，端口监听正常
第五模块：网络配置与排查（解决网络不通，运维刚需）
任务 1：网络基础操作
操作要求 1：查看服务器 IP 地址、网卡信息
操作要求 2：查看路由表，测试与网关、百度的连通性
操作要求 3：查看系统所有监听端口，筛选 80 端口（Nginx 默认端口）
核心命令：ip addr、route -n、ping、ss -tulnp
验证：信息显示完整，连通性正常
任务 2：网络故障模拟与排查（实战核心）
操作要求 1：模拟网络不通：关闭网卡，再重新启用网卡
操作要求 2：模拟端口占用：启动 Nginx（80 端口），再尝试用其他程序占用 80 端口，排查占用进程并杀死
操作要求 3：测试远程连接：用另一台虚拟机 / 主机 ssh 连接该服务器，成功登录
核心命令：ifdown、ifup、ssh、lsof（或 ss）
验证：故障模拟成功，排查后能恢复正常，远程 ssh 登录成功
第六模块：软件安装与日志管理（运维日常部署 + 排查）
任务 1：软件安装（3 种常用方式，全覆盖）
操作要求 1：用 yum 安装 Nginx、MySQL（mariadb-server）、vim（最小化安装可能没有）
操作要求 2：用 rpm 安装一个软件（比如 wget，下载 rpm 包后安装）
操作要求 3：源码安装 Nginx（下载源码包、解压、编译、安装，对比 yum 安装区别）
核心命令：yum install、rpm -ivh、tar、./configure、make、make install
验证：软件安装成功，能正常启动
任务 2：日志管理（运维排查核心）
操作要求 1：查看 Nginx 日志（访问日志/var/log/nginx/access.log、错误日志error.log），统计访问次数最多的 IP
操作要求 2：查看系统安全日志/var/log/secure，筛选 ssh 登录记录（查看谁登录过服务器）
操作要求 3：日志切割：将/var/log/messages按日期切割（手动切割，模拟日志轮转）
核心命令：grep、awk（统计 IP）、cp、cat /dev/null > 日志文件（清空日志）
验证：日志分析结果准确，日志切割成功
第七模块：数据备份与定时任务（运维重中之重，保障数据安全）
任务 1：数据备份（全量备份实战）
操作要求 1：将/root/ops目录全量备份，打包为ops_backup_202XxxXx.tar.gz（带日期），保存到/root/ops/backup
操作要求 2：解压备份包到/tmp目录，验证备份完整性（对比原目录内容）
核心命令：tar（zcvf 打包、zxvf 解压）
验证：备份包生成成功，解压后内容与原目录一致
任务 2：定时任务（自动化备份核心）
操作要求 1：创建定时任务，每天凌晨 2 点自动备份/root/ops目录，备份包带日期，保留 7 天内的备份（自动删除 7 天前的备份）
操作要求 2：查看当前定时任务列表，测试定时任务（手动触发一次）
核心命令：crontab -e、crontab -l
定时任务示例：0 2 * * * tar -zcvf /root/ops/backup/ops_bak_$(date +\%Y\%m\%d).tar.gz /root/ops && find /root/ops/backup -name "ops_bak_*.tar.gz" -mtime +7 -delete
验证：定时任务配置成功，手动触发后生成备份包
通关验收标准（柳女侠认证）
所有任务独立完成，无报错，每一步操作能说出目的（比如为什么改静态 IP、为什么做定时备份）
核心命令无需查笔记，能熟练敲出（cd/ls/vim/grep/chmod/systemctl/tar 等）
能独立排查基础问题：比如 Nginx 启动失败（查日志、查端口、查配置）、网络不通（ping 网关、查网卡、查防火墙）
所有操作记录完整运维笔记，包含「操作步骤 + 命令 + 验证结果」
关键提醒（避坑指南）
全程用 root 用户操作（学习环境），生产环境严禁 root 直接操作，需用普通用户 sudo
rm -rf命令谨慎用，先确认路径再执行，建议先备份再删除
vim 编辑文件时，别误操作，记牢核心快捷键（i 插入、Esc 退出插入、:wq 保存）
遇到报错先看报错信息，优先查日志，再查命令是否输错、路径是否存在
