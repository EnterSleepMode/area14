#  RESPECT 电棍

IC · 国服卫月助手

在一个中文面板里查看目标距离、深层迷宫楼层和幻卡收藏，记录金碟币目标。输入 `/ic` 即可打开或关闭面板。

**v0.1.0** · 国服 Dalamud API 15 · Windows x64 · 预览版

## 订阅安装

复制下面的仓库地址，在卫月中添加一次，后续即可通过插件安装器检查更新。

```text
https://raw.githubusercontent.com/EnterSleepMode/asokonameta1/main/pluginmaster.json
```

1. 在游戏中输入 `/xlsettings`，进入「实验性选项」，找到「自定义插件仓库」。
2. 粘贴上面的地址，点击添加，勾选启用并保存。
3. 输入 `/xlplugins`，在可用插件中搜索 `IC`，安装并启用。
4. 输入 `/ic` 打开面板。在「偏好设置」中可以调整玻璃背景的不透明度，或让面板随插件加载自动打开。

## 面板功能

| 页面 | 可以做什么 |
| --- | --- |
| 实时概览 | 查看角色等级、体力和战斗状态。选中目标后显示双方中心点之间的直线距离。 |
| 深层迷宫 | 查看当前楼层、区域 ID 和地图 ID，每十层显示一组进度。 |
| 幻卡图鉴 | 按卡名或图鉴编号搜索，勾选「只看未获得」查找缺卡。收藏状态约每两秒刷新一次。 |
| 金碟计划 | 手动填写持有量和目标金额，查看完成比例及还差多少金碟币。 |

金碟记录和界面设置由同一插件配置下的角色共享。目标距离未扣除判定半径，仅供参考。

## 安装排查

- **搜索不到 IC**　确认仓库已启用，地址以 `pluginmaster.json` 结尾。打开[仓库索引](https://raw.githubusercontent.com/EnterSleepMode/asokonameta1/main/pluginmaster.json)应能看到包含 IC 的 JSON 数据。若出现 503，请稍后重试。
- **输入 `/ic` 没有反应**　在插件安装器中确认 IC 已启用，并检查当前卫月是否兼容 API 15。

当前版本已通过编译，尚未完成游戏内验证。如遇问题，请在 [Issues](https://github.com/EnterSleepMode/asokonameta1/issues) 中提供游戏版本、卫月版本、复现步骤和已隐藏个人信息的错误日志。
