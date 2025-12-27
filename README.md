# 运维学习路线（实操为主）🎯

本指南按阶段、按能力拆解，目标是把你从零带到能胜任运维/系统工程岗的水平。每一阶段都以“实操 + 总结”为主线：看完学会做，做完记得写文档与复盘。

---

## 目录
- 第一阶段：Linux 系统基础
- 第二阶段：基础运维保障
- 第三阶段：自动化与工具实践
- 第四阶段：云原生进阶
- 第五阶段：协作与软素质
- 第六阶段：加分项
- 学习计划（时间安排）
- 关键提醒 & 避坑

---

## 第一阶段：Linux 系统基础（重中之重）
目标：吃透基础命令和系统核心，能独立操作 Linux 服务器。  
推荐发行版（优先掌握两种）：
- 主力：CentOS 7/8（企业线下集群常用）
- 辅助：Ubuntu Server（云/容器环境常用）

练习环境：
- 本地虚拟机（VMware/VirtualBox），至少 2 台，纯命令行操作（不要用图形界面）
- 模拟集群与远程连接

核心知识点（必须熟练，不用每次查）：
- 基础命令（每日练）
  - 目录/文件：`cd` `ls` `pwd` `mkdir` `rm` `rmdir` `cp` `mv` `touch`
  - 查看/编辑：`cat` `less` `more` `tail -f` `head` `vim`（必会：i, :w, :q, :q!, :wq）
  - 查找：`find`、`grep`（`grep -n`、`grep -v`）、`which`
  - 权限：`chmod`、`chown`（理解 rwx、属主/属组）
  - 系统信息：`df -h` `free -h` `top`/`htop` `uname -r` `hostname`

- 系统核心
  - 用户/组：`useradd` `userdel` `usermod` `groupadd`，`visudo` 配置 sudo
  - 进程：`ps -ef`、`kill`/`killall`、`nohup`、`&`
  - 网络：`ifconfig`/`ip addr`、`ping`、`telnet`、`netstat`/`ss`（`ss -tulnp` 必记）
  - 软件管理：`yum`（CentOS）/`apt`（Ubuntu）、`rpm`/`dpkg`

实操建议（写笔记）：
- 给 2 台虚拟机配置静态 IP，互相 ping 通，使用 `ssh user@IP` 远程连接
- 模拟：创建目录、批量复制、修改权限、用 `vim` 编辑配置、实时查看日志 `tail -f /var/log/messages`
- 排查场景：磁盘满（`df -h`）、内存占用高（`top`）、端口被占（`ss -tulnp | grep 端口号`）

---

## 第二阶段：基础运维保障（岗位刚需）
目标：能独立完成日常运维任务，保障系统/业务稳定。

1) 服务器日常维护（每天做）
- 日常巡检脚本：自动检查 CPU/内存/磁盘/端口/核心服务（nginx/mysql）
- 日志查询：定位业务日志（通常在 `/var/log/` 或业务目录），用 `grep` 过滤，区分 info/warn/error

2) 系统补丁更新
- CentOS：`yum update -y`
- Ubuntu：`apt update && apt upgrade -y`
- 测试环境先行，再到生产

3) 数据备份（运维核心）
- 原则：全量 + 增量、异地、定期校验
- 常用命令：
  - 打包：`tar -zcvf backup.tar.gz /path/to/dir`
  - 解压：`tar -zxvf backup.tar.gz`
- 定时备份：`crontab -e`（示例：每天凌晨 2 点备份）
  - 例子：`0 2 * * * tar -zcvf /backup/log_$(date +\%Y\%m\%d).tar.gz /var/...`

4) 监控告警（先懂逻辑再用工具）
- 手动：用 `top`/`df`/`free`/`ss` 写阈值告警脚本
- 入门工具：Zabbix（配置 CPU/内存/磁盘/端口监控并发送邮件告警）
- 故障排查流程示例：
  - 网络：`ping` 网关 → `ping` 目标 → `telnet` 端口 → 检查防火墙（firewalld/iptables）
  - 服务宕机：`ps` → `tail -f` 日志 → 检查配置 → `systemctl restart 服务名`
  - 原则：先恢复服务，再查根因

5) 服务部署（实操）
- 核心练习：Nginx、MySQL（全程命令行）
- 流程：安装 → 配置 → 启动 → 开机自启（`systemctl enable`）→ 验证

---

