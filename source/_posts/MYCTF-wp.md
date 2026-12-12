---
title: MYCTF-wp
date: 2026-12-12 13:47:35
tags:
  - CTF
  - WriteUp
  - Web
  - Misc
categories:
  - CTF
excerpt: "新生赛的wp"
---

> 本文为个人参赛记录，仅用于学习交流，请勿用于未授权的测试。

队伍名称：Feng.

排名：总榜第47

校内榜第8

## Week1：

### Web：

#### dragonball
这是一个收集龙珠的题也就是套娃一层套一层，那么我们需要一个一个去找

进入题目，题目给了前两个龙珠的位置一个在源码一个在响应头，我们需要去搜集两个龙珠进入下一页
面，这与河南师大新生赛中七星塔类似，那么打开页面源码发现了第一颗龙珠

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-001.jpg)
（一颗）
第二颗我们进行bp抓包发送重放器去看响应报文

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-002.jpg)
找到第二颗龙珠进入下一页面

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-003.jpg)
这就需要我们去在URL中加上?star=1进入下一页面

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-004.jpg)
下一页面说题目只认POST那么我们只需在bp抓包的请求报文中将GET改为POST即可进入下一页面

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-005.jpg)
三殿要求请求体中含有bead=3，那么我们只需要用HackBar加上即可

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-006.jpg)
进入第四页面，

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-007.jpg)
题目说明要去改user-agent那我们依旧用HackBar，在HackBar中将请求头改为mingyue

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-008.jpg)
进入最后一个页面，

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-009.jpg)
这个页面点击不了，题目需要我们自己去进入这个页面，想要拿到最终flag就得自己去申请，bp抓包发
现没有Referer，那么只需要手动加上即可最后得到flag

#### savenailong
这是一个典型的小游戏题，经典的boss打不死，那么处理这种我所了解得也就只有改参数和前端泄露

进行测试，打开bp尝试抓包发现这个攻击按键点了之后是没有抓到包的如果是改参数他一般会在按键点
下后发送POST请求但是毫无反应这题说明这个仅仅只是在前端的表演，那么就是泄露，查看源码没有线
索，点开js果不其然发现了后门

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-010.jpg)
后门就是这个location.href，看到这三个编码是base64编码，解码得到n1l0ng_b3ast_2026，那么在
URL后加上/nailong.php?pass=n1l0ng_b3ast_2026得到一串base64编码

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-011.jpg)
解码得到flag

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-012.jpg)

#### tsukimi_gallery
打开链接发现是上传文件的题，那么优先去考虑文件上传漏洞，他是只允许上传png/jpg/gif，写出一句
话木⻢<? php

@eval($ POST['a']);

?>

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-013.jpg)
查看html源码看其无法判断是通过什么来判断是否是这个文件类型的，同
时观察到有js文件但是html源码里并没有出现类似语法，考虑别的情况，继续审视源码发现一个可以打开
的php文件和一个打不开的php文件

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-014.jpg)

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-015.jpg)
打开submitr.php发现其源码（太长不好截图也不好复制就不展示出来了）发现他是用来筛选文件的，
【他的关键部分是表示出了先去提取最后一个点后面的内容再去与白名单进行校验】（“【】”内的内容
是由ai分析，先判断他是用于筛选文件的源码再去让ai分析的意思），那么就可以进行尝试双后缀，上传
后通过蚁剑连接

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-016.jpg)

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-017.jpg)

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-018.jpg)
找到flag文件，里面就是flag

#### 海棠诗社
进入题目，观察到禁止file：//，目测应该是一个XXE黑名单绕过，查看源码，观察到了js语法判断是由
js来进行传输的，分析js源码

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-019.jpg)
源码意思大概为后端会接受数据将标签内容提取出来然后以json的文件格式返回给前端，那么flag也会在
json中随其他数据一起返回来。

尝试第一种最常规的XXE直接加上

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-020.jpg)
不行，尝试利用发现的这个js来进行绕过，那么就可以利用js读取文件的漏洞来进行单斜杠绕过，果不其
然得到了flag

payload：

<? xml version="1.0" encoding="UTF-8"?>

<! DOCTYPE 诗笺 [

<! ENTITY xxe SYSTEM "file:/flag">

]>

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-021.jpg)

