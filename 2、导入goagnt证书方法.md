延续自上一篇：[〖1、Chrome GoAgent设置〗](https://github.com/comeforu2012/GoAgentForMacOS/wiki/1%E3%80%81Chrome-GoAgent%E8%AE%BE%E7%BD%AE)

***
### 下面说一下导入goagnt证书的方法
双击goagnt目录下的CA.crt证书导入到系统，如下图：

![](https://l1feta.bl3301.livefilestore.com/y2mKAPGYZLO33sgtQ4ypu79noFwZ_w9FjJm5PBXJ5iaxxvyYvsio9tLR0HfkCcF_XXOCFNKytVwRmXHeouvNQHMJc8Sux_e24j_rLmxfYvx2savfRMwNcqRVgQGgXIG9f4g/psb%20%281%29.png?psid=1)

在Launchpad=>实用工具=>钥匙串访问=>系统=>中找到GoAgnt CA并双击，选择=>信任=>使用此证书时=>总是信任，如下图：
![](https://l1feta.bl3301.livefilestore.com/y2mU-v59Sss538sizauqiXa6232IDopRSE5zhOdAnKkk7aVMriTXCyNj29lU-O27c0jhGl0c0XcbpR_dd60sVi2dYm_Yx8Mj1bJOSPRlv535GhDcqKMjpcMiUt8d9eHO4Vj/psb.jpg?psid=1)

完成后，重启浏览器就不会再出现证书错误的提示了。