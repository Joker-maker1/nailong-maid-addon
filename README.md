# nailong-maid-addon[README.md](https://github.com/user-attachments/files/35623743/README.md)
# 奶龙 · 车万女仆扩展包

给 Minecraft 的车万女仆（Touhou Little Maid）加入一只圆滚滚的奶龙。放出它时，它会说「我是奶龙！！」，头顶也会同步冒出文字气泡。

**适用 Minecraft 1.20.1 · Forge 47.x · 已实测车万女仆 1.5.2**

[前往 GitHub Releases 下载](https://github.com/Joker-maker1/nailong-maid-addon/releases)
<img width="201" height="177" alt="image" src="https://github.com/user-attachments/assets/a07467ea-2e77-41e9-8231-e996e2618657" />


## 扩展内容

- **奶龙模型**保留了大肚肚、短腿和尾巴，用方块和阶梯轮廓做出圆润的外形。
- **奶龙魂符**可以直接放出已驯服的奶龙。它使用车万女仆的原有属性、任务和背包，也可以用空魂符收回。
- **8 句视频原声**配有头顶文字气泡。初次放出、空手互动、进食和待机会触发相应语音。

## 下载与安装

1. 在 Releases 选择 `v1.3.0`。直接玩就下载 `nailong-maid-1.3.0-forge+mc1.20.1.jar`。需要编辑模型或单独试听语音，可以下载完整 ZIP，里面包含 JAR、Blockbench 模型和 OGG 音频。
2. 安装 Minecraft 1.20.1 的 Forge 47.x，并下载车万女仆 1.5.2 的 Forge 1.20.1 版。[车万女仆官方文件列表](https://www.curseforge.com/minecraft/mc-mods/touhou-little-maid/files/all)
3. 把车万女仆和奶龙扩展这两个 JAR 放进同一个游戏实例的 `mods` 文件夹。如果使用 PCL 的版本隔离，请打开当前游戏版本自己的 `mods` 文件夹。
4. 从旧版升级时，先移出旧版奶龙扩展 JAR，再启动游戏。游戏所需的模型和语音已内置在新版 JAR 中。

## 在游戏里使用

1. 在创造模式物品栏搜索 **奶龙魂符**。也可以用有权限的玩家执行以下指令获取。

   ```mcfunction
   /give @s nailong_maid:nailong_soul
   ```

2. 手持奶龙魂符右键地面，就能放出自己的奶龙。需要带走时，手持车万女仆的空魂符右键奶龙即可收回。
3. 想单独听一条语录，可以靠近自己的奶龙，输入下方指令。把末尾的 `1` 改为 `2` 至 `8`，即可切换语录。

   ```mcfunction
   /nailong_quote 1
   ```

## 反馈

遇到问题时，可附上 Minecraft、Forge、车万女仆和本扩展的版本，以及复现步骤。有崩溃时也可以附上相关日志。[提交 GitHub Issue](https://github.com/Joker-maker1/nailong-maid-addon/issues)

本项目是车万女仆的非官方同人扩展。感谢 TartaricAcid 和车万女仆团队。[车万女仆项目主页](https://github.com/TartaricAcid/TouhouLittleMaid)