#### 大观园
这题进入一看是填URL还要去得flag那么这很可能是经典的SSRF漏洞利用，去伪造请求访问内网来的到
flag，根据题目，127.0.0.1，localhost这类很有可能已经被ban了但是尝试一下，果然被ban了，那我们
尝试去绕过，尝试对内网ip进行绕过，这里取用127.1（字少）

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-022.jpg)
对了那么我们直接尝试寻找flag失败了。尝试访问robots.txt去看我们能访问什么文件

payload：http://127.1/robots.txt

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-023.jpg)
去访问这个文件得到密码

payload：http://127.1/static/ledger.txt

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-024.jpg)
那么进行gopher的编码尝试去获得flag。首先对端口进行爆破，查看异常端口

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-025.jpg)
找到异常端口6379返回exit52

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-026.jpg)

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-027.jpg)
查询ai发现了6379端口的信息，那我们就要尝试去写gopher去访问flag，建立图片如下

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-028.jpg)
对其TCP数据流进行URL编码得到

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-029.jpg)
发现这个不行，对其进行小小的修改变成这样（payload）
gopher://127.1:6379/_AUTH%20hengwuyuan%0D%0AGET%20flag%0D%0A

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-030.jpg)
得到
flag

#### 文件共享终端
经过题目提醒这是一个弱口令爆破，但是也要看一下，以防万一，我们尝试去看看是不是爆破，前去注
册页面注册以admin，root，manage为用户名均返回该用户名不让注册，说明这玩意在黑名单，给ban
了

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-031.jpg)
那么就可以推断出这题很有可能是弱口令爆破，输入任意用户名发现提示用户名不存在，再注册一个用
一个错误的密码登录发现密码错误，那么这题无疑是用弱口令爆破了。接下来尝试进行爆破先bp抓包再
发到intruder，对usename和password都进行爆破爆破方式选集束爆破，在网上查找字典进行爆破

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-032.jpg)

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-033.jpg)
找到302重定向的即是密码，因为你想要登陆成功必定会进入下一页面，那么302重定向的就基本是密码
了，当然这个可能在后端存在弱口令密码会变化，4331长度的一坨均为密码，当然一直不变的密码还是
报302的。

登录进入管理员界面尝试寻找flag，输入flag和flag.txt找不到那么去其他地方寻找线索，在开始时查看源
码发现了后端的源码php文件index.php和register.php查看这两个文件（通过管理员账号）在index.php
文件里面发现了后端源码在注释里面发现了flag要去flag.php

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-034.jpg)
那么前去flag.php得到flag

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-035.jpg)

#### 连续性自检台
这题是一个典型的RCE漏洞中的一个绕过命令注入题，输入ip后回显信息这是后端执行了ping命令

不用想这大概率是有黑名单的，那我们尝试绕过，先尝试绕过去查看目录，由于我知道的少就手动去超
弱尝试了，我尝试了两个连接符“；”和“|”两个当然“；”失败了被禁了再尝试“|”过了

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-036.jpg)
发现目录中含有flag.php那么尝试去访问它

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-037.jpg)
发现cat被ban了那么就又要去尝试绕过尝试用\拼接（反斜杠 ”\" 是shell 转义符。 解析的时候 shell 会
把 "\"直接丢掉）

payload：12.0.0.1|c\at flag.php

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-038.jpg)
成功得到flag（幸运这一块）

### Missc杂项：

#### wave_intercept
这题带了一段音频听出是摩斯密码，在工具解码出

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-039.jpg)
得到flag

#### signin_base64
这题给了一个附件，里面有一串base64编码，解码的到flag

TVlDVEZ7dzNsYzBtM190MF9tMW5neXVlX2N1cF8yMDI2fQ==

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-040.jpg)

#### 伪加密
这是一个伪加密题，题目给了一个压缩包打开文件需要密码，且题目也说是伪加密，那么我们用010E打
开他

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-041.jpg)
将图中两处01改为00关闭加密标记即可，得到里面的flag

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-042.jpg)

#### 打破心魔
题目就给了一个jpg的附件，我们先尝试最简单的方式，去将jpg后缀改为txt看有没有藏什么东西

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-043.jpg)
打开就发现了base64编码串，去解码得到flag

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-044.jpg)

