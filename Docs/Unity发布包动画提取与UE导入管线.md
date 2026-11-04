# Unity 发布包动画提取、UE 导入与 ALS 重定向管线

本文规定从**合法取得且有权处理**的 Unity 游戏发布包恢复模型、骨架和动画，经过 Unity、FBX、Blender 导入 Unreal Engine 的通用流程。它适用于 Windows、Linux、macOS 和部分移动端发布包，但不保证绕过加密、DRM、自定义压缩、网络下载内容或厂商专用保护。开始前应确认许可、著作权和使用范围；本流程不提供绕过访问控制的方法。

目标不是“FBX 能打开”，而是保证最终动画使用 ALS Skeleton，具备完整骨骼轨道、正确比例、正确时长和稳定引用，并能在 UE 冷启动后继续加载和播放。不同源骨架必须先导入独立的 Source Staging Skeleton，再通过 IK Rig / IK Retargeter 生成 ALS AnimSequence；禁止把不兼容 FBX 强行绑定到 ALS Skeleton。

## 零、以后每批必须遵守的结论

1. 发布包、恢复工程和原始 FBX 始终只读，所有加工写入批次暂存区。
2. 先判断 Humanoid、Generic、Legacy 或运行时驱动；Humanoid MuscleClip 必须由有效 Avatar 和 Mecanim 烘焙，不能把“只有少量辅助骨在动”当作完整动画。
3. 每个 AnimationClip 输出一个 FBX；坐标、比例、FPS、Action 范围和秒数全部验证后才能进入 UE。
4. UE 先建立源 Source Staging Mesh/Skeleton，再导入源 AnimSequence；最终业务动画一律重定向到 `/ALS/ALS/Character/SK_Als`。
5. IK Rig 自动生成和 Exact Mapping 只能作为候选，必须人工或脚本逐条核对 Root、Spine、四肢、Hand、Foot、Toe 与 Finger Chain。
6. 批量前至少打通一个 Idle、一个移动、一个攻击/持武器、一个受击/死亡和一个含 Root Motion 的代表动作。
7. 手指必须先统计源动画真实轨道数，再决定一对一、一对多或保持 ALS Hand Pose；禁止默认源骨架一定有完整五指。
8. 资产生成、结构验证和人工观感分开记录；只有冷启动验证和 ALS 角色目视通过后才能进入正式目录。

## 一、总体流程

```text
只读复制 Unity 发布包
  → 识别 Unity 版本、后端和资源容器
  → 建立资产清单与依赖关系
  → 恢复模型、Avatar、Animator、AnimationClip
  → 按动画类型选择直接导出或 Unity 运行时烘焙
  → 每个动作导出为独立 FBX
  → Blender 清洗坐标、比例、Action 和时间轴
  → UE 导入 Source Staging Mesh/Skeleton 与源 Animation
  → 建立 Source IK Rig 与 ALS IK Retargeter
  → 校准 Retarget Pose、手指、Root、脚和朝向
  → 生成绑定 ALS Skeleton 的 AnimSequence
  → 冷启动结构验证与 ALS 角色目视验证
  → 进入 ALS 正式动画目录
```

原发布包始终只读。所有恢复、烘焙和转换均在独立暂存目录进行。

## 二、开工前识别发布包

### 2.1 必须记录的信息

| 项目 | 需要确认的内容 |
| --- | --- |
| 平台 | Windows、Linux、macOS、Android、iOS 或主机平台 |
| Unity 版本 | 优先读取 Player 日志、可执行文件信息或资产文件版本 |
| 脚本后端 | Mono 或 IL2CPP；这主要影响脚本和类型恢复，不直接决定动画能否提取 |
| 资源位置 | `<Game>_Data`、AssetBundle、StreamingAssets、Resources、Addressables、APK/OBB 等 |
| 资源容器 | SerializedFile、`.assets`、`.resource`、`.resS`、AssetBundle、自定义容器 |
| 动画系统 | Humanoid、Generic、Legacy，或多种并存 |
| 压缩与保护 | Unity 原生压缩、外层压缩、自定义加密、DRM、在线资源 |
| 目标 UE | UE 版本、目标目录、目标 Skeleton、是否需要 Retarget |

