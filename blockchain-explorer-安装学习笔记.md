  总结下这2天的安装学习情况,基于个人的理解,也是刚刚学习.不妥之处,还请见谅.

blockchain-explorer是关于查看和监控区块链的运行情况,具体的介绍请参考[blockchain-explorer](https://github.com/hyperledger/blockchain-explorer)

操作环境情况
* win 10
* VMware workstation
* centos 7 mimi
* secureCRT

 安装注意
1. 安装VMware 需要以管理员身份执行,不然VMware安装没有出现虚拟网络的现象
1. 分配磁盘空间推荐为20Gb, 最小也得10Gb [如果安装标准版本,系统本身需要4,5Gb左右]
1. 如果是mini版本安装,则需要安装必要的一些依赖包,安装blockchain-explorer需要使用命令

我参考文章为 [CentOS 7 最小化安装后的注意事项及一些必备组件的安装](http://blog.csdn.net/f_srion/article/details/54910943)
按照步骤操作就行

按照必要组件/工具 (不分先后)
* 安装nodejs
* docker
* git
* docker compose
* nginx
* go
完成之后,设置环境变量

  如果安装blockchain-explorer介绍所说,执行 脚本 bootstrap-1.0.2.sh 这个消耗时间,和网络速度,同事说可导入docker镜像,暂时不会.
 接着就是按照介绍一步一步的操作.

创建于 2018-01-12 19:59:42