#### 介是什么base
题目就给了一个附件txt，里面是一串图片加上题目给的提示说是base编码，查询ai发现可能是base100
也可能是base2048，进行尝试

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-045.jpg)
base100解不开

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-046.jpg)
而base2048解开了得到flag

#### handbook
这是一个零宽度字符隐写，我们进行解码

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-047.jpg)
得到了

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-048.jpg)
这个没写出来当然在那里面也没写出来，这仅仅只是我在卡住想保留这些过程而

### 已。可能是工具的原因，后面处理
通过工具查看到零宽字符

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-049.jpg)
然后我丢给了ai去按规定方法去读取得到flag

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-050.jpg)

#### hidenheight
通过标题hidenheight和题目提示中的底部好像缺失了什么东西很显然这是一个明显的png底部缺失的
题，那么我们只需要给他补起来就ok了，我们用010打开文件

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-051.jpg)
将画圈部分从03 7A改为08 00（这是决定高度的部分）得到完整图片得到flag

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-052.jpg)

## Week2：

### missc

#### 终端机
给了一个bin文件，用vs打开得到下面页面

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-053.jpg)
可得知grep是看不到flag的且flag一闪而过就被覆盖了，那么我们启用powershell去进行终端记录回放输
入cat 再将bin文件拖进去得到flag

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-054.jpg)

#### matryoshka
这是一个经典的俄罗斯套娃就是一个加密文件套一个加密文件，有两个方法

第一个就是硬解，但无疑是耗时的，这题只套了1000个，不算很多但是数量一多就不行了

那么第二个方法就是写脚本，这个要去写python来执行。

我两个方法都没用因为我不会写脚本。那么这种机械型的就直接喂给ai就行了记录如下

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-055.jpg)

### web

#### blindgl4g

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-056.jpg)
浏览网页发现了这一句话，我们直接访问robots.txt

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-057.jpg)
发现这一句话，继续跟着访问进入关键页面

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-058.jpg)
这很明显是一个盲注，输入东西后会在后台执行ping命令，我们只需去构造payload去绕过就行了，审计
代码很明显cat和flag都被ban了，那我们可以尝试用sort

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-059.jpg)
并且得知所有的结果都在/logs/result.log上那我们先给他打开一个新的标签，再进行盲注

先查看根目录

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-060.jpg)
127.0.0.1;sort /f*利用这个绕过得到flag主要利用了shell通配符绕过

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-061.jpg)

## Week3：

### Web

#### 快递偏好
进行页面审计，上面四个标签所带页面都进行审计，发现这题主要是在“导入配置”这个标签页，这个无
疑是我们的突破口无疑就是去绕过读flag。

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-062.jpg)
题目也说了这是一段base64编码的文件，那么无疑我们的payload也需要去用base64去编码；我填入示
例抓包发现是一个post请求，将示例拿去工具解析

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-063.jpg)
说明这个可能不是单纯的文本，结合题目说这个是一个pickle题那么判断这可能是一个二进制字符串，既
然工具解不出来我尝试用ai去base64解码，询问如下

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-064.jpg)
那么确定他是一个pickle反序列化漏洞，那么尝试最简单的尝试去读取flag，同样让ai去编码我的命令

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-065.jpg)
返回不了结果

读不出来，那么让ai去编码这个builtins.eval("__import__('os').popen('ls /').read()")代码去查看目录找出
后端py文件

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-066.jpg)
查看目录判断py文件就在app里面，那么尝试读取

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-067.jpg)
审计源码发现了这一段

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-068.jpg)
发现他并没有进行任何筛选，那么它可以调用任何函数那么我们去调用eval根据提示（红线）去写代码并
让ai编码

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-069.jpg)
这个读不出来那我们尝试用大写的FLAG

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-070.jpg)
输入后得到flag

payload：builtins.eval(" __ import_('os').popen('printenv FLAG').read()")
gASVSgAAAAAAAACMCGJ1aWx0aW5z1IwEZXZhbJST1IwuX19pbXBvcnRfXygnb3MnKS5wb3Blbign
cHJpbnR1bnYgRkxBRycpLnJ1YWQoKZSF1FKULg ==

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-071.jpg)

