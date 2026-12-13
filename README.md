# LXGW WenKai GB <sup>Lite</sup> / 霞鹜文楷 GB <sup>轻便版</sup>
An open-source Simplified Chinese font derived from Klee One. 一款开源中文字体，基于 FONTWORKS 出品字体 Klee One 衍生。

[![开源授权](https://img.shields.io/github/license/lxgw/LxgwWenkaiGB-Lite?style=flat-square)](https://github.com/lxgw/LxgwWenkaiGB-Lite)
[![最新版](https://img.shields.io/github/release/lxgw/LxgwWenkaiGB-Lite?style=flat-square)](https://github.com/lxgw/LxgwWenkaiGB-Lite/releases)

为便于开发者将字体嵌入软件中，按照 [霞鹜文楷 GB 早期版本](https://github.com/lxgw/LxgwWenKaiGB/releases/v1.011) 的字库大小提供轻便版（Lite 版）。

作为原 [霞鹜文楷 GB](https://github.com/lxgw/LxgwWenKaiGB) 字体的精简版，与霞鹜文楷 GB 完整版相比，本字体剔除完整版增补的一些较不常用的汉字及谚文字符，适合嵌入于 APP 中。

若完整版有字形优化或特性更新，轻便版也将会跟进。

「霞鹜文楷 GB 轻便版」支持 Unicode 变体序列（Unicode Variation Sequences, UVS），用于标点符号宽度和位置的选择，以及笔画形态的切换，点击此处查看[标点符号一览表](documentation/uvs.pdf)、[笔画一览表](documentation/uvs-strokes.pdf)。

历史版本的 Release，请在 [Release](https://github.com/lxgw/LxgwWenKaiGB-Lite/releases) 页面查看。文字版本的更新记录请在 [HISTORY.md](./HISTORY.md) 查看。

## 字体介绍及预览

字体介绍请参阅 [霞鹜文楷 GB](https://github.com/lxgw/LxgwWenKaiGB) 专页。

字汇请参阅 [霞鹜文楷 Lite](https://github.com/lxgw/LxgwWenKai-Lite) 专页。

## 字体预览
![](https://raw.githubusercontent.com/lxgw/LxgwWenkaiGB-Lite/main/documentation/wenkaigblite-1.png)

![](https://raw.githubusercontent.com/lxgw/LxgwWenkaiGB-Lite/main/documentation/wenkaigblite-2.png)

![](https://raw.githubusercontent.com/lxgw/LxgwWenkaiGB-Lite/main/documentation/wenkaigblite-3.png)

![](https://raw.githubusercontent.com/lxgw/LxgwWenkaiGB-Lite/main/documentation/wenkaigblite-4.png)

![](https://raw.githubusercontent.com/lxgw/LxgwWenkaiGB-Lite/main/documentation/wenkaigblite-5.png)

![](https://raw.githubusercontent.com/lxgw/LxgwWenkaiGB-Lite/main/documentation/wenkaigblite-6.png)

![](https://raw.githubusercontent.com/lxgw/LxgwWenkaiGB-Lite/main/documentation/wenkaigblite-7.png)

![](https://raw.githubusercontent.com/lxgw/LxgwWenkaiGB-Lite/main/documentation/wenkaigblite-8.png)

## 获取字体

### ⅰ. 直接下载

1. 在 [Releases](https://github.com/lxgw/LxgwWenkaiGB-Lite/releases) 界面下载 ttf 格式字体文件。
2. [永硕 E 盘个人下载站](http://lxgw.ysepan.com/)、[蓝奏云（密码：8ppk）](https://lxgw.lanzoui.com/b0cqwpt3i) 会在本项目更新后 48 小时之内更新。

### ⅱ. 从源代码生成

可通过 `make` 运行完整的构建流程： `make build`。目前的源代码依赖子模块 [LxgwWenKai-shared]( https://github.com/lxgw/LxgwWenKai-Shared)，且只能在类 Unix 系统运行，需要安装 Python 3。

## 注意事项

1. 本字体可与完整版霞鹜文楷 GB 共存，其在简体中文环境下的字体家族名称为「**霞鹜文楷 GB 轻便版**」，其他语言环境下为 **LXGW WenKai GB Lite**，敬请留意。
2. 本字体由于是精简版，故在 GB 18030-2022 实现级别 2 范围内会缺少一部分较为生僻的汉字，如特别需要这些字，请下载 [完整版](https://github.com/lxgw/LxgwWenKaiGB)。

## 授权信息

本字体在 FONTWORKS（今 Monotype KK）开发并发布的 [Klee](https://github.com/fontworks-fonts/Klee) 开源项目基础上改造，采用 [SIL Open Font License 1.1](https://openfontlicense.org) 授权许可。Klee 是 FONTWORKS 的商标。

> [!NOTE]
> [猫啃网](https://www.maoken.com/)提供 SIL Open Font License 1.1 非官方[简体中文译本](https://www.maoken.com/ofl)便于理解，仅供参考。

### 许可

- 这款字体无论是个人还是企业都可以自由使用，包括商用，无需付费，也无需另行知会原作者。（但如果告知，我会很感激。🫶）
- 这款字体可以自由传播、分享，可安装于系统、嵌入软件或 APP 中，也可与任何软件捆绑再分发或一并销售。（再分发时需附带 [OFL.txt](./OFL.txt) 全文。）
- 这款字体可以自由修改、改造，制作衍生字体。修改或改造后的字体也必须同样遵守 [SIL Open Font License 1.1](https://openfontlicense.org/open-font-license-official-text/) 所规定的条款与条件。

### 限制

- 根据 OFL 1.1「许可与条件」第 1 条，**禁止单独出售字体文件**（OTF/TTF 格式）。

- 根据 OFL 1.1「许可与条件」第 3 条，在制作衍生字体时，未经作者明确的书面授权，字体名称不可使用原有字体的「保留名称」。本字体的保留名称为：**霞鹜**（霞鶩）、**落霞孤鹜**（落霞孤鶩）、**LXGW**。基于本字体衍生的字体，未经作者（@lxgw）明确书面授权，名称不可出现上述字样。
  
  以下两种情况可作为特例继续使用保留名称：
  1. 未对字体源代码进行修改，仅重新编译的字体。
  2. 仅为网页端渲染优化（Web Font）之目的进行子集化（Subsetting）或格式转换（如 WOFF/WOFF2），且不将其作为可安装的桌面字体文件提供给公众下载（如 [Google Fonts](https://fonts.google.com) 等主流网页字体托管平台，或 [ZSFT](https://fonts.zeoseven.com/) 等由作者（@lxgw）认可的第三方公益平台；其他平台如需适用此特例，请联系作者确认）。
  
  同时，根据 OFL 1.1「许可与条件」第 4 条，未经作者（@lxgw）明确书面授权，本字体的任何衍生字体不得以作者的名义推广、背书或宣传。

- 根据 OFL 1.1「许可与条件」第 5 条，该字体不可在 OFL 1.1 以外的授权许可下发行，亦不可将该字体与可能造成许可证冲突的其他协议字体（如 GNU GPL、IPA 等）混合至同一字体文件，这会让。

> [!NOTE]
> **关于多个字体合集售卖情况的分别讨论**
> - 若将本字体与其他多款 OFL 字体打包，构成「**聚合/捆绑分发包**（aggregate/bundling）」进行售卖，这在 OFL 协议框架内是[允许](http://lists.opensource.org/pipermail/license-review_lists.opensource.org/2008-November/000396.html)的。**前提是**：售卖者必须在该分发包中完整保留所有字体的版权声明及 OFL 许可证文件（通常为 `OFL.txt`）。
> - 若分发包中包含采用宽松许可证的字体（如 MIT License、Apache License 2.0），应分别保留其许可证文件、版权声明，以及 NOTICE 文件（如适用）；若分发包中包含采用 GPL（v2 或 v3）许可证的字体，除保留其许可证文件和版权声明外，还必须随包提供该字体的完整对应非二进制源代码（如 `.sfd`、`.glyphs` 等可于文本编辑器直接编辑的源文件，或 `.ufo` 目录），否则该分发行为可能不符合 GPL 的要求。
> - 若将本字体与 IPA 协议的字体打包售卖，则可能违反 IPA 协议中关于衍生字体再分发的限制条款。IPA 1.0 对衍生字体再分发收费设有严格限制，且不同语言版本/解释下适用范围存在差异：[日文版](https://moji.or.jp/ipafont/license/)主要将费用上限与邮寄分发方式绑定，[英文版](https://opensource.org/license/ipa)则可能被理解为对线上分发与邮寄方式均有约束。此外，它还要求为用户提供恢复到原始 IPA 字体的方法，整体比 OFL 更严格。如需将本字体与《霞鹜新晰黑》这类 IPA 协议衍生字体打包售卖，请谨慎评估。
> - 若将本字体与非开源字体打包售卖，必须获得被一同打包的非开源字体版权方的明确授权，不得侵犯其著作权；获得授权后，也应在分发包中附上该字体的授权说明。

> [!IMPORTANT]
> **重要声明**  
> 关于「霞鹜」「LXGW」保留名称的使用规则以及其他与授权许可有关的问题，本人已发布正式声明，详见：[微博 @孤鹜先森](https://weibo.com/6624339726/R5poUq43u) | [微信公众号：霞鹜](https://mp.weixin.qq.com/s/5BIIoRZGPchiBlmZNVd0Mg) | [哔哩哔哩 @霞鹜lxgw](https://www.bilibili.com/opus/1216899818532634627) | [小红书 @落霞孤鹜lxgw](https://www.xiaohongshu.com/explore/6a39704f000000000603559e?xsec_token=LBvtoxSAPxoKcDkaglzGkD8DGWXHFX8GC6r7QF6rZbtqo=)。

## 鸣谢

- Fontworks Inc.（今 [Monotype KK](https://en.fontworks.co.jp/)）提供原始开源字体； [开发者 GitHub 主页](https://github.com/fontworks-fonts/)
- 原始字体的设计师周建豪先生（Francis Chow），以及 @荆南字坊、[@夜煞之乐](https://github.com/NightFurySL2001) 等为字形设计与修改提供指导；
- [@Georgome](https://github.com/GeorgomeFont)、[@Magmeta](https://github.com/Des-Magmeta)、[@Steve-Yuu](https://github.com/Steve-Yuu) 等协助完善字体；
- [@江大桥BridgeRiver](https://space.bilibili.com/431213752?spm_id_from=333.337.0.0)、[@ItMarki](https://github.com/ItMarki)、[@真理哥](https://github.com/zhenlige) 等对修改过程中存在的遗漏字形提供反馈；
- [Iosevka](https://github.com/be5invis/Iosevka) / [Nerd-Fonts](https://github.com/ryanoasis/nerd-fonts) 提供等宽字体所用的 Powerline 符号；
- 部分字形和笔形借自[「芫荽」/ Iansui](https://github.com/ButTaiwan/iansui)、[「芫茜雅楷」/ Jyunsai Kaai](https://github.com/ItMarki/jyunsaikaai)；
- 制表符、表意文字结构描述符（Ideographic Description Character, IDC）等字符借自 [思源黑体](https://github.com/adobe-fonts/source-han-sans)；
- 吉祥图案、CC 许可图标等字符衍生自 [煮豆黑体](https://github.com/Buernia/Zhudou-Sans)；
- 缺字标记 `.notdef` 的「🤔」外部轮廓取自 [Noto Emoji (Monochrome)](https://github.com/googlefonts/noto-emoji)；
- 带圈无衬线数字序号（➀`U+2780`～➓`U+2793`、🄋`U+1F10B`、🄌`U+1F10C`）内部数字字形借自 [Ysabeau Office](https://github.com/CatharsisFonts/Ysabeau) 字体。

## 相关资料
- [通用规范汉字表](http://www.moe.gov.cn/jyb_sjzl/ziliao/A19/201306/t20130601_186002.html)
- [通用规范汉字笔顺规范](http://www.moe.gov.cn/jyb_sjzl/ziliao/A19/202103/t20210318_520473.html)
- [GB/T 2312-1980 信息交换用汉字编码字符集 基本集](https://openstd.samr.gov.cn/bzgk/gb/newGbInfo?hcno=5664A728BD9D523DE3B99BC37AC7A2CC)
- [GB/T 12345-1990 信息交换用汉字编码字符集 辅助集](https://openstd.samr.gov.cn/bzgk/gb/newGbInfo?hcno=90394D2B4115D9291C825A7651AEFE4B)
- [GB/T 8565.2-1988 信息处理 文本通信用编码字符集 第二部分:图形字符集](https://openstd.samr.gov.cn/bzgk/gb/newGbInfo?hcno=87A92BDBEA7EBE5843EA16378837F981)

## 关注作者

- **Telegram：** [@lxgwtg](https://t.me/lxgwtg) | [频道](https://t.me/lxgwfont)
- **微信公众号：** 霞鹜 *（ID: lxgwshare）*
- **[小红书](https://www.xiaohongshu.com/user/profile/64770ed70000000012035f3b)、[即刻](https://m.okjike.com/users/2e826735-48e6-46c5-b0c2-278cb1853b54?ref=PROFILE_CARD&source=user_card&s=eyJ1IjoiNWVlMzkwZGRkNWNhNTgwMDE3NjljZjFiIiwiZCI6MX0%3D&utm_source=create_card)、[少数派](https://sspai.com/u/ng008g7q)、[站酷](https://www.zcool.com.cn/u/26715019)、[酷安](https://www.coolapk.com/u/633884)：** @落霞孤鹜lxgw
- **微博：** [@孤鹜先森](https://weibo.com/6624339726)
- **哔哩哔哩：** [@霞鹜lxgw](https://space.bilibili.com/3461565661579301)

<h2>
<img alt="霞鹜开源字体" src="https://raw.githubusercontent.com/lxgw/lxgw/refs/heads/main/images/osf-logo/lxgwosf-sc-day.svg#gh-light-mode-only" width = "512" height = "128"/>
<img alt="霞鹜开源字体" src="https://raw.githubusercontent.com/lxgw/lxgw/refs/heads/main/images/osf-logo/lxgwosf-sc-night.svg#gh-dark-mode-only" width = "512" height = "128"/>
</h2>

### 「霞鹜文楷」系列
- [霞鹜文楷 / LXGW WenKai](https://github.com/lxgw/LxgwWenKai) | [Lite](https://github.com/lxgw/LxgwWenKai-Lite)
- [霞鹜文楷 GB / LXGW WenKai GB](https://github.com/lxgw/LxgwWenKaiGB) | **Lite**
- [霞鹜文楷 TC / LXGW WenKai TC](https://github.com/lxgw/LxgwWenKaiTC)
### 「晰致尚铭」系列
- [霞鹜新晰黑 / LXGW Neo XiHei](https://github.com/lxgw/LxgwNeoXiHei)
- [霞鹜新致宋 / LXGW Neo ZhiSong](https://github.com/lxgw/LxgwNeoZhiSong)
- [霞鹜晰黑 / LXGW XiHei](https://github.com/lxgw/LxgwXiHei)
- [霞鹜致宋 / LXGW ZhiSong](https://github.com/lxgw/LxgwZhiSong)
- [霞鹜尚智黑 / LXGW Fasmart Gothic](https://github.com/lxgw/LxgwFasmartGothic) 停止维护
- [霞鹜铭心宋 / LXGW Heart Serif](https://github.com/lxgw/LxgwHeartSerif) 停止维护
### 其他
- [霞鹜漫黑 / LXGW Marker Gothic](https://github.com/lxgw/LxgwMarkerGothic)
- [霞鹜臻楷 / LXGW ZhenKai](https://github.com/lxgw/LxgwZhenKai)
- [小赖字体 / Xiaolai](https://github.com/lxgw/kose-font)
- [悠哉字体 / Yozai](https://github.com/lxgw/yozai-font)

## 打赏支持

[点击进入打赏页面。](https://github.com/lxgw/lxgw/blob/main/Donate.md)


## Stargazers over time

[![Stargazers over time](https://starchart.cc/lxgw/LxgwWenkaiGB-Lite.svg)](https://starchart.cc/lxgw/LxgwWenkaiGB)
