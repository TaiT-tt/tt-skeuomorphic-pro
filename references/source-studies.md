# 案例源码与可迁移方法

用于拟物产品的成品打磨，或用户提供实现案例时。下面先记源码事实，再给当前项目的应用判断。源码研究日期为 2026-11-19，4Track 使用固定提交 db78e00f8552a4f143d808f37def6f72c0cb63fc，线上界面的部署版本需另行核对。

## Petr Knoll 的 Push Button

原生 button 内分外层与内层，文字再单独处理。底座伪元素补接触暗部，外层负责投影，内层叠加渐变与内阴影。悬停同时收投影、改变裁切与内遮蔽，文字轻微缩放，active 再压缩内层。细节多用 em，共随字号缩放，裁切量用 clamp 限制。JS 区域为空。该例的主要凹陷效果绑定 hover，产品化时应补齐实际按压与输入路径。[原始 HTML 与 CSS](https://codepen.io/Petr-Knoll/pen/qEBWjRV)

可迁移的判断是先明确底座、活动面与标记各自的视觉职责，再让状态影响相关层。尺寸、材料、字标与行程按目标物件重新设计。具体阴影数量、数值和悬停策略适合在项目中重新校准。

## 4Track 的整机与控件组织

FourTrack.svelte 组合旋钮、推子、磁带与传输键。壳体维持设计比例，面板用 Grid 分区，重复通道用同一段结构生成。局部控件建立查询容器，以 cqw、cqh 在各自尺寸内绘制。外框、面板、分缝与噪声纹理各自有层。[整机组件](https://github.com/andreboekhorst/4-track-recorder/blob/db78e00f8552a4f143d808f37def6f72c0cb63fc/src/lib/components/FourTrack.svelte)

Knob.svelte 分开外圈刻度、同心材质层与指示线，仅指示层映射数值旋转。Slider.svelte 把数值归一化，计算滑块位置并扣除滑块高度。两个控件都按实际元素尺寸换算指针增量，使用指针捕获。[旋钮](https://github.com/andreboekhorst/4-track-recorder/blob/db78e00f8552a4f143d808f37def6f72c0cb63fc/src/lib/components/els/Knob.svelte) · [推子](https://github.com/andreboekhorst/4-track-recorder/blob/db78e00f8552a4f143d808f37def6f72c0cb63fc/src/lib/components/els/Slider.svelte)

Cassette.svelte 把磁带底图、卷轴、窗口遮蔽和玻璃反射分层，卷轴角度取自传入时间。TransportButtons.svelte 组合独立按钮状态图、图标和阴影，并连接功能命令。AudioEngine 管理播放状态、位置与音频功能，整机把这些值传到显示与控件。[磁带窗口](https://github.com/andreboekhorst/4-track-recorder/blob/db78e00f8552a4f143d808f37def6f72c0cb63fc/src/lib/components/Cassette.svelte) · [传输键](https://github.com/andreboekhorst/4-track-recorder/blob/db78e00f8552a4f143d808f37def6f72c0cb63fc/src/lib/components/TransportButtons.svelte) · [功能引擎](https://github.com/andreboekhorst/4-track-recorder/blob/db78e00f8552a4f143d808f37def6f72c0cb63fc/src/lib/audio/engine.svelte.ts)

应用到新项目时，先让整机布局确定部件的位置与尺度，再让部件内部处理表面与动作。独立纹理和局部图像可承载难以程序化的材料细节，交互结构、活动件和命中范围仍逐件实现。根据项目选取程序化绘制与素材的分工，保持尺度、光向和状态之间的对应关系。

本次在线核对了 4Track 的静态整机、旋钮拖动及播放／停止按钮反馈。CodePen 的实时预览遇到访问验证页，对该例的分析依据可读取的 HTML/CSS。

## 阅读用户提供的新案例

沿着一条可见动作读源码，从语义控件到事件、实际值、运动层、材质层和结果。再沿着一处静态接缝查布局容器、内外轮廓、投影、裁切与纹理所属的表面。区分可访问源码中的事实、线上实际观察和自己的实现推断。

把学到的方法落在当前项目的高频控件或关键区域，放回整机检查是否改善比例、材质连续性和动作反馈。项目使用的框架、素材与工具按现有条件选择。浏览器交互或部分源码不可访问时，写清已核对的范围。