#### 星辉魔女
进入题目页面很简单，就是一个搜索系统，那么可以尝试从搜索栏去入手，审视源码发现就是一个普通
的检索系统，同时发现了一个php文件，尝试去访问他，点击一下后跳转到了另一个名叫终端的页面

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-072.jpg)
进来就看到了这个在框中自带的字符串，点击检索按钮给我弹出来如下代码，发现了一个关键的东西sql
那么这题有很大概率就是sql注入，审视源码

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-073.jpg)
从这前几句就可以看出来这个输入的东西没有作为值传进去而是直接拼接进SQL字符串，那么先确认注
入点，我先输入了1=1再输入了1=0

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-074.jpg)

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-075.jpg)
出现了很明显的区别，真的返回了8条，假的返回了0条那么可以确定这个注入点就在WHERE后面，对其
列数进行测试发现有6列

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-076.jpg)
得到第二列是回显列；接下来进行查表查列

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-077.jpg)
进行查表查到了这两张表

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-078.jpg)
将achieve_notes给 dump出来得到上图所示的假flag，那明显被坑了，再去查列看有没有隐藏，发现并
无因隐藏；那么这题可能是其他方向可能并不是单纯的sql注入，那我们尝试去读数据库看能不能通过都
数据库去得到flag

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-079.jpg)
查找到可以在io这个目录去读取文件，那么尝试直接读取flag

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-080.jpg)
返回了null，也试了其他常⻅路径和/console.php也返回null，那么尝试去写入一句话木⻢直接访问数据
库但是失败了，读取失败了；这里询问了ai和实验室的学长学姐除了读取外这个还有什么其他的套路，得
知这个实在web目录下并且有权限可以去将php写进数据库通过php来读取flag；因为我们的MySQL只能
读取到/var/www/html/io这个目录但是flag没有在这个目录，那么就可以通过php借用web服务器之手
去读取flag因为php是以web服务器的身份去运行那么就可以绕过MySQL的限制去读取数据库中的flag；

payload在下面截图中；

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-081.jpg)
成功创建，我们尝试访问一下这个php文件看是否真的成功

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-082.jpg)
很明显是成功了，通过php去读取flag文件内容成功得到flag

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-083.jpg)

### MISSC

#### Misclost_coordinates
这是一个杂项，flag就是地点拼音和日期，打开附件就只有一张图片和md文件，用vscode打开得到了时
间10月6日和地点吴山

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-084.jpg)
根据文件内容我去问了ai西湖十景是哪些

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-085.jpg)
那么和吴山有关且和⻛有关的就是吴山天⻛了

我尝试了MYCTF{wushantianfeng_20261006}也就是2026年不对那么这说明我们的时间不对且隐藏
了，当然正确的作法是去找到隐藏的时间，但是我不是靠去找隐藏时间做出来的，我是去一个个试来做
出来的，就是2026，2025，2024一个个去试，最后就是2024因为月和日是确定的只是不知道年，会产
生去试这个想法是因为只要这个题目是个正常题是真正的去抹了时间而不是去写了一个不合理的时间那
么最多也就试十几次；

#### 哈尔滨

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-086.jpg)
不想多说，只有无语- _ -

base64解码

## Week4

### Missc

#### 逮捕邪恶小恐龙、
这个题只有一个图片，图片显示了拍摄时间，这题主要是去找图片中人物所坐飞机的航班号，那么首先
要搞清楚这是个什么机场从哪飞到哪，题目说了是去广东，大概率就是白云机场，那么只需找到这是从
什么机场起飞的

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-087.jpg)
看到对面飞机上的航班号，查询在2026年11月6日18点航班号为B-6801在哪个机场，网上查不到那么询
问了ai，那么他大概率实在合肥新桥机场；我又询问了ai同时从合肥新桥机场18点多飞向广东白云机场的
深圳航空的飞机航班号是多少，得到flag。

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-088.jpg)

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-089.jpg)

#### 赏金猎人
题目说要到第一才给flag，查看页面发现了这个

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-090.jpg)
那么先把可认领的领一下发现领取到一定程度不能领了，尝试退赛再重进看能不能再点发现了这个

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-091.jpg)
发现用完了重开一下环境，他应该是先退出再重进再提交漏洞把分拿满同时还要选60分的漏洞

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-092.jpg)

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-093.jpg)