## 第三阶段：自动化与工具实践（提升效率）
目标：用脚本/工具替代重复操作，提升效率。

1) Shell 脚本（必学）
- 核心：能写批量执行、日志分析、服务启停脚本
- 必学语法：变量、if、for、函数、参数
- 三个必做脚本：
  - 批量执行命令（SSH 免密 + for 循环）
  - 日志分析（统计 error 次数、时间筛选）
  - 服务监控（若服务宕机自动重启并记录告警日志）

示例：批量执行（伪代码）
```bash
for host in host1 host2 host3; do
  ssh $host "df -h"
done
```

2) Python（加分）
- 用于更复杂的数据处理、自动化任务
- 学会 `os`/`subprocess`、`paramiko`
- 实战：批量采集多台机器 CPU/内存，输出表格（CSV/Excel）

3) Docker（基础）
- 概念：镜像、容器、仓库
- 常用命令：
  - 拉取镜像：`docker pull`
  - 运行容器：`docker run`
  - 查看：`docker ps` / `docker images`
  - 进入容器：`docker exec -it CONTAINER /bin/bash`
- 实操：用 Docker 部署 Nginx，理解与原生部署的差异

4) 运维文档（必须）
- 服务器信息表（IP、用途、配置、负责人）
- 操作手册（部署步骤、故障排查、备份流程：一步一命令）
- 规范文档（巡检、权限、变更流程）

---

## 第四阶段：云原生进阶（加分）
目标：掌握基础 K8s 与云原生监控（运维侧重部署/运维/排查）。

1) Kubernetes（K8s）
- 前提：Linux + Docker 熟练
- 环境：Minikube（单节点，适合学习）
- 必懂资源：
  - Pod：`kubectl get pods`、`kubectl logs`、`kubectl exec`
  - Deployment：扩缩容、滚动更新、回滚
  - Service：NodePort/ClusterIP、服务发现
  - Namespace：资源隔离
- 实操任务：用 K8s 部署 Nginx，做 2 个副本，暴露服务，扩容到 5 个并回滚（全部用 YAML + kubectl）

2) 监控进阶：Prometheus + Grafana
- 在 Minikube 上部署 Prometheus & Grafana，采集 K8s 指标，做可视化与告警

---

## 第五阶段：协作与软素质（加分项）
运维不只技术，沟通与责任心决定上限。

- 责任心：所有操作先备份，生产改动先在测试验证
- 沟通：学会用“现象 → 排查步骤 → 当前进展”来表达问题
- 学习能力：关注官方文档与技术动态（Linux、K8s 等）
- 抗压能力：模拟故障演练（服务宕机、磁盘满），训练冷静排查思路

---

## 第六阶段：加分项（丰富简历）
- 做项目：整合 Linux 运维 + 脚本自动化 + Docker/K8s，写成项目总结
- 写博客：把学习过程、脚本、排查思路写成文章（面试中非常加分）
- 了解云服务：阿里云/腾讯云基础操作与实例管理

---

## 学习计划（可落地时间表）
| 阶段 | 时间 | 目标 |
|---|---:|---|
| 第一阶段 | 1–2 个月 | Linux 基础 + 系统常用命令，能独立操作服务器 |
| 第二阶段 | 1 个月 | 日常运维保障、备份与监控实战 |
| 第三阶段 | 1 个月 | Shell/Python 脚本、Docker、文档规范 |
| 第四阶段 | 1–2 个月 | K8s + Prometheus/Grafana 进阶 |
| 最后整理 | 1 个月 | 项目整合、博客、复盘与简历准备 |

---

## 关键提醒（避坑）
- 别只看视频不动手：运维是实践驱动，所有命令都要亲自敲
- 先打牢基础，再学 Docker/K8s
- 备份不校验 = 没备份（定期恢复校验）
- 重视日志：遇事先查日志，养成习惯

---

## 常用命令速查（可保存到笔记）
- 查磁盘：`df -h`
- 查内存：`free -h`
- 查进程：`ps -ef | grep <name>`
- 查端口：`ss -tulnp | grep <port>`
- 日志查看：`tail -f /var/log/messages`
- systemctl：`systemctl status <service>` / `systemctl restart <service>` / `systemctl enable <service>`

---

如果你愿意，我可以基于这个 README 生成：
- 更短的版本用于个人主页
- 英文翻译版
- 可打印的学习清单（Markdown → PDF）
选一个告诉我就行，我会把文件生成好。🚀
