[Uploading README.md…]()
# 奶龙 · 车万女仆扩展包

用奶龙魂符放出一只会说「我是奶龙！！」的女仆，再用野生狗奶在奶龙、奶娃和小奶之间切换。三种形态都有自己的声音和头顶文字气泡，小奶还可以骑乘。

**扩展包 1.4.2 · Minecraft 1.20.1 · Forge 47.x · 已实测车万女仆 1.5.2**

[打开 GitHub Releases](https://github.com/Joker-maker1/nailong-maid-addon/releases)

## 三种形态

| 奶龙 | 奶娃 | 小奶 |
| :---: | :---: | :---: |
| ![奶龙，绿眼睛、圆肚子和尾巴](images/nailong.png) | ![奶娃，体型更大，笑起来眼睛眯成一条线](images/naiwa.png) | ![小奶，圆头、大眼睛和短手脚](images/xiaonai.png) |
| 默认形态。沿用 1.3.0 的模型和 8 句视频原声。 | 体型最大。每隔 2–3 秒双手捧腹、弯腰大笑，直接播放视频里的笑声。 | 体型最小。会用婴儿学语般的音色说「咿呀咿呀」，也能当坐骑。 |

展示图由扩展包自带的模型和贴图渲染，三张图采用相同尺度。

## 下载与安装

1. 安装 Minecraft 1.20.1 的 Forge 47.x 和同版本的车万女仆 1.5.2。[车万女仆官方文件列表](https://www.curseforge.com/minecraft/mc-mods/touhou-little-maid/files/all)
2. 从 Releases 下载 `nailong-maid-1.4.2-forge+mc1.20.1.jar`。完整 ZIP 也包含安装用 JAR、可编辑的 Blockbench 模型和独立 OGG 语音。[扩展包发行页](https://github.com/Joker-maker1/nailong-maid-addon/releases)
3. 将车万女仆和奶龙扩展的两个 JAR 放入同一个游戏实例的 `mods` 文件夹。PCL 开启版本隔离时，请使用对应游戏版本的 `mods` 文件夹。
4. 从旧版升级时，先移出旧版奶龙扩展 JAR，再放入新版。游戏所需的模型和语音已内置在 JAR 中。

## 玩法

### 放出和收回

在创造模式物品栏搜索 **奶龙魂符**，拿着它右键地面就能放出已驯服的奶龙。拿车万女仆的空魂符右键可以收回，重新放出时会保留形态、归属、任务和背包。

### 合成野生狗奶和切换形态

在工作台用 **1 桶牛奶 + 2 根骨头**无序合成野生狗奶。它可以当作下界合金级的斧和铲使用，耐久 **1000**，基础攻击伤害 **0.91**。

手持野生狗奶，右键自己的奶龙，按 **奶龙 → 奶娃 → 小奶 → 奶龙** 的顺序循环切换。每次成功切换消耗 1 点耐久，女仆的归属、任务和物品都会保留。

### 骑乘小奶

双手空着右键自己的小奶即可骑乘。用 **WASD** 移动、**空格**跳跃，按**潜行键**下来。骑乘前按住潜行键再右键小奶，可以打开原有的女仆界面。

### 快速体验

拥有命令权限的玩家可以用前两条命令获取物品。靠近自己处于默认形态的奶龙，输入第三条命令试听原声，编号支持 `1` 到 `8`。

```mcfunction
/give @s nailong_maid:nailong_soul
/give @s nailong_maid:wild_dog_milk
/nailong_quote 1
```

## 反馈

遇到问题时，可附上 Minecraft、Forge、车万女仆和本扩展的版本，以及复现步骤。有崩溃时也可以附上相关日志。[提交 GitHub Issue](https://github.com/Joker-maker1/nailong-maid-addon/issues)

本项目是车万女仆的非官方同人扩展。感谢 TartaricAcid 和车万女仆团队。[车万女仆项目主页](https://github.com/TartaricAcid/TouhouLittleMaid)
