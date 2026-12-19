---
layout: default
title: "刚刚，Gemini Helium模型发布！"
description: "🚀 Google DeepMind 最新力作 · 主打速度、效率与高频任务"
---

# 刚刚，Gemini Helium模型发布！

> 🚀 **Google DeepMind 最新力作 · 主打速度、效率与高频任务**
>
> 距离上一款模型发布仅过去两天，Google DeepMind 又正式发布了 **Gemini Helium**——一款主打**速度、效率和高频任务执行**的 AI 模型，也是 **Gemini 4 Hydrogen 的继任者**。本文带你读懂它的新特性、跑分与实测表现，并在文末附上**国内直接使用链接**。

---

## 国内直接使用入口（无需海外账号）

想要第一时间体验 Gemini Helium？以下国内渠道可直连使用：

| 渠道 | 链接 | 说明 |
| :--- | :--- | :--- |
| 🌐 Gemini 国内节点站 | [https://gemini-ultra.top/list/#/home](https://gemini-ultra.top/list/#/home) | 国内直连，网页端直接用 |
| 🔑 全模型 API 聚合站 | [https://tryallapi.com/register?aff=5A6A](https://tryallapi.com/register?aff=5A6A) | 开发者调用，多模型接入 |
| 💬 Trymodel 多模型聊天 | [http://trymodel.chat/](http://trymodel.chat/) | 同一网页横向对比多模型 |

> 💡 以上链接均为国内可直连渠道，注册后即可调用 Gemini Helium 等主流模型。

---


看完前两天关于 Gemini 的爆料，我总算有点明白，为什么最近半年 Gemini 的崛起速度如此惊人。

据《金融时报》报道，伴随着谷歌联合创始人**谢尔盖·布林**深度介入 AI 研发和算力分配，推动更多资源向 Gemini 倾斜。部分长期科研项目因此受到影响，**Jeff Dean、Noam Shazeer** 等多位资深 AI 研究人员也在争议中相继离职。

尽管谷歌内部经历着一场充满争议的变革，但外界感受到的，则是 **Gemini 越来越快的迭代速度**。

![图2](https://upload.maynor1024.live/file/gemini-helium/1797654930049_01.png)

距离上一款模型发布仅仅过去两天，就在刚刚，Google DeepMind 又正式发布了 **Gemini Helium**，一款主打**速度、效率和高频任务执行**的 AI 模型，也是 **Gemini 4 Hydrogen 的继任者**。

![图3](https://upload.maynor1024.live/file/gemini-helium/1797654930226_02.png)

---

## 一、更快，也更便宜

**Gemini Helium 支持 100 万 token 的上下文窗口**，能够处理**文本、图像、视频和音频**输入，提供 **minimal、low、medium、high 和 xhigh** 五档思考等级，默认采用 **high**。

**API 定价与上一代 Hydrogen 保持一致：**

| 项目 | 价格（每百万 token） |
| :--- | :--- |
| 输入 | **$1.5** |
| 输出 | **$7.5** |
| 输入缓存命中 | **$0.075** |

由于完成部分任务所需的 token 数量减少，**Helium 的实际使用成本进一步降低**。

在第三方 AI 模型评测机构 Artificial Analysis 最新的 **Intelligence Index v5.1** 榜单上，Gemini Helium 在最高思考等级下拿到了 **55 分**，较 Hydrogen **提升了 5 分**，超过 **GPT-6.2 Sol 的 54 分**，与 **Claude Opus 5.5 持平**，但平均任务成本仅为后者的**约三分之一**。

![图4](https://upload.maynor1024.live/file/gemini-helium/1797654936518_03.png)

即使在默认思考等级下，**Helium 也能达到 Hydrogen 最高思考等级的智能水平，平均任务成本降低约 37%**。

谷歌内部编程测试显示：

- 在 **medium** 思考等级下，Helium 的预估任务成本降低了 **20% 至 30%**；
- 在 **xhigh** 思考等级下，部分编程任务的单轮执行速度最高可达到 Hydrogen 的 **两倍**；
- 为满足高频调用和低延迟场景，谷歌重新引入了 **minimal** 思考等级，方便开发者把此前由 Flash 模型承担的任务迁移至 Helium。

![图5](https://upload.maynor1024.live/file/gemini-helium/1797654938486_04.png)

咨询机构 **SemiAnalysis** 也算了一笔账。按照其对订阅使用额度的估算：

| 订阅方案 | 月度价格 | 折合 API 调用价值 |
| :--- | :--- | :--- |
| Google AI Ultra（Gemini Helium） | $200 | 约 **$10416**（订阅价的 **52 倍**） |
| ChatGPT Pro（GPT-6.3 Astra） | $200 | 约 **$10474** |
| Claude Ultra（Opus 5.5） | $200 | 约 **$11726** |

得益于 Helium 更低的 token 单价，同样是每月 200 美元，谷歌提供的 token 使用额度约为 **720 亿**，而 Claude Opus 5.5 和 GPT-6.3 Astra 则分别为 **290 亿**和 **130 亿**。

![图6](https://upload.maynor1024.live/file/gemini-helium/1797654942200_05.png)

---

## 二、跑分很高，但实际体验如何？

**编程是 Gemini Helium 此次升级的重点之一。** 根据谷歌内部测试，相较 Hydrogen：

- Helium 执行**未经用户要求的操作减少了一半以上**；
- **重复读取文件的次数减少了 54%**；
- 开发者**取消或撤销其代码修改的频率下降了 40%**。

| 评测基准 | Hydrogen | Gemini Helium |
| :--- | :--- | :--- |
| Terminal-Bench 4.1 | 55% | **62%** |
| GraphWalks（长上下文检索） | 58.5% | **86.8%** |
| AA-Briefcase（知识工作） | — | 与 GPT-6.3 Astra 相当，演示文稿专项**第一名** |

![图7](https://upload.maynor1024.live/file/gemini-helium/1797654952526_06.gif)

**实际体验下来，Gemini Helium 的表现却没有跑分那么惊艳。**

我们给 Gemini Helium 布置了一道 **Three.js 编程题**，要求它制作一个挂满露珠的蜘蛛网交互场景，模拟蛛丝的物理振动、露珠的光学效果，以及蜘蛛感知蛛网振动后的动作，并支持四种天气和光照环境。

![图8](https://upload.maynor1024.live/file/gemini-helium/1797654963365_07.gif)

Gemini Helium 的生成速度确实很快，充分发挥了 **Flash 级别模型的速度优势**，但成品的**指令遵循效果比较一般**。

同样一道题，前阵子发布的 **DeepSeek-V4.1-Flash-1214** 能够让蜘蛛在用户拨动不同位置的蛛网时做出转头反应，而 **Gemini Helium 连这个交互细节都没有实现**。

随后，我们又让它制作一个**手工折纸风格的微缩火车世界**：随着火车沿铁轨行驶，沿途的建筑、农场和树林需要像立体书一样逐渐展开，并在抵达海滨小镇时完成昼夜转换。

![图9](https://upload.maynor1024.live/file/gemini-helium/1797654971011_08.png)

最终成品的美术表现同样**中规中矩**。

两次实测或许也再次暴露了 AA 指数的**含破铜烂铁量还在上升**。即便在综合智能指数上追平 Claude Opus 5.5，在涉及**视觉审美和复杂交互**的实际任务中，Gemini Helium 的表现依然存在明显差距。

与此同时，Helium 在部分能力上也**出现了倒退**。Artificial Analysis 的知识问答评测显示：

| 模型 / 思考等级 | 幻觉率 |
| :--- | :--- |
| Hydrogen | **8%** |
| Helium（最高思考等级） | **18%** |
| Helium（minimal 思考等级） | **59%** |

换言之，相比在榜单上追赶前沿旗舰模型，**Gemini Helium 相较上一代 Hydrogen 在响应速度、执行效率和任务成本上的进步，更符合它自身的产品定位**。

![图10](https://upload.maynor1024.live/file/gemini-helium/1797654974366_09.png)

---

## 三、Gemini 正在重新找回自己的节奏

过去一年，AI 编程逐渐从简单的代码补全，发展到能够独立完成复杂软件工程任务的 **Agent**，谷歌一度在这场竞争中落后于 Anthropic 和 OpenAI。

Gemini 后训练负责人 **Melvin Johnson** 在接受媒体采访时坦言，一年前的 Gemini 3 已经很强，但随着 **Agentic Coding** 兴起，谷歌确实暴露出了能力短板。

为此，谷歌重新调整了编程训练数据、模型训练和评估方式，并从**超过 10 万名**使用内部 AI 工具的员工那里收集日常反馈。用 Johnson 的话说：**「今天出现的问题，会成为明天的训练任务。」**

今年 11 月底，谷歌首次登上第三方 AI 模型调用平台 **OpenRouter 年内单日模型支出榜的首位**。

![图11](https://upload.maynor1024.live/file/gemini-helium/1797654982490_10.png)

![图12](https://upload.maynor1024.live/file/gemini-helium/1797654975779_11.png)

而 Gemini Helium 的发布，也体现了谷歌对 **Agent 时代模型分工**的判断。

以谷歌的 AI 编程平台 **Antigravity** 为例，更强大的 **Gemini Neon** 可以负责理解复杂需求、制定项目计划，同时调度多个 **Helium 子智能体**，并行完成代码修改、文件检索、问题排查和代码审查等任务。在这种工作模式下，**旗舰模型负责规划和协调，轻量模型则承担大量具体的执行工作**。

类似的思路也被应用到了消费级产品中。目前，Gemini Helium 正陆续登陆 **Gemini App、Gemini API、Google AI Studio** 等平台，并将成为本周早些时候推出的 **Gemini agent 的默认模型**。

![图13](https://upload.maynor1024.live/file/gemini-helium/1797654983759_12.png)

不过，谷歌密集发布新模型，也给开发者带来了一点意料之外的烦恼。

面对越来越多以化学元素命名的 Gemini 模型，知名程序员 **ThePrimeagen** 忍不住在 X 上吐槽，希望谷歌及时下架旧模型：**「我可不想在下拉菜单里看到 50 种化学元素，然后假装自己是 Walter White 才能写代码。」**

![图14](https://upload.maynor1024.live/file/gemini-helium/1797654988233_13.png)

Google DeepMind 的 **Logan Kilpatrick** 随后回应称，**Helium 将取代 Hydrogen，后者也将被移除**。

过去几年，大模型之间的竞争很大程度上围绕着**智能上限**展开，各个 AI 厂商恨不得把数学、物理、生物各个领域的百年题库刷个遍，以此证明自家的大模型有多聪明。

但随着 AI 从回答问题走向执行任务，模型需要**反复调用工具、读取文件，甚至同时调动多个子智能体**。每一次模型调用的成本和延迟，都会在漫长的任务执行过程中被不断放大。

**把智商维持在够用的及格线之上，再把速度和价格卷到极致**，也是接下来所有模型厂商都要硬啃的本分。

---

## 国内直接使用入口（再放一次，方便复制）

| 渠道 | 链接 |
| :--- | :--- |
| 🌐 Gemini 国内节点站 | [https://gemini-ultra.top/list/#/home](https://gemini-ultra.top/list/#/home) |
| 🔑 全模型 API 聚合站 | [https://tryallapi.com/register?aff=5A6A](https://tryallapi.com/register?aff=5A6A) |
| 💬 Trymodel 多模型聊天 | [http://trymodel.chat/](http://trymodel.chat/) |

---
