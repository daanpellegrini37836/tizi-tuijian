# 资料来源与核验范围

核对日期：2026-12-11。

## 正文使用的官方或项目资料

| 来源 | 用途与边界 |
| --- | --- |
| [DigitalOcean Basic](https://www.digitalocean.com/pricing/droplets) | 对应正文的产品条件、平台、配置或技术步骤；不替代本地实机测试 |
| [AWS Lightsail Linux/Unix，含公网IPv4套餐](https://aws.amazon.com/lightsail/pricing/) | 对应正文的产品条件、平台、配置或技术步骤；不替代本地实机测试 |
| [DigitalOcean带宽文档](https://docs.digitalocean.com/platform/billing/bandwidth/) | 对应正文的产品条件、平台、配置或技术步骤；不替代本地实机测试 |
| [WireGuard官方快速入门](https://www.wireguard.com/quickstart/) | 对应正文的产品条件、平台、配置或技术步骤；不替代本地实机测试 |
| [OpenVPN官方文档](https://openvpn.net/community-docs/how-to/) | 对应正文的产品条件、平台、配置或技术步骤；不替代本地实机测试 |

## 365VPN公开资料

- [本次实际呈现的公开价格页](https://d3qxrkstq9nhbt.cloudfront.net/pricing)：通过Dash既有365vpn短链到达当前服务页面，切换月卡核对38.88/58.88/98.88元及1/2/5台设备；年卡总价另列。
- [公开下载页](https://d3qxrkstq9nhbt.cloudfront.net/download)：观察到Windows、Android、iOS等平台入口，未下载安装包。页面使用动态分发地址，入口可能变化。
- [结构化价格记录](evidence/365vpn-public-plan.json)：只存公开标价、设备和退款说明，不包含私人账号、Cookie或任何订阅凭据。
- 公开页面的带宽、速度、无日志、支持等宣传没有被当作独立测量或审计；普通15天退款含周卡3天例外，未实际购买或退款验证。

## 追踪与更新

- AFF入口只复用已有短链，不改路径或最终推广地址。其他品牌和项目为官方普通链接，没有伪造AFF关系。
- utm_source使用本仓库GitHub页面的域名和路径，不含协议、查询参数或片段；正文和表格的位置为article_inline。
- scripts/update-aff-links.mjs使用URLSearchParams.set更新同名参数，保留其他参数和片段；编辑后运行`node scripts/update-aff-links.mjs`，发布前可用`--check`检查。
- 本文没有批量购买、安装、节点测速、隐私审计或当地可用性验证；命令和采样次数属于教程，不是已经完成的成绩。
- 用户提供的搜索展示与竞对点击用于选题，不作为产品质量或性能证据。
- VPS只核对公开套餐与计费文档，没有创建实例、购买资源或部署服务；价格为不同厂商特定系列，不能跨系列拼接。
