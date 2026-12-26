---
name: ui-ux-craft-vocabulary
description: >-
  Use when designing, prompting, implementing, or reviewing UI/UX craft and
  interaction quality; provides 130 bilingual UI/UX terms across 13 categories
  to turn vague polish goals into precise design and engineering specs.
---
# ui-ux-craft-vocabulary

Distilled from @VaneAILab (X): https://x.com/VaneAILab/status/2130259942645100819

Use this vocabulary when designing, prompting, implementing, or reviewing UI/UX craft. Replace vague polish goals with named mechanisms, then treat those names as design constraints and review criteria.

## Workflow
1. Translate vague intent into named mechanisms (replace "smooth", "responsive", "intuitive", "polished" with 2–5 exact terms).
2. Design & prompt with constraints using the applicable categories as acceptance criteria.
3. Audit & review by diagnosing defects by name and proposing the matching fix.

## 1. 操作手感与交互精度 · Feel & Interaction Precision (16)
- 触摸容差 (Touch slop / Drag threshold) — 区分点击与拖动的阈值
- 滞回机制 (Hysteresis) — 防边缘抖动的迟滞区间
- 输入缓冲 (Input buffering) — 提前缓存操作防吞按键
- 手势消歧 (Gesture disambiguation) — 区分单击、长按与滑动
- 指针捕获 (Pointer capture) — 拖出元素外也不脱手
- 指针取消 (Pointer cancellation) — 按下拖走松手可反悔
- 触觉反馈 (Haptic feedback) — 档位与确认的微震动
- 惯性滚动 (Momentum / Inertial scrolling) — 离手后的自然减速滑行
- 滚动吸附 (Scroll snapping) — 停靠时自动精准对齐
- 橡皮筋效应 (Rubber-banding / Overscroll bounce) — 拉到边界的弹性回弹
- 悬停意图 (Hover intent) — 区分路过与有意停留
- 安全三角 (Safe triangle / Aim cone) — 斜移子菜单不意外收起
- 热区扩展 (Hit-target expansion / Hit slop) — 图标不变、点击区变大
- 磁吸档位 (Magnetic detent / Snap detent) — 靠近关键值的轻吸附感
- 轴向锁定 (Axis locking) — 滑动时锁定横轴或纵轴
- 滚动穿透遏制 (Overscroll containment) — 弹窗滚到底不带底层

## 2. 响应速度与动效 · Responsiveness & Motion (14)
- 感知延迟 (Perceived latency) — 让等待主观上感觉更快
- 帧间隔稳定性 (Frame pacing) — 帧率均匀不卡顿抖动
- 弹簧动画 (Spring physics animation) — 真实物理弹性运动
- 可中断动画 (Interruptible animation) — 播到一半也能随时转向
- 速度连续性 (Velocity continuity) — 动画无缝继承手势初速
- 对象恒常性 (Object constancy) — 切换视图元素不瞬间消失
- 空间连续性 (Spatial continuity) — 页面进出方向始终一致
- 乐观更新 (Optimistic UI) — 不等接口先显示成功态
- 渐进式渲染 (Progressive rendering) — 核心首屏优先呈现
- 多尔蒂阈值 (Doherty threshold) — 400ms 内响应进入心流
- FLIP 动画 (FLIP: First, Last, Invert, Play) — 高性能平滑布局过渡
- 共享元素转场 (Shared element transition) — 跨页面主体无缝变形
- 投机性预加载 (Speculative prefetching) — 悬停时提前拉取数据
- 防闪烁加载延迟 (Anti-flicker loading delay) — 极快请求不闪转圈

## 3. 状态管理与体验连续性 · State & Continuity (10)
- 滚动锚定 (Scroll anchoring) — 顶部插内容不顶跳阅读
- 滚动位置恢复 (Scroll restoration) — 返回列表精准回原位
- 状态持久化 (State persistence) — 刷新重启不丢当前配置
- 状态恢复 (State restoration) — 重开应用无缝回到现场
- 焦点管理 (Focus management) — 精准控制键盘焦点去向
- 任务恢复延迟 (Resumption lag) — 被打断后找回思路的耗时
- 焦点陷阱 (Focus trap) — 弹窗内锁住 Tab 不外逃
- 焦点归还 (Focus return) — 关弹窗焦点回到原按钮
- 漫游索引 (Roving tabindex) — 方向键在组件内高效游走
- URL 状态真源 (URL as state) — 筛选条件进链接可分享

