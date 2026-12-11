# tt超拟物设计

![tt超拟物设计 Skill 内置预览图](assets/skill-built-in-preview.png)

**tt-Skeuomorphic-pro** 是一套给编程 Agent 使用的拟物前端绘制流程。它用 HTML、CSS、SVG 和 Canvas 2D，把文字想法或参考图变成可以操作的网页产品，也适合继续打磨已有项目。

它关注的不是给界面加一层高光，而是让形体、材料、装配和动作说得通：按钮按下去有行程，卡片插入时对得上槽口，几层包边共享同一条轮廓。外观要在真实显示尺寸下成立，交互反馈要跟实际状态一致。

## 适用场景

- 拟物硬件、复古电子设备、赛博机械、极简磨砂产品
- 需要复杂轮廓、嵌套边框、真实接缝和物理操作的界面
- 从参考图重建可操作的正视产品，或对已有产品做局部、整机标准化
- 滑杆、旋钮、插拔、齿轮、动态屏幕等有明确结构关系的交互

普通页面排版和通用 UI 不必调用这套流程。它沿用项目已有前端技术栈，不依赖 Three.js、WebGL 或其他 3D 渲染方案。

## 使用

把整个目录放进 Agent 的 Skills 目录。Codex 的路径示例：

```text
~/.codex/skills/tt-skeuomorphic-pro/
```

在任务中调用：

```text
$tt-skeuomorphic-pro 按这张参考图绘制一台可操作的复古随身听。
$tt-skeuomorphic-pro 将这个产品的屏幕包边和旋钮做局部标准化。
```

调用名使用小写 `tt-skeuomorphic-pro`，界面显示名为「tt超拟物设计」。

## 工作方式

1. **先定构造。** 从用途和主操作确定视角、轮廓、分区与活动件；参考图有透视时，按主要操作面重建正投影。
2. **先做干净版。** 统一整机比例、光向和控件尺度，再把一个高频操作做精，随后扩展到其余部件。
3. **让动作落在结构上。** 用 DOM 保留可操作控件，CSS 负责表面与形变，SVG 负责异形轮廓，Canvas 2D 只处理需要逐帧绘制的内容。
4. **在浏览器里收敛。** 检查真实尺寸、触控与键盘路径、状态变化，以及接缝、阴影和层叠是否合理。
5. **按需做旧。** 只有用户明确输入「做旧层」后，才开始透明图层做旧；默认先交付完整的干净产品。

详细的执行规则见 [SKILL.md](SKILL.md)。按任务选择相应参考文档：

| 主题 | 文档 |
| --- | --- |
| 造型与材质 | [产品结构与材质](references/form-and-material.md) |
| 轮廓重建 | [标准化](references/shape-standardization.md) |
| 多层边框与圆角 | [等距偏移与同心几何](references/nested-geometry.md) |
| 机械动作与反馈 | [交互机制与反馈](references/interaction.md) |
| 成品检查 | [验收与迁移](references/review.md) |
| 案例研究 | [案例源码与可迁移方法](references/source-studies.md) |
| 可选的磨损效果 | [透明图层做旧](references/weathering-overlay.md) |

## 示例

[E22V 便携设备组](https://e22v-portable-system.tangyongqi.chatgpt.site/) 是一组可操作的网页产品：掌机、随身听、卡带盒、机械玩具、配色模块和 TF 卡模块共用一套结构与交互逻辑。
