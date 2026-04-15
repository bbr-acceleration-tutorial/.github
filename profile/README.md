
你有没有遇到过这种情况——花钱买了个配置不错的 VPS，结果跑起来慢吞吞的，晚高峰时看个视频卡成幻灯片，Shadowsocks / Xray 跑到 20Mbps 就开始抖。

不是带宽的问题，也不是服务器的问题。多半只是少了一个叫 **BBR 加速** 的东西。

这篇文章手把手带你走一遍：搞懂 BBR 加速是什么、为什么有用、怎么开启，最后再聊聊选什么样的 VPS 才能让 BBR 发挥最大效果。

---

## BBR 加速是啥，为什么它能让网速变快

先说结论：BBR 加速是 Google 开源的一套 TCP 拥塞控制算法，已经并入 Linux 内核，内核版本 4.9 以上就自带。开启它，绝大多数跨境线路的吞吐量能提升 3 倍甚至更多。

传统的 TCP 拥塞算法（比如 Cubic）是"被动式"的——碰到丢包才降速，碰到拥塞才退缩，一旦跨洋线路出现 1%-3% 的正常丢包，带宽就被压到地板。

BBR 的逻辑不一样，它主动测量 RTT（往返时延）和带宽，自己估算当前最大可用带宽，不靠丢包来判断拥塞。用一句话概括：**传统算法是被动挨打，BBR 是主动出击**。

效果有多明显？有人实测过：同一台 VPS，Cubic 算法跑 iperf3 只有 120Mbps，换成 BBR 直接稳在 360Mbps，晚高峰也没掉速。还有人说，没开 BBR 时下载速度只有 5MB/s，开了之后飙到 10MB/s 以上。

当然，BBR 不是万能药：
- 它只优化 **TCP 传输**，UDP 协议（如 QUIC）不在管辖范围
- 对延迟改善有限，主要提升的是**吞吐量**
- OpenVZ 架构的 VPS 不支持（KVM、Xen、VMware 均支持）
- 对延迟极度敏感的场景（比如高频交易），BBR 的排队策略可能带来额外 5-10ms 的延迟

---

## 准备工作：确认你的 VPS 支不支持

在动手之前，先做两件事。

**第一：确认虚拟化架构**

bash
# 安装检测工具
wget http://people.redhat.com/~rjones/virt-what/files/virt-what-1.14.tar.gz
tar zxvf virt-what-1.14.tar.gz
cd virt-what-1.14/ && ./configure && make && make install
virt-what


显示 `kvm`、`xen`、`vmware` 就没问题。显示 `openvz` 的话，你的 VPS 内核是共享的，BBR 开不了，只能换机。

**第二：确认内核版本**

bash
uname -r


版本号 4.9 以上可以直接开启 BBR。低于 4.9 需要先升级内核。Ubuntu 18.04+ 和 Ubuntu 20.04+ 默认内核已经满足条件，可以跳过升级步骤。

---

## 第一步：升级内核（内核版本低于 4.9 才需要）

如果你用的是 Ubuntu 18.04 / 20.04 / 22.04，直接跳到第二步。

**CentOS 用户：**

bash
sudo yum update -y
sudo grubby --update-kernel=ALL --args="net.core.default_qdisc=fq net.ipv4.tcp_congestion_control=bbr"
sudo reboot


重启后用 `uname -r` 确认内核版本是否更新。

如果不想手动折腾，可以用社区内核脚本，国内用得比较多的是 teddysun 的一键脚本：

bash
wget --no-check-certificate https://github.com/teddysun/across/raw/master/bbr.sh
chmod +x bbr.sh
./bbr.sh


脚本安装大约需要两分钟，完成后会提示是否重启，输入 `y` 确认就好。

> ⚠️ 注意：升级内核有一定风险，生产环境建议先备份重要数据，或者在测试机上先试一遍。

---

## 第二步：开启 BBR 加速

内核版本够了之后，正式开启 BBR，就三条命令的事：

**Ubuntu / Debian 系统：**

bash
# 第一步：确认内核已加载 tcp_bbr 模块
sudo modprobe tcp_bbr

# 第二步：写入 sysctl 配置
cat <<'CFG' | sudo tee /etc/sysctl.d/90-bbr.conf
net.core.default_qdisc=fq
net.ipv4.tcp_congestion_control=bbr
CFG

# 第三步：应用配置
sudo sysctl --system


**CentOS 系统：**

bash
echo "net.core.default_qdisc=fq" >> /etc/sysctl.conf
echo "net.ipv4.tcp_congestion_control=bbr" >> /etc/sysctl.conf
sysctl -p


> 小提示：如果你的 VPS 装了宝塔或 aaPanel 面板，建议把 BBR 配置写进 `/etc/sysctl.d/` 目录下的独立文件，不然面板可能会覆盖 `/etc/sysctl.conf` 里的设置。

---

## 第三步：验证 BBR 是否成功开启

bash
sysctl net.ipv4.tcp_congestion_control


如果输出 `net.ipv4.tcp_congestion_control = bbr`，恭喜，成功了。

还可以进一步确认内核模块：

bash
lsmod | grep bbr


有输出就说明模块已加载，一切正常。

---

## 进阶：BBR、BBR Plus、BBR2 有什么区别

开启了 BBR 之后，你可能会在各种教程里看到 BBR Plus、BBR2 这样的名字，稍微解释一下：

| 版本 | 内核要求 | 特点 | 推荐度 |
|------|----------|------|--------|
| BBR（原版） | 4.9+ | 开源稳定，官方支持，兼容性最好 | ⭐⭐⭐⭐⭐ |
| BBR + CAKE/FQ | 5.x+ | 搭配更优队列算法，晚高峰更稳 | ⭐⭐⭐⭐ |
| BBR Plus | 4.14 特定版 | 民间魔改版，部分场景更激进 | ⭐⭐⭐ |
| BBR2 | 5.15+ | 跨洋线路更稳，但稳定性略逊 | ⭐⭐（不建议生产用） |

实际用下来，**BBR 原版 + FQ 队列**的组合就够了。有人测过，BBR + FQ 和 BBR + CAKE 效果相差不大，BBR2 比 BBR 多 5%-8% 吞吐，但 CPU 占用稍高，且稳定性有一些不足，生产环境谨慎使用。

至于 BBR Plus 魔改版——效果确实更激进，但也更容易被运营商判定为异常流量，不推荐在正式业务上用。

---

## BBR 加速的效果上限在哪里：线路才是天花板

这里说个重要的事：**BBR 是算法层面的优化，跑出什么成绩，很大程度上取决于底层线路质量**。

如果你的 VPS 走的是普通国际线路，延迟高、丢包率高，开了 BBR 顶多让你把这条线路的带宽榨干，但榨干的也就是那点带宽。

反过来，如果底层线路是 CN2 GIA、AS9929 这种精品网络——三网大陆优化、低延迟、丢包率接近 0——配上 BBR 加速，才是真正的如虎添翼。

👉 [丽萨主机（LisaHost）](https://lisahost.com/aff.php?aff=6499) 就是这个思路——他们官方在部分产品（比如日本 ISP 住宅 IP、美国纽约、芝加哥大带宽系列）的描述里直接注明"**建议开启 BBR 加速**"。

丽萨主机成立于 2017 年，总部在香港新界，主要做双 ISP 家宽住宅原生 IP 的 VPS，线路覆盖美国 9929 精品网、CN2 GIA、AS4837 不限流量等主流方案，支持支付宝付款，48 小时无理由退款，适合需要稳定国际访问的用户。

---

## 常见问题和排错

**开启后速度没提升？**

80% 的情况是线路本身的问题，不是 BBR 的锅。可以用 `iperf3` 测一下基准：

bash
# 对比开 BBR 前后的吞吐量
iperf3 -c iperf.he.net -t 30


另一个常见原因是服务器同时跑了多条代理，带宽被榨干了，BBR 再怎么优化也没用。给各进程加限速或 QoS 能缓解。

**延迟反而变高了？**

检查一下是不是代理进程太多、带宽已经饱和。BBR 在带宽打满的情况下，排队策略会带来额外延迟。

**面板改了又被覆盖？**

把配置写在 `/etc/sysctl.d/90-bbr.conf` 里，不要改 `/etc/sysctl.conf` 本身。

**内核不支持怎么办？**

用的是低版本内核的 VPS 就升级内核，或者直接换一台新机器。KVM 架构的 VPS 基本没有这个问题，选购时注意避开 OpenVZ。

---

## 丽萨主机套餐一览（BBR 加速适配方案）

以下是丽萨主机目前主要在售套餐，全部 KVM 架构，完整支持 BBR 加速。

### 美国 9929 精品网络双 ISP 住宅 IP VPS（一期）

| 套餐 | CPU | 内存 | 硬盘 | 带宽 | 流量 | 价格 | 购买 |
|------|-----|------|------|------|------|------|------|
| 精简版 | 1核 | 1G | 10G NVMe | 50Mbps | 1000GB/月 | ¥68/月 |  [立即订购](https://lisahost.com/aff.php?aff=6499&pid=65) |
| 基础版 | 1核 | 1G | 20G NVMe | 60Mbps | 2000GB/月 | ¥88/月 |  [立即订购](https://lisahost.com/aff.php?aff=6499&pid=58) |
| 进阶版 | 2核 | 2G | 40G NVMe | 80Mbps | 4000GB/月 | ¥158/月 |  [立即订购](https://lisahost.com/aff.php?aff=6499&pid=59) |
| 豪华版 | 4核 | 4G | 80G NVMe | 100Mbps | 8000GB/月 | ¥388/月 |  [立即订购](https://lisahost.com/aff.php?aff=6499&pid=60) |
| 不限流量 Lite | 2核 | 2G | 40G NVMe | 20Mbps | **不限** | ¥498/月 |  [立即订购](https://lisahost.com/aff.php?aff=6499&pid=62) |
| 不限流量 Pro | 4核 | 4G | 80G NVMe | 50Mbps | **不限** | ¥1288/月 |  [立即订购](https://lisahost.com/aff.php?aff=6499&pid=63) |
| **特价年付版** | 1核 | 1G | 10G NVMe | 50Mbps | 600GB/月 | **¥499/年（约¥41/月）** |  [立即订购](https://lisahost.com/aff.php?aff=6499&pid=168) |

> 所有套餐均为美国洛杉矶机房，9929 顶级精品网，双 ISP 家宽住宅美国原生 IP，KVM 架构，NVMe 高性能固态，自动开通，48 小时不满意无条件退款。

### 其他热门系列

| 系列 | 特点 | 入口 |
|------|------|------|
| 美国 4837 超大带宽（不限流量） | 美国双 ISP 住宅原生 IP，不限流量 |  [查看套餐](https://lisahost.com/aff.php?aff=6499&gid=35) |
| 美国纽约大带宽（不限流量） | 纽约双 ISP 住宅 IP，官方建议启用 BBR |  [查看套餐](https://lisahost.com/aff.php?aff=6499&gid=38) |
| 美国芝加哥大带宽（不限流量） | 芝加哥双 ISP 住宅 IP，不限流量 |  [查看套餐](https://lisahost.com/aff.php?aff=6499&gid=21) |
| 香港三网 CMI/CU2/CN2 精品网 | 大陆平均延迟约 50ms，低延迟建站首选 |  [查看套餐](https://lisahost.com/aff.php?aff=6499&gid=11) |
| 日本 ISP 原生住宅家宽 VDS | ISP 住宅 IP，官方注明建议开启 BBR |  [查看套餐](https://lisahost.com/aff.php?aff=6499&gid=37) |
| 新加坡原生 IP 大带宽 VPS | 新加坡原生 IP，TikTok / Shopee 友好 |  [查看套餐](https://lisahost.com/aff.php?aff=6499&gid=15) |
| 台湾双 ISP 住宅动态 IP VDS | 中华电信 hinet，解锁动画疯/Disney+ |  [查看套餐](https://lisahost.com/aff.php?aff=6499&gid=17) |
| 英国双 ISP 住宅原生 IP VPS | 英国原生 IP，解锁 BBC iPlayer / 英区 TikTok |  [查看套餐](https://lisahost.com/aff.php?aff=6499&gid=14) |
| 韩国双 ISP 住宅静态 IP VPS | 三网优化，低延迟，TikTok 运营友好 |  [查看套餐](https://lisahost.com/aff.php?aff=6499&gid=23) |
| 德国双 ISP 住宅家宽 VDS | 德国原生双 ISP，TikTok 数据好 |  [查看套餐](https://lisahost.com/aff.php?aff=6499&gid=22) |
| 越南双 ISP 住宅家宽 VPS | 西贡邮电小众 IP 段，TikTok 友好 |  [查看套餐](https://lisahost.com/aff.php?aff=6499&gid=16) |
| 年付特价系列 | 低至月均 ¥16 起，性价比首选 |  [查看套餐](https://lisahost.com/aff.php?aff=6499&gid=29) |

---

## 谁适合用，谁不适合

用 BBR 加速收益最大的场景：

- **科学上网 / 代理**：Shadowsocks、Xray、V2Ray 等，BBR 对高延迟跨境线路提速效果最明显
- **建站**：WordPress 多站点、上传大文件、备份同步，速度体验显著提升
- **流媒体**：搭配丽萨主机这类原生 IP VPS，解锁 + BBR 双管齐下
- **跨境电商**：需要模拟境外网络环境，稳定带宽是基础

不太适合的场景：
- **OpenVZ 架构 VPS**：内核共享，开不了
- **高频交易 / 超低延迟业务**：BBR 排队策略会带来额外几毫秒延迟
- **主要用 QUIC / HTTP3 的服务**：BBR 对 UDP 无效

---

## 总结

BBR 加速这件事，说复杂也不复杂——几条命令，十分钟搞定，代价几乎为零，但收益在跨境场景下非常实在。

不过要记住一点：**BBR 是给好的线路锦上添花，不是给烂线路起死回生**。如果底层线路质量差，开了 BBR 也只是把那点带宽榨干而已。

所以两件事要一起做：选个线路好的 VPS，然后把 BBR 打开。

👉 如果你在找支持 BBR、线路有保障的 VPS，可以看看 [丽萨主机的方案](https://lisahost.com/aff.php?aff=6499)，9929 精品网 + KVM 架构，BBR 开箱即用，还有 2 元/天的试用套餐可以先体验再决定。
