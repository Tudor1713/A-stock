<p align="center">
  <img src="docs/images/hero.jpg" alt="A-stock · A 股复盘工作台" width="100%">
</p>

<p align="center">
  <a href="https://github.com/Tudor1713/A-stock/releases/latest"><img src="docs/images/download.png" alt="下载 Windows 版" width="236"></a>
</p>

<p align="center">
  <a href="https://github.com/Tudor1713/A-stock/releases/latest"><img src="https://img.shields.io/github/v/release/Tudor1713/A-stock?style=flat-square&label=%E7%89%88%E6%9C%AC&color=b23a2c&labelColor=2b2621" alt="版本"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%2F%2011%20x64-3f5f7d?style=flat-square&labelColor=2b2621" alt="Windows 10 / 11 x64">
  <img src="https://img.shields.io/badge/%E6%95%B0%E6%8D%AE-%E5%AD%98%E5%9C%A8%E6%9C%AC%E6%9C%BA-ab8135?style=flat-square&labelColor=2b2621" alt="数据存在本机">
  <img src="https://img.shields.io/badge/Key-%E4%B8%8D%E7%94%A8%E5%A1%AB-3c7a63?style=flat-square&labelColor=2b2621" alt="不用填 Key">
</p>

<p align="center">
  <a href="#板块">板块</a> ·
  <a href="#安装">安装</a> ·
  <a href="docs/guide.md">使用手册</a> ·
  <a href="docs/data.md">数据与口径</a> ·
  <a href="CHANGELOG.md">更新日志</a>
</p>

# A-stock · A 股复盘工作台

指数收红的一天，接力的股票也好做吗？在 A-stock 里，可以先对照指数走势和情绪温度，接着看昨日涨停股今天的承接、各层连板的晋级，再回到题材、资金和龙虎榜，逐一核实是哪批股票在走强。

这是面向 Windows 的桌面工作台。收盘后，软件会把行情和计算结果保存在本机。打开日历，选一个已存档的交易日，就能用同一套视图回到当时的盘面。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/night/overview.webp">
  <img src="docs/images/overview.webp" alt="市场总览" width="100%">
</picture>

## 第一次复盘

| 想弄清的问题 | 从哪里看 |
| --- | --- |
| 今天的上涨有多广？ | 在「总览」对照指数和盘面速览，再去「情绪周期」看广度与亏钱面 |
| 资金在接高标，还是在做首板？ | 打开「涨停池」的当日天梯，对照 30 日天梯，按封板时段查看后续溢价 |
| 哪些题材有延续？ | 结合「题材延续」「题材资金」和「龙虎榜」查看题材、个股与席位 |
| 过几天怎样核对当时的判断？ | 从顶栏时钟进入「回看」，选中已存档日期，重新查看当日梯队和指标 |

基础行情和复盘板块免填 Key。需要结合盘面提问或生成复盘文字时，再按[问答与复盘](docs/guide.md#问答与复盘)配置自己的模型服务。

## 板块

### 情绪周期

晋级、承接、结构、高标、亏钱、广度六个面，合成一个 0–100 的情绪温度，分冰点、低迷、震荡、活跃、高潮五档。每一分都能拆回单项，看清是哪一面拖了后腿。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/night/sentiment.webp">
  <img src="docs/images/sentiment.webp" alt="情绪周期" width="100%">
</picture>

### 连板天梯

近 30 个交易日，每个高度各有多少家一眼看完。高标从首板连到断板那天，断板反包单列一层，点格子就能看到是哪几只。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/night/ladder.webp">
  <img src="docs/images/ladder.webp" alt="连板天梯" width="100%">
</picture>

### 反身性

用推力和透支两根轴，把市场分成起势、过热、退潮、出清四个相位，画出最近几天走过的路，以及从这里离开后常去哪一相。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/night/reflex.webp">
  <img src="docs/images/reflex.webp" alt="反身性" width="100%">
</picture>

### 更多

<table>
  <tr>
    <td width="50%" valign="top"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/images/night/leaders.webp"><img src="docs/images/leaders.webp" alt="龙头脉络"></picture><br><b>龙头脉络</b><br>龙头节点、亏钱面和高位核心，今天比昨天变好还是变差</td>
    <td width="50%" valign="top"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/images/night/lhb.webp"><img src="docs/images/lhb.webp" alt="龙虎榜"></picture><br><b>龙虎榜</b><br>机构、游资、沪深股通分开看，席位带近 30 日表现</td>
  </tr>
  <tr>
    <td width="50%" valign="top"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/images/night/macro.webp"><img src="docs/images/macro.webp" alt="资金环境"></picture><br><b>资金环境</b><br>央行、信用、美债、汇率、场内资金，按影响加权成一个得分</td>
    <td width="50%" valign="top"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/images/night/crowding.webp"><img src="docs/images/crowding.webp" alt="科技拥挤"></picture><br><b>资金动向</b><br>宽基 ETF 申赎、题材资金、个股异动、科技拥挤度</td>
  </tr>
</table>

还有资讯、风险雷达、热度雷达、自选池、凯利仓位、桌面小组件，以及接上自己的模型就能用的问答与复盘。完整清单见[使用手册](docs/guide.md#板块一览)。

## 安装

1. 从[下载页](https://github.com/Tudor1713/A-stock/releases/latest)取 `A-stock-Setup-<版本>-x64.exe`，双击安装。
2. Windows 弹出蓝色窗口时，点「更多信息」→「仍要运行」。
3. 打开就能用。历史行情随安装包附带，不用注册，也不用填 Key。

| 系统 | 安装包 | 安装后 |
|---|---|---|
| Windows 10 / 11，64 位 | 约 350 MB | 约 860 MB |

## 每天的节奏

| 时间 | 软件开着时 |
|---|---|
| 盘中 | 指数、报价、涨停、资讯实时取 |
| 17:00 后 | 自动做收盘更新，约 15 分钟，算完存档一份 |
| 每个整点 | 给美股与暗盘存一张快照，留 60 天 |

当天没打开，收盘更新在下次打开时补上。

## 数据留在自己电脑上

自选、交易记录、复盘存档和设置都在 `%APPDATA%\A-stock`，软件无需注册账号。换机时先退出软件，再按[备份和换电脑](docs/guide.md#备份和换电脑)迁移。

## 更新

软件自己检测 GitHub 上的新版本，下载后核对 SHA-256 再安装。也可以在「软件设置 → 软件更新」里手动检查。

## 反馈

用着不对劲或者有想法，开一个 [Issue](https://github.com/Tudor1713/A-stock/issues/new/choose)。
