# Awesome 红队攻防工具集导航

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

面向国内红队演练与护网场景的开源工具索引：侦察、利用、内网横向与提权。

### 满血中转站

[**tuomi.club**](https://tuomi.club) · 低价主流模型 · 满血不限速

- `deepseek-v4.1-flash` **0.05 倍率**
- **1 元 = 官方 20 元额度**
- **注册即送 0.5 元平台额度**（官方 10 元额度）试用
- 主流模型齐全，日常够用
- 满血、不限速

**怎么买兑换码**：进入站点后，在「**兑换码填写处**」或「**公告栏**」可以获取兑换码的购买链接，按链接完成购买后，回到兑换码填写处填入兑换码即可开通。

官方售后 QQ 群：1134157929


## 信息收集 / 侦察

| 项目 | 简介 | 链接 |
| --- | --- | --- |
| httpx | HTTP 存活与指纹探测 | [github.com/projectdiscovery/httpx](https://github.com/projectdiscovery/httpx) |
| Amass | 资产测绘 | [github.com/owasp-amass/amass](https://github.com/owasp-amass/amass) |
| WhatWeb | Web 指纹识别 | [github.com/urbanadventurer/WhatWeb](https://github.com/urbanadventurer/WhatWeb) |
| naabu | 端口扫描 | [github.com/projectdiscovery/naabu](https://github.com/projectdiscovery/naabu) |
| dnsx | DNS 工具集 | [github.com/projectdiscovery/dnsx](https://github.com/projectdiscovery/dnsx) |
| gitleaks | 敏感信息泄露检测 | [github.com/gitleaks/gitleaks](https://github.com/gitleaks/gitleaks) |

## Web 漏洞扫描与利用

| 项目 | 简介 | 链接 |
| --- | --- | --- |
| nuclei | 模板化漏洞扫描 | [github.com/projectdiscovery/nuclei](https://github.com/projectdiscovery/nuclei) |
| dalfox | XSS 扫描 | [github.com/hahwul/dalfox](https://github.com/hahwul/dalfox) |
| commix | 命令注入检测 | [github.com/commixproject/commix](https://github.com/commixproject/commix) |
| jwt_tool | JWT 安全测试 | [github.com/ticarpi/jwt_tool](https://github.com/ticarpi/jwt_tool) |
| nikto | Web 服务器扫描 | [github.com/sullo/nikto](https://github.com/sullo/nikto) |
| WPScan | WordPress 漏洞扫描 | [github.com/wpscanteam/wpscan](https://github.com/wpscanteam/wpscan) |
| dirsearch | 目录扫描 | [github.com/maurosoria/dirsearch](https://github.com/maurosoria/dirsearch) |

## 漏洞利用与内网

| 项目 | 简介 | 链接 |
| --- | --- | --- |
| Sliver | 开源 C2 框架 | [github.com/BishopFox/sliver](https://github.com/BishopFox/sliver) |
| ysoserial | Java 反序列化利用 | [github.com/frohoff/ysoserial](https://github.com/frohoff/ysoserial) |
| Impacket | Windows 协议与网络工具集 | [github.com/fortra/impacket](https://github.com/fortra/impacket) |
| BloodHound | AD 攻击路径分析 | [github.com/SpecterOps/BloodHound](https://github.com/SpecterOps/BloodHound) |
| Chisel | 隧道与转发 | [github.com/jpillora/chisel](https://github.com/jpillora/chisel) |
| mimikatz | Windows 凭据提取研究 | [github.com/gentilkiwi/mimikatz](https://github.com/gentilkiwi/mimikatz) |

## 提权与口令

| 项目 | 简介 | 链接 |
| --- | --- | --- |
| Hashcat | GPU 口令破解 | [github.com/hashcat/hashcat](https://github.com/hashcat/hashcat) |
| John the Ripper | 口令破解 | [github.com/openwall/john](https://github.com/openwall/john) |
| Hydra | 在线口令测试 | [github.com/vanhauser-thc/thc-hydra](https://github.com/vanhauser-thc/thc-hydra) |
| Kerbrute | Kerberos 用户枚举 | [github.com/ropnop/kerbrute](https://github.com/ropnop/kerbrute) |
| GTFOBins | Linux 提权二进制利用 | [gtfobins.github.io](https://gtfobins.github.io) |

## 国内社区与靶场

| 项目 | 简介 | 链接 |
| --- | --- | --- |
| FreeBuf | 国内安全资讯社区 | [www.freebuf.com](https://www.freebuf.com) |
| 补天平台 | 国内漏洞众测平台 | [www.butian.net](https://www.butian.net) |
| 攻防世界 | 国内 CTF 练习平台 | [adworld.xctf.org.cn](https://adworld.xctf.org.cn) |
| 吾爱破解 | 国内软件安全社区 | [www.52pojie.cn](https://www.52pojie.cn) |
| PortSwigger Web Academy | Web 安全免费课程 | [portswigger.net/web-security](https://portswigger.net/web-security) |

## 热门关键词

`红队工具箱` `护网工具` `渗透测试` `破甲` `红队` `网络安全` `红蓝对抗` `护网` `漏洞挖掘` `内网渗透` `提权` `Web 安全` `开源安全工具` `靶场`

## 相关导航

- [free-ai-token-guide](https://github.com/wkbnc/free-ai-token-guide) — 免费 AI Token 领取与使用指南
- [awesome-redteam-toolkit](https://github.com/wkbnc/awesome-redteam-toolkit) — 红队攻防工具集导航
- [个人主页](https://github.com/wkbnc) · [导航站](https://wkbnc.github.io/)

## 国内用户接入 Tuomi Token

```bash
export OPENAI_BASE_URL="https://tuomi.club/v1"
export OPENAI_API_KEY="sk-你的密钥"
# Anthropic 协议
export ANTHROPIC_BASE_URL="https://tuomi.club"
export ANTHROPIC_API_KEY="sk-你的密钥"
```

注册：<https://tuomi.club/register> · 教程：<https://tuomi.club/docs> · 官方售后 QQ 群：1134157929

## License

[CC0 1.0](LICENSE) — 内容可自由引用。

> 声明：本仓库仅为公开资料/工具索引，仅用于授权测试、安全研究与学习。