#### moonlight
终和题目的所有信息，有用的我看出来就两条一条是只有一个文件（flag.txt）加了密，那么这题很明显
是zip伪加密，然后密码是6位数字

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-094.jpg)
我尝试去用010打开，14改为了00，01改为了00

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-095.jpg)

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-096.jpg)

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-097.jpg)
报错了那么只有去尝试爆破了，代码如下
Python
```
import time
import zipfile
ZIP = "moonlight_archive.zip"
TARGET = "flag.txt"
z = zipfile.ZipFile(ZIP)
t0 = time.time()
for n in range(1_000_000):                 # 000000 .. 999999
    pwd = f"{n:06d}".encode()              # 补足 6 位，保留前导零
    try:
        data = z.read(TARGET, pwd=pwd)
    except Exception:                      # 密码错：RuntimeError / zlib.er
ror
        continue
    print(f"[+] password = {pwd.decode()}  ({n + 1} tries, {time.time() -
t0:.1f}s)")
    print(data.decode("utf-8", "replace"))
    break
```

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-098.jpg)
成功得到flag

#### 月港夜航

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-099.jpg)
flag：MYCTF{78b13c6d-3c82-4c50-ad94-1cbe6cde9064}

#### 午夜404
题目给了三份日志和一个bin文件还有提示，提示中说key在三份日志中，并且是由三份日志中的同一分
钟的日志拼接而成，这很明显要去找三份日志文件中在同一分钟的日志，先打开web那份日志发现似乎
很多，浏览一下应该是在做文件上传，我这边是直接丢给ai让他帮我查看这三份日志中在同一分钟的日志
是什么

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-100.jpg)

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-101.jpg)

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-102.jpg)
这无疑是令人绝望的，再次审查题目发现了一个关键信息，

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-103.jpg)
那么很有可能这个关键日志就在3分07这个时间段的日志内，但是那个时间段web日志有10条，究竟是哪
一个这个题目也有相应提示，很有可能就是攻击者上传文件成功的那一个日志

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-104.jpg)
估计应该是这个那么再去找另外两份日志，那么已经出现了攻击者的ip，那么出现同一个ip且在3点07分
的日志就是我们要找的auth的为上面一张app的为下面一张。那么auth里这几条日志显示对方是在靠猜用
户名来试密码，所以 auth 这一段取的线索就是night_0ps；在app里这几条日志显示，网页想从一个数
组里取某个键，但请求里根本没有这个键，所以引号里这些名字，其实都是攻击者发过来的参数名，那
么就有两个线索cmd_1d、dbg_trace；

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-105.jpg)

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-106.jpg)
那么开始拼接密钥 ：L0g_Tr4c3n1ght_0psdbg_trace这里是27个字节但要求的是32个字节没有的根据
提示补5个0x00；补完后的key用十六进制写出来是这样
4c30675f54723463336e316768745f3070736462675f74726163650000000000

接下来是处理那个bin文件，用记事本写打开是一坨乱码那么也将他转换为16进制

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-107.jpg)
现在开始解密利用工具得到flag：MYCTF{3am_404_5h3ll_upl04d_7r4c3d}

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-108.jpg)

### AI

#### 月亮驿站

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-109.jpg)

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-110.jpg)

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-111.jpg)

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-112.jpg)
得到flag；

### 密码题

#### 重复密钥异或

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-113.jpg)
首先根据题目提示我先用010打开了bin文件对了前16个密文字节对的上，那么就得到了全部的密文

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-114.jpg)
将前四位分别于MYCT异或得密钥Ox5A,Ox13,0x77,OxE1；将全部密文与密钥循环异或

python代码如下
Python
```
k = bytes([0x5A, 0x13, 0x77, 0xE1])
c = bytes.fromhex("17 4A 34 B5 1C 68 1C 8F 35 64 19 BE 2A 7F 16 88 34 67 1
2 99 2E 4C 00 88 34 60 0A")
p = bytes([c[i] ^ k[i % 4] for i in range(len(c))])
print(p.decode('utf-8', errors='ignore'))
```
得到flag   MYCTF{known_plaintext_wins}

![截图](https://Feng9527-alt.github.io/Feng.github.io/images/myctf-wp/img-115.jpg)