不要仅凭文件扩展名判断内容。`.unity3d`、无扩展名文件和普通二进制文件都可能是 AssetBundle。

### 2.2 常用工具职责

| 工具 | 职责 |
| --- | --- |
| AssetRipper | 恢复 Unity Project、Prefab、Avatar、Animator、AnimationClip 和依赖关系 |
| AssetStudio/分支版本 | 浏览容器、导出模型与普通 Transform 动画、导出烘焙后的 Animator FBX |
| 与源版本匹配的 Unity Editor | 执行 Humanoid Avatar/Mecanim、约束、脚本驱动或特殊运行时动画烘焙 |
| Blender | 检查骨架、清洗比例、拆分 Action、修正时间轴、输出 UE 可控 FBX |
| Unreal Editor Python/导入任务 | 两阶段导入、显式绑定 Skeleton、生成报告和冷启动验证 |

工具版本必须记录。恢复项目使用的 Unity Editor 应尽量匹配源发布包版本；无法取得完全一致版本时，先在副本中验证升级是否改变 Avatar、动画时长或骨架。

## 三、资产盘点与依赖恢复

### 3.1 建立清单

至少枚举并关联：

- `GameObject`、`Transform`、`Prefab`
- `Mesh`、`SkinnedMeshRenderer`、材质和贴图
- `Avatar`、`Animator`、`AnimatorController`、`AnimatorOverrideController`
- `AnimationClip`、AvatarMask、BlendTree
- AnimationClip 所在 Bundle 与角色 Prefab 所在 Bundle
- 骨骼层级、Bind Pose、根骨、挂点和武器骨骼

输出清单至少包含资产名称、容器、PathID/GUID、类型、长度、帧率、动画类型、目标角色和处理决策。名称只用于辅助筛选；最终以依赖和实际轨道验证为准。

### 3.2 恢复工程

AssetRipper 应同时载入动画容器和对应角色容器。只恢复 AnimationClip，通常会缺少 Prefab、Avatar 或 Animator，导致 Humanoid 动画无法正确求值。

遇到以下情况应停止批量处理并先做单个样例：

- 资源由 Addressables 或运行时下载，安装目录不完整；
- Bundle 有自定义加密或修改后的压缩格式；
- Avatar、Mesh 或 AnimationClip 依赖丢失；
- 恢复工程打开后发生大规模序列化升级；
- 同名角色存在多套不同骨架或参考姿势。

## 四、按动画类型选择导出路线

### 4.1 Generic / Legacy / 普通 Transform 动画

若 AnimationClip 已包含骨骼 Transform 的 Position、Rotation、Scale 曲线，可先尝试直接导出：

1. 导出带骨架的角色 FBX；
2. 导出或关联 AnimationClip；
3. 在 Blender 检查 Hips、Spine、Head、四肢等预期轨道；
4. 验证通过后进入清洗步骤。

武器弦、弹匣、扳机、机关、门、载具零件等机械动画通常属于此类，但必须使用自己的骨架，不能强行绑定到人物 Skeleton。

### 4.2 Humanoid MuscleClip

Unity Humanoid 的主体动作可能保存在 Muscle 数据中，而不是普通骨骼 Transform 曲线。AssetStudio 直接导出的 FBX 可能只有肩甲、呼吸骨、挂点等少量辅助骨运动，人物主体完全不动。

Humanoid 必须通过有效 Avatar 和 Mecanim 求值后烘焙：

1. 在恢复工程中找到与目标角色匹配的 Prefab、Animator 和 Avatar；
2. 为源 AnimationClip 建立临时 AnimatorController；
3. 绑定有效 Humanoid Avatar；
4. 按源采样率逐帧执行 `Animator.Play` 和 `Animator.Update`；
5. 记录所有骨骼的 `localPosition`、`localRotation`、`localScale`；
6. 处理 Quaternion 连续性，避免同一旋转在 `q` 与 `-q` 之间翻转；
7. 把采样写入新的 Transform AnimationClip；
8. 将角色 Prefab、Avatar 和烘焙 Clip 打入临时 AssetBundle；
9. 再用 AssetStudio 的 Animator 模式导出 FBX。

