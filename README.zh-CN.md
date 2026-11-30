<h1 align="center"><img src="docs/banner.gif" alt="SpriteCast" width="100%"></h1>

<p align="center"><b>放进一张插画，得到一个游戏角色。</b><br>
一个用于 Claude Code 的 2D 精灵图生成器，等距或横版卷轴都行：8 方向行走、动作和像素画，<br>
都按你游戏的相机角度生成，每一帧下面都有 3D 阴影，还有能摆在旁边的道具 ——<br>
以及不用 Tripo、不必每个都做 3D 模型、画在 SpriteCast 自带 3D 人偶走路姿势上的角色、怪物和镇民。</p>

<p align="center"><a href="https://github.com/Sunghwan0112/spritecast/stargazers"><img src="https://img.shields.io/github/stars/Sunghwan0112/spritecast?style=social" alt="GitHub stars"></a></p>

<h2 align="center">🆕 现在画在 3D 人体模型上</h2>

<p align="center"><img src="docs/levelup.gif" alt="素色 3D 人体模型在走路、挥动品红色的棒子,旁边是画在它上面的三次雨女孩 - 雨衣和伞、骑士、更高阶的骑士 - 每个动作都一样" width="100%"></p>

<p align="center"><b>大更新 (0.32)。</b>每个动作都画在 SpriteCast 自己的 3D 人体模型上 - 不需要 Tripo,也不需要角色的 3D 模型。<br>
图像模型不仅跟随模型的姿势,还跟随它的<b>比例</b> - 身高、四肢长度、体型。所以角色的样子和动作由模型决定。<br>
这就是模型最重要的原因,每一个都精心制作。<br>
走路、任何 Mixamo 动作(攻击、挥手)、手中的剑、两个动作之间的姿势、挥动的轨迹 - 直接导出到 Godot、Phaser、Unity、Aseprite。<br>
<b>一套指引,任意多种外观:</b>雨女孩升级后换上盔甲和更长的剑,每个动作都保持不变。</p>

<p align="center"><img src="docs/anime-wave.gif" alt="穿天蓝色连衣裙的动漫风年轻女性走来、停下、转向我们并挥手 - 画在女性模型上" width="72%"><br><i>穿连衣裙的女性,当下的动漫画风,画在女性模型上:走路、停下、减到三帧的 Mixamo 转身、逐个部位生成的中间动作(<code>"between"</code>),以及只有手臂在动的挥手 - 身体比例再用 <code>bodyedit.py</code> 凭眼睛调整。</i></p>

<p align="center"><img src="docs/lizard-walk.gif" alt="腿部着色的灰色蜥蜴模型走过阳光下的草地,画在它上面的巨蜥跟在后面" width="100%"><br><i><b>0.33 新模型:蜥蜴。</b>向两侧伸出的腿、长尾巴、呈 S 形摆动的身体 - 按设计图调整比例(这里是巨蜥:腿 1.2 倍,身体 1.16 倍)。</i></p>

<p align="center">现有模型:男性、女性、少年、少女、儿童、能适配任何体型的四足动物,以及蜥蜴。<b>模型会按类别陆续增加。</b></p>

<p align="center">
<a href="#能做什么">能做什么</a> ·
<a href="#行走角色">角色</a> ·
<a href="#不用-tripo画在-spritecast-的-3d-人偶的走路上">不用 Tripo</a> ·
<a href="#横版卷轴游戏只画一个朝向怪物用-2d-画">横版卷轴</a> ·
<a href="#像素画街机尺寸">像素画</a> ·
<a href="#道具与场景">道具</a> ·
<a href="#安装">安装</a> ·
<a href="#常见问题">常见问题</a> ·
<a href="README.md">English</a> · <a href="README.ko.md">한국어</a> · <a href="README.ja.md">日本語</a> · <a href="README.es.md">Español</a> · <a href="README.pt-BR.md">Português</a>
</p>

![只用 GPT：只有一个方向，总是同一条腿在前，没有阴影。SpriteCast：同一个角色在游戏地面上朝八个方向行走，每个方向都有阴影；一排来自同一个 3D 模型的动作，挥击时甩出水花；像素画版本；以及横版卷轴游戏用的石狼、鹿、卫兵、草药商、主角和蜥蜴，各自走在画它所依据的人偶旁边](docs/hero.zh-CN.gif)

<p align="center"><i>同一个图像模型，同一张角色设定图。左：让 GPT 画行走，原样输出的结果。右：3D 带来的东西。<br>下：横版卷轴游戏的生物和人，现在连主角也是，每个都画在旁边那个素色人偶的走路上。</i></p>

![一辆拉面小摊车的 3D 模型的四个面，以及同样四个面的像素画精灵图，旁边是小小的像素角色](docs/pixel-props.zh-CN.png)

<p align="center"><i>不只是人，物体也行：任何物体都能做成像素画，任意一面，与角色同一比例。<a href="#像素画道具任何物体任何一面">做法</a>。</i></p>

```
claude plugin marketplace add Sunghwan0112/spritecast
claude plugin install spritecast@spritecast
```

然后直接说：*"这是我的角色（hero.png）。让她朝 8 个方向走。"*
**想免费试用、不需要密钥**，就让 Claude *"try SpriteCast"*。

画图由图像模型完成（OpenAI 的，用你自己的密钥）。身体、动作、角度和阴影来自 3D，所以
每一帧都是同一个人，而且她真的在走。

**所有东西用同一个角度。** 等距游戏看起来像 AI 做的，原因很少是某一张图画得差，而是不同机位看到的东西摆在一起：从斜上方画的角色站在平铺的方形贴图上，旁边放着图标包里正面的爱心和药水。不只是角色、树木和地面，连她捡起的爱心和药水，都用同样的等距视角、同样的光来画——每样都有自己的 3D 模型和影子——游戏就不再像拼贴出来的。（像顶部的生命爱心这类贴在屏幕上的 UI 可以保持正面，用同一个 3D 爱心从正面画即可。）

![同一场景：左边是以前的游戏——方形草地贴图和图标包里正面的爱心和药水；右边是现在——3D 草地，以及用 3D 模型按游戏角度做出的爱心和药水及其影子](docs/one-angle.png)

<a name="cost"></a>免费，MIT 许可：你直接付费给 OpenAI 和 Tripo（Tripo 1 点 = $0.01），作者不收任何钱，每个付费步骤都会显示费用并等你确认。一个会走路的角色用它自己的 3D 模型约 **$3**，不用 Tripo、画在 SpriteCast 自带的 3D 人偶上约 **$0.55**，道具只要几美分，横版卷轴游戏的一个怪物约 **$0.18**；3D 引导图、收尾、地面（草地、小路、水洼）、3D 影子、半透明、生物的姿势、风、导出到 Phaser 和 Godot 以及试用都免费。

<details><summary>各项费用</summary>

| | 你提供 | 你得到 | 约 |
|---|---|---|---|
| **会走路的角色** | 一张插画 | 8 方向行走、站立视图、每帧影子 | **$2.9**（绘制 $2.1 + Tripo $0.75） |
| **画在 3D 人偶上的会走路的角色** | 一段描述和一张你游戏里的图 | 从上方看的 8 方向走路（或侧面），画在 SpriteCast 自带的 3D 人偶上，不做角色的 3D 模型 | **$0.54**（设计图 $0.06 + 每个朝向 $0.06） |
| **更多动作** | 动作名称（Tripo：快），或 Mixamo FBX（更自然） | 跑、跳、斩、投掷……8 方向 | 每个动作 **$0.8–1.5**（绘制 $0.7–1.4 + Tripo $0.10；FBX 免费） |
| **像素画** | 会走路的角色 | 约 100 px 高的像素精灵 | 8 方向行走 **$1.35**（每张 $0.075） |
| **动物** | 一张插画 | 四足行走 8 方向 | **$2.8**（绘制 $2.5 + Tripo $0.30） |
| **横版卷轴游戏的主角** | 一张插画 | 从侧面看的走路和站立（只画一个朝向，另一个是它的镜像）、她的动作 | **$1.1**（绘制 $0.33 + Tripo $0.75），每个动作约 $0.3 |
| **横版卷轴游戏的怪物或镇民** | 一段描述和一张你游戏里的图 | 设计图、画在人偶姿势上的走路、一张四个瞬间的图（被击中、散开） | **$0.18**（每张图 $0.06；不做它的 3D 模型） |
| **坐下** | 会走路的角色 | 8 方向坐姿，放在你的道具上 | **$0.22**（四个朝向：$0.11） |
| **道具、摆好姿势的 NPC** | 一段描述 | 精灵、影子、锚点 | **$0.08**（每多一个朝向 $0.09） |
| **像素画道具** | 一段描述 | 各个方向的像素精灵，与像素角色同比例 | 一个方向 **$0.28**（Tripo $0.20 + 每个方向 $0.08） |

这些是每个脚本在花钱之前显示的数字；实际账单略低一些（一个道具的绘制：$0.068）。

</details>

**没有 API 密钥？在 ChatGPT 应用里手动绘制。** `pixelart.py CHAR.json --manual`（其他步骤用 `SPRITECAST_DRAW=manual`）不调用 API，不花钱：每张表都会成为本地页面（127.0.0.1:8790）上的一个任务，页面会显示要发送的内容。在 ChatGPT 的新对话里（免费方案也可以，在其次数限制内）发两条消息：先发参考图，它只回答“ready”；再发引导图和提示词，它才开始画。保存结果，它会自动从下载文件夹取走。用雨中女孩的行走测试过：只给引导图时，8 帧都是同一个角色；先发参考图时（3 帧），雨衣的纽扣也画出来了。结果仍比 API 的略朴素，可能有一两帧需要重画。

## 能做什么

![从上方看、朝 8 个方向走路的城堡卫兵，每个朝向旁边是画他时所依据的素色人偶的走路，两者都带影子](docs/mannequin-walk.gif)

<p align="center"><b><a href="#不用-tripo画在-spritecast-的-3d-人偶的走路上">不用 Tripo</a></b>：由一张设计图画在 SpriteCast 的 3D 人偶上的 8 方向走路，约 $0.55，不做角色的 3D 模型。</p>

