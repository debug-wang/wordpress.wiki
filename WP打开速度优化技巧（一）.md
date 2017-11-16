第一部分：谷歌的问题

现象对于Wordpress初学者来说，不论是Wordpres网站前台还是管理后台，操作反应都是特别特别慢，一个操作反应要等上20秒。

原因：这是由于Wordpress系统默认使用谷歌字体，在国内谷歌域名被屏蔽，所以导致操作反应慢。对于很多商业主题默认使用了谷歌字体、谷歌ajax库、谷歌地图等谷歌服务，所以导致网站前台访问速度慢。

原理：googleapis.com被屏蔽，但谷歌这些库的确是好东西，国内360给予镜像，地址是useso.com，内容与谷歌的一样，国内速度快。

解决方法：对于后台：找到Wordpress这个文件 \wp-includes\script-loader.php，找到：fonts.googleapis.com，全部替换 成：fonts.useso.com。或者干脆把“googleapis”替换成“useso”。对于前台：近期测试了很多替换插件，网上推荐的大部分已 经不管用了，后来发现这个最有用，而且更新比较勤：“Useso take over Google”，近几个月测试只是这个最好用。