仅调用编辑器的 `AnimationMode.SampleAnimationClip` 不一定会完整执行旧版 Unity 的 Humanoid retargeting。必须用一个动作验证全身骨骼实际发生运动。

### 4.3 约束、IK、脚本或 Timeline 驱动动画

若最终姿势依赖 Animation Rigging、Constraint、IK、PlayableGraph、Timeline 或 MonoBehaviour：

- 需要在 Unity 中实例化完整对象并按运行时顺序求值；
- 每帧记录最终 Transform，而不是只复制源 AnimationClip；
- IL2CPP 或缺失脚本可能使运行逻辑无法恢复，此时只能恢复可见的序列化数据，不能声称还原了完整运行时表现；
- 粒子、材质、摄像机和程序动画不属于骨骼 FBX 的自动迁移范围，应单独处理。

### 4.4 Root Motion 与 In-Place

在 Unity 侧同时记录：

- Root/Hips 的位移和旋转；
- `Apply Root Motion` 与 Root Transform Rotation/Position 设置；
- Bake Into Pose 选项；
- 动画是否预期原地播放。

不要在不知源语义时自动移除 Root Motion。需要 In-Place 版本时保留源动作副本，并把转换规则写入清单。

## 五、Unity 烘焙的通用要求

### 5.1 采样率和采样点

优先使用源 Clip 的实际帧率；不能默认所有游戏都是 30 FPS。采样应覆盖起点和终点：

```text
采样间隔数 ≈ ClipLength × SampleRate
采样点数 = 采样间隔数 + 1
```

循环动画应检查首尾姿势是否按源数据闭合，不要擅自删除最后一帧。

### 5.2 动画完整性

全身动画应至少覆盖骨盆、脊柱、头部和预期四肢。运动骨骼数量阈值不能跨项目写死：

- 先用一个已知全身动作建立该骨架的正常基线；
- 常规动作低于基线时失败；
- 眨眼、呼吸、手指、肩甲等局部动作使用明确白名单；
- “导出了很多曲线”不代表曲线属于主 Armature。

### 5.3 临时 Bundle 输出

每批烘焙输出应包含：

- 源 Clip 名、目标 Clip 名；
- 源长度、源帧率、采样点数；
- Transform 总数和实际运动 Transform 数；
- Prefab、Avatar 和临时 Bundle 路径；
- 成功、跳过或失败原因。

## 六、FBX 与 Blender 清洗

### 6.1 选择正确 Action

同一 Clip 可能为 Armature、挂点、IK 节点和普通 GameObject 生成多个 Action。应按骨骼路径和 FCurve 覆盖率选择主 Armature Action，不能只按名称最短、名称最长或列表第一项选择。

### 6.2 坐标与比例

Unity 使用左手 Y-Up，UE 使用左手 Z-Up；FBX 导入器和 Blender 会参与轴转换。必须通过实际人物高度和骨长验证，不能只看导入选项。

常见失败是导出层级带 `0.01` Scale，Blender 又把比例转移到 Armature，UE 中骨骼全部挤在原点。清洗时检查：

- Mesh、Armature 和顶层 Empty 的 Scale；
- 角色身高和 Hips/Head 的世界高度；
- 骨骼局部长度；
- 负 Scale、镜像骨架和非统一 Scale；
- Bind Pose 与第一帧是否被混淆。

只有在确认单位换算来源后才正规化 Scale。`0.01 → 1.0` 是常见修复，不是适用于所有游戏的固定规则。

### 6.3 时间轴

- Blender Scene FPS 必须等于源采样率或经过明确换算；
- Scene Start/End 必须等于 Action 范围；
- 禁止保留 Blender 默认 `1–250` 范围；
- FBX 工具把时间解释为 25 FPS、30 FPS 或其他基准时，应按**时长不变**原则重标关键帧；
- UE 播放长度与 Unity 源长度误差不得超过一个源采样间隔。