## 4. 软件架构与可靠性 · Architecture & Reliability (12)
- 优雅降级 (Graceful degradation) — 低配环境平滑退回基础版
- 渐进增强 (Progressive enhancement) — 保底可用再叠加高级体验
- 本地优先 (Local-first) — 数据本地秒读写、后台同步
- 离线优先 (Offline-first) — 断网照常编辑、连网同步
- 幂等性 (Idempotency) — 连点多次结果只生效一次
- 竞态条件 (Race condition) — 旧请求晚到覆盖新结果
- 最终一致性 (Eventual consistency) — 多端同步后收敛为一致
- 有限状态机 (Finite state machine / FSM) — 消灭非法的中间 UI 状态
- CRDT 协同 (CRDT collaboration) — 多人实时无冲突并发编辑
- 单一数据源 (Single source of truth / SSOT) — 数据只一处维护不打架
- 过期重验证 (Stale-while-revalidate / SWR) — 先秒开缓存、后台静默拉新
- 虚拟化渲染 (List virtualization / Windowing) — 万级列表只渲染视口内

## 5. 人机交互与认知 · HCI & Cognition (14)
- 直接操纵 (Direct manipulation) — 直接拖拽改对象、所见即所得
- 自然映射 (Natural mapping) — 控件排布与结果方向一致
- 可供性 (Affordance) — 对象客观具备的操作可能
- 意符 (Signifier) — 告诉用户“点哪、怎么用”的线索
- 执行鸿沟 (Gulf of execution) — 想做却不知怎么点的落差
- 评估鸿沟 (Gulf of evaluation) — 点完却不知成没成的落差
- 模式错误 (Mode error) — 忘掉当前模式导致的误操作
- 认知卸载 (Cognitive offloading) — 用界面替人脑记住信息
- 认知黏滞性 (Viscosity) — 修改已有决策的麻烦程度
- 过早承诺 (Premature commitment) — 信息不全就逼用户做死决定
- 心智模型 (Mental model) — 用户脑中对产品的运作预期
- 希克定律 (Hick's law) — 选项越多、决策越慢
- 泰斯勒定律 (Tesler's law) — 复杂度应由系统替用户扛
- 雅各布定律 (Jakob's law) — 顺应用户已有的使用惯例

## 6. 信息架构与导航 · Information Architecture & Navigation (8)
- 信息气味 (Information scent) — 点进去前对内容价值的预判
- 信息觅食 (Information foraging) — 按收益成本比快速扫读
- 渐进式披露 (Progressive disclosure) — 高级功能按需逐层展开
- 分面导航 (Faceted navigation) — 多维度自由组合筛选
- 语义距离 (Semantic distance) — 用户口语与界面命名的差距
- 命令面板 (Command palette) — ⌘K 搜索直达任意功能
- 寻路定位 (Wayfinding) — 随时清楚“我在哪、能去哪”
- 零结果救援 (Zero-results recovery) — 搜不到时给纠错与推荐

## 7. 视觉感知与注意力 · Visual Perception & Attention (11)
- 变化盲视 (Change blindness) — 切屏瞬间的巨变常被忽略
- 无意视盲 (Inattentional blindness) — 专注时对眼前提示视而不见
- 注意力捕获 (Attentional capture) — 闪烁弹窗强行抢走视线
- 凸显效应 (Pop-out effect) — 单一特征让重点一眼跳出
- 图底关系 (Figure-ground relationship) — 前景主体与背景清晰分离
- 视觉重量 (Visual weight) — 大小明暗带来的主观轻重感
- 视觉节奏 (Visual rhythm) — 间距比例构成的浏览韵律
- 感知均匀性 (Perceptual uniformity) — 数值等差对应人眼等差
- 格式塔原则 (Gestalt principles) — 靠近、相似即被视为一组
- 孤立效应 (Von Restorff / Isolation effect) — 一堆相似项里唯一不同的最抢眼
- 旗帜盲区 (Banner blindness) — 自动过滤长得像广告的区域

## 8. 人体工学 · Ergonomics (6)
- 菲茨定律 (Fitts's law) — 目标越大越近、点得越快
- 导引定律 (Steering law) — 通道越窄越长、指针越难滑
- 无限边缘 (Infinite edges) — 贴屏幕边缘“撞墙”极好点
- 拇指热区 (Thumb zone) — 单手握手机的自然舒适范围
- 最小触控目标 (Minimum touch target) — 触控区不小于 44×44px
- 双手非对称分工 (Bimanual asymmetric interaction) — 左手定基准、右手做精细

## 9. 视觉工艺与字体排版 · Visual Craft & Typography (13)
- 光学对齐 (Optical alignment) — 按视觉重心而非几何坐标对齐
- 光学居中 (Optical centering) — 让人眼真正“看着居中”
- 光学尺寸 (Optical sizing) — 字号不同、笔画粗细自动微调
- 字形超调 (Overshoot) — 圆字略探出基线才显得齐平
- 基线对齐 (Baseline alignment) — 不同字号沿统一文字基线对齐
- 等宽数字 (Tabular numerals / `tabular-nums`) — 数字跳动时不左右晃动
- 字偶间距 (Kerning) — 特定相邻字符对的精细微调
- 标点悬挂 (Hanging punctuation) — 引号句号微探出让边缘笔直
- 同心圆角 (Concentric border radii) — 外圆角等于内圆角加内边距
- 超椭圆圆角 (Squircle / Continuous corners) — 苹果级无折痕顺滑圆角
- OKLCH 色空间 (OKLCH color space) — 同亮度参数人眼真正等亮
- 同时对比 (Simultaneous contrast) — 同色在深浅底上的明暗错觉
- 孤字抑制 (Widow / Orphan prevention) — 杜绝标题末尾孤零零掉一字

## 10. 无障碍与包容性设计 · Accessibility & Inclusive Design (6)
- 动态字号 (Dynamic type) — 随系统字体缩放无损排版
- 情境性能力受限 (Situational impairment) — 单手抱娃、户外强光等受限场景
- 减弱动态效果 (`prefers-reduced-motion`) — 为易晕用户降级大幅动画
- 键盘焦点可见 (`:focus-visible`) — 鼠标无感、Tab 清晰显焦点环
- 非纯色编码 (Non-color-only encoding) — 不只靠红绿、辅以图标文字
- 镜像布局 (RTL / Mirrored layout & text expansion) — 适配从右到左语种与文本膨胀

## 11. AI 交互设计 · AI Interaction Design (8)
- 混合主动性交互 (Mixed-initiative interaction) — 人与 AI 交替主导推进任务
- 可调节自主性 (Adjustable autonomy) — 按风险调节 AI 建议或代执行
- 信任校准 (Trust calibration) — 让信任匹配 AI 真实能力不盲信
- 人在回路 (Human-in-the-loop / HITL) — 关键节点由人类审批把关
- 幽灵文本 (Ghost text) — 低打扰行内灰字补全、Tab 接纳
- 差异审阅 (Diff review) — AI 改动作提案、支持逐块采纳
- 上下文显性化 (Context visibility) — 明确告知 AI 当前看见了什么
- 生成式界面 (Generative UI) — 按任务实时拼装定制交互控件

## 12. 容错与反馈设计 · Error Tolerance & Feedback (6)
- 撤销优于确认 (Undo over confirmation) — 先执行给撤销、少弹窗打断
- 刻意摩擦 (Intentional friction) — 高危不可逆操作前提高确认门槛
- 宽容输入 (Forgiving input) — 自动兼容空格、大小写与多格式
- 早奖励晚惩罚 (Reward early, punish late) — 输错失焦再提示、改对立刻绿
- 打扰梯度 (Interruption hierarchy) — 行内 → 轻提示 → 横幅 → 弹窗
- 防呆设计 (Poka-yoke) — 从交互结构源头杜绝误操作

## 13. 设计系统与行为伦理 · Design Systems & Ethics (6)
- 语义设计令牌 (Semantic design tokens) — 解耦色值支撑多主题演进
- 容器查询 (Container queries) — 组件按父容器而非整屏自适应
- 无头组件 (Headless components) — 抽离交互与无障碍、样式全定制
- 峰终定律 (Peak-end rule) — 整体记忆由峰值与结尾主导
- 冷静技术 (Calm technology) — 留在外围注意力、不绑架用户
- 暗黑模式反模式 (Dark patterns) — 警惕虚假紧迫感与诱导陷阱
