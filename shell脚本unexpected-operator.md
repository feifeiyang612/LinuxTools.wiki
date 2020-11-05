参考[https://blog.csdn.net/qk1992919/article/details/60742166](https://blog.csdn.net/qk1992919/article/details/60742166)
因为ubuntu默认的sh是连接到dash的,又因为dash跟bash的不兼容所以出错了.执行时可以把sh换成bash 文件名.sh来执行.成功.dash是什么东西,查了一下,应该也是一种shell,貌似用户对它的诟病颇多.\\
修改sh默认连接到bash的一种方法：\\
sudo dpkg-reconfigure dash \\
选择no即可.