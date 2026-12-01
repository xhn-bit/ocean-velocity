# Ocean Velocity · 极速海域

基于 Unity 官方 Boat Attack 示例二次开发的 3D 水上竞速游戏。玩家可以独自刷新圈速，也可以与蓝色 AI 同场竞速。全程共 15 道计时门，中段的潮流让琥珀色近路与蓝色绕行成为不同的驾驶选择。

> **English overview** — Ocean Velocity is a Unity boat-racing project built on Boat Attack. It adds a branching tidal course, sector timing, a physics-driven rival, and a complete race flow from boat customization to results.

![Ocean Velocity 人机竞速实机截图，绿色玩家艇旁是蓝色 AI 对手](docs/media/ai-race.png)

[实机动图](#实机动图) · [船身配色](docs/media/02-paint.png) · [赛道分岔图](docs/media/race-flow.png)

## 实机动图

约 8 秒的实机录制。蓝色 AI 从右侧发车，右上角显示它的过门进度。绿色玩家艇随后加速穿过第一道门，并朝下一道门转向。

![与蓝色 AI 并排发车、通过第一道门并转向的实机动图](docs/media/ai-race-demo.gif)

[查看过门后的 HUD 截图](docs/media/03-race.png)

## 游戏玩法

| 模式 | 玩法 |
| --- | --- |
| 单人计时 | 正向依次通过 15 道门，挑战个人最佳。潮流开启和关闭分别记录最快圈。 |
| 人机竞速 | 与蓝色 AI 同时发车，双方各自推进门点。先通过终点的一方获胜，玩家可以在对手完赛后继续跑完。 |

通过第 6 道门后选择分岔。近路穿过横向潮流，绕行避开潮流核心。通过分岔入口后，需穿过同色出口，两条路线在第 9 道门汇合。第 5、9、15 道门记录三段用时。

## 原示例与二次开发

| 模块 | Boat Attack 提供的基础 | Ocean Velocity 的实现 |
| --- | --- | --- |
| 场景与物理 | 岛屿环境、Interceptor 船模、发动机、浮力和刚体 | 独立挑战场景，局部横流、分岔门和适配挑战的开赛流程 |
| 图形与镜头 | URP 水面、Gerstner 波、平面反射、WaterFX、焦散和 Cinemachine | 挑战场景跟拍与赛道重入修复。为配色页搭建独立的网格预览相机并管理渲染目标 |
| 赛程与 AI | 原示例的比赛管理与 AI 航点系统 | 共用过门规则的玩家与对手机制，独立 AI 控制、分段计时、结果判定和个人最佳 |
| 界面与交付 | 原示例菜单、UGUI 与 Addressables 基础 | 静态封面、赛制选择、实时配色、比赛 HUD、暂停设置、Windows 构建与 Player 自检 |

## 技术讲解

- **固定步过门与判先**。以 0.03 s 固定步采样船位，将前后两个位置转换到目标门坐标。检测由门局部坐标的负 Z 侧到非负 Z 侧的线段穿越，并检查交点的宽、高。人机终点用交点比例估计同一物理步内的过线时间。
- **潮流与船体控制**。沿潮流区横轴投影船速，以目标流速和横向速度差计算有上限的加速度，并在边缘渐变。AI 根据目标门、偏航角速度、下一段方向和横漂估计生成油门与舵量，控制原发动机与刚体。
- **图形与资源生命周期**。配色相机仅渲染预览网格，使用 `RenderTexture` 输出。预览和玩家船用 `MaterialPropertyBlock` 覆盖颜色且共享材质，退出配色页释放渲染目标。退出赛道时先完成波面采样 Job，再释放持久数组和缓冲，重入时重新建立采样器。这里展示的是资源管理和场景集成，性能结论见验证范围。

~~~mermaid
flowchart LR
    A["TitleMenu + PaintMenu<br/>赛制、潮流、配色"] --> B["TideTrial<br/>开赛与固定步时钟"]
    K["键盘"] --> B
    B --> R["TrialRival<br/>AI 油门与舵量"]
    B --> E["Engine + Rigidbody<br/>推进、转向和浮力"]
    R --> E
    T["TideCurrent<br/>局部横向加速度"] --> E
    E --> G["TrialGate<br/>线段与门平面求交"]
    G --> B
    B --> H["TideTrialHud + TrialMenu<br/>进度、结算与暂停"]
    B --> P["TideTrialRecord<br/>单人最佳圈"]
~~~

## 开发环境与展示内容

Unity **2019.4.41f2** · C# · URP **7.3.1** · Cinemachine **2.5.0** · Input System **1.3.0** · Addressables **1.18.19** · Windows x64 / D3D11。

本仓库收录作品说明、技术流程图、实机截图和上游署名。以下操作对应本地验证的 Windows 版本。

1. 在封面选择「单人计时」或「人机竞速」，设定潮流后点「开始游戏」。
2. 选择船身颜色，再点「进入赛道」。W / ↑ 加速，A / ← 与 D / → 转向。
3. Esc 暂停或继续，R 重开，Enter 在结算后重试。C 可在封面和单人结算时切换潮流。

## 验证结果

| 验证项 | Windows x64 / D3D11 实测 |
| --- | --- |
| 单人流程 | 完整门点、两条分岔、分段、选色、暂停、设置应用、返回封面与重新发车通过 Player 自检 |
| 人机竞速 | AI 在潮流开启、玩家无碰撞干扰的样本中沿蓝色绕行通过 15 道门，耗时 68.56 s，未触发恢复。双方获胜分支使用受控玩家过门验证 |
| 潮流对照 | 固定初始姿态与 6 m/s 前向速度，各 3 次、每次 36 个固定步（1.08 s）。解压版实测开启较关闭平均沿流向多移动 1.163 m，波浪相位随运行变化 |
| 发布包 | 从解压目录运行并完成 Player 自检。重启回归确认个人最佳、音量与船色可读 |

测试设备为 NVIDIA GeForce RTX 4060 Laptop GPU。以上为功能和物理位移验证。当前公开材料中暂无可复现的帧耗时、内存或 GPU 性能基线。

## 来源与授权

Boat Attack copyright © 2018 Unity Technologies ApS。项目保留 Unity Companion License 原始声明、上游制作人员 Credits 和第三方许可。原示例的模型、音频、渲染和船体能力按上表归属。 [Boat Attack 官方仓库](https://github.com/Unity-Technologies/BoatAttack) · [原始许可证](LICENSE.md) · [上游 Credits](docs/BOAT_ATTACK_CREDITS.md)