### 6.4 一动作一文件

最终导入 UE 前，每个 AnimationClip 拆成一个独立 FBX。导出时通常只需要 Armature；若用于首次建立 Skeleton，可同时带 Mesh。

禁止把大量 Action 导入同一个 UE 包。某些导入路径会在当前进程里显示多个 AnimSequence，但冷启动 Asset Registry 只登记包内主资产。

## 七、UE Source Staging 与 ALS 重定向标准

### 7.1 源骨架两阶段导入

1. **建立 Source Staging 骨架**：只导入源 Skeletal Mesh，关闭动画导入，保存独立 SkeletalMesh 和 Skeleton；根据需要关闭材质、贴图和 Physics Asset。
2. **导入源动画**：关闭 Mesh 导入，选择 Animation，显式指定 Source Staging Skeleton；每个 FBX 使用独立目标名和独立 `.uasset`。
3. **重定向到 ALS**：源 AnimSequence 只作为只读输入，使用 Source IK Rig、ALS Target IK Rig 和专用 IK Retargeter 生成绑定 `/ALS/ALS/Character/SK_Als` 的新 AnimSequence。

同名 Skeleton 不代表兼容。必须核对骨骼名称、父子层级、参考姿势、比例、根骨、虚拟骨、Socket 和动画轨道。不同骨架使用 IK Rig / IK Retargeter，不要强行指定 ALS Skeleton，也不要用 Skeleton 替换功能掩盖层级差异。

### 7.2 采样和压缩

- 不要把 30 FPS 当作全局固定值；UE 的采样率应与源动作或明确的重采样目标一致；
- 首次导入先关闭会掩盖问题的激进压缩；
- 记录 Animation Length、Number of Sampled Keys、Rate Scale、Root Motion 设置；
- 导入警告必须分类，不以“没有报错”代替验证。

### 7.3 命名、目录与只读边界

建议：

```text
/Game/<Source>/SourceStaging/<Rig>/Meshes
/Game/<Source>/SourceStaging/<Rig>/Animations/<Family>
/Game/<Source>/Retargeting
/Game/<Source>/Retargeted/ALS/Preview
/Game/<Source>/Retargeted/ALS/Animations/<Family>
/Game/<Source>/Weapons/<WeaponRig>/Animations
```

保留源 Clip 名并做 UE 合法字符转换，同时保存源名→FBX 名→UE 包名映射。`OH`、`MH`、左右手、武器姿态等语义必须结合源 Animator、AvatarMask 和视觉结果确认，不能只按英文缩写猜测。

SourceStaging、源 IK Rig 和源动画保持只读。业务蓝图、Montage、BlendSpace 和 ALS Profile 只能引用 `Retargeted/ALS` 下已经绑定 ALS Skeleton 的结果，不能直接引用源 Skeleton 动画。

### 7.4 IK Rig、Retarget Pose 与身体 Chain

Source IK Rig 至少检查以下 Chain：

- Retarget Root、Root Motion Bone 与 Pelvis/Hips；
- Spine、Neck、Head；
- Left/Right Clavicle、Arm、Hand；
- Left/Right Leg、Foot、Toe；
- 左右手所有实际存在的 Finger Chain。

ALS Target IK Rig 使用插件提供的 `/ALS/ALSSampleTemplate/Retargeting/IK_Als_Target`。自动映射后逐条读取最终 Source Chain，不能只判断 API 返回成功。用代表动作检查朝向、髋部高度、肩宽、肘膝弯曲方向、手腕旋转、脚底和 Root Motion；需要时建立专用 Retarget Pose，不修改共享 ALS Skeleton 的 Reference Pose。

### 7.5 手指专项门槛

手指问题不是 Unity→UE 必然问题，而是源骨架与 ALS 在轨道数量、层级、Reference Pose、Bone Axis 或指骨长度不一致时的常见跨骨架问题。IK Rig 自动生成的 Chain 只能作为起点。源骨架与目标骨架即使骨骼名称接近，手指轴向也可能完全不同；只映射部分手指通常比完全不映射更容易出现折指、反卷、穿掌或手掌收缩。

