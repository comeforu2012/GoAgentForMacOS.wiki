* 此方法整理自网上教程，流量所用appid为本项目自创，特此说明。
* 本文中所说的goagnt指的就是GoAgent。
* 往下看之前，请确定你的MAC系统上已经安装好了谷歌Chrome浏览器，然后用chrome看这篇教程。

###  第一步：配置chrome浏览器
####   1）安装SwitchySharp扩展。
这个扩展在Chrome应用店的地址：https://chrome.google.com/webstore/detail/proxy-switchysharp/dpplabbmogkhghncfbfdeeokoefdjegm

如果你能在Chrome应用店里安装成功就可以直接看第2）小步，如果不能安装，那就下载这个扩展再安装。方法：

点右边的链接去我网盘下载SwitchySharp扩展：http://pan.baidu.com/s/1pJ0kzcJ

下载后，打开chrome的扩展程序页面，地址：[chrome://extensions/](chrome://extensions/)

把刚刚下载下来的SwitchySharp.crx文件拖拽到扩展程序页面，松开鼠标，弹出的安装提示点【添加】，如下图：

![](https://qnyceq.bl3301.livefilestore.com/y2mh0dfVcT-htWdZospc4kJ1VKXI8ni-q1M2bpGB8wm82B5fGvMK-9jZABTgJtF_5oQH6DnbYrWjQy8ILvqqV5Jo6ybsb0Fs0Ra_D1BC8A1UfhmuA0PZsv43R1OJt3fNqtX/psb.png?psid=1)

安装成功后会自动打开SwitchySharp 选项页面。
####  2）导入SwitchySharp的配置文件
先去我网盘将我设置好的配置文件（SwitchyOptions.bak）下载下来：http://pan.baidu.com/s/1i3FpMr7

再点SwitchySharp 选项页上的【导入/导出】（如下图），接着点【从文件恢复】（如下图），会弹出定位窗口，定位到刚刚下载的SwitchyOptions.bak文件，点确定导入。

![](https://qnyceq.bl3301.livefilestore.com/y2mctI_jZODehcXpEowRPAayGKdKDpi_UK19bqjeDsQf9vK7eOQ9RZm4wwKDrJZiYj58CgBNTwsyT2P8fwEgjrQAcffrNhztmD4cpjceDcsqHaw5yyVrnmoB3rMaXOfqwfI/psb%20%281%29.png?psid=1)

弹出确认导入的对话框，点【确定】，导入成功，再点【确定】，如下图：

![](https://qnyceq.bl3301.livefilestore.com/y2mX6_9qIG3BHXTFPGbOK7BakZJJXFHvMvPBT3MJEO7P61K4oeaE1iGoefHKTVIeMxnuZtU33kzq5sY4GTgrF7Oo35te5lwwSkthGUcCuvkb2c/psb%20%282%29.png?psid=1)
![](https://qnyceq.bl3301.livefilestore.com/y2m3jRI2l3RHPxaRrl8PwAKUEdOaPDf8v8Zw5z-0NeNvhks6r2dnnY-hGjCgKKB1tzqn_2lWhSPUvueSkcHGlHl79cVjzu4BvuS8lk7WQ0xzy6Rz1RTCtpVOn4L5vsl4bAm/psb%20%283%29.png?psid=1)

如果导入设置这一步提示“备份文件已损坏”，那就再试一次。

####  3）选择代理模式。
点一下chrome右上角的地球图标，下拉菜单有几种代理模式，点一下【自动切换模式】（如下图），建议在一般情况下使用这种模式，比较方便自定义。

![](https://qnyceq.bl3301.livefilestore.com/y2mWl1XoOpa9AScEKOYmPy6dMJrSmpEmMWcRaIhHVt98ZHKloncn0rnm9Ej7LrAaSJepGsZ0t6sjURNZt7iyzV-pH0fWaXVjQfNwGoSvp_lCTBHs8lW4wT8VLw8ahixHppr/psb%20%284%29.png?psid=1)

下面简单说一下几种模式各自的作用：
* 【直接连接】：就是不使用任何代理。
* 【8087 全局代理】：选择此项，则访问的网站都使用goagnt代理，除部分谷歌域名。如果想在访问墙内网站时隐藏真实ip，可以选择这个。某个网站打不开也可以选择这个。缺点是访问墙内网站速度慢。
* 【PAC 8086】：由goagnt文件夹内的pac文件来定义访问规则，大体上是墙内直连，墙外使用goagnt。
* 【PAC 8086 白名单】：由goagnt文件夹内的另一个pac文件来定义访问规则， 这个pac文件内都是世界排名靠前的墙内网站，所以如果使用此项，那就是除了pac文件内的网站，其它网站都使用goagnt 代理。
* 【自动切换模式】 ：通过在SwitchySharp 选项里设置的规则来控制一个网站是否启用代理，规则内没有的域名是直接连接。这个比PAC模式自定义设置方便。

每一项必须选中后才会起作用，两种PAC模式自定义规则比较麻烦，所以还是建议使用【自动切换模式】。

###  第二步：下载 和 运行goagnt
####  1）下载goagnt
点下面任意一个链接去把我已经设置好的goagnt下载下来：
* 好盘：http://hf928.com/file/d6wfyr2/c7bac382/
* 百度盘：http://pan.baidu.com/s/1gdMN5jt 提取密码：i8tj
* SHA1: 7CF3D1387CE8F2E51912613763AB10281C8359E2

####  2）解压goagnt
下载后解压出来，解压的时候选择【解压到当前的文件夹】这样的操作，因为压缩包内已经包含goagnt这个文件夹，确保打开goagnt文件夹就能看见里面的十个文件，然后把goagnt文件夹拖拽到如下图位置，确认路径没有错误（下图左边的红箭头所指的地方写的名字是aa，这个在你那里可能是别的名字，只要认准是那个”小房子“的图标就行）。

![](https://qnyceq.bl3301.livefilestore.com/y2mjH7QanAB3H6WuTwjQUo7y5ntHdbwlpyVhNmH3uIrDoic4Ajc9_9XJ7SRPgufvt7P-fkOCzDGRyzipw0dGkZ5HQf2finj3tpVy379mBYuh-YB8QKJZb1fP_3N8u2JMgNU/psb%20%285%29.png?psid=1)

####  3）运行goagnt
打开终端，输入cd goagnt回车，然后再输入python proxy.py回车，如下图：

![](https://qnyceq.bl3301.livefilestore.com/y2mq1Kp_xOUc5LfgjkIIt-1xCaDLRPzIpUh5lZSv7631jH1vAMHVmIWJ-wk0hmLYQgdm4WuW-fd2gSk0GkEXM53jjHiC8xIaDdDei5BwS2WX2Y4Q4nLrvFi-T_vSnhaKa6s/psb%20%286%29.png?psid=1)

这一步完成后就可以用之前设置好的chrome浏览器上外网了。以后每次使用只需要执行此步即可。

***

**需要注意**：如果打开一些https链接出现<安全证书不受信任>的情况，只需要导入goagnt文件夹下的CA.crt证书就可以解决此问题。
导入证书方法请看另一篇：**[导入GoAgent证书方法](https://github.com/comeforu2012/GoAgentForMacOS/wiki/2%E3%80%81%E5%AF%BC%E5%85%A5GoAgent%E8%AF%81%E4%B9%A6%E6%96%B9%E6%B3%95)**