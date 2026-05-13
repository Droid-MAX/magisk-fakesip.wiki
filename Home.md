## MagiskFakesip

Run fakesip on boot with Magisk

> 由于 `FakeSIP` 目前正处于初步开发阶段，故使用方法在未来可能会发生变化！

### 安装前的准备工作

1. 查看内核版本是否满足要求：在终端输入或者 `adb` 输入 `uname -a` 或者 `cat /proc/version`

内核版本要求：`>=3.8`

2. 查看内核功能是否满足要求：在终端输入或者 `adb` 输入 `zcat /proc/config.gz | grep -E "CONFIG_INET|CONFIG_NETFILTER|CONFIG_NFT_CT|CONFIG_NFT_QUEUE|CONFIG_NF_CONNTRACK|CONFIG_NF_TABLES"`

确认相关功能已启用(输出项未被注释，值不为 `N/n` 或非空)

### 使用方法

进入 [Releases](https://github.com/Droid-MAX/magisk-fakesip/releases/latest) 页面，下载 `MagiskFakesip-[VERSION].zip` 压缩包。在 `Magisk` 、 `KernelSU` 或 `APatch` 管理器当中安装该模块后重启。

模块默认配置文件位于 `/sdcard/.fakesip.conf` ，默认日志文件位于 `/sdcard/.fakesip.log` ，默认启用安静模式 `silent mode` ，默认监听 `wlan0` 接口，使用 `iptables` 命令来创建防火墙规则，同时处理出站及入站的 `IPv4/IPv6` 流量。

`interface/payload` 参数可以指定多个，使用英文逗号进行分隔。

若需要监听所有接口，修改配置文件中的 `interface` 变量值为 `all` ，保存重启后即可生效。

若需要禁止输出日志文件，注释掉或者删除配置文件中的 `logfile` 变量所在行代码，重启后即可生效。

动态 TTL：例如入站方向跃点数为 12，`pct` 设为 60 可以将 TTL 提升为 12 * 60% = 7。注意不对称路由情况（入站/出站方向跃点数不一致），不要将百分比设置太大。

端口黑白名单：端口黑名单与白名单参数为互斥参数，当设置了端口白名单 `white` 参数时，就会仅处理源端口或目的端口为指定端口号的数据包，相反，当设置了端口黑名单 `black` 参数时，就会跳过源端口或目的端口为指定端口号的数据包。

### 适用平台

详见：[各系统支持情况](https://github.com/MikeWang000000/FakeSIP/wiki)

内核： Linux >= 3.8

依赖： nft >= 0.9.6 或者 iptables >= 1.4.20

### 开源许可证

GNU General Public License v3.0