重定向前必须输出左右手的真实动画轨道清单，而不是只看 Skeleton Tree。按实际情况选择：

| 源手指情况 | 处理 |
| --- | --- |
| 完整五指且层级对应 | 五指逐条映射，再校准目标 Retarget Pose |
| 三指/合并控制骨 | 按蒙皮和实际动作建立一对多映射，例如源 Ring 同时驱动 ALS Middle、Ring、Pinky |
| 只有部分手指有关键帧 | 明确哪些手指保持 ALS Pose，哪些传递动画；禁止静默留下半套映射 |
| 完全没有手指轨道 | 使用 ALS Hand Pose、Additive Pose 或 Control Rig，不伪造源手指动画 |
| 程序或 IK 驱动手型 | 回 Unity 烘焙最终 Transform，或在 UE 单独重建运行时手型逻辑 |

按下列顺序试制握拳或持武器代表动作：

1. 先重定向 Root、Spine、四肢和 Hand；
2. 可暂时清空 Finger Chain，确认异常是否确由手指映射造成；这个结果只用于诊断，不能作为需要握拳的最终动画；
3. 按源真实轨道建立完整的一对一或一对多映射；
4. 使用 Chain To Chain 或逐骨旋转 Offset 校准目标 Retarget Pose；
5. 在动画开始、中间、接触和结束帧检查张合、相邻指间距、穿掌、反折和帧间跳变；
6. 确认输出包含预期 ALS Finger Track，并在实际 ALS Mesh 上目视通过后才允许批量。

Pillars2 M_HUM → ALS 的安全试验资产使用 `/Game/Pillars2Animations/Retargeting/RTG_M_HUM_To_ALS_FingersSafe`。该版本保留身体与手掌动作，但有意不传递源手指动画，只适合作为诊断折指的临时基线，不能作为需要握拳动画的最终结果。

M_HUM 每只手只有 Thumb、Index、Ring 三组动画轨道，而 ALS 有完整五指。最终映射使用 Thumb→Thumb、Index→Index，并让源 Ring 同时驱动目标 Middle、Ring、Pinky；随后以 Chain To Chain 方法校准目标手指 Retarget Pose。对应资产为 `/Game/Pillars2Animations/Retargeting/RTG_M_HUM_To_ALS_FingersCalibrated`。遇到类似三指控制骨架时，必须先检查真实动画轨道再建立一对多 Chain 映射，不能仅按目标五指名称自动匹配。

轻微角度差异可能由指骨长度和关节位置差异造成。普通第三人称攻击中无明显反折、穿掌、穿武器或跳变时可以接受；第一人称、手部特写或精确握持应使用专用 Hand Pose / Additive Pose / Control Rig 做动作族级修正，不要逐个破坏数百条源动画。

### 7.6 ALS 最终资产要求

最终 AnimSequence 必须满足：

- Skeleton 为 `/ALS/ALS/Character/SK_Als`；
- 时长与源动画误差不超过一个源采样间隔；
- Root Motion、Force Root Lock、Additive 和循环属性按源语义明确设置；
- 业务所需的手指、脚趾和 IK 轨道存在且有合理运动；
- Montage 的 Slot 使用当前 ALS 消费的 `PostLocomotion`；
- 移动套装继续按照 `AnimationAdaptation.md` 生成 Pose、Overlay、Standing、曲线、BlendSpace 和 Profile；攻击重定向成功不等于命中、连击或伤害逻辑已接入。

## 八、强制验证门槛

| 阶段 | 通过条件 |
| --- | --- |
| 来源 | 发布包只读；Unity 版本、平台、资源容器和工具版本已记录 |
| 清单 | 每个目标 Clip 有来源、角色、Avatar、类型和处理结果 |
| Unity | 长度、帧率、采样点、运动骨骼符合该骨架基线或专项白名单 |
| FBX | 主 Armature 轨道完整；人物比例、骨长、Scale、参考姿势合理 |
| 时间 | Action 与 Scene 范围正确；时长误差不超过一个源采样间隔 |
| UE SourceStaging | Mesh、Skeleton、每个源 AnimSequence 是独立包；源动画未被业务直接引用 |
| Chain | Root、躯干、四肢、手脚、脚趾和实际存在的手指逐条检查；无静默半映射 |
| 手指 | 已记录真实轨道数；一对一/一对多策略明确；握拳或持物代表动作无反折、穿掌和跳变 |
| ALS Skeleton | 最终动画全部引用 `/ALS/ALS/Character/SK_Als`；无静默生成的重复 Skeleton |
| ALS 运行时 | 在实际 ALS Mesh/AnimBP 或 Animation Lab 播放，不能只看 Retargeter 预览 |
| 冷启动 | 关闭导入进程后，用全新 UE 进程重新扫描、加载和计数 |
| 视觉 | 代表性的 Idle、移动、主手、副手、攻击、受击、死亡、Root Motion 和机械动画人工确认 |
| 回归 | 正式目录外既有资产未被覆盖；源发布包和恢复工程未被修改 |

批量导入前至少完成一个 Idle、一个移动、一个攻击/持武器、一个受击/死亡和一个 Root Motion 动作的端到端 ALS 样例；有手指动画时攻击样例必须覆盖握拳或持物。任一门槛失败时只进入 Preview，不进入正式动画库。

## 九、常见故障诊断

| 现象 | 常见原因 | 处理 |
| --- | --- | --- |
| 只有肩甲或呼吸骨运动 | Humanoid MuscleClip 被当作普通 Transform Clip 导出 | 回 Unity 使用有效 Avatar/Mecanim 烘焙 |
| 所有骨骼挤成一个球 | Armature/顶层节点 Scale 被重复换算 | 检查 Empty、Armature、单位和人物高度 |
| 动画是 249 帧或 9.96 秒 | Blender 默认 1–250 Scene 范围被导出 | Scene 范围限制为 Action 范围 |
| 动作快或慢 | FPS 元数据与关键帧时间基准不一致 | 按保持秒数不变重标关键帧 |
| UE 提示 Mesh 没有有效 Skeleton | 把 Mesh、Skeleton、动画混在错误导入阶段 | 先建立独立主 Skeleton，再做 Animation-only 导入 |
| 当前进程有很多动画，重启只剩一个 | 多个 Action 被写入同一个 UE 包 | 每个动作拆 FBX，并指定独立目标包名 |
| 人物朝向、左右手或 Root Motion 错 | 坐标转换、命名推断或源语义判断错误 | 在 Unity、Blender、UE 三处对照根骨和代表动作 |
| 角色穿地或脚滑 | Root/Hips、参考姿势、Retarget 或 Root Motion 设置不一致 | 对照源首帧、脚底高度和根轨迹 |
| 动画导入但模型不可见 | 动画资产没有 Preview Mesh，或导入的是武器骨架 | 为 Skeleton 指定兼容 Preview Mesh；人物与武器分开 |
| 手指全部伸直 | Finger Chain 被关闭、源无轨道或只生成诊断版本 | 检查真实 Finger Track；补全映射或使用 ALS Hand Pose |
| 只有部分手指弯曲 | 源骨架是三指/合并控制骨，自动 Exact Mapping 漏掉 ALS 手指 | 按蒙皮建立一对多 Chain 映射，并验证五指输出轨道 |
| 手指反折、卷曲或穿掌 | Reference Pose、Bone Axis 或 Chain 起止骨不一致 | 校准目标 Retarget Pose；逐骨检查轴向和层级，禁止直接批量 |
| 手型基本正确但有微小角度差 | 两套模型指骨长度、关节位置不同 | 普通第三人称可验收；特写用 Hand Pose/Additive/Control Rig 修正 |

## 十、自动化与交付记录

每批在 `Saved/AnimationImports/<批次>/Reports` 保存：

- 源容器清单和哈希；
- AssetRipper 恢复报告；
- Unity 烘焙报告；
- FBX Action、骨骼、比例和时间轴报告；
- UE SourceStaging 导入映射、资产类型、Skeleton、时长和失败原因；
- IK Rig Chain、最终 Chain Mapping、Retarget Pose、Finger Track 与 Root Motion 报告；
- ALS 输出资产、目标 Skeleton、时长误差和运行时引用报告；
- 冷启动验证结果；
- 代表动作人工验收结果。

长期规则维护在本文；批次脚本和绝对路径只作为证据，不成为运行时依赖。版本库由用户提交，Agent 只执行 add/delete。

## 十一、Pillars of Eternity II 已验证案例

本案例用于说明上述流程，不是其他游戏的硬编码配置。

### 11.1 环境与关键发现

- 发布包：`C:\App\Steam\steamapps\common\Pillars of Eternity II`
- Unity：`5.6.3p3`
- 主动画包：`PillarsOfEternityII_Data\assetbundles\animation.unity3d`
- 角色包：`characters.unity3d`
- 角色：`M_HUM`，动画主体为 Humanoid MuscleClip
- 直接 AssetStudio 导出只产生肩甲、Clavicle、Breather 等少量运动轨道，因此使用 Unity Mecanim 烘焙
- AssetStudio/Blender 时间基准表现为 25 FPS，源动作是 30 FPS，按保持秒数重标关键帧
- 顶层 `0.01` Scale 需要在本案例中正规化，否则 UE 骨骼挤在原点

样例 `1H_003_OH_Slash01`：源长度 `1.733333` 秒、30 FPS、Unity 采样 54 点、85 个 Transform，其中 38 个发生运动。`OH` 在该角色上是 Off Hand/左手动作；`1H_023_FastSlash01` 是已确认的主手/右手样例。

### 11.2 UE 交付

```text
/Game/Pillars2Animations/Playable/M_HUM/Rig_MasterV2
/Game/Pillars2Animations/Playable/M_HUM/Animations/1H
/Game/Pillars2Animations/Playable/M_HUM/Animations/2HC
/Game/Pillars2Animations/Playable/M_HUM/Animations/2HW
/Game/Pillars2Animations/Playable/M_HUM/Animations/DW
/Game/Pillars2Animations/Playable/M_HUM/Animations/UNI
/Game/Pillars2Animations/Retargeting
/Game/Pillars2Animations/Retargeted/ALS/Preview
```

共 335 个独立 AnimSequence：`1H` 46、`2HC` 41、`2HW` 51、`DW` 5、`UNI` 192。全部引用 `SK_M_HUM_Master_Skeleton`，在全新 UE 进程中逐项加载通过，时长误差均小于一个 30 FPS 采样间隔。

上述 335 个是 SourceStaging 源动画，不是 ALS 最终业务资产。ALS 试制使用：

```text
/Game/Pillars2Animations/Retargeting/IK_M_HUM_Source
/Game/Pillars2Animations/Retargeting/RTG_M_HUM_To_ALS_FingersCalibrated
/Game/Pillars2Animations/Retargeted/ALS/Preview/A_M_HUM_UNI_003_Slash01_ALS_FingersCalibrated
```

试制结果绑定 `/ALS/ALS/Character/SK_Als`，与源动画同为 `1.933333` 秒、58 帧。左右十条目标 Finger Chain 均有映射，30 根 ALS 手指骨骼均存在动画轨道。`FingersSafe` 关闭手指映射的版本只用于故障隔离，不能作为最终握拳动画。

未将 `UNA` 徒手家族纳入本批次，也未把 `w_*` 武器机械动画混入人物 Skeleton。动画总览地图为：

```text
/Game/Pillars2Animations/Showcase/L_Pillars2Animations_All
```

地图按五个家族摆放 335 个循环播放角色。每个角色上方同时显示黄色中文动作释义和
英文资产原名；英文使用 TextRender，中文使用 World Space Widget 与 Slate 动态字体
fallback（TextRender 的离线字形图集不能可靠显示中文）。全部描述绕 Z 轴旋转 180°。
展示组件关闭碰撞和导航影响。
