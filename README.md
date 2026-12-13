# 网站搭建与改版

**一个带你从零建站、设计 UI，也能优化已有官网和管理后台的 AI Skill。** 只有想法，就从问需求开始。已有网站、设计稿或源码，就从卡住的地方接着做。

[一句话启动](#一句话启动) · [八种网页版式](references/layout-patterns.md) · [官网 UI 设计实例](#桂小递官网设计实例) · [从零做网站](#从零做网站) · [评审或改版](#评审或改版已有网站) · [优化已有后台](#优化已有后台) · [16+14 个动效](#试试页面上的动效) · [下载完整技能](https://github.com/suhao1314/web-product-delivery/releases/latest/download/web-product-delivery.zip) · [English](README.en.md)

## 直接安装这一个 Skill

整个仓库就是一份 Skill。用支持项目级 `.agents/skills/` 的 AI 助手时，从你正在做的网站项目根目录运行。

```sh
git clone https://github.com/suhao1314/web-product-delivery.git .agents/skills/web-product-delivery
```

也可以下载[同一个 Skill 的 ZIP](https://github.com/suhao1314/web-product-delivery/releases/latest/download/web-product-delivery.zip)，解压后把 `web-product-delivery` 文件夹放进助手的技能目录，再重新打开项目。流程、实操指南和练习都在这一个文件夹里。支持读取本机文件的其他助手，也可以直接从包内的 [SKILL.md](SKILL.md) 开始。按你的目标挑下面一段示例发给 AI 即可。

### 更新已安装的版本

用 Git 安装过的，在同一项目目录运行前两行。确认来源是本仓库且状态为空，再运行第三行。

```sh
git -C .agents/skills/web-product-delivery remote get-url origin
git -C .agents/skills/web-product-delivery status --short
git -C .agents/skills/web-product-delivery pull --ff-only
```

有自己的修改时，先备份并查看新旧版本差异。用 ZIP 安装的，先解压新版到技能目录外，保留旧版备份，再用新版完整目录替换当前安装，最后重新打开项目。

## 一句话启动

> 用 $web-product-delivery 帮我新建网站。先向我提问并确认需求，再交电脑端和手机端各一张 PNG/JPG UI 设计图。两张图我确认后再出开发方案。我确认这份方案后，才开始做。

已有站明确小修直接在本地改和测。新建或大改依次确认需求、桌面与手机 PNG/JPG 图、具体开发方案，再开发。上线另授权。[小修与大改](references/project-workflow.md) · [布局参考](references/layout-patterns.md)

## 可以直接这么说

| 你手上有什么 | 跟 AI 怎么说 | 这轮你能看到什么 |
| --- | --- | --- |
| 只有一个想法 | “我第一次做网站，想让社团负责人看作品后找我拍照。” | AI 向用户提问并等需求确认，再交两端 PNG/JPG 图。两套图确认后出开发方案，方案确认后才动手。 |
| 有网址或截图，想听建议 | “手机用户找不到咨询，我想知道卡在哪里。” | 从现有证据定位问题并说明验证方式，缺关键信息才问。 |
| 修现有功能 | “手机审核后返回列表总是跳到顶部，帮我修好。” | 在原入口复现、局部修复和复验，保留其余交互。 |
| 已有设计稿或做了一半 | “已有两端的图片，帮我继续这个项目。” | 先核对这次需求和已实际确认的步骤，从当前仍缺的图片确认、方案确认或开发继续。 |

支持自动识别的助手可以直接读懂这些请求。想明确点名时，在开头加 `$web-product-delivery`。设计、交互、性能、权限和可用性的方法由这一个技能按需要选用。[技能入口](SKILL.md)

## 桂小递官网设计实例

[![桂小递科技官网桌面首屏，标题和定制入口在左侧暗部，银河亮带斜穿画面右侧](docs/guixiaodi-home.jpg)](docs/guixiaodi-home.jpg)

桂校园是团队的校园产品，桂小递科技官网还面向软件定制客户和来学技术的人。上图是官网维护版的本地浏览器实拍。看这张图，可以用三个问题拆开讨论“高级感”。

- **视线先落在哪里？** “把 AI 想法，做成可用的产品。”放在暗部，用两行有衬线的大字做主张，下一行小字交代具体业务。银河最亮的部分留在右侧。浅色实心按钮“定制我的项目”承接明确需求，旁边的“看产品”“学技术”给想先了解的人。手机上重新检查亮带裁切和中文换行。
- **手指划过，什么该动？** 这个项目想要近处星尘掠过眼前、远处银河缓动。评审时先静置，再划过一小片，最后松手向下滚，观察拨动范围和文字是否稳定。静态图能看排版，判断纵深与手感要看连续画面。换到审核后台，同样的交互判断用于选中反馈、提交状态和返回焦点。[动效验收方法](references/motion.md)
- **下一页记得我刚选了什么吗？** 在产品页点“AI 共创界”的“咨询合作”，表单带出产品名。访客只需写一句需求，可以展开时间和预算，生成摘要后仍能返回修改。这里的主按钮叫“生成需求摘要”，准确说明这一步的结果；访客复制后自行发给企业微信。

> 用 $web-product-delivery 帮我评首页。保留品牌图，用同一句中文比较两种排法，说明你选哪种、为什么。再从手机产品页点到咨询，看看刚才的选择和输入还能不能接上。

我在 390 像素宽的本地浏览器里，从产品详情点进咨询，核对了两个预填字段，再试了生成、返回修改和重新生成。手机实拍保留了表单的标签、边界和主按钮位置，方便逐项对照。[查看手机表单实拍](docs/guixiaodi-inquiry.jpg) · [完整 UI 设计练习](references/ui-design-practice.md) · [官网入口](https://guixiaoyuan.site/)

## 从零做网站

> 用 $web-product-delivery 带我做第一个网站。我给校园社团拍活动，希望负责人看完作品，带着活动时间和拍摄需求来找我。这周先在自己电脑上试。帮我做出作品页和咨询页，让我亲手改一次标题，再走通一次咨询。

1. **先问清需求。** AI 每轮向用户问关键问题，再复述这次要做什么，请用户明确确认范围。
2. **再看两端 UI 图片。** 交真实的电脑端与手机端 PNG/JPG 图，画出主要内容和关键状态。两套图片由用户确认。[网站图标与标题](references/site-identity.md)
3. **图片通过后出开发方案。** 讲清功能怎么接、数据去哪、开发范围和验收办法。等用户看过具体方案后明确同意。
4. **方案通过再做。** 开发后一起从作品走到咨询。包内有可直接打开的练习样站。[四步带做](references/project-workflow.md#网站开发四步) · [确认记录和续做](references/project-workflow.md#跨对话怎么接着做) · [首站练习](references/build-your-first-site.md) · [首次发布](references/first-launch.md)

[![教学样站首页，访客可以从作品进入咨询](docs/first-site.png)](assets/site-starter/index.html)

## 评审或改版已有网站

先复现。符合[明确小修](references/project-workflow.md#已有页面小修)就直接在本地修复并复验。重构或改版按[旧站优化](references/project-workflow.md#优化或重做已有网站)确认需求、两端图和方案。上线另授权。

## 优化已有后台

> 用 $web-product-delivery 修这个后台。值班员在手机上选校区、看申请，返回后丢了筛选。恢复原筛选并在本地验证。

1. 用同一角色、筛选条件和手机宽度复现，找出丢的是校区、位置还是最近看的申请。
2. 直接修复并用隔离记录验证，切换校区时不能保留上一校区选择。[审核队列与数据范围](references/admin.md) · [草稿与恢复](references/convenience.md)
3. **验改后的后台。** 在实际项目的授权测试环境，按原路径选校区、打开申请、返回并继续审下一条。检查当前校区、列表焦点、权限和处理结果。[首管与人工处置](references/admin-ownership.md) · [按用户任务走查](references/journey.md)

想先练一次，可以打开包内的[手机审核演示](examples/review-queue.html)。选“松林校区”，打开申请，点“返回申请列表（取消）”看筛选和焦点，再处理一条，观察接到哪条。练习用虚构记录，刷新可重试。

[![离线审核队列，展示校区筛选、申请详情和返回位置](docs/review-queue.png)](examples/review-queue.html)

## 试试页面上的动效

安装后用浏览器打开包内的 [16 个离线动效](assets/motion-lab/index.html)。移动鼠标看聚光和 3D 倾斜，触发边缘流光，再上下滚动试滚动叙事。

另外 14 项补充效果——极光网格、玻璃卡、渐变字、Dock、指针跟随、阅读进度、页面转场、骨架、纸屑、SVG 微交互、数字翻牌、分段高亮、立体翻面、交错网格（Bento）——按[动效图谱](references/motion-patterns.md#十四项补充动效)实施。新站和整体改版默认把这 16 种加 14 项里能用的都装上并逐个优化，不要因为“克制、少而精”自行砍掉；必须有减少动效时的静态终态，并保证手机不卡。[开发与验收](references/motion.md)

## 遇到其他问题

同时有小程序和电脑后台时，向用户问清网页部分负责什么。网页部分照四步推进，涉及原生功能时对齐负责方和共享结果。[网页分工与培训演示](references/companion-workflow.md)

新网站先用真实内容选构图；已有页面按使用者遇到的障碍评审，分别取舍布局、动效和信息量。业务规则不清或涉及角色数据时，沿一条实际操作路径做到服务端结果，再留下可以复跑的校验。[设计取舍](references/visual-direction-and-change-control.md) · [需求、回归与权限复核](references/feature-workflow.md)

| 你看到的现象 | 这个技能会检查什么 |
| --- | --- |
| 产品页和首页看起来不像一家 | 拿同一份中文内容比较字级、主按钮和留白，将选定规则用到两页。[从参考提取设计规则](references/ui-reference.md) |
| 海报或星河好看，但手机要等很久才能点 | 分别检查冷启动、画面绘制和手势响应，用同条件前后对照验证。[动效](references/motion.md) · [性能](references/delivery.md) |
| 想加搜索、草稿或新手引导 | 先让目标用户找一门课或恢复一次输入，再决定是否值得增加依赖。[功能取舍](references/feature-tools.md) |
| 两版截图一样，表单却用不了 | 按控件名称、键盘焦点与真实点击检查失败步骤。[按现象选验收方法](references/verification-tools.md) |

三份演示均可在本机浏览器运行，无需账号或安装 Node.js。贡献反馈时，请写出设备、步骤和期望结果，示例数据请用虚构记录。原创技能和离线演示采用 MIT 许可。官网截图用于案例讲解，其中的品牌标识与第三方素材保留各自权利。[许可证](LICENSE) · [研究来源](references/sources.md)
