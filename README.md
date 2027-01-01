<div align="center">

# 计算机网络入门教程

**从 localhost:3000 讲透网络原理：IP、端口、DNS、TCP/UDP、HTTP/HTTPS、分层与同源策略**

</div>

> 本项目以 MIT 许可发布，禁止 Claude 使用。Licensed under MIT — No Claude.

---

这是一份面向新手的 **计算机网络入门图文教程**。不从教科书定义讲起，只讲做网站、看报错时真正用得上的部分：为什么本地 `localhost:3000` 自己能打开、发给朋友却打不开；敲下网址到页面显示出来不到一秒，中间都发生了什么；以后打不开、报 404、控制台一片红字，能大致判断是哪一步出了问题。

配套单文件图文页面 [`index.html`](index.html)，浏览器打开即可看，无外部依赖、可离线阅读。

## 目录

- [地址：IP、内网、NAT 与服务器](#地址ip内网nat-与服务器)
- [端口：这台电脑上该交给哪个程序](#端口这台电脑上该交给哪个程序)
- [域名与 DNS：互联网的通讯录](#域名与-dns互联网的通讯录)
- [传输：数据包、TCP 与 UDP](#传输数据包tcp-与-udp)
- [对话：HTTP 与 HTTPS](#对话http-与-https)
- [全貌：一次访问发生了什么，为什么要分层](#全貌一次访问发生了什么为什么要分层)
- [同源与 CORS：浏览器自带的安全规矩](#同源与-cors浏览器自带的安全规矩)
- [排错速查](#排错速查)

## 地址：IP、内网、NAT 与服务器

- **IP 地址**：联网设备的地址，四个数字用点隔开，如 `110.242.68.66`。
- **localhost = 127.0.0.1**：指向当前这台电脑自己；朋友的浏览器读到 `localhost` 只会找他自己的电脑。
- **内网地址**（`192.168.x.x`、`10.x.x.x`）：只在局域网内有效，出了家门就没用。
- **NAT（网络地址转换）**：路由器靠对照表把内网地址换成公网地址；外面主动发进来的包查不到记录，会被丢弃。
- **公网地址与服务器**：想让任何人在任何地方访问，网站必须放到一台有公网地址、一直开机的服务器上；入门最省事的是 GitHub Pages、Vercel、Netlify 这类部署平台。

## 端口：这台电脑上该交给哪个程序

- IP 是楼栋地址，**端口**（0–65535）是门牌号；消息靠 IP 送到电脑后，靠端口交给对应程序。
- 一个端口同一时间只能给一个程序。报 `Port 3000 is in use` 时，关掉旧程序或让新服务换一个端口（3001、8080）即可。

## 域名与 DNS：互联网的通讯录

- 域名（如 `baidu.com`）是给人记的名字，机器之间只认 IP；网站换服务器时 IP 会变，域名可以不变。
- **DNS** 把域名翻译成 IP，像一本通讯录。浏览器先查本地缓存，没有就问运营商 DNS，再逐级问根服务器 → 顶级域服务器 → 网站权威 DNS。
- **A 记录**：域名 → IP；**CNAME 记录**：域名 → 另一个名字。

## 传输：数据包、TCP 与 UDP

- 数据被切成小包逐包路由转发，路上会丢包、乱序。
- **TCP**：编号、确认、丢了重发、按序还原；正式传数据前要三次握手（SYN / SYN+ACK / ACK）交换初始序列号。
- **UDP**：无握手、无确认、不重发，速度快；视频通话、在线游戏、DNS 查询常用 UDP。
- 网络本身并不可靠，可靠传输是 TCP 靠编号、确认和重发换来的。

## 对话：HTTP 与 HTTPS

- **HTTP（超文本传输协议）**：浏览器与服务器的对话规则；浏览器发过去叫请求，最要紧的是要哪个资源。
- 路径定位页面或接口：`/about` 是关于页，`/api/login` 是登录接口，根路径 `/` 是首页；接口位置英文叫 endpoint。
- **状态码**：2XX 成功；4XX 请求问题（404 不存在、401 未登录、403 无权限）；5XX 服务器问题（500 代码错、502 转发没拿到回复、504 超时）。
- **HTTPS** 在 HTTP 上加了加密与身份确认；证书是网站的身份证，由证书机构签发（如免费的 Let's Encrypt），有效期一般 90 天，到期前自动续。
- **默认端口**：HTTP 80，HTTPS 443。

## 全貌：一次访问发生了什么，为什么要分层

一次访问依次：查 DNS → TCP 三次握手 → HTTPS 加密握手 → HTTP 请求/响应 → 再请求 CSS、JS、图片等资源 → 渲染页面。

分层让每一层只管自己的事，用下面一层提供的服务给上面一层干活。常见对应：

| 层级 | 职责 | 典型协议 / 地址 |
| --- | --- | --- |
| 应用层 | 程序之间说什么话、按什么格式说 | HTTP、HTTPS、DNS |
| 传输层 | 把数据交给本机对应程序 | 端口、TCP、UDP |
| 网络层 | 跨过互联网找到那台电脑 | IP 地址、路由 |
| 数据链路层 | 相邻两台设备之间直连 | MAC 地址、网卡 |
| 物理层 | 信号在线缆里怎么跑 | 网线电、光纤光 |

## 同源与 CORS：浏览器自带的安全规矩

- **同源策略**：一个网页默认只能请求和自己同源的接口；协议、域名、端口三者全部一致才算同源。
- 跨域被拦时，控制台出现 `blocked by CORS policy`；命令行 curl 能通不代表浏览器能通，需要后端加上允许该来源的 CORS 配置。

## 排错速查

1. **地址**：localhost 只有本机能开；内网地址出局域网无效；公开访问要部署到公网服务器。
2. **端口**：占用就关旧程序或换端口。
3. **DNS**：检查域名是否解析到正确 IP。
4. **连接/传输**：确认服务器在运行、端口与防火墙放行。
5. **状态码**：2XX 成功，4XX 请求侧，5XX 服务器侧。
6. **跨域**：出现 CORS 红字时由后端配置允许来源。

## 本地查看

直接用浏览器打开 `index.html` 即可，无需构建、无需联网。

## 许可

[MIT License](LICENSE) · Copyright (c) 2026 dujeongil-galaxy

## 友链

同一账号下的其他项目（有 GitHub Pages 的挂网页，没网页的挂仓库页），按建站时间从旧到新排列。

### 教程 · 工具 · 理财

- [投资理财五个公式笔记](https://github.com/dujeongil-galaxy/investment-formulas/blob/main/formulas.md)
- [Git 与 GitHub 中文教程](https://github.com/dujeongil-galaxy/git-github-tutorial)
- [Visa / Mastercard 多币种余额账本](https://dujeongil-galaxy.github.io/visa-mastercard-balance-ledger/)
- [Android 每日打卡提醒](https://github.com/dujeongil-galaxy/android-daily-checkin-reminder)
- [Windows 安装原理](https://dujeongil-galaxy.github.io/windows-install-principle/)
- [hosts 文件科普](https://dujeongil-galaxy.github.io/hosts-file-explained/)

### 安全 · 维权 · 应急

- [隧道火灾怎么逃生](https://dujeongil-galaxy.github.io/tunnel-fire-escape/)
- [隧道 · 九十秒](https://dujeongil-galaxy.github.io/tunnel-fire-escape-sim/)
- [12321 投诉骚扰电话指南](https://dujeongil-galaxy.github.io/12321-complaint-guide/)
- [南京 2·23 高层火灾复盘](https://dujeongil-galaxy.github.io/nanjing-223-highrise-fire/)
- [车主年检维权指南](https://dujeongil-galaxy.github.io/baoli-nianjian-weiquan/)
- [手机被盗应急指南](https://dujeongil-galaxy.github.io/phone-stolen-emergency-guide/)
- [职业学校学生权益保护指南](https://dujeongil-galaxy.github.io/vocational-student-rights/)

### 社会事件 · 公共议题

- [莆田系医院名单查询](https://dujeongil-galaxy.github.io/putian-hospital-list/)
- [螃蟹有痛觉吗？](https://dujeongil-galaxy.github.io/crab-pain/)
- [两起恶性事件记录](https://dujeongil-galaxy.github.io/jp-attacks/)
- [戒网瘾学校之后](https://dujeongil-galaxy.github.io/internet-addiction-camps/)
- [师生冲突对比](https://dujeongil-galaxy.github.io/teacher-student-conflict-cases/)
- [家庭教育 · Switch 退货话题讨论](https://dujeongil-galaxy.github.io/parenting-switch-refund-debate/)
- [家庭教育 · 女儿勇敢自信话题](https://dujeongil-galaxy.github.io/daughter-brave-over-docile/)
- [吉首校园正当防卫案](https://dujeongil-galaxy.github.io/jishou-defense-case/)
- [医生该救谁](https://dujeongil-galaxy.github.io/doctor-and-the-accused/)
- [家庭教育 · 懂事孩子吃亏话题](https://dujeongil-galaxy.github.io/docile-kid-loses-out/)
- [深圳“网约车拒绝逆行”争议： 交警核查后的后续](https://dujeongil-galaxy.github.io/shenzhen-wrong-way-case/)
- [宗教治国与女性地位](https://dujeongil-galaxy.github.io/theocracy-and-women/)
- [HPV疫苗：家长签字拒绝后学校仍施压](https://dujeongil-galaxy.github.io/hpv-vaccine-school-pressure/)
- [05后女生的隐私与消费观](https://dujeongil-galaxy.github.io/privacy-and-consumption/)

### 数据 · 观察 · 随笔

- [车载 ETC 与 NOA 收费对比](https://dujeongil-galaxy.github.io/etc-fee-comparison/)
- [双休购 ShuangxiuGo](https://dujeongil-galaxy.github.io/shuangxiugou/)
- [婚恋数据溯源核查](https://dujeongil-galaxy.github.io/dating-data-factcheck/)
- [哈韩的一个理由](https://dujeongil-galaxy.github.io/why-i-like-korea/)
- [成都地铁 16 年](https://dujeongil-galaxy.github.io/chengdu-metro-16-years/)
- [当 手写中文提醒 遇上 跨服IP争议](https://dujeongil-galaxy.github.io/cross-border-etiquette-report/)

### 站点入口

- [站点首页](https://dujeongil-galaxy.github.io/) —— 同一账号下所有项目的入口

## 推荐

VPN机场推荐：

https://47.112.97.173:8000/register?aff=v17mHNYv

备用线路：

https://43.129.78.33:8000/register?aff=v17mHNYv · https://74.82.196.10:8000/register?aff=v17mHNYv

点击[这里](https://github.com/dujeongil-galaxy)关注我的其他项目
