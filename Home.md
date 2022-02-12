Welcome to the kmusubi wiki!

2022/2/12(周六)  日本儿童食堂网站建设志愿者项目KickOff会
1. 日本时间晚上8点腾讯会议线上集合，每人使用1~2分钟作自我介绍。
2. 项目说明会，项目内容，项目目的，项目周期，使用技术，通过该项目的实践，能够学到什么？

儿童食堂的数据来源是有地推人员去跟商家谈判，因为本身是非盈利的自愿者活动，对于餐饮店也有引流作用，所以很多餐饮店是非常愿意合作的。
加入进来的餐饮店多了以后，能够提供给儿童免费就餐的选择也多，帮助了困难家庭的儿童的同时，也帮助餐饮店的广告宣传。

项目周期目前没有什么限制，但是拖的太久也不利于项目进展，由于大家也都是兼职，并没有全部的时间投入，所以目标定为1年吧。

使用技术是免费使用的开发软件wordPress作为基础软件包，在此基础上进行改造。
通过该项目的实践，能够学习到以下知识。
* 项目管理相关知识
* 项目开发流程(需求定义，概要设计，基本设计，详细设计，写代码，测试，资源管理，资源发布)
* Git/Github/团队协作/wordPress/HTML/CSS/JavaScript/PHP/XAMPP/SQL/数据移行/服务器/域名/企业邮箱
* 培养自主学习的能力
3. 关于wordPress的介绍
具体大家可以百度，谷歌，和查看官网的说明，以及各种视频平台bilibili，Youtube，小红书，快手，抖音等知识分享型博主。
什么是CMS？内容管理系统。具备后台管理画面，网页投稿不需要编辑HTML文件，通过ftp文件传输到服务器，可以直接通过后台管理画面编辑网页内容，提交到服务器。
wordPress.com和wordPress.org有什么区别？
4. 本项目的参考网站
5. 本项目之外，wordPress能做成什么样的网站？
info.cookpad.com
6. wordPress运行的本地环境搭建
方法1 从wordPress官网下载最新的软件包和安装XAMPP工具包，进行环境搭建。
方法2 使用山狼上传到github上的wordPress软件包和SQL数据进行本地环境搭建。方法2中可以使用kmusubi和ITCompany。

安装步骤的细化:
下载XAMPP，安装。Mac的朋友可以参照https://blanche-toile.com/web/mac-xampp的安装手顺。
下载wordpress，解压后把软件包放到C:\xampp\htdocs\下面，wordpress命名成kmusubi。C:\xampp\htdocs\kmusubi
配置wp-config-sample.php改成wp-config.php
配置完之后，通过XAMPP的MySQL管理页面追加数据库。数据库名字可以自己定，但是要和wp-config.php配置的一致。也可以统一成LAA1310979-kmusubi。
导入提供的数据内容\kmusubi\docs\008_データ移行\LAA1310979-kmusubi.sql,选择新创建目标数据库，导入LAA1310979-kmusubi.sql。

wp-config.php
define('DB_NAME', 'LAA1310979-kmusubi');

/** MySQL データベースのユーザー名 */
define('DB_USER', 'root');

/** MySQL データベースのパスワード */
define('DB_PASSWORD', '');

/** MySQL のホスト名 */
define('DB_HOST', '');

7. 完成以上步骤的环境构建后，输入http://localhost/kmusubi/wp-admin，账号/密码: test,进入后台管理页面。简单的网站的话，基本上在后台管理就能搭建出漂亮的个人网站。

8. 根据人员属性，能力，做简单的分组。