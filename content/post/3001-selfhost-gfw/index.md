+++
title = "如何自建梯子翻墙（新手友好版）"
date = "2026-03-08"
tags = [
    "GFW","docker","reality","vless"
]
[params]
  no_toc = false
  no_date = false
+++

> 截止到 2026.12.08，本文的翻墙攻略仍然可以使用。但是：
>
> 1. 本文介绍的搬瓦工 2026.10 全面涨价，最便宜的每年 $49 的服务器变成了 $99，本文以后会更新其它 vps 供应商的自建翻墙攻略。
>
> 2. 最近 GFW 技术进步，技术比以前复杂了一些。在运行攻略 6 条命令的 第 5 条之前，建议尽量按照提示，寻找适合自己的伪装网站。

## 0.介绍：如何简单地自建梯子翻墙的教程

这是一篇教程，面向非技术人士，讲述如何用最简单的流程，自行购买海外服务器，自建梯子翻墙。

> 注意，中国区的苹果手机用户，请先参见[本文第 4 部分的翻墙工具](#4%E4%BD%BF%E7%94%A8%E5%A6%82%E4%BD%95%E5%9C%A8%E7%94%B5%E8%84%91%E5%92%8C%E6%89%8B%E6%9C%BA%E4%B8%8A%E4%BD%BF%E7%94%A8%E7%BF%BB%E5%A2%99%E8%B4%A6%E5%8F%B7)。如果你没有海外的苹果账号，很可能无法用本文的方法翻墙！
> 以及，本文提到的，购买 VPS 的网站、下载翻墙工具、以及这篇文章本身，可能需要你先能翻墙。

和寻找购买翻墙账号（所谓「机场」）相比，最隐蔽、最安全、也最划算的翻墙方式，从来都是自建梯子。

- 首先是安全性，很多大家能在国内买到的机场，本身就带有官方色彩，你通过这些机场上网，上网可能仍然受到监控；
- 如果机场运营方被抓，你和机场的交易付费，可能被追踪甚至追究；
- 购买的机场，因为用的人多，更容易被国家防火墙（GFW）识别而被封禁；自己建的梯子，如果只给自己和几个亲友用，反而不容易被盯上；
- 机场也可能中断服务跑路……总之，如何寻找安全而靠谱的机场，本身也是一个难题；
- 自建的梯子更划算。以搬瓦工服务器为例，无折扣的情况下，每年 $49.99 美金，折合每月人民币￥30。每个月的流量限额为 1TB，可以和几个私密亲友同时使用，不限设备数量。这个性价比，应该远远超过购买的机场。

在这里，我们试着提供一篇攻略，希望能尽量简单，让非技术人士只需要逐行复制几个指令，就能自己动手建一个梯子。

- 这不是一篇教你如何运营机场的攻略。它没有为每个人建不同的账户、监控他们的流量、乃至计费；仅仅是用最简单的方式，生成一个翻墙账号。这个账号可以在很多个设备上一起用，也可以分享给你信任的亲友（如果每月 1TB 还会因为超出用量而争执，那就算了……），但无论如何，不要把账号流传给外人。
- 这也不是一篇，如何更好使用自建服务器（VPS）的攻略。[本站的其它文章](https://selfhostvps.github.io/)，致力于向大家介绍，如何在自己的海外服务器（VPS）上，使用各种便捷的工具：网盘、笔记、博客、密码管理、私密聊天、社群讨论……但这些存在更高的技术门槛。这篇攻略里，关于服务器的设置，做了很多简化，它的安全性和扩展性并不完美，但对于一架梯子来说，足够了。

这篇攻略包括以下步骤：

1. 购买海外服务器（VPS）；
2. 初始化服务器，进入命令行界面（ssh、或者服务商自带的界面）；
3. 在服务器安装翻墙服务，获得翻墙账号；
4. 在自己的电脑和手机上使用翻墙账号。

---

## 1.购买：海外服务器

首先，买哪一家的服务器，需要考虑的因素。如果只是用来建翻墙梯子，只需要考虑四点：

1. 海外服务器在国内的访问速度；
2. 每月的流量限额；
3. 价格；
4. 你买到的服务器的 ip 地址，会不会已经被国内封了？

如果你还计划用这台服务器做其它事情（譬如练习建个网站），还需要考虑更多：CPU、内存、硬盘……但如果只是梯子的话，上面四点足够了。事实上，很多专门用来做梯子的服务器，同样价格下，也会更偏向提供更多速度和流量，机器本身性能不高，也做不了太多额外的事情。

网上有很多各家服务器的对比，这里就无脑**推荐 bandwagonhost.com** （搬瓦工）了。当然，访问这个网站本身，也是要先翻墙的。

搬瓦工的付费方式，包括信用卡、支付宝、银联、微信……用国内的支付方式当然不安全；不过，在当今的监管力度下，如果不涉及运营机场，只是付款买个服务器，应该还不至于被找麻烦。

搬瓦工最基本的[服务器产品](https://bandwagonhost.com/order/basic/Los%20Angeles/USCA_2)，个人用足够了：

- 年费 $99.99
- 每月 2TB 流量
- 1G 网速，国内实测下载 18MB/秒、上传 6MB/秒，当然，多人同时使用会变慢
- 内存 2GB，磁盘 40GB。运行系统和安装梯子，会占用不到 300MB 内存，8GB 磁盘。如果你会玩，还有足够的空间跑个 blog ^^

更高一档的[服务器，年费 $299.99 或季付 $89.99](https://bandwagonhost.com/order/ecommerce/Los%20Angeles/USCA_9)，同样每月 2TB 流量，机器性能也不变；但速度更快，可以在全球 12 个机房切换，尤其是一些具备 [CN2 GIA 线路](https://bandwagonhost.com/cn2gia-vps.php)的机房，连通中国大陆的网速更快。不差钱的用户可以考虑。但是

1. 首先，**不建议买机房在香港的服务器**，虽然香港的网速可能更快一点，但是，香港仍然存在着相当程度的网络封禁。很多和[香港时代革命](https://zh.wikipedia.org/zh-hk/%E5%8F%8D%E5%B0%8D%E9%80%83%E7%8A%AF%E6%A2%9D%E4%BE%8B%E4%BF%AE%E8%A8%82%E8%8D%89%E6%A1%88%E9%81%8B%E5%8B%95)相关的网站，[被香港封禁](https://www.bbc.com/zhongwen/trad/chinese-news-55729016)。以及，很多 AI 厂商（譬如 OpenAI）并不对香港提供服务，翻墙到香港仍然不能使用 ChatGPT ……
2. 那些连中国网速更快的 [CN2 GIA 机房](https://bandwagonhost.com/cn2gia-vps.php)，也是很多商用机场的优选机房。在中国大陆严打翻墙的时期，可能因为商用机场的 ip 被查封，而导致附近的你的 ip 也被查封，所以还不如躲远一些……其实，最便宜的年费 $49.99 的 VPS，个人上网确实足够用了。

另外，**关于搬瓦工的优惠码和邀请码**：

>上网搜 搬瓦工优惠码，有时会有。在付款时输入，有大概 6% 的优惠（最近没有了）；
>
>邀请其它人注册购买搬瓦工，可以获得你的下线付款的 22% 的提成，还是很多的！**本站的邀请码**链接为：[https://bandwagonhost.com/aff.php?aff=80635](https://bandwagonhost.com/aff.php?aff=80635)  欢迎大家通过我们的链接注册搬瓦工。本站获得的提成收入，将**全部用于为国内需要翻墙的社群提供援助**。读者注册后，也可以在 [Affiliate 页面](https://bandwagonhost.com/affiliates.php)开通提成功能，再去邀请其他人，但要注意身份保密。

具体购买的过程，大家应该自己看英文界面，就能搞定吧？

1. 进入网站 https://bandwagonhost.com/ （需要翻墙）；
2. 选择[最初级的产品（Basic VPS）](https://bandwagonhost.com/order/basic)，然后选择机房和数据中心（建议不要选香港），[洛杉矶这个](https://bandwagonhost.com/order/basic/Los%20Angeles/USCA_2)用的大公司多，口碑好一点。但是不同的海外机房，在中国大陆的不同地区，访问速度并不一致。[这个网站](https://www.bandwagonhost.net/test-ip)提供了搬瓦工不同的机房的速度测试，可以先测一下，选个网速快的；
3. 选第一行年费 $99.99 的方案，加入购物车；
4. 在购物车里可以输入优惠码 Promotional Code，验证优惠码后，进入 Checkout；
5. 填写注册信息，需要一个有效的电子邮件地址，其它姓名住址，乱填也可以；
6. 选择付款方案，付费。

[这个网站](https://www.bandwagonhost.net)有更详细到每一步的[中文购买教程](https://www.bandwagonhost.net/716.html)，大家可以参考一下。当然，网站里的链接都是带着它家的提成代码的。

---

## 2.登录：初始化服务器

### 进入搬瓦工的管理界面

这时，你已经完成了搬瓦工（或者其它家服务器）的注册与购买。在搬瓦工页面的右上方，进入 Client Area。

在网页菜单中，选择 Services - My Services，可以看到你购买的服务器。点击 Manage 下方的齿轮图标，Open KiwiVM，进入服务器的设置页面。

在 KiwiVM 界面的 Main controls 中，可以看到你购买服务器的使用信息，以后可以随时登录到这里，查看你使用了多少流量

- ip 地址
- 启动、停止 服务器的按钮
- 内存（RAM）和硬盘（Disk usage）的使用量
- 本月已使用多少流量（Bandwidth usage）

![](01011-main-controls-stop.jpg)

此时可以检查一下（参照本文[末尾的说明](#%E6%A3%80%E6%9F%A5-vps-%E7%9A%84-ip-%E6%98%AF%E5%90%A6%E8%A2%AB%E5%B0%81)），新的 VPS 的 ip 地址，是不是已经被中国大陆封禁了？多数情况下，搬瓦工服务商会确保，最初给你的 ip 是没有被封禁的。

然后，重装系统。

### 重装系统

首先在 Main controls 里，点击 Stop，把正在运行的服务器停止。

![](01012-stopping.jpg)

点击左边的 Install new OS，给服务器安装操作系统。在右侧页面列出来的操作系统里，选择最下方的 Ubuntu-24.04，勾选确认框后，点击 Reload。

![](01013-new-os-1.jpg)

下一步的页面里，显示正在重装系统，同时，会生成一个根用户的密码（root password），把这个密码记录下来。——如果只是按照本站教程，在搬瓦工的网页里自建梯子，应该是用不到这个密码的；但如果你有更高级的需求，需要自行远程登录 VPS 服务器，这个密码是必须的。

![](01014-new-os-2.jpg)

在上面的页面，点击 Go Back 后，会显示安装进度，几分钟后安装完毕。

![](01015-new-os-3.jpg)

安装完毕后，进入 Main control，查看系统是否处于 Running 状态。

![](01015-new-running.jpg)

### 进入 VPS 的命令行界面

#### 搬瓦工网页自带的命令行界面

搬瓦工的 KiwiVM 网页上，自带一个简易的，用来进入 VPS 命令行界面的入口。新人使用这个界面就足够了。本文下一节的安装翻墙服务的命令，都做了相应的优化，可以在这个简易界面里运行。

点击左边栏的 Root shell - Basic，看到右边黑色屏幕中的命令行提示符 

```
[root 	/]#
```

就可以进入下一阶段，复制命令，安装梯子软件。

![](01016-root-shell.jpg)

#### 或者，使用专门的 ssh 软件登录 VPS

有能力的用户，也可以如本站[另一篇文章所示](/post/2001-new-vps-setup/#1-%E4%BD%BF%E7%94%A8-ssh-%E7%99%BB%E5%BD%95%E5%88%B0-vps)，从自己的电脑通过 ssh 工具连接 VPS。需要之前重装系统时显示的 root 根用户密码。

---

## 3.安装：复制 6 行命令，在 VPS 安装翻墙服务

本文的翻墙教程，使用 Reality 技术，和之前的翻墙技术相比，更加隐蔽，省略了自己购买、验证域名的步骤。关键的程序，采用了 [wulabing 制作](https://github.com/wulabing/xray_docker/tree/master/reality)的 Docker 程序包，让安装过程更为简单。

一共有 6 行命令，在 root # 提示符后面，复制下面的命令，然后按回车键执行。直到提示符再次出现，复制运行下一条命令。运行效果大致如图（一些命令已经过修改，和演示图片上的有些不一致，以下文的命令为准）：

![](0300-commands.jpg)

1. 更新系统软件

```
apt-get update
```

2. 安装系统防火墙

```
apt-get -f install ufw fail2ban
```

3. 启动、配置防火墙。

```
ufw enable && ufw allow 443
```

4. 安装 Docker，一个可以简化安装过程的工具

```
curl -fsSL get.docker.com -o get-docker.sh && sh get-docker.sh
```

5. 安装梯子程序，命令里的 `VPN_SITE=goodtimer.net`，如果**有技术能力的话，强烈建议改成其它的适合自己服务器 ip 地址的伪装网站**。可以参考本文末尾【[选择合适的伪装网站](/post/3001-selfhost-gfw/#%E9%80%89%E6%8B%A9%E5%90%88%E9%80%82%E7%9A%84%E4%BC%AA%E8%A3%85%E7%BD%91%E7%AB%99)]】的部分。

```
VPN_SITE=goodtimer.net && VPN_PORT=443 && docker run -d --name xray_reality --restart=always --log-opt max-size=10m --log-opt max-file=3 -p $VPN_PORT:443 -e EXTERNAL_PORT=$VPN_PORT -e DEST=$VPN_SITE:443 -e SERVERNAMES=$VPN_SITE wulabing/xray_docker_reality:latest
```

6. 获得翻墙账号
```
docker cp xray_reality:/config_info.txt ./ && cat config_info.txt
```

安装完成！！

最终的账号，长相是这个样子的
```
vless://07e947d3-0028-47e5-a761-c706203a9781@123.123.123.123:443?encryption=none&security=reality&type=tcp&sni=goodtimer.net&fp=chrome&pbk=L7ILrfR3VuLhHIn6CjCMlWrfTj9JsMJoHUQooqxc4R8&flow=xtls-rprx-vision#123.123.123.123-wulabing_docker_vless_reality_vision
```


## 4.使用：如何在电脑和手机上使用翻墙账号

并不是所有常见翻墙软件，都支持本文生成的翻墙账号（譬如著名的 SSR 小火箭，就还没有支持最新的 vless reality 协议）。本文只是简单地列出了，各个平台的一些可用的工具；并不能列举所有。

本文也并没有为每个软件，写出手把手的截屏教程，工作量太大。所以目前只是粗略地介绍一下，以后视需求进行补充。大家可以自行搜索相应的软件的使用教程。

### android 安卓手机

- 推荐用 [v2rayNG](https://github.com/2dust/v2rayng)，从 github [直接下载 apk](https://github.com/2dust/v2rayNG/releases) 安装，默认下载 [universal 版本](https://github.com/2dust/v2rayNG/releases/download/2.0.15/v2rayNG_2.0.15_universal.apk)就可以。

### ios 苹果手机

对于国内用户而言，苹果手机的翻墙，是最麻烦的。

- 如果你只有国区的苹果账号，那么，应该没有任何已知的方法，可以为苹果手机安装，支持自建翻墙账号的软件。苹果商店里搜到的翻墙软件，都是软件商本身在卖机场的，就像本文开头说的，安全性和稳定性都存在问题。
- 所以，苹果手机唯一的方法，大概是先去弄个海外的苹果账号，就可以在苹果商店下载这些翻墙程序：
	- v2box，[官网？教程](https://v2rayn.org/)，[下载地址](https://apps.apple.com/en/app/v2box-v2ray-client/id6446814690)。有广告，据说休眠时也会掉电量，但翻墙功能本身，似乎比其它软件更好用一些。
	- v2RayTun，[官网](https://v2raytun.com/)，[下载地址](https://apps.apple.com/en/app/v2box-v2ray-client/id6446814690)。
	- 最近新出的 Anywhere Proxy，群友反映比上面两个好用，[下载地址](https://apps.apple.com/us/app/anywhere-proxy/id6758235178)。

另外，如果你在家里的局域网（wifi）使用 iphone 或 ipad，而 wifi 里有其它电脑。可以在其它电脑上配置翻墙软件后，让 iphone 连接同一 wifi 里的电脑进行翻墙。大致的教程可以[看这篇帖子](https://github.com/bannedbook/fanqiang/blob/master/ios/fqByLan.md)。最新的 PC 端的 v2rayN 软件，允许其它设备一起翻墙的开关在：Settings - Core: basic settings - Allow connections from the LAN

### windows 电脑

-  v2rayN（[官网](https://v2rayn.2dust.link/)，[github](https://github.com/2dust/v2rayn)），支持 Windows、Linux、MacOS，可从 github [直接下载 apk](https://github.com/2dust/v2rayN/releases) 安装包，具体哪个平台下载哪个安装包，可以参见[官网的说明](https://github.com/2dust/v2rayN/wiki/Release-files-introduction)。Windows 通常下载 v2rayN-windows-64.zip 即可。具体使用教程可以[参见这篇文章](https://v2rayn.org/)中的 "剪贴板导入教程" 部分，复制上面生成的 vless:// 地址，在软件中从剪切板导入。

### macos 苹果电脑

如果你使用的是 ARM 架构（Apple silicon）的 Mac 电脑，那么理论上来讲，任何手机上的 iOS 程序，也都可以在电脑使用。同时，也有专门为电脑设计的客户端：

- 刚刚提过的 v2rayN（[官网](https://v2rayn.2dust.link/)，[github](https://github.com/2dust/v2rayn)），支持 Windows、Linux、MacOS，可从 github [直接下载 apk](https://github.com/2dust/v2rayN/releases) 安装包，具体哪个平台下载哪个安装包，可以参见[官网的说明](https://github.com/2dust/v2rayN/wiki/Release-files-introduction)。具体使用教程可以[参见这篇文章](https://v2rayn.org/)中的 "剪贴板导入教程" 部分，复制上面生成的 vless:// 地址，在软件中从剪切板导入。
- 有个 v2rayu 也可以用，但不是开源软件，大家酌情。[英文官网](https://en.v2rayu.org/)很清爽，[中文官网](https://v2rayu.org/)有详细教程但广告超级多（（

## 5.备注

1. 这篇教程面向单纯购买 VPS 只是为了翻墙的用户，对 Linux / Docker 有经验的用户，可以根据自己需要更改（关键只是第 5 条命令而已），参照本站的《[自建翻墙 - 高级篇](/post/5507-selfhost-gfw-docker-compose/)》，使用更加便于管理的 docker compose，也可以参考 [wulabing 的 Dockerfile 文件](https://github.com/wulabing/xray_docker/blob/master/reality/Dockerfile)，自行编译更安全的版本。

2. 如果需要停止翻墙程序，只需要根据相应的容器名称，运行：

```
# 停止翻墙程序
docker stop xray_reality
# 重新启动翻墙容器
docker start xray_reality
```

使用上面的命令，重新启动翻墙程序后，原有的翻墙账号不会改变。如果想要作废原有的账号，重新生成翻墙账号，需要运行：

```
# 停止翻墙程序
docker stop xray_reality
# 删除当前翻墙配置
docker rm xray_reality
```

然后重新运行正文 [6 条翻墙命令中的 5 6 两条](/post/3001-selfhost-gfw/#3%E5%AE%89%E8%A3%85%E5%A4%8D%E5%88%B6-6-%E8%A1%8C%E5%91%BD%E4%BB%A4%E5%9C%A8-vps-%E5%AE%89%E8%A3%85%E7%BF%BB%E5%A2%99%E6%9C%8D%E5%8A%A1)，就可以生成新的翻墙账号。


## 6.其它

### 选择合适的伪装网站

本文使用的 Reality 翻墙技术，是目前比较隐蔽的，而且和其它翻墙技术相比，它不需要专门购买域名，比较方便。这项技术把翻墙的流量，伪装成访问其它网站的流量。早年，很多人随便选个网站，伪装成微软、苹果之类的大站就可以了，但最近随着 gfw 的发展，选这种大站很容易被识别。所以要精心选择伪装的网站，也就更加重要。

选择的需要伪装的网站，需要满足：

- 网站本身没有被封，可以从国内访问；
- 技术上：支持 TLS 1.3，密钥交换支持 X25519，支持 HTTP/2；
- 尽量避开使用 cloudflare 之类 CDN 的网站； 
- 尽量避开热门网站如微软、苹果；
- 尽量选择和自己服务器 ip 地址临近的网站（有条件的话，使用自己的域名建伪装站更好）。

有一些工具，可以自动检测自己 vps ip 附近的，满足这些要求，可以用来伪装的网站。如 [RealiTLScanner](https://github.com/XTLS/RealiTLScanner/releases/tag/v0.2.1)（这里有 Windows 版的[图形界面](https://github.com/EikeiDev/RealiTLScanner-GUI)）、[RealityChecker](https://github.com/V2RaySSR/RealityChecker)（进一步检测，在 Linux / Mac 命令行使用），都需要一些命令行的操作。

有能力的话，在服务器上，逐条执行下方的命令（ # 开头的是说明，可以忽略）。其中 RealiTLScanner 的部分，最好能在墙内环境运行，不过也可以直接在 vps 上运行，然后按下文所示，最后手动检查选出来的网站能否在墙内直连：

```
# 创建临时项目文件夹
mkdir ~/reality-checker && cd ~/reality-checker

# 下载 RealiTLScanner 程序，建议使用 v0.2.1 版本，和 RealityChecker 匹配
wget https://github.com/XTLS/RealiTLScanner/releases/download/v0.2.1/RealiTLScanner-linux-64
# 赋予程序可执行权限
chmod u+x RealiTLScanner-linux-64
# 运行 RealiTLScanner，寻找临近 ip 的网站
./RealiTLScanner-linux-64 -addr 123.123.123.123/24 -port 443 -thread 100 -timeout 5 -out file.csv

# 下载 unzip 解压软件（如果不是 root 账号，请添加 sudo）
apt install -y unzip

# 下载 RealityChecker 并解压
wget https://github.com/V2RaySSR/RealityChecker/releases/download/v2.2.3/reality-checker-linux-amd64.zip && unzip reality-checker-linux-amd64.zip
# 运行 RealityChecker，查看哪些网站合适伪装
./reality-checker csv file.csv
```

可以看到如下图的运行结果。

![](01017-reality-checker.jpg)

选出满足下列要求的网站，

- CDN：无
- 热门：-
- 页面状态：200
- 握手时间：尽量低一些，无所谓。

然后在自己没有翻墙的浏览器上，逐个测试一下，能够不翻墙直接连上，就可以用来替换正文第 5 条翻墙命令中的 `VPN_SITE=newsite.com`，用做自己的 reality 的伪装网站了。

对非技术人士来说，确实还没有更加一键显示伪装网站的简便方案。建议找懂技术的人士帮忙……

> 我的 ip 地址是 123.123.123.125，可以帮我找个合适的 reality 的伪装网站吗？（不需要给出真实 ip，最后一个数字改一下也可以）

### 检查 VPS 的 ip 是否被封

搬瓦工有一个自带的，检查服务器 ip 是否被封禁的工具。登入搬瓦工网站后，在浏览器的地址栏，输入下面的网址，把其中的 1234567 改成图中你的当前 VPS 的数字 ID 编号：

```
https://kiwivm.64clouds.com/1234567/main-exec.php?mode=blacklistcheck
```

![](01011-main-controls-stop.jpg)

运行 Test，如果显示 IP NOT BLOCKED，表示当前 VPS 的 ip 地址，没有被中国大陆封禁。如果你在国内，也可以（断开已有翻墙连接后）直接在你的电脑上检查 ip 地址能不能连通（譬如 ping 工具）。

绝大多数情况下，新购买的搬瓦工 VPS，服务商会确保分配给你的，是一个没有被封禁的 ip 地址。然而，使用一段时间后，可能出现 ip 地址被封禁的情况。通常有这些原因：

- 翻墙账号泄露了。如果只是私下使用，不会出现这种情况。
- 翻墙使用的技术过时了，被大陆防火墙（GFW）识别。本篇文章所使用的技术，至少到现在还是安全的。
- 附近 ip 上了黑名单，于是 GFW 把一大片 ip 全都封掉了，殃及池鱼。这就没有办法了……

搬瓦工提供更换 ip 的服务，而且确保新的 ip 在更换的那一刻，是没有被封禁的。这项服务曾经有一些途径可以免费获取，但现在只有收费的了，目前 $7.39 一次。登入搬瓦工网站后，输入下面的网址，可以进入更换 ip 的服务。

```
https://bandwagonhost.com/ipchange.php
```

---

祝大家翻墙愉快。