| | |
|---|---|
| ![8 个朝向的行走](docs/character-walk.gif) | ![拿着雨伞跑、跳和挥砍](docs/actions.gif) |
| **[8 个朝向的行走](#行走角色)**，只需一张插画，每帧一个阴影 | **[动作](#更多动作跑跳挥砍)**：跑、跳、挥砍，或任意 Mixamo 片段 |
| ![像素画精灵图在等距地面上朝五个方向扔雪球](docs/pixel-throw.gif) | ![一只穿黄色雨衣的橘色虎斑猫朝 8 个方向行走](docs/animal-walk.gif) |
| **[像素画](#像素画街机尺寸)**，高约 100 px，包括拿在手里和扔出去的东西 | **[四足动物](#四足动物)**，不用买骨骼绑定 |
| ![雨中女孩坐在十种不同的座位上](docs/seats.png) | ![引导图 → 精灵图](docs/showcase.png) |
| **[坐姿](#坐姿)**，坐在你的道具上，她前面的扶手由 3D 算出 | **[道具](#道具与场景)**，按真实尺寸，全都在同一块地面上 |
| ![藤编孔雀椅的像素画,分别在太阳、阴天、裸灯泡、前后两处灯和高处的大灯下(橡木地板随灯光明暗) —— 阴影由 3D 模型烘焙,藤编处透光](docs/indoor-shadows.png) | ![像素风的树(两个面)在风中摇动 —— 叶团一次移动一个像素,树干不动,阵风时树顶倾斜 —— 以及从 3D 模型分出的叶团(着色显示)](docs/sway.gif) |
| **[从 3D 模型烘焙的阴影](#light-shadow-wind)**:太阳、阴天,或你自己摆放的灯 | **[叶间的风](#light-shadow-wind)**,来自同一个模型,一枝一枝地摇 |
| ![一款横版卷轴游戏：城门口的雨衣女孩，身边有一名卫兵和一名草药商，城墙顶的走道上一只石狼，木栈道上方一朵雨云](docs/side-game.png) | ![石狼、野猪和鹿各按自己的步幅行走](docs/creature-walk.gif) |
| **[横版卷轴游戏](#横版卷轴游戏只画一个朝向怪物用-2d-画)**：只画一个朝向，另一个是它的镜像 | **[用 2D 画的怪物和人](#横版卷轴游戏只画一个朝向怪物用-2d-画)**：画在人偶的走路姿势上，不必每个都做 3D 模型 |

## 可以这样提要求

- *"这是我的角色（hero.png）。让她朝 8 个方向走。"*
- *"加上跑和跳。再加一个投掷，这是 Mixamo 片段（Throw.fbx）；在她手里放一个雪球。"*
- *"我们的游戏是像素画。把她的行走和投掷做成像素精灵图，高约 96 px。"*
- *"让她坐下，把她放到这张扶手椅上。"*
- *"做一个店主 NPC，穿棕色开衫的老人，四个方向。"*（摆姿势的人物：有描述就够了）
- *"做一个等距书架，高 1.8 m，摆满书，用 cozy 风格。"*
- *"我们在做横版卷轴游戏。做出她从侧面看的走路和攻击。"*
- *"再给它做一只狼、一头野猪和一个镇上的卫兵，不要每个都做 3D 模型。"*
- *"这是我游戏里的一个道具（props/barrel.png）。照这个风格做一个配套的木箱。"*

## 为什么可行

图像模型无法在帧与帧之间保持同一个身体和姿势。用文字让它画行走，它会给你八张好看但并不在走的图，
也就是最上面那张图的左边，原样输出：

| 只用 GPT | SpriteCast |
|---|---|
| 八帧都是同一条腿在前 | 腿的动作来自 3D 行走 |
| 手臂随机抽动 | 手臂与腿反向摆动 |
| 相机在视平线高度 | 你游戏的相机（默认俯视 30°） |
| 没有阴影 | 3D 身体自己的阴影，逐帧 |

所以 SpriteCast 从不让它干这件事。**动作由 3D 完成；图像模型只负责重绘**每一帧渲染图，画成你插画的
样子。每张画之后都会被贴合回它的渲染图并与之对照：画成别的姿势的帧会被标记出来，可以
重画，绝不会被硬挤进去。道具也是同样的做法，只是用真实尺寸的方块代替骨骼。

## 用它做的游戏

两个作为示例做的小游戏，各花了大约一天，里面的每一张图都出自 SpriteCast——用来展示你能用它做出什么。

### Rain Girl：等距像素画

<p align="center"><a href="https://sunghwan0112.github.io/rain-girl/"><img src="docs/rain-girl-play.gif" alt="Rain Girl:穿黄色雨衣的女孩,像素风的树、岩石、灌木,红、绿、紫色的火焰怪物和燃烧的地面" width="100%"></a></p>

<p align="center"><a href="https://sunghwan0112.github.io/rain-girl/"><b>▶ 在浏览器里直接玩</b></a> &nbsp;·&nbsp; <a href="https://github.com/Sunghwan0112/rain-girl">游戏代码</a><br>不用安装,不用注册。</p>

<p align="center"><i>Rain Girl,一个小型像素动作游戏:穿黄色雨衣的女孩用伞里的水扑灭火焰怪物,不让森林烧起来。</i></p>

- **女孩。** 一张插画 → Tripo 模型,绑定骨骼,按游戏的相机(2:1,俯视 30°)渲染 → 打伞行走、挥伞、站立,四个斜向(`"facings": 4`),
  每一帧重画成 96 px 的像素画。挥伞洒出的水是用 3D 渲染的特效、用同样的方法画成;站立循环来自 `idleclip.py`。
- **森林。** 七个道具 —— 树、半烧焦的树、烧焦的树、灌木、烧焦的树桩、岩石、蘑菇 —— 各自做成 Tripo 模型,按女孩的比例
  (每米 74 px:2.4 m 的树约 175 px 高)从四面渲染并画成像素画:共 28 张精灵图。游戏为每个道具随机显示一面;着火的树从原来那一面
  变成半烧焦,再变成烧焦。
- **一个光源,不手工上阴影。** 28 张都像它们的 3D 引导图一样从右上方受光。下面是每个道具的每一面:

<details><summary>游戏草地上的 28 张道具精灵图</summary>

![游戏草地上的 28 张道具精灵图:树、半烧焦的树、烧焦的树、灌木、树桩、岩石和蘑菇各四面,全部从右上方受光](docs/rain-girl-props.png)

</details>

- **连招。** 把同一套 Mixamo 动作中的两个(下劈和回旋斩)套到骨骼上,把斧头劈砍改成走弧线的剑斩,并让第二招从第一招的最后姿势开始
  (`motion.py`)。画成四个方向的像素画,水在她身高两倍的距离处渐渐消失。下劈时再按一次,回旋斩就接上,一个和攻击范围一样大的环绕住她。
- **特效。** 命中、火被扑灭、飞来的火球和被挡住、拾取道具以及回旋斩的环,都是 [PVFX Foundry](https://nerijs.itch.io/pvfx-foundry)(CC0)的特效。
  SpriteCast 现在附带其中 253 个,用 `fxpack.py` 查找并按精灵的尺寸和颜色导出。环绕她的环从中间切开:远的一半画在身体后面,近的一半画在前面。

![近看雨女孩:下劈和带水环的回旋斩、在火焰怪物身上溅开的水、飞来的火球、拾取药水瓶和爱心](docs/fx-in-game.gif)

<details><summary>SpriteCast 附带的 253 个特效中的 32 个</summary>

![SpriteCast 附带的 253 个特效中的 32 个:水花、命中、火、爆炸、冰、闪电、神圣、暗影、奥术、自然、风、剑痕、飞行的火球、道具](docs/fx-pack.png)

</details>

- 更多 —— 统一的调色板、走进树荫会变暗、挡住火球的掩体、风：[制作过程](docs/guide/rain-girl.md)（英文）。

### The Castle Wall：横版卷轴游戏

<p align="center"><a href="https://sunghwan0112.github.io/rain-girl-castle-wall/"><img src="docs/castle-wall-play.gif" alt="The Castle Wall：城门口的雨衣女孩，身边有一名卫兵和一名草药商，城墙顶的走道上一只石狼，木栈道上方一朵雨云，下着雨" width="100%"></a></p>

<p align="center"><a href="https://sunghwan0112.github.io/rain-girl-castle-wall/"><b>▶ 在浏览器里直接玩</b></a> &nbsp;·&nbsp; <a href="https://github.com/Sunghwan0112/rain-girl-castle-wall">游戏代码，以及每张图是怎么做的</a><br>不用安装,不用注册。</p>

同一个女孩来到一个手绘的横版卷轴世界：她在城墙上猎杀被雨唤醒的东西，一轮接一轮，一轮比一轮难。里面的每一张图
图是这样做的：

| | 做法 |
|---|---|
| **女主角** —— 走路、两种带水的斩击、跳跃、空中斩、梯子、抓取；被击中、精疲力竭 | 从侧面看她自己的 3D 模型（`"view": "side"`）；最后两个由她的站立图直接用 2D 画出 |
| **五种怪物** —— 石狼、野猪、鹿、水洼、雨云 | 每种一张设计图，在按它调整过的人偶上画走路，再画一张被击中的图（`creature.py`） |
| **三个镇民** —— 卫兵、草药商、男孩 | 同样的做法，画在没有头发的男人、女人和孩子人偶上 |
| **场景** —— 城墙、天空、远山、地面、梯子、栈道 | 用 2D 绘制；城墙和灯笼画在各自的 3D 模型上，视角与角色相同 |

没有一个怪物或镇民有自己的 3D 模型 —— 它们是怎么画的：[横版卷轴游戏](#横版卷轴游戏只画一个朝向怪物用-2d-画)。

## 行走角色

做走路有两种方式：**画在 SpriteCast 的 3D 人偶上** —— 不做角色的 3D 模型、不用 Tripo，8 个朝向约 $0.55（[见下](#不用-tripo画在-spritecast-的-3d-人偶的走路上)）；
或者**用它自己的 3D 模型**，由 Tripo 制作，约 $3 —— 要拿武器攻击的角色需要这种。

![一张插画 → 3D → 绘制的帧 → 8 个朝向的行走](docs/character.zh-CN.png)

给它一张角色插画（面朝前方、站直、不摆姿势），你会得到 8 个朝向的行走（每个 8 帧）和 8 张站立图，画风与
那张插画一致。动作来自 3D（[原因](#为什么可行)）：
1. 根据插画画出一张转面图。
2. [Tripo](https://www.tripo3d.ai) 据此生成 3D 模型，绑定骨骼，并给它一个行走和一个待机动画。
3. 行走用游戏相机渲染（免费），每一帧都带有 3D 身体自己的阴影，沿光线方向
   压平到地面上。
4. 图像模型在渲染图上重绘，每次调用 4 帧。先画正面，其他朝向都以它为准，所以
   始终是同一个人。
5. 每一帧都被贴合回它的渲染图，头部大小保持稳定，边缘清理干净。你得到帧条、每帧一个阴影
   （脚踩在阴影上，抬起的脚有自己的阴影）以及一个锚点。

```
$PYTHON skills/spritecast/scripts/charpipe.py turnaround hero.json --yes   # then 3d (model, rig, renders) and draw (then finish, preview by themselves)
```
默认会画全部八个朝向。左右对称的设计可以设置 `"mirror": true`，把西侧朝向由东侧
翻转得到（各自保留自己的阴影）：大约省 $0.66，绘制约 $1.4 而不是 $2.1。
或者 `"facings": 4`：只画四个斜向（东南、西南、东北、西北），绘制约减半（行走：约 $1 而不是约 $2；像素画约 $0.7 而不是约 $1.35）——或者 `"facings": "cardinal"`：只画东南西北四个正向，适合上下左右移动的游戏。无论哪种，角色仍然能朝 8 个方向走：导出的角色朝 8 个方向中任何一个走时，都显示已画朝向中最近的那个并保持住，所以笔直横着走也不会闪。

带上你自己绑好骨骼的 GLB（`"rig_glb"`）时，直接跳到 `render`。一个角色的费用：[最上面的表](#cost)。

更多选项（多套服装、预览视频、Meshy、带骨骼的示例角色）：[docs/guide/characters.md](docs/guide/characters.md#walking-characters)（英文）。

### 不用 Tripo：画在 SpriteCast 的 3D 人偶的走路上

![从上方看、朝 8 个方向走路的城堡卫兵，每个朝向旁边是画他时所依据的素色人偶的走路，两者都带影子](docs/mannequin-walk.gif)

SpriteCast 自带几个素色的 3D 人偶：男人、女人、孩子和狗 —— 没有头发的灰色身体，每条肢体颜色各不相同：右臂（狗是右前腿）红色、右腿黄色，左臂蓝色、左腿绿色。`creature.py` 用游戏的相机渲染
你的描述所对应的人偶走路（免费），图像模型在它的姿势上画出你的角色：先一张设计图，再每个朝向一张图。不用 Tripo，也不做角色的 3D 模型：
8 个朝向的走路约 $0.54。

```
$PYTHON skills/spritecast/scripts/creature.py mannequin guard.json   # 免费：人偶走路，每个朝向一张引导图；然后 design，再 walk（先画一个朝向：--only south-east）
```
- `"view": "above"`：从上方看的 8 个朝向（或 4 个），用于等距或俯视游戏。`"view": "side"`（默认）：横版卷轴游戏的一个朝向
  （[见下](#横版卷轴游戏只画一个朝向怪物用-2d-画)）。
- 像素画：不用人偶做 —— 用 Tripo 做角色自己的 3D 模型（见下）。
- 上面的卫兵由一张从侧面看的设计图画出：8 个朝向都是同一个人（斗篷、搭扣和钥匙都在），朝北的是背影。每一帧都带锚点（他脚下的
  地面）和一步走多远，所以脚不会打滑。还带**影子**：用更大的太阳（4.5°）渲染人偶自己的 3D 影子 ——
  脚下清晰、越远越柔和地散开，光头人偶身上没有的斗篷和头发也落在这份柔和里。之所以做得柔和，
  是因为实际角色和人偶的形状不同。想要完全贴合角色形状的清晰影子，我们建议一开始就用 Tripo 做角色自己的 3D 模型 —— 不过影子是否那么重要，
  我们也说不准。
- **太阳大小**（`"sun_disc"`，太阳的半径（度），**默认 4.5°**）：如果角色的轮廓和人偶相近（贴身的衣服、短发），用小一点的太阳也可以 —— `"sun_disc": 2`，
  或真实太阳的 0.27 —— 影子会更清晰。下面是同一个影子的四种大小：上面是人偶，下面是披斗篷的卫兵 —— 0.27° 时影子是光头人偶的形状，
  4.5°（默认）时斗篷落在影子里。

  ![同一走路帧的影子，太阳半径 0.27°、2°、4.5°、8°：上面在人偶下，下面在披斗篷的卫兵下 —— 小太阳的清晰影子是光头人偶的形状，4.5° 柔和到能盖住斗篷](docs/shadow-sun-sizes.png)

**什么时候改用它自己的 3D 模型：像素画。** 人偶用于普通画 —— 侧面或上方看的画、手里的武器、Mixamo 攻击都行。像素画不论侧面还是从上方看，
都请用 Tripo 做角色自己的 3D 模型（[见上](#行走角色)），再用 `pixelart.py` 画 —— 我们的 [Rain Girl](https://sunghwan0112.github.io/rain-girl/)
游戏就是这样做出来的。缩成精灵像素后，人偶留给图像模型的信息太少：手里的东西只剩一像素宽的线（测试中 3D 把雨伞向前举起，8 帧里有 3 帧却画成垂下），
走路的腿也画得不对。

<details><summary>画在角色自己的 3D 模型上的像素画：拿着雨伞的 Rain Girl，4 个朝向</summary>

![Rain Girl 以像素画从上方看的 4 个朝向走路，手里拿着雨伞，影子来自她自己的 3D 模型 —— 和游戏里一样画在 Tripo 模型上](docs/pixel-iso-tripo.gif)

</details>

### 四足动物

Tripo 给四足动物的骨骼绑定走起来很糟（没有脊椎，肩膀挂在脖子上），所以动物不使用买来的骨骼绑定。
用 `"kind": "animal"` 时只需要 3D 模型本身（Tripo，约 30 积分）：骨架从网格中找出（脚、
背、头、尾巴，以及它面朝哪边），它以猫或狗的步态行走，并获得与人一样的绘制、贴合和
3D 阴影。

转面图要画成四脚着地，每条腿彼此分开，尾巴伸向后方；衣服只能是贴身的（针织背心，而不是
斗篷或围巾，任何垂下来的东西都会跟着最近的那条腿动）。绘制前先检查渲染图：四条腿、头朝前、尾巴
在后。如果 Tripo 的模型多长出一条腿，就重新生成，或者用 Meshy（`"modeler": "meshy"`）。

<details><summary>一只穿黄色雨衣的橘色虎斑猫朝 8 个方向行走</summary>

![一只穿黄色雨衣的橘色虎斑猫朝 8 个方向行走](docs/animal-walk.gif)

</details>

这只猫在 [`examples/tabby_cat`](examples/tabby_cat) 里：一只穿着黄色小雨衣（那个女孩的）的橘色虎斑猫，包括它的设计、
转面图、spec、帧条、阴影和整张图。花了 30 Tripo 积分和约 $2.5 的绘制费用，包括重画和设计尝试。它的
帧与渲染图的贴合度为 0.76-0.97（东北和西北用 `"mix"` 逐帧混合，见 reference/character.md）。

### 横版卷轴游戏：只画一个朝向，怪物用 2D 画

做平台跳跃或侧视角 RPG 时，`"view": "side"` 把相机放在平视的正侧面。只画一个朝向（向右走），另一个朝向是它的镜像：八个朝向
要 18 张的走路和站立，这里只要 3 张（约 $0.33）。身体默认朝观看者转 45°，这样两只眼睛都看得见，横过身体的挥击也不会
被身体挡住（要严格的侧面就用 `"turn": 0`）。动作照常可用：带水花的斩击、跳跃（`"air"`）、背对我们爬的梯子（`"face": "away"`）。

**怪物、动物和镇民不必每个都做 3D 模型。** `creature.py` 按你游戏里一张图的画风画出一张设计图，再把它画在 SpriteCast 自带的素色
**人偶**的走路姿势上（一只灰色的狗，或没有头发的男人、女人、孩子；靠近观看者的四肢是红色和黄色，远侧是蓝色和绿色）。它做的其他动作
（被击中、散开、跳一下）用文字写出四个瞬间，画成一张图。每张图约 $0.06。

- **四足生物。** 先把狗人偶拉伸到设计图自己的腿长、身体厚度和脖子（免费）。直接画在原样的狗上时，野猪和鹿都长出了狗的腿；
  调整之后，各自保住了体型。石狼的 8 帧与人偶的位置相差不到 3 px。
- **人。** 设计图按人偶站立的样子画出来，再画在它的走路姿势上。披斗篷的卫兵和穿裙子的草药商在 8 帧里一直保留着搭扣、钥匙和辫子。
- **像素画**不画在人偶上：用 Tripo 做角色自己的 3D 模型（[原因](#不用-tripo画在-spritecast-的-3d-人偶的走路上)）。
- **在游戏里**，走路的帧按走过的距离来取（一整步是 `step` px），这样脚不会打滑。

<details><summary>野猪和鹿：设计图、画在原样狗人偶上的走路、画在按它们比例调整后的人偶上的走路</summary>

![野猪和鹿：设计图、画在原样狗人偶上的走路（成了狗腿）、画在按它们比例调整后的人偶上的走路](docs/creature-fit.png)

![石狼、野猪和鹿各按自己的步幅行走](docs/creature-walk.gif)

![走路的男、女人偶，以及画在它们姿势上的披斗篷卫兵和草药商](docs/people-mannequin.png)

</details>

腿向两侧伸开站立的东西现在有了蜥蜴人偶（`"mannequin": "lizard"`，和狗一样按设计图的腿长和身体厚度调整）；八条腿的蜘蛛还没有。

**用人偶，还是用它自己的 3D 模型？** 和其他角色一样：[什么时候改用它自己的 3D 模型](#不用-tripo画在-spritecast-的-3d-人偶的走路上)。
详见 [reference/creature.md](skills/spritecast/reference/creature.md)。

**从侧面看的场景也画在 3D 模型上。** 他们身后的城墙是一个道具：一个用文字生成的 Tripo 模型，从侧面平视渲染
（`"camera": {"pitch": 6, "yaw": 90}`）并打上光，再在上面画。画在从 12° 上方看的灰色方块上时，墙顶成了宽阔的地面 —— 从上方看的
城墙，旁边却是从侧面看的角色；画在 6° 的灰色方块上，又画得扁平（没有光的引导图，图像模型无从塑造石头的体积）。画在它自己打了光
的模型上，就有了托臂、城齿的侧面和它们的影子。

### 更多动作：跑、跳、挥砍

除了行走，角色还可以跑、跳或挥动东西。把它们列在 spec 里，`"actions": ["run", "jump", {"name": "slash",
"hold": "umbrella"}]`：骨骼从 Tripo 获得这些动画（每个约 10 积分；有 run、jump、slash、shoot、dive、climb、fall、
hurt 和 turn），每个动作都像行走一样在 8 个朝向上渲染、绘制和收尾，输出成各自的帧条，每帧
一个阴影。挥砍需要手里有东西：`"hold"` 用简单形状搭出它并放进手里，于是它随
每一帧移动（目前有雨伞、手枪或水枪；默认右手，或 `"hand": "left"`）。用你自己绑好骨骼的模型时，里面的任何片段都可以作为动作。手持物会被
逐部分地描述给图像模型，最仔细描述的是手握的那一端（握把、杆身的第一段），它很小又贴着
身体，模型在这里最容易乱猜。

**用哪个：想省时间用 Tripo，看重效果用 Mixamo。** Tripo 一步就给出动作，不用下载；行走、跑、跳这类手里不拿东西的动作，Tripo 做得就很好。如果效果比时间更重要，推荐用 [Mixamo](https://www.mixamo.com/#/?page=1&query=melee&type=Motion%2CMotionPack)（免费，需要 Adobe 账号），攻击动作尤其如此：动作捕捉更自然，动作有几千个，同一套里的攻击起止姿势相同，容易接成连招（`motion.py link`）。多花一点时间：下载一个（FBX Binary、30 fps、Without Skin），运行 `addclip.py hero.json Move.fbx name` 就能免费套到角色的骨骼上。也有麻烦的地方：Mixamo 没有 API，技能无法直接获取，需要你自己去网站浏览、挑选并下载动作（Claude 会给你搜索链接）。不要把 FBX 文件放进公开仓库。

![雨中女孩拿着雨伞跑、跳和挥砍，挥砍从侧面看](docs/actions.gif)

**大部分一次就能成功。** 雨中女孩的行走、跑和跳在每一帧与 3D 渲染图的贴合度都在 0.78 以上，全部
只画了一次。雨伞挥砍更难（一个绕着身体挥动的细长物体）：画错位置的武器会被自动
重画，剩下的在她深弯腰处贴得稍松一些，也就是姿势画得稍微直一点，在动起来时看着没问题。
这些帧会列出来供你查看；保留或重画都可以。

**一直拿着的东西，左右手都行**（应用户要求）。把 `"hold"` 放在 spec 本身而不是某个动作里，
`"hold": {"kind": "watergun", "hand": "left"}`，角色在行走、站立图和每个动作中都会拿着它。
下面是左手拿着水枪：上面是 3D 引导图，下面是绘制出的帧。

<details><summary>左手拿着水枪</summary>

![左手拿着水枪：向西走、向东走和跑，3D 引导图在绘制帧的上方](docs/carry-left-hand.zh-CN.gif)

</details>

- **它一直在那只手里。** 一只手拿着东西的角色左右并不对称，所以任何帧都不会通过
  翻转另一帧得到，翻转的话东西就换手了。（`"mirror": "never"` 让任何不
  对称的角色也这样处理：眼罩、单边袖子。）每张图都会被告知是哪只手、渲染图中东西在哪里，之后每一
  帧都会与它的渲染图对照：上面 24 帧中，有一帧被点名让你查看。
- **手握住握把。** 骨骼的手指是伸直的，在此基础上画出来的是一只张开的手旁边飘着一把
  枪。所以引导图会把握持的手弯起来：握把放进拳头里，四根手指从一侧绕过去，
  拇指从另一侧绕过去，每根手指只弯到碰到为止。粗握把手握得松一些；粗到手
  握不住的会被做细。
- **画之前先看手。** 在一帧中握持只有几个像素，所以免费的 `render` 步骤还会保存这只手
  各个方向的特写（`render/hand-walk.png`），并打印每个指尖离握把多远。在这里修正，不花钱。
- 已经是你自己骨骼模型一部分的东西：`"hold": {"in_model": true, "words": "In the LEFT hand: a black pistol."}`。

上面的示例绘制费用约 $0.7（8 张图：三个方向的行走和一个方向的跑）。

<details>
<summary><b>其他尺寸：用同一批绘制得到 512、64 和 32 px</b></summary>

**你需要的任何尺寸**（应用户要求）：帧默认高 256 px，`charpipe.py pack CHAR.json --px 64` 可以用同一批绘制
生成任意高度的另一套，比 256 大也同样清晰，因为帧保留了绘制本身的细节。帧条、阴影和该尺寸的 `character.json` 放在 `out-64px/`，
不重画任何东西，`out/` 保持原样（spec 中的 `"frame_px"` 设置默认值）。下面分别是 512、256（默认）、64 和 32 px 高，都以相同大小显示（逐像素放大）。64 时头发、雨衣、
靴子和雨伞都看得清；32 时姿势和颜色还在，但脸基本没了，这只是普通的缩放，还没有专门为这个尺寸
做的处理（见[路线图](#路线图)）。

![跑、跳和挥砍，分别为 512、256（默认）、64 和 32 px 高，以相同大小显示](docs/actions-small.gif)

</details>

### 挥动时的特效：水、火、树叶

挥动可以在空中留下东西。给动作加上 `"trail"`，`{"name": "slash", "hold": "umbrella", "trail": "water"}`，
你就会得到作为单独精灵图的特效，叠在身体上。**它是免费的，不会重画任何东西**：3D 骨骼知道
伞尖在每个时刻的位置，所以特效由这条轨迹计算得出。已有的挥砍也能加上特效，不用改动
它的帧。

<details><summary>雨中女孩的雨伞挥砍，带八种特效</summary>

![雨中女孩的雨伞挥砍，带八种特效：plain、wind、water、fire、leaves、petals、snow、sparkle](docs/effects.gif)

</details>

- **它跟随真实的动作。** 让图像模型画挥砍，它会编一条弧线然后反复用；现成的特效是同一个形状贴在
  每次挥动上。这里的光带和碎片来自这个角色的雨伞在这个动作中走过的轨迹，从 8 个朝向
  分别看，身体和雨伞会挡住经过它们后面的部分。改变动作，特效也会跟着变。
- **十一种外观**：`plain`、`wind`、`water`、`fire`、`drops`、`flames`、`leaves`、`greenleaves`、`petals`、`snow`、`sparkle`。颜色、
  数量和速度都可以改，新外观只是文件里多一个条目，你还可以提供自己的小图片让它
  散落出来（`"image": "mine.png"`）。
- **碎片一帧接一帧地飞。** 一片叶子只放出一次，被挥动带着走一小段，翻转、摇摆，然后落到
  地上，每一帧都是同一片叶子，而不是每次重新撒一遍。
- **水和火作为一个整体运动**（应用户要求）。水先成片甩出，拉成细丝，碎成水滴，留下
  水雾；火焰中心是白黄色，然后是橙色，再外面是冷却时逐渐变暗的红边，还有灰烬向上飘。
- **水看起来像水。** 薄的水浅而透明，深的水更暗，有明亮的边缘和来自与角色
  同一光源的高光；快速的水滴沿运动方向拉长，有几滴落地溅成一圈水花。
- **只有挥动本身。** 举起雨伞时不会甩出任何东西：动作中快速的那一段会被自动找出。
- **比身体更多的帧。** 身体画了 8 帧，但水有 24 个特效帧（每帧三个），火有 16 个（每帧两个），叠在上面以更快的速度
  播放。只用 8 帧时，水片在一帧里还是完整的，下一帧就已经成了水滴。这些帧分布在身体帧的前后
  （提前 ⅓ 帧、正好、延后 ⅓ 帧），所以水跟着画出的雨伞走，而不会跑到它前面。
- **像素画也可以**，按精灵图的尺寸：实体保持硬边，水雾保持透明。

![雨衣女孩的两段连击(96 像素像素画),水与火:挥动轨迹与特效包的光环(fxpack --set water-swing, fire-swing)](docs/combo-water-fire.gif)

像素画连招 - 雨女孩的下劈和回旋斩,四个方向,连同水和回旋斩的环(`motion.py`、`fxpack.py`;两个 Mixamo 动作:见[像素画](#像素画街机尺寸)里的「雨女孩连招预设」):

![雨女孩的连招,四个方向的像素画:下劈,接着带水漩涡、环绕身体的环和地面扩散的环的回旋斩](docs/combo-pixel.gif)

**老实说：** 这些是计算出来的，不是画出来的，所以它们干净而非手绘感。轨迹
是手持物的，所以动作需要手里有东西。目前只在雨伞挥砍上制作和检查过。

### 衔接两段动画：进入挥击，再退出来

行走不会停在攻击的第一个姿势上，攻击也不会停在行走的姿势上：一个接一个播放，身体会跳一下。
3D 骨骼会生成中间的帧（应用户要求）：`{"name": "ready", "between": ["walk", "slash"], "frames": 3}` 和
`{"name": "recover", "between": ["slash:end", "walk"], "frames": 4}`。下面全部是绘制的：她拿着雨伞走，下沉进入
架势（骨骼生成 3 帧），带着水特效挥动，再起身（另外 4 帧），继续走。

<details><summary>雨中女孩拿着雨伞走，下沉进入架势，挥动雨伞溅出水花和水雾，起身后继续走</summary>

![雨中女孩拿着雨伞走，下沉进入架势，挥动雨伞溅出水花和水雾，起身后继续走](docs/loop-2d.gif)

</details>

- **原理。** 骨骼同时播放两段动画，各自停在某一时刻，然后从一个过渡到另一个，带缓入
  缓出。`"slash:end"` 从攻击的最后一个姿势而不是第一个开始。
- **渲染免费，绘制方式与普通动作相同**，三四帧一张图，约 $0.08。
- **连起来看**：`charpipe.py loop hero.json --only walk,ready,slash,recover --facing south-east`（免费）用完成的帧生成
  一个像上面那样的 GIF，这样在重画任何东西之前就能看到跳动的帧。像素画的一套
  也可以这样在[像素编辑器](#像素画街机尺寸)里把所有帧连起来直接修（`--join`）。
- **只有一帧不对？单独画它。** `charpipe.py frame hero.json --only slash --facing south-east --frame 5 --yes`（约 $0.08）只
  重画那一帧；动作里的 `"frame_words"` 告诉图像模型那一帧的渲染图表达不了的东西。上面的第 5 帧连续五次
  左拳飘在雨伞上方；告诉它那只手大部分藏在她头后面之后，就画对了。
- **手里的东西一直在手里。** 要让它在行走中也在，行走就得拿着它（这里是在行走片段上加一个
  带雨伞的动作）；否则它会在第一个中间帧里凭空出现。

### 像素画（街机尺寸）

<details><summary>雨中女孩朝五个朝向扔雪球，每个雪球在等距地面上沿各自的方向飞出</summary>

![雨中女孩朝五个朝向扔雪球，每个雪球在等距地面上沿各自的方向飞出](docs/pixel-throw.gif)

</details>

对于用像素绘制的游戏，比如清版动作、格斗、街机平台跳跃，同一个角色可以做成真正的像素画，高约 100 px：
每个像素一种颜色，调色板约 40 色，深色描边，没有模糊，并带有每帧的 3D 阴影。不是把绘制好的
帧缩小：顺序正好相反。

![一帧的四个阶段：3D 渲染图、像素化的引导图、模型的绘制、精灵图](docs/pixel-steps.zh-CN.png)

3D 渲染图被像素化成引导图，图像模型把它重绘成像素画，然后**按模型绘制时用的网格读回**
这张画，头部用它自己的网格线，这样眼睛和嘴巴能保留下来，再根据渲染图确定大小和位置。

```
$PYTHON skills/spritecast/scripts/pixelart.py hero.json                        # the plan and its cost - spends nothing
$PYTHON skills/spritecast/scripts/pixelart.py hero.json --clips walk,throw --yes
```
每张图约 $0.075：全部八个朝向的行走是 18 张（约 $1.35）；上面的投掷有五个朝向，用了 14 张。

**一张图画几帧是自动算出来的：** `pixelart.py` 量出渲染的大小，放得下几帧就放几帧——行走 4 帧，拿着东西 2 帧，长距离挥动 1 帧（所以攻击比行走贵）；花钱之前计划会显示出来。

- **拿着和扔出去的东西。** `"hold": {"kind": "snowball", "until": "auto"}` 把它放进手里，在手
  移动最快时松手。之后 `pixel.json` 会告诉你是哪一帧、在帧中哪个位置、朝哪个方向以及多快，足够你的引擎生成
  投射物；你还会得到雪球、它的飞行形状和 4 帧的碎裂效果。上面的图就是回放这些数据的结果。
- **任意 Mixamo 动画**，按[更多动作](#更多动作跑跳挥砍)里的方法套到骨骼上：上面的投掷
  就是用 `addclip.py hero.json Throw.fbx throw` 加进来的。
- **连贯的连招。** `motion.py` 像游戏那样把一次攻击接到下一次：下一招从上一招结束的姿势开始，挥击本身不变。
  它还把套来的动作中悬空的脚放回地面，把斧头劈砍改成走弧线的剑斩。在骨骼上完成，免费 - [从 Mixamo 到游戏的流程](skills/spritecast/reference/character.md)。
- **雨女孩连招预设。** 自己下载这两个 Mixamo 动作，设置同[更多动作](#更多动作跑跳挥砍)，另外不做关键帧精简：[Standing Melee Attack Downward](https://www.mixamo.com/#/?page=1&query=Standing+Melee+Attack+Downward&type=Motion%2CMotionPack) 和 [Standing Melee Attack Backhand](https://www.mixamo.com/#/?page=1&query=Standing+Melee+Attack+Backhand&type=Motion%2CMotionPack)。`motion.py preset hero.json rain-girl-combo` 用同样的数值做同样的修改，并把两个动作写进规格。预设里只有修改，没有动作本身 —— [改了什么](docs/guide/pixel-art.md#pixel-art-arcade-size)（英文）。
- **它会自我审查。** 每一帧都会与它的渲染图对照（姿势、手持物）；`--redraw` 重画被标记的图，
  保留更好的那张。投掷的 40 帧在一次重画后全部通过。
- **最后一点交给像素编辑器。** 像素画不能全靠规则得到。`pixeledit.py hero.json` 在
  浏览器中打开每一帧：魔术擦除残留的白色块、铅笔、换颜色、移动选区、把一张好脸复制到其他
  帧。可以往调色板里加任何颜色；帧本身也可以复制（作为中间帧在上面画，8 帧变成 9 帧）、
  删除和移动：阴影和游戏数据会跟着变。编辑会被保留，之后每次构建都会重新叠加上去。
  连续播放的几段动画可以合在一起打开，播放整个循环，哪里跳就在哪里修：
  `pixeledit.py hero.json --join walk,ready,slash,recover --facing south-east`。

<details><summary>像素编辑器</summary>

![像素编辑器：网格上的一帧，前一帧淡淡地显示，工具栏，以及 AI 和手工各完成了多少](docs/pixel-edit.png)

</details>

还可以把这一帧所依据的 3D 渲染图显示在旁边（按键 `3`），或者淡淡地垫在下面，这样在动手之前就能看出一个
拿不准的像素本来应该是什么：

<details><summary>像素编辑器中，一个 64 px 的角色正要扔雪球，从侧面看，在左边</summary>

![像素编辑器中，一个 64 px 的角色正要扔雪球，从侧面看，在左边；右边是同一帧的 3D 渲染图](docs/pixel-edit-character.png)

</details>

留给手工的有多少：很少。40 帧投掷，AI 绘制约 6 分钟，AI 抠图约 2 分钟；之后唯一的
手工是魔术橡皮擦：在 40 帧中的 10 帧里，对每个残留白点点一下（131 个像素，占
精灵图的 0.15 %）。没有动过任何一张脸：它们就是流程生成的样子。每次构建都会打印这些数字。

**更难的一套，以及手工做了什么。** 如果角色拿着东西（武器、雨伞），这件东西的细节需要手工稍作修正：每帧几个像素，
用橡皮擦和铅笔就行，不需要绘画技能。与"衔接两段动画"中相同的循环，做成像素画——
四段动画连在一起，共 23 帧。手工修正的只有雨伞：让伞尖和伞边在帧与帧之间保持一致。角色本身没有修，只是擦掉了几个残留的白点。
总共 51,442 个像素中改了 1,196 个（2.3 %），由一个不会画画的人在几分钟内完成。之所以快，也是像素画里最重要的一点：不是一帧一帧地看，而是把 23 帧连起来播放着看。修正就是让任何部分的像素在帧与帧之间都不会大幅变化。
没修的：两帧行走中雨伞画得与 3D 雨伞的角度和长度略有偏差。

- **编辑器会显示 3D 中东西的位置**（按键 `4`）：手持物显示为红色，身体轮廓显示为蓝色，叠在你
  正在画的帧上，所以画得太长或角度不对的雨伞一眼就能看出来。

<details><summary>像素编辑器中，3D 雨伞以红色、3D 身体轮廓以蓝色叠在一帧行走上</summary>

![像素编辑器中，3D 雨伞以红色、3D 身体轮廓以蓝色叠在一帧行走上：画出的雨伞与红色的那把重合](docs/pixel-edit-shapes.png)

</details>

**多少种颜色。** 一套默认约 40 色。`--colours 16` 把它限制在最多 16 色（最少 8 色），
`--palette` 把每个像素换成指定调色板中最接近的颜色：可以是技能自带的 15 个调色板之一，按名称指定
（`--palette pico8`；`--palette list` 列出它们），或者你自己的 Aseprite 能读取的文件：`.png` `.gif` `.bmp` `.pcx`、`.hex`
（Lospec）、`.gpl`、`.pal`、`.act`、`.col`、`.aseprite`。两者都免费：不会重画任何东西，只是用
另一个调色板读取同一批绘制。道具也支持这两个选项。降到 16 色时角色仍然很好；到 8 色时相近的颜色会合并（她的藏青色腿
变成黑色），而调色板中如果没有与她某种颜色接近的颜色，那种颜色就会变掉，保留之前先看看结果。

<details><summary>同样的三个精灵图，分别为默认 43 色、--colours 32、16 和 8，以及 16 色的 PICO-8 调色板</summary>

![同样的三个精灵图，分别为默认 43 色、--colours 32、16 和 8，以及 16 色的 PICO-8 调色板](docs/pixel-colours.zh-CN.png)

</details>

自带的调色板，用同样的两个精灵图展示。黄色外套需要调色板里有黄色（`c64`、`gameboy`、
`slso8` 和 `sweetie16` 没有）：

<details><summary>雨中女孩和拉面车在 15 个调色板中的效果</summary>

![雨中女孩和拉面车在 15 个调色板中的效果：aap64、apollo、c64、cga、db16、db32、endesga32、endesga64、gameboy、nes、pico8、resurrect64、slso8、sweetie16、zx](docs/pixel-palettes.png)

</details>

*调色板归各自的作者所有：AAP-64 by Adigun A. Polack、Apollo by AdamCYounis、DawnBringer 16/32 by DawnBringer、Endesga 32/64
by ENDESGA、Resurrect 64 by Kerrie Lake、SLSO8 by Luis Miguel Maldonado、Sweetie 16 by GrafxKid，取自
[Lospec](https://lospec.com/palette-list)。*

**尺寸。** 96 px 是普通比例角色的尺寸。**64 px 适用于专门设计成小个子的角色**，大约三
头身，有它自己的 3D 模型，出来大约 70 px。再小就不会交给图像模型了：它守不住这么
少的格子（32 px 试了四种方式）。`--px 32` 以 64 绘制，再从中免费生成 32 的一套，动作和帧相同，
脸更粗糙。64 是效果好的那个。

<details><summary>小个子角色在 64 px 下朝八个朝向行走和投掷，以及由它生成的 32 px 一套</summary>

![小个子角色在 64 px 下朝八个朝向行走和投掷，以及由它生成的 32 px 一套](docs/pixel-small.gif)

</details>

两套都在 [`examples/rain_chibi`](examples/rain_chibi) 里：根据雨中女孩画的三头身设计、它的转面图、
spec、`pixel64/`（八个朝向的行走和投掷，128 帧，每帧带阴影；没有任何像素经过手工修改），以及由它生成的 `pixel32/`。她的投掷是用 `addclip.py --clear-head 55` 套上的 Mixamo 片段；片段和
骨骼不在仓库里。

<details><summary>同一个小个子角色的五种做法</summary>

![同一个小个子角色的五种做法：以 64 px 绘制、由它生成的 32 px 一套，以及三种直接让图像模型画 32 px 的方式](docs/pixel-sizes.zh-CN.png)

</details>

**为什么不直接要 32 px？** 图像模型（GPT）按自己的尺寸
画"像素"，要求 8 px 的格子，它画出来的从 7.4 到 10.8 都有，而在 32 格里差一格就是少一只眼睛。上图：最上面一行
是它在 64 下画的；三行红色的是直接要 32 px 的结果，每行用不同的图排布，画的都是同一个行走；绿色那行
是由 64 那套生成的 32 套。详情：[reference/pixel.md](skills/spritecast/reference/pixel.md)。

上面的精灵图在 [`examples/rain_girl/pixel`](examples/rain_girl/pixel) 里：五个朝向的投掷、两个朝向的行走和
雨伞挥砍的帧条，它们的阴影，带飞行形状和碎裂效果的雪球，以及包含松手数据的 `pixel.json`。

### 像素画道具：任何物体，任何一面

<details><summary>一辆拉面小摊车的 3D 模型的四个面，以及同样四个面的像素画精灵图</summary>

![一辆拉面小摊车的 3D 模型的四个面，以及同样四个面的像素画精灵图](docs/pixel-props.zh-CN.png)

</details>

对物体的做法与角色相同：它的 3D 引导图被像素化，图像模型在同一网格上把它重绘成像素画，
然后按那个网格读回这张画，并调整到引导图的大小。角度就是相机的角度，所以一个物体转四个方向就是
同一个物体的四张精灵图：同样的顶棚、同样的轮子，每一面都有该有的东西。

```
$PYTHON skills/spritecast/scripts/isoprop.py model cart.json --yes    # Tripo makes the 3D model from the description (~20 credits)
$PYTHON skills/spritecast/scripts/isoprop.py render cart.json         # free: the guide from each side ("views": [0, 90, 180, 270])
$PYTHON skills/spritecast/scripts/proppixel.py cart.json --yes        # ~$0.08 a side → out-pixel/sprite-<side>.png
```

- **真正的 3D 模型才能让各个面画对。** 只有方块的话，图像模型分不清哪一面上有什么：
  一台街机框体在四个视图中有一个把屏幕画到了错误的那一面。上面的摊车是 Tripo 模型；四个面
  第一次绘制就全部对上了。简单物体（椅子、木箱）的单个视图用方块就够了。
- **与角色同一比例。** `--ppm` 是每米像素数：像素角色的像素高度除以它的米制身高
  （小个子示例角色为 54），这样道具和角色站在同一块地面上，像素大小也相同。
- **抠图的收尾由你来做。** 顶棚下面和辐条之间的空隙由 AI 抠图清除；剩下的，在
  与角色相同的像素编辑器里打开（`pixeledit.py cart.json`），四个面就是四帧。上面的摊车用这种方式收尾了 122 个像素。
- 摊车在 [`examples/ramen_cart`](examples/ramen_cart) 里：spec、Tripo 模型、四张引导图
  和四张精灵图。

<a name="light-shadow-wind"></a>
### 来自 3D 模型的光、影和风

做出道具四个面的模型,也知道光在哪里被挡住、枝条在哪里。所以阴影、灯在地面上的光和叶间的风都由它算出 —— 免费,在你的电脑上,不需要绘制。

- **阴影由 3D 模型烘焙**(免费、几秒、自动完成):地面上太阳和天空的光,各按物体遮挡的多少计算 —— 所以靠近处深(摊车底下、
  树干根部周围),从高处投下的阴影更淡(树冠的影子,叶间透出光点),按像素画分成 5 级。太阳就是引导图自己的光,所以道具上画的明暗和地面的
  阴影方向一致。阴天用 `--shadow overcast`(或在 spec 里写 `"shadow": "overcast"`):没有太阳,只有四周柔和的暗影。
  输出 `out-pixel/shadow-<面>.png`,位置写在 `pixel.json` 里;画在精灵图下面即可。

![摊车四个面和从 3D 模型烘焙的阴影;下方是一棵树的阴影 —— 晴天(树干旁深、树冠的影子柔和)和阴天(只有四周柔和的暗影)](docs/prop-shadows.png)

- **阴影的深浅**(免费):在规格里写 `"shadow_strength"`,或用 `--shadow-strength`。数值相当于把阴影叠画这么多次。
  按光照原样(1)的阴影是对的,但偏淡:在深色地面上会被吃掉,精灵看起来像浮在地上而不是站在地上。像素画需要比实际
  稍微夸张一点,所以**像素精灵默认是 1.5**,道具和角色都一样(最深处从 56% 变为 71%)。浅色地板上显得太重就用 1,
  地面很暗就用 2。光照编辑器里有对应的滑块。

<details><summary>同一棵树和雨衣女孩,阴影强度分别为 1、1.5 和 2</summary>

![同一棵树和雨衣女孩,阴影强度分别为 1、1.5 和 2:在昏暗下雨的草地上,1 的阴影几乎看不见,两者像浮着,1.5 时站在地上;在浅色地板上 1 已经清楚,2 显得太重](docs/shadow-strength.gif)

</details>

- **室内:灯放在你想放的地方。** `--lamp -1,2.4,-0.2 --lamp-size 0.03`(从道具脚下算起的米数:向右、向上、朝向观看者;灯本身的
  大小)—— 阴影背着灯落下,灯越低越长,裸灯泡清晰、大灯罩柔和,并随灯光在地面上的衰减变淡。灯光在地面上的光斑也一并输出 —— `light-<面>.png`:灯正下方最亮,
  道具挡住的地方被挖掉,各级之间用抖动衔接;用叠加(ADD)铺在地面上。灯本身也以像素画(`lamp.png`)输出,
  每个面里的位置写进 `pixel.json`,游戏可以照编辑器里看到的样子画出地面、光、阴影、道具和灯。不写就用太阳。**透光的部分**(藤编、
  树叶、网)在模型上只是画上去的,并没有镂空:`"see_through": [{"colour": "#c8955a", "open": 0.35}]` 让这个颜色的部分透过相应
  比例的光。一把藤编孔雀椅([`examples/rattan_peacock_chair`](examples/rattan_peacock_chair))在六种光下:

<details><summary>藤编孔雀椅的像素画,分别在太阳、阴天、裸灯泡、前后两处灯和高处的大灯下(橡木地板随灯光明暗) —— 阴影由 3D 模型烘焙,藤编处透光</summary>

![藤编孔雀椅的像素画,分别在太阳、阴天、裸灯泡、前后两处灯和高处的大灯下(橡木地板随灯光明暗) —— 阴影由 3D 模型烘焙,藤编处透光](docs/indoor-shadows.png)

</details>

- **自己移动光源**: `lightedit.py PROP.json` 会在你的电脑上打开一个页面:在地面上拖动灯,用滚轮调高度,用滑块调大小 ——
  阴影和灯光在地面上的光斑随即重画;保存后每个面都按这盏灯烘焙,并写进 spec。
  **用你自己的灯**:载入灯的图(与道具同比例、抠好的 PNG),点一下光从哪里发出 —— 它立在你拖到的地方(在道具前就画在前面,
  在后就画在后面),光从那里发出。阴影、光晕和地面的光可选像素画(分级、抖动)或平滑(渐变,适合非像素风的游戏:`"light_style": "smooth"`)。

![光源编辑器运行中:把像素落地灯绕着瓷砖地面上的藤椅拖一整圈 —— 椅子的阴影转到背对灯的一侧,时长时短,灯在地面上的光也跟着移动,灯从椅子后面和前面经过](docs/light-editor.gif)

<details><summary>在光源编辑器里把像素落地灯绕着藤椅移动</summary>

![在光源编辑器里把像素落地灯绕着藤椅移动:右前方、左后方,以及平滑效果](docs/own-lamp.png)

</details>

- **风中的摇动也来自 3D 模型**(在 spec 里写 `"sway": "leaves"`,或 `propshade.py PROP.json --sway leaves`;免费):树冠不是一整片,而是
  一根根枝条。每个叶子像素取它所显示的模型上的点,这些点按 3D 位置分组(前面的枝和后面的枝分开),每一团整体移动,形状不变,
  一次一个像素,先画远的;树干不动。不扭曲画面,也不用手画帧。输出 `sway-<面>.png`(12 帧 × 无风 / 微风 / 阵风,循环播放一行)、
  可自行驱动的 `clumps-<面>.png` 和每团的 3D 位置,以及 `preview-sway.gif`。这棵树在 [`examples/forest_tree`](examples/forest_tree)。

![像素风的树(两个面)在风中摇动 —— 叶团一次移动一个像素,树干不动,阵风时树顶倾斜 —— 以及从 3D 模型分出的叶团(着色显示)](docs/sway.gif)

- **哪里会挡路,也来自同一个模型**(免费,和阴影一起烘焙):`solid-<side>.png` 是走不进去的地方 —— 把模型在贴近地面处切开得到的
  道具落脚范围(树根、靠四条腿站着的桌子)。加上 `"collide": {"cover": [0.55]}`,还会得到在那个高度飞行的东西被挡住的地方:树干挡得住
  火球,上面的树冠挡不住。两者都带位置和用于碰撞多边形的轮廓。并且**角色走进阴影会变暗**:每个阴影都写明了离地高度上该怎么读,
  所以脚、腰、头各按它和太阳之间挡着的东西变暗。
- **进入引擎**:`export.py PROP/out-pixel` 写出 Phaser 3 模块和 Godot 4 场景 —— 阴影、灯光、风、落脚范围的碰撞多边形,以及可以询问的
  `shade()` / `cover()`(已在 Phaser 3.90 和 Godot 4.7 中打开检查;Unity 和 Aseprite 目前只支持角色)。小东西也会摇:蘑菇的菌盖会点头
  (`"sway": "caps"`,[`examples/forest_mushrooms`](examples/forest_mushrooms))。

<details><summary>导出到 Phaser 的两棵像素风的树和三处蘑菇在草地上</summary>

![导出到 Phaser 的两棵像素风的树和三处蘑菇在草地上:烘焙的阴影、阵风中摇动的树冠、走过树荫时变暗的雨衣女孩、在膝盖高度飞行的球(一个被树干挡住,一个从树冠下穿过),最后显示模型给出的挡路范围 —— 红色是走不进去的地方,蓝色是挡住飞行物的地方](docs/prop-scene.gif)

</details>

### 透明的东西与会动的生物

火焰、幽灵、水滴应该让地面透出来——薄的尖端比厚的中间更透。在道具 spec 里写 `"translucent": "fire" | "ghost" | "water"`，每个像素的透明度就由**它那里 3D 模型的厚度**决定（就像光穿过介质），分成几个固定档位，所以仍是像素画；眼睛和嘴保持清楚。加上 `"pulse"`，动画中薄的部分会不时更透，火焰是摇曳而不是闪烁。免费。

![火焰怪、幽灵和水滴：原样与按 3D 厚度加透明度后的对比——火焰尖、幽灵的尾巴和手臂、水的边缘变透明](docs/translucent.png)

**没有骨骼也能动的东西**（幽灵的尾巴、小手臂）：`proprig.py` 在模型里找出几根骨头（沿尾巴的一串、从身体伸出的手臂），用你的相机渲染一组循环姿势（免费，先看）；`propanim.py` 把它们**每张 4 帧**画成像素画，帧与帧一致（每张约 $0.08），并逐个姿势烘焙透明度。像树的风一样导出到 Phaser 和 Godot。

<details><summary>幽灵的循环：尾巴像蜗牛一样摆动，手臂摆动，薄的部分不时消失</summary>

![草地上幽灵的 8 帧循环](docs/creature-loop.gif)

</details>

### 地面：草地、小路、水洼

在同样的相机和光线下，做出精灵站立的地面——**免费**，不用图像模型绘制。`ground.py meadow GROUND.json` 按高斯密度种下**3D 的草、蕨类、野花和三叶草**（随技能附带：用 Tripo 制作，MIT）——有密有疏，而不是均匀的地毯；铺出一条有两道车辙和 3D 碎石的土路；用道具的太阳照亮（植物之间互相投影），再用**你自己精灵的调色板**变成像素画。整张地图是一张图：没有贴图，所以没有重复，没有网格。

![同一片地面三种做法：方形贴图重复（看得见网格）、一张贴图的草叶按高斯密度撒开、带碎石路的 3D 草地](docs/ground.png)

- **草里的脚。** 植物还会按根部位置切成条（`ground-front.png` / `.json`）：把条画在站在它后面的东西之上，角色的脚就在草里，树根也埋在草里（[附 Phaser 代码的用法](skills/spritecast/reference/ground.md)）。
- `ground.py terrain`：由 3D 高度图得到的地面起伏，用同一个太阳照亮，盖在地面上的一切之上。
- `ground.py puddles`：从大到快干的五个水洼（同一个形状缩小，干得自然）——浅坑里的暗色水，按相机角度映出天空和树荫，还有湿边。
- `ground.py grass2d`：不用 3D，把一张无缝草贴图的草叶用同样方式撒开（一秒）。
- **不是像素画？** 在规格里写 `"style": "smooth"`（`translucent.py` / `propanim.py` 用 `--smooth`）：同样的地面、半透明和会动的生物，光、色、透明度连续，边缘柔和——适合插画风游戏。

<details><summary>草里的脚和树根，水洼</summary>

![前方草叶后面的雨靴，埋在草里的树根](docs/ground-feet.png)

![从大到快干，陷在草地里的五个水洼](docs/ground-puddles.png)

</details>

### 跳过绘制：直接用 3D 渲染作为帧

在 spec 中设置 `"draw": false` 时，没有图像模型来画帧：3D 模型自己的渲染图（卡通着色，用它自己的贴图）就是
帧，带有同样的 3D 阴影和锚点。图像模型只画转面图（约 $0.09）；如果用你自己绑好骨骼的 GLB
（`"rig_glb"`；动物：它的模型 `"model_glb"`），就什么都不画。这时一个角色的费用就是转面图加上 3D
（75 Tripo 积分，动物 30），两次确认，`3d` 一完成就做完了。代价是清晰度：没有画出来的线条，脸更简单，
模型的贴图保持原样（毛发和褶皱更模糊）。

<details><summary>同样的女孩和猫在行走</summary>

![同样的女孩和猫在行走：只用 3D 渲染图对比绘制的帧](docs/render-vs-drawn.zh-CN.gif)

</details>

<details><summary>按帧条原始像素放大</summary>

![按帧条原始像素放大：只用 3D 对比绘制](docs/render-vs-drawn-zoom.zh-CN.png)

</details>

## 坐姿

![雨中女孩在 8 个朝向的坐姿，以及坐在示例扶手椅中、被其前景部分遮挡的样子](docs/sitting.png)

角色会走之后，就可以让 Claude *"让她坐下"*。她的 3D 模型会被免费弯成坐姿（大腿水平、膝盖弯曲、双手放在
大腿上），8 个朝向；你先看这些渲染图，然后它们会像站立图一样被绘制（两张图，约 $0.22）。她
是坐在空气上的，你游戏里的椅子放在她下面。`character.json` 会得到一个 `sit` 块：每个朝向的文件、**座位点**
（放在椅子的座面上；以帧的比例表示，和 `anchor` 一样）、座面高度和阴影。要把她放到你的
某个道具上，`seat.py` 会把她放在它的座面上，并根据两者的 3D 高度算出道具**挡在她前面的部分**（扶手、长椅的靠背、长凳的
靠背），不需要手绘：

<details><summary>雨中女孩坐在十个座位上</summary>

![雨中女孩坐在十个座位上：四个方向的扶手椅、Tripo 扶手椅、两个方向的餐椅、教堂长椅、两个方向的弧形长凳](docs/seats.png)

</details>

它会找出座面的高度和朝向，让她往后坐，直到膝盖到达座面边缘。如果坐得有点偏，
就在修饰页面上拖动她（见下文）。
详情：[reference/sitting.md](skills/spritecast/reference/sitting.md)。

```
$PYTHON skills/spritecast/scripts/charpipe.py sit <name>.json            # free: the seated renders
$PYTHON skills/spritecast/scripts/charpipe.py sit <name>.json --draw     # ~$0.22: drawn and finished
$PYTHON skills/spritecast/scripts/seat.py <prop>.json <name>.json --height 1.3   # free: on a prop, its front piece worked out
```

## 手动修正

![三个座位：自动算出的前景部分，旁边是同一个座位经过手工涂绘和移动后的结果](docs/touchup.png)

自动步骤能帮你完成大部分工作；最后一点最好靠眼睛来做。**手工涂绘比任何
自动步骤都准确**：上图中，教堂长椅的靠背把整个女孩都挡住了，直到涂绘并把她往上移才好，餐椅和
扶手椅的靠背也在错误的位置切开了她。抠图也不完美：手臂和身体之间残留一点纸色，白色
衬衫被抠图当成了纸。让 Claude
打开修饰页面（或运行 `$PYTHON skills/spritecast/scripts/touchup.py <spec>.json`）：该道具或
角色的每一张完成图都会在浏览器中打开，可以涂绘，边画边保存。

| 颜色 | 作用 |
|---|---|
| 红色 | 清除：变为透明 |
| 绿色 | 恢复：这些像素从绘制图本身取回（打开 "drawing under" 可以看到它） |
| 蓝色（道具） | **前景部分**：在物体内部挡在角色前面的东西，比如拱门靠近的柱子、凉亭的顶、椅子靠近的扶手 |
| ⬠ 多边形 (P) | 点击各个角并闭合（双击、Enter，或点第一个角）：用正在涂的颜色填充，或擦除 |
| 🪑（座位） | 拖动坐着的角色（或用方向键）；松手后从那个位置重新生成座位和它的前景部分 |

然后运行 `touchup.py <spec>.json --apply`（角色的帧条会重新打包）。有前景部分的道具会得到 `sprite-front.png` 以及
`sprite.json` 中的 `"front"`：把精灵图画在站在其中的角色后面，把前景部分画在角色上面。`finish` 会自动重新
叠加涂绘；如果某张图在涂绘之后被重画过，它的涂绘会被放到一边，而不会叠到另一张绘制上。

**像素精灵图**有自己的逐像素编辑器，见[像素画](#像素画街机尺寸)。

## 道具与场景

![引导图 → 精灵图](docs/showcase.png)

让图像模型画"一把等距扶手椅"，你会得到一张好看但角度略微不对的图。再要一次，你会得到
另一个不对的角度和另一个尺寸。把十个放在同一块地面上，没有一个对得齐。

SpriteCast 给模型一张难以看错的引导图（万一看错了，会告诉你）：
1. Claude 用简单的方块按**真实米制尺寸**搭出物体。
2. 方块用你游戏的**精确相机**渲染。
3. 图像模型只是把这张引导图重绘成你的**美术风格**。
4. 绘制被抠出来并**贴合到引导图的外框**，所以它的尺寸和占地就是引导图的；轮廓
   不符合引导图的绘制会被标记，而不是被强行套上。它还会得到烘焙好的阴影和供引擎使用的锚点。

道具出来是绘画风格的（`cozy` 风格：平滑的明暗、细描边），或者是你自己一张图的风格。

## 一次会话的流程

![一次会话的流程](docs/session.png)

你描述道具。Claude 只问缺少的信息：尺寸、朝向、你游戏的视角、你的风格。它免费渲染
引导图并给你看。它告诉你费用并等你确认。然后你得到 `sprite.png`、`shadow.png` 和
`sprite.json`。

## 示例

都在 [`examples/`](examples) 里，每个都有它的 spec 和生成的文件（原始绘制保存为 WebP，以保持仓库较小）。

| | | |
|---|---|---|
| ![](examples/reading_armchair/preview.png) | ![](examples/potted_monstera/preview.png) | ![](examples/arcade_cabinet/preview.png) |
| `reading_armchair`：9 个方块：座面、靠背、扶手、腿 | `potted_monstera`：一个花盆，植物作为一个整体体积给出 | `arcade_cabinet`：正面朝左下 |

<details><summary>四个朝向和一个俯视图</summary>

![四个朝向和一个俯视图](docs/views.png)

</details>
`armchair_four_ways`：`views: [0, 90, 180, 270]`。后面的视图以第一个为参考来画，所以始终是同一把
椅子。`arcade_cabinet_topdown`：`camera: "topdown"`。`reading_armchair_tripo`：同一把扶手椅，用 Tripo 模型（见下文）。

示例中的 3D 模型（`reading_armchair_tripo`，以及行走角色的网格和骨骼）由 [Tripo](https://www.tripo3d.ai) API 生成。

## 更多细节：先做 3D 模型（Tripo）

<details><summary>方块与 Tripo 模型作为引导图的对比</summary>

![方块与 Tripo 模型作为引导图的对比](docs/tripo.png)

</details>

当重要的只是东西放在哪、有多大时，方块就够了。想要更多细节（弯曲的扶手、收窄的腿、纽扣、
雕花），就先让 [Tripo](https://www.tripo3d.ai) 根据描述生成一个真正的 3D 模型。它的高度按方块给定的来做，
保持自身比例（它实际覆盖的占地会写入 `sprite.json`；`"shape": "box"` 则把它压进方块的外框），
然后它就成为引导图。图像模型于是在真实的形状上绘制，3D
阴影也是模型自己的。

```
$PYTHON skills/spritecast/scripts/isoprop.py model  armchair.json --yes   # Tripo text-to-model (~20-40 Tripo credits, ~2 min); the spec now uses it
$PYTHON skills/spritecast/scripts/isoprop.py yaws   armchair.json         # free: the model turned four ways; set "model": {"yaw": ...} to the right one
$PYTHON skills/spritecast/scripts/isoprop.py render armchair.json         # then draw, finish as usual
```
需要 `TRIPO_API_KEY`。方块会以 `blocks_draft` 的形式保留在 spec 中。

## 摆姿势的角色（根据描述）

<details><summary>一个人偶引导图和两个四个朝向的角色</summary>

![一个人偶引导图和两个四个朝向的角色](docs/characters.png)

</details>

只是站着的 NPC 不需要插画，也不需要骨骼：它的做法和道具一样。Claude 按这个人的真实身高摆一个素体人偶，在每个朝向上渲染（4 或
8 个）。图像模型按你的描述给它穿上衣服。先画第一个朝向，其他朝向以它为准，所以始终是同一个人。

```json
{ "name": "barista",
  "character": { "body": "woman", "height": 1.63, "build": "slim", "directions": ["south-east", "south-west", "north-east", "north-west"] },
  "description": "a cheerful young café barista: a short dark-brown bob, a cream cable-knit sweater under a forest-green apron, ..." }
```

`"body"` 是摆姿势用的素色人偶：`"man"`、`"woman"` 或 `"child"`，SpriteCast 自带这三个没有头发的人偶。（0.29 之前它是用方块搭的人偶，上面两个角色就是画在那上面的。）

锚点在两脚之间。第一个朝向约 $0.08，其他每个朝向 $0.09。

<details>
<summary><b>姿势、自定义角度，以及重画单个朝向</b></summary>

**姿势。** 人偶有关节。`"pose"` 可以是 `stand`（默认）、`wave`、`point`、`hold`（双手在身前合拢：杯子、
托盘、书）、`arms-crossed` 或 `walk`（迈步中）。描述与之相配的内容（"waving hello"、"holding a coffee cup"）。或者自己给出角度，Claude 可以帮你调整
（"把手臂抬高一点"），并在免费渲染中检查：

```json
"pose": { "base": "stand", "arm": { "left": [[150, 10], [170, 10]], "right": [[150, 10], [170, 10]] } }
```
每条肢体分为上下两段（每段 `[out, forward]` 度）：先向身体侧面转出，再向前摆。`left` 和
`right` 是人物自己的左右。

手掌的朝向也可以指定（`"palm": {"left": "front"}`，挥手时张开的手朝前）。手臂也不会穿过身体或另一只手臂：姿势摆好之后，重叠的地方会被推开，所以抱臂时一只手臂叠在另一只上面。

![男人、女人、孩子人偶的六种姿势：站立、挥手、指向、捧着、抱臂、行走](docs/mannequin-poses.png)

![挥手的村里男孩：孩子人偶的引导图和完成的精灵，正面和背面](docs/mannequin-figure.png)

**单张图片。** 这些摆姿势的人物每个朝向一张图；要行走，见[行走角色](#行走角色)。
每个朝向都要自己看一遍（轮廓检查看不出头转错了方向）；用
`draw <spec> --yes --again --only north-west` 重画其中一个。

</details>

## 与绘画相符的阴影

3D 引导图的阴影对家具这类实体是对的。但绘制中有方块没有的东西：头发、外套的兜帽、
从花盆里垂出来的叶子。

<details>
<summary><b>阴影是怎么算出来的</b></summary>

所以 SpriteCast 还会渲染引导图的**高度图**：每个像素离地面有多高。离地 h 米的点在屏幕上
投下的阴影偏移固定的距离（h 乘以光线的偏移量），与深度无关。于是绘制中的每个像素取它下面
引导图的高度，对于超出引导图的头发或叶子则取最近的引导图像素的高度，再按那个距离移动。

形状是绘制的。起始位置是 3D 模型的：每只脚开始自己的阴影，花盆的阴影从它的
底部开始。只有接触地面的部分需要精确。再往上（物体高度的 10 % 到 35 %），高度逐渐过渡为
从屏幕上读出的平滑高度，所以头发、帽子和叶子投下自然的阴影，而不是引导图的硬边。在它站立的地方
（引导图 12 cm 以下的部分：鞋、花盆底部）会加上引导图自己的 3D 阴影，这样阴影和物体的衔接就像真实的
阴影一样：在背光的一侧，绝不会在前面。摆姿势的人物和 `loose` 物体使用这种阴影；实体道具保留 3D
阴影，行走角色投射 3D 身体自己的阴影（见上文）。用 `"shadow": "drawn" | "guide"` 选择。

</details>

<details><summary>来自方块的阴影与来自绘制的阴影</summary>

![来自方块的阴影与来自绘制的阴影](docs/shadows.png)

</details>

**行走角色的阴影,就是光落下来的样子**(自 0.20 起):把摆好姿势的 3D 身体沿太阳圆盘的 16 个方向和天空的 48 个方向压到地面上,
再把每个方向挡住的部分加起来 —— 和[道具烘焙阴影](#light-shadow-wind)是同一种算法。所以脚下和身体下方最深,远处边缘最淡,
并随每一帧的姿势变化。阴影帧条按 character.json 的 `shadow_alpha`(0.56)显示;像素套图分五级。
在 spec 里写 `"shadow": "flat"` 可保留以前那种单一浓度的硬边阴影。

<details><summary>雨衣女孩走、跑、跳时和她的阴影 —— 左</summary>

![雨衣女孩走、跑、跳时和她的阴影 —— 左:以前,一种浓度的硬边形状;右:现在,脚下最深,边缘柔和而淡](docs/character-shadow.png)

</details>

## 相机

2:1 等距（默认，俯视 30°）、真等距、3/4 俯视、正面，或用 `{"pitch": 40, "yaw": 30}` 指定任意角度 —— [表格](docs/guide/props.md#cameras)（英文）。

## 放进你的引擎

`export.py <name>/out`（免费）直接生成 **Godot 4、Unity、Phaser 3、Aseprite** 用的文件：身体、阴影和挥动特效按名字播放（`play("walk", "south-east")`）。道具连同阴影、光、风和碰撞导出到 Phaser 和 Godot。也可以自己读 `sprite.json` / `character.json` 里的数值。**[docs/guide/engines.md](docs/guide/engines.md)**（英文）—— 还有逐步的工作原理、常见错误和发送内容。

## 安装

在终端中：
```
claude plugin marketplace add Sunghwan0112/spritecast
claude plugin install spritecast@spritecast
```
或者在 Claude Code 内：`/plugin marketplace add Sunghwan0112/spritecast`，然后 `/plugin install spritecast@spritecast`。

**另外只需要** Python 3.9+ 和一个浏览器（Chrome 或 Edge，每台 Windows 都有）。第一次使用时，Claude 会运行环境
检查（`doctor.py --fix`）：它在 `~/.cache/spritecast/` 中创建自己的 venv 并装上几个包（约 10 秒），不动你的
Python，并告诉你每样东西是做什么用的。不需要手动安装任何东西。

<details>
<summary><b>自己运行脚本</b></summary>

**自己运行脚本。** Claude 会替你运行它们。要在本仓库的克隆中手动运行，请使用
`doctor.py` 最后一行打印的 Python（`PYTHON=...`）；`--fix` 之后它是 `~/.cache/spritecast/venv/bin/python`（Windows：
`%USERPROFILE%\.cache\spritecast\venv\Scripts\python.exe`）。普通的 `python` 可能没有这些包（`No module named ...`）。下面的命令
把它写成 `$PYTHON`：
```bash
python3 skills/spritecast/scripts/doctor.py --fix
PYTHON=$(python3 skills/spritecast/scripts/doctor.py | sed -n 's/^PYTHON=//p')
$PYTHON skills/spritecast/scripts/isoprop.py --help
```
在 Windows 上，用 PowerShell：
```powershell
python skills/spritecast/scripts/doctor.py --fix
$PYTHON = "$env:USERPROFILE\.cache\spritecast\venv\Scripts\python.exe"
& $PYTHON skills/spritecast/scripts/isoprop.py --help
```
在那里，把下面的 `$PYTHON ...` 命令写成 `& $PYTHON ...` 来运行。

</details>

| 什么 | 用途 | 是否必需 |
|---|---|---|
| Python 3.9+ | 运行脚本 | 是 |
| numpy, pillow, scipy | 抠图、贴合、阴影 | 是（自动安装） |
| playwright + Chrome 或 Edge | 在你的电脑上渲染 3D 引导图（免费） | 是（自动安装；会使用你已有的浏览器） |
| onnxruntime + 一个 224 MB 的模型 | 仅限角色：在白纸上保住白鞋的 AI 抠图 | 角色需要（自动下载一次） |
| `OPENAI_API_KEY` | 绘制 | 绘制需要 |
| `TRIPO_API_KEY` | 3D 模型：行走角色的模型（带骨骼和行走），或为了更多细节而做的道具模型 | 行走角色需要；用方块做的道具、摆姿势的角色和 `creature.py` 不需要 |

**先免费试用，不需要密钥：** 让 Claude *"try SpriteCast"*。它会在你的电脑上渲染某个示例的引导图，并用
示例自带的绘制完成收尾（`isoprop.py try`），让你在付费之前看到完整流程。

<details>
<summary><b>密钥：放在哪里，以及 OpenAI 的验证</b></summary>

密钥：**放在插件的设置里。** 启用 SpriteCast 时，Claude Code 会要求你填写（之后要修改：`/plugin` → SpriteCast → configure）：
OpenAI 密钥，如果要做行走角色还有 Tripo 密钥——从 Tripo 的 API 平台获取，API 积分也在那里购买（每个角色 75，每个动物 30）。
它们保存在系统的凭据存储中，以掩码显示，并在会话开始时交给 SpriteCast 的脚本。如果设置里没有，
环境变量中已有的密钥仍然有效：

```bash
export OPENAI_API_KEY=sk-...          # macOS / Linux (add it to ~/.zshrc or ~/.bashrc to keep it)
```
```powershell
setx OPENAI_API_KEY "sk-..."          # Windows (then open a new terminal)
```
在 Windows 上，只有当 Claude Code 在 Git Bash 中运行命令时（安装了 Git 时的默认设置），设置才会传给脚本；在
PowerShell 中请使用环境变量。无论哪种方式，都请在启动 Claude Code 之前设置或修改密钥：运行期间设置的密钥
要重启后才能生效。你的密钥留在你的电脑上，只会发送给 OpenAI。

OpenAI 可能会要求你先验证组织，密钥才能使用图像模型（platform.openai.com → Settings →
Organization）：在第一次绘制前做一次即可。

</details>

除了绘制（OpenAI）和 3D 模型（Tripo，或选用的 Meshy），一切都在你的电脑上运行。[发送什么、下载什么](docs/guide/engines.md#what-it-sends-and-fetches)（英文）。

## 路线图

接下来的计划，大致按这个顺序（没有日期，会根据反馈调整）：
- **贴合座位的姿势与乘骑**：按座位调整的姿势，角色坐进推车和载具。
- **旋转的物体**：载具平滑转动，而不是在 8 个朝向间跳变。
- **夜间版本**：发光部分（窗户、灯泡、霓虹）的遮罩。
- **可穿过的道具，自动化**：从 3D 引导算出前景部分（目前在修图页面手绘）。
- **更多手持物**（剑、法杖）和不需要手持物的特效（踢腿、脚步溅水）。
- **小尺寸精灵**：一步从普通设计做出小设计，32px 的脸无需手修。
- **像素集的引擎导出。**

每个版本改了什么，见 [CHANGELOG.md](CHANGELOG.md)。

## 反馈

反馈决定接下来做什么，因反馈而做的改动会在更新日志中标注。
- **出了故障**：用 bug 表单提一个 [issue](https://github.com/Sunghwan0112/spritecast/issues/new/choose)，你的操作系统、Python 版本、
  命令和报错信息最有帮助。
- **一个想法或缺少的功能**：[issues](https://github.com/Sunghwan0112/spritecast/issues/new/choose) 中的功能请求表单。
- **展示你的作品，或询问怎么做**：[Discussions](https://github.com/Sunghwan0112/spritecast/discussions)。

## 说明
- 输出归你所有。
- 不要在描述中使用真实品牌、商标以及现有游戏中的角色。
- 未经在世艺术家许可，不要用他们的作品作为你的风格图片。
- 用于角色肖像的 `photo`：只能使用本人同意的照片。
- 实体道具得到方块的 3D 阴影；摆姿势的人物和 `loose` 物体得到绘制形状的阴影（见阴影）；
  行走角色得到 3D 身体的阴影。
- 设置：`SPRITECAST_MODEL`（默认是 `gpt-image-2.6-sunburst`；设为 `gpt-image-2.5-sunburst` 则用上一代模型绘制）和 `SPRITECAST_QUALITY`（`low` | `medium` | `high`）。

## 常见问题
- **要花多少钱？** 见靠近开头的[各项费用](#cost)。
- **我需要哪些密钥？** 绘制需要 `OPENAI_API_KEY`，行走角色和动物需要 `TRIPO_API_KEY`（Meshy 可选）。放在哪里，以及
  OpenAI 的验证：[密钥](#安装)。
- **这不就是 AI 绘画吗？** 是的：上色是图像模型做的；尺寸、相机角度、
  行走和阴影都来自 3D（[为什么可行](#为什么可行)）。你可以用自己的美术作为风格，或者设置 `"draw": false`，让图像模型不画行走
  角色的帧：3D 渲染图就是帧。转面图仍然要画，除非你带上自己绑好骨骼的模型
  （[跳过绘制](#跳过绘制直接用-3d-渲染作为帧)）。
- **像素画要一帧一帧自己画吗？** 不用。图像模型照着 3D 渲染来画，后续处理是自动的；一张图放几帧也是按渲染大小算出来的。剩下的只是在[像素编辑器](#像素画街机尺寸)里每帧改几个像素。
- **它做不到什么？** 行走角色要从面朝前方、站直的插画开始。像素画适用于 96 px，以及专门设计成小个子的
  角色的 64 px；32 px 的一套由 64 的生成，脸更粗糙
  （[路线图](#路线图)）。摆姿势的单张图片（挥手、指向、拿着……）只需要描述。地毯这类又大又平的东西最好俯视绘制再斜贴到地面上
  （[技巧](skills/spritecast/reference/tips.md)）。结果要自己看一遍：轮廓检查看不出头转错了方向。
- **支持哪个引擎？** 任何能用 PNG 的引擎：你会得到精灵图、它的阴影和 JSON 中的锚点。Phaser、Godot 和 Unity 的用法见
  [放进你的引擎](#放进你的引擎)。

## 许可证
MIT：代码和示例（图片、帧条以及雨中女孩的骨骼模型都包括在内）。three.js（内置于 `skills/spritecast/scripts/vendor/three`）是 MIT，© three.js authors. `skills/spritecast/effects/pvfx` 中的特效是 Pixel VFX Studio 的 PVFX Foundry，CC0 1.0（见该处的 LICENSE.txt）。
