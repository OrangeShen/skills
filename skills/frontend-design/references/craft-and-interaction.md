# Craft vocabulary and interaction principles

Part of the `frontend-design` skill. Load this when designing, prompting, implementing, or reviewing UI/UX craft, interaction quality, and software behavior: a catalog of 130 bilingual UI/UX terms across 13 categories, 12 named craft principles, and 50 concrete UI pattern words with copy-paste prompts. Use them to turn vague polish goals ("make it feel smoother", "make it look cleaner") into precise design and engineering specs.

Sources: Part A — @VaneAILab (不叫韦恩), [UI/UX craft vocabulary](https://x.com/VaneAILab/status/2130259942645100819). Part B — Vineer (@vineerpasam), [12 words that change how you build software](https://x.com/vineerpasam/status/2128435023389081741). Part C — Isaac (@isaacdsign), [50 design words that make AI build what you actually want](https://x.com/isaacdsign/status/2136887219574939948).

---

## Part A. UI/UX Craft Vocabulary (130 Terms)

Use precise UI/UX terminology when designing, prompting, implementing, or reviewing interfaces. Vague requests like "make it feel smoother" or "make it look cleaner" produce generic results; naming the exact mechanism produces concrete craft.

## Workflow

1. **Translate vague intent into named mechanisms.** Replace "smooth", "responsive", "intuitive", or "polished" with the 2–5 exact terms from the catalog below that govern the behavior.
2. **Design & prompt with constraints.** When specifying a component, interaction, or flow, pick the applicable categories (e.g., Categories 1–3 for interactive controls, Category 9 for typography/geometry, Category 11 for AI surfaces, Category 12 for forms and destructive actions) and state the exact terms as acceptance criteria.
3. **Audit & review.** During a UI/UX review, diagnose defects by name (e.g., missing `Focus return`, violated `Concentric border radii`, `Mode error`, or broken `Overscroll containment`) and propose the matching fix.

---

## 1. 操作手感与交互精度 · Feel & Interaction Precision (16)

- **触摸容差 (Touch slop / Drag threshold)** — 区分点击与拖动的阈值
- **滞回机制 (Hysteresis)** — 防边缘抖动的迟滞区间
- **输入缓冲 (Input buffering)** — 提前缓存操作防吞按键
- **手势消歧 (Gesture disambiguation)** — 区分单击、长按与滑动
- **指针捕获 (Pointer capture)** — 拖出元素外也不脱手
- **指针取消 (Pointer cancellation)** — 按下拖走松手可反悔
- **触觉反馈 (Haptic feedback)** — 档位与确认的微震动
- **惯性滚动 (Momentum / Inertial scrolling)** — 离手后的自然减速滑行
- **滚动吸附 (Scroll snapping)** — 停靠时自动精准对齐
- **橡皮筋效应 (Rubber-banding / Overscroll bounce)** — 拉到边界的弹性回弹
- **悬停意图 (Hover intent)** — 区分路过与有意停留
- **安全三角 (Safe triangle / Aim cone)** — 斜移子菜单不意外收起
- **热区扩展 (Hit-target expansion / Hit slop)** — 图标不变、点击区变大
- **磁吸档位 (Magnetic detent / Snap detent)** — 靠近关键值的轻吸附感
- **轴向锁定 (Axis locking)** — 滑动时锁定横轴或纵轴
- **滚动穿透遏制 (Overscroll containment)** — 弹窗滚到底不带底层

## 2. 响应速度与动效 · Responsiveness & Motion (14)

- **感知延迟 (Perceived latency)** — 让等待主观上感觉更快
- **帧间隔稳定性 (Frame pacing)** — 帧率均匀不卡顿抖动
- **弹簧动画 (Spring physics animation)** — 真实物理弹性运动
- **可中断动画 (Interruptible animation)** — 播到一半也能随时转向
- **速度连续性 (Velocity continuity)** — 动画无缝继承手势初速
- **对象恒常性 (Object constancy)** — 切换视图元素不瞬间消失
- **空间连续性 (Spatial continuity)** — 页面进出方向始终一致
- **乐观更新 (Optimistic UI)** — 不等接口先显示成功态
- **渐进式渲染 (Progressive rendering)** — 核心首屏优先呈现
- **多尔蒂阈值 (Doherty threshold)** — 400ms 内响应进入心流
- **FLIP 动画 (FLIP: First, Last, Invert, Play)** — 高性能平滑布局过渡
- **共享元素转场 (Shared element transition)** — 跨页面主体无缝变形
- **投机性预加载 (Speculative prefetching)** — 悬停时提前拉取数据
- **防闪烁加载延迟 (Anti-flicker loading delay)** — 极快请求不闪转圈

## 3. 状态管理与体验连续性 · State & Continuity (10)

- **滚动锚定 (Scroll anchoring)** — 顶部插内容不顶跳阅读
- **滚动位置恢复 (Scroll restoration)** — 返回列表精准回原位
- **状态持久化 (State persistence)** — 刷新重启不丢当前配置
- **状态恢复 (State restoration)** — 重开应用无缝回到现场
- **焦点管理 (Focus management)** — 精准控制键盘焦点去向
- **任务恢复延迟 (Resumption lag)** — 被打断后找回思路的耗时
- **焦点陷阱 (Focus trap)** — 弹窗内锁住 Tab 不外逃
- **焦点归还 (Focus return)** — 关弹窗焦点回到原按钮
- **漫游索引 (Roving tabindex)** — 方向键在组件内高效游走
- **URL 状态真源 (URL as state)** — 筛选条件进链接可分享

## 4. 软件架构与可靠性 · Architecture & Reliability (12)

- **优雅降级 (Graceful degradation)** — 低配环境平滑退回基础版
- **渐进增强 (Progressive enhancement)** — 保底可用再叠加高级体验
- **本地优先 (Local-first)** — 数据本地秒读写、后台同步
- **离线优先 (Offline-first)** — 断网照常编辑、连网同步
- **幂等性 (Idempotency)** — 连点多次结果只生效一次
- **竞态条件 (Race condition)** — 旧请求晚到覆盖新结果
- **最终一致性 (Eventual consistency)** — 多端同步后收敛为一致
- **有限状态机 (Finite state machine / FSM)** — 消灭非法的中间 UI 状态
- **CRDT 协同 (CRDT collaboration)** — 多人实时无冲突并发编辑
- **单一数据源 (Single source of truth / SSOT)** — 数据只一处维护不打架
- **过期重验证 (Stale-while-revalidate / SWR)** — 先秒开缓存、后台静默拉新
- **虚拟化渲染 (List virtualization / Windowing)** — 万级列表只渲染视口内

## 5. 人机交互与认知 · HCI & Cognition (14)

- **直接操纵 (Direct manipulation)** — 直接拖拽改对象、所见即所得
- **自然映射 (Natural mapping)** — 控件排布与结果方向一致
- **可供性 (Affordance)** — 对象客观具备的操作可能
- **意符 (Signifier)** — 告诉用户“点哪、怎么用”的线索
- **执行鸿沟 (Gulf of execution)** — 想做却不知怎么点的落差
- **评估鸿沟 (Gulf of evaluation)** — 点完却不知成没成的落差
- **模式错误 (Mode error)** — 忘掉当前模式导致的误操作
- **认知卸载 (Cognitive offloading)** — 用界面替人脑记住信息
- **认知黏滞性 (Viscosity)** — 修改已有决策的麻烦程度
- **过早承诺 (Premature commitment)** — 信息不全就逼用户做死决定
- **心智模型 (Mental model)** — 用户脑中对产品的运作预期
- **希克定律 (Hick's law)** — 选项越多、决策越慢
- **泰斯勒定律 (Tesler's law)** — 复杂度应由系统替用户扛
- **雅各布定律 (Jakob's law)** — 顺应用户已有的使用惯例

## 6. 信息架构与导航 · Information Architecture & Navigation (8)

- **信息气味 (Information scent)** — 点进去前对内容价值的预判
- **信息觅食 (Information foraging)** — 按收益成本比快速扫读
- **渐进式披露 (Progressive disclosure)** — 高级功能按需逐层展开
- **分面导航 (Faceted navigation)** — 多维度自由组合筛选
- **语义距离 (Semantic distance)** — 用户口语与界面命名的差距
- **命令面板 (Command palette)** — ⌘K 搜索直达任意功能
- **寻路定位 (Wayfinding)** — 随时清楚“我在哪、能去哪”
- **零结果救援 (Zero-results recovery)** — 搜不到时给纠错与推荐

## 7. 视觉感知与注意力 · Visual Perception & Attention (11)

- **变化盲视 (Change blindness)** — 切屏瞬间的巨变常被忽略
- **无意视盲 (Inattentional blindness)** — 专注时对眼前提示视而不见
- **注意力捕获 (Attentional capture)** — 闪烁弹窗强行抢走视线
- **凸显效应 (Pop-out effect)** — 单一特征让重点一眼跳出
- **图底关系 (Figure-ground relationship)** — 前景主体与背景清晰分离
- **视觉重量 (Visual weight)** — 大小明暗带来的主观轻重感
- **视觉节奏 (Visual rhythm)** — 间距比例构成的浏览韵律
- **感知均匀性 (Perceptual uniformity)** — 数值等差对应人眼等差
- **格式塔原则 (Gestalt principles)** — 靠近、相似即被视为一组
- **孤立效应 (Von Restorff / Isolation effect)** — 一堆相似项里唯一不同的最抢眼
- **旗帜盲区 (Banner blindness)** — 自动过滤长得像广告的区域

## 8. 人体工学 · Ergonomics (6)

- **菲茨定律 (Fitts's law)** — 目标越大越近、点得越快
- **导引定律 (Steering law)** — 通道越窄越长、指针越难滑
- **无限边缘 (Infinite edges)** — 贴屏幕边缘“撞墙”极好点
- **拇指热区 (Thumb zone)** — 单手握手机的自然舒适范围
- **最小触控目标 (Minimum touch target)** — 触控区不小于 44×44px
- **双手非对称分工 (Bimanual asymmetric interaction)** — 左手定基准、右手做精细

## 9. 视觉工艺与字体排版 · Visual Craft & Typography (13)

- **光学对齐 (Optical alignment)** — 按视觉重心而非几何坐标对齐
- **光学居中 (Optical centering)** — 让人眼真正“看着居中”
- **光学尺寸 (Optical sizing)** — 字号不同、笔画粗细自动微调
- **字形超调 (Overshoot)** — 圆字略探出基线才显得齐平
- **基线对齐 (Baseline alignment)** — 不同字号沿统一文字基线对齐
- **等宽数字 (Tabular numerals / `tabular-nums`)** — 数字跳动时不左右晃动
- **字偶间距 (Kerning)** — 特定相邻字符对的精细微调
- **标点悬挂 (Hanging punctuation)** — 引号句号微探出让边缘笔直
- **同心圆角 (Concentric border radii)** — 外圆角等于内圆角加内边距
- **超椭圆圆角 (Squircle / Continuous corners)** — 苹果级无折痕顺滑圆角
- **OKLCH 色空间 (OKLCH color space)** — 同亮度参数人眼真正等亮
- **同时对比 (Simultaneous contrast)** — 同色在深浅底上的明暗错觉
- **孤字抑制 (Widow / Orphan prevention)** — 杜绝标题末尾孤零零掉一字

## 10. 无障碍与包容性设计 · Accessibility & Inclusive Design (6)

- **动态字号 (Dynamic type)** — 随系统字体缩放无损排版
- **情境性能力受限 (Situational impairment)** — 单手抱娃、户外强光等受限场景
- **减弱动态效果 (`prefers-reduced-motion`)** — 为易晕用户降级大幅动画
- **键盘焦点可见 (`:focus-visible`)** — 鼠标无感、Tab 清晰显焦点环
- **非纯色编码 (Non-color-only encoding)** — 不只靠红绿、辅以图标文字
- **镜像布局 (RTL / Mirrored layout & text expansion)** — 适配从右到左语种与文本膨胀

## 11. AI 交互设计 · AI Interaction Design (8)

- **混合主动性交互 (Mixed-initiative interaction)** — 人与 AI 交替主导推进任务
- **可调节自主性 (Adjustable autonomy)** — 按风险调节 AI 建议或代执行
- **信任校准 (Trust calibration)** — 让信任匹配 AI 真实能力不盲信
- **人在回路 (Human-in-the-loop / HITL)** — 关键节点由人类审批把关
- **幽灵文本 (Ghost text)** — 低打扰行内灰字补全、Tab 接纳
- **差异审阅 (Diff review)** — AI 改动作提案、支持逐块采纳
- **上下文显性化 (Context visibility)** — 明确告知 AI 当前看见了什么
- **生成式界面 (Generative UI)** — 按任务实时拼装定制交互控件

## 12. 容错与反馈设计 · Error Tolerance & Feedback (6)

- **撤销优于确认 (Undo over confirmation)** — 先执行给撤销、少弹窗打断
- **刻意摩擦 (Intentional friction)** — 高危不可逆操作前提高确认门槛
- **宽容输入 (Forgiving input)** — 自动兼容空格、大小写与多格式
- **早奖励晚惩罚 (Reward early, punish late)** — 输错失焦再提示、改对立刻绿
- **打扰梯度 (Interruption hierarchy)** — 行内 → 轻提示 → 横幅 → 弹窗
- **防呆设计 (Poka-yoke)** — 从交互结构源头杜绝误操作

## 13. 设计系统与行为伦理 · Design Systems & Ethics (6)

- **语义设计令牌 (Semantic design tokens)** — 解耦色值支撑多主题演进
- **容器查询 (Container queries)** — 组件按父容器而非整屏自适应
- **无头组件 (Headless components)** — 抽离交互与无障碍、样式全定制
- **峰终定律 (Peak-end rule)** — 整体记忆由峰值与结尾主导
- **冷静技术 (Calm technology)** — 留在外围注意力、不绑架用户
- **暗黑模式反模式 (Dark patterns)** — 警惕虚假紧迫感与诱导陷阱

---

Source: [@VaneAILab (不叫韦恩)](https://x.com/VaneAILab/status/2130259942645100819)


---

## Part B. Twelve Words for Software Craft

Distilled from Vineer (@vineerpasam), "12 words that change how you build software" (X, Dec 3, 2026): https://x.com/vineerpasam/status/2128435023389081741 (list by @poteto).

Use it two ways: while designing or building a product, UI, or backend feature, or when reviewing an existing screen, flow, or system. When reviewing, run through the 12-item checklist at the end and report each gap with a concrete fix.

## 1. Interaction feel
1. **Coyote Time** — *Build for how people actually behave, not for how the rules say they should.*
   - Give users a tiny window of grace when they miss a strict boundary by a split second (like jumping just past a platform edge).
   - Apply it with: undo windows (Gmail's Undo Send), hit targets larger than the visible button, forgiving search that corrects typos, and forgiving gesture thresholds.
2. **Hitstop** — *A pause at the right moment makes an action feel like it mattered.*
   - A brief freeze or tactile beat on impact gives important actions weight instead of letting them slide past like air.
   - Apply it with: subtle haptic buzz on payment confirmation, a deliberate beat or spring settle on completion, or an overscroll bounce at the end of a list.
3. **Impact Frame** — *Break the pattern for one instant to mark what matters.*
   - Reserve a sharp, unmistakable visual break for rare, high-stakes moments so users immediately register them.
   - Apply it with: a brief flash on capture/screenshot, a stark high-contrast banner for true emergencies, or a distinct confirmation flash on irreversible actions. Don't overuse it or it stops working.
4. **Perceived Latency** — *People judge speed with their eyes, not with a stopwatch.*
   - Two-second waits feel endless on a blank screen with a spinner, and quick when progress appears incrementally (layout, then text, then images).
   - Apply it with: skeleton placeholders, streaming/progressive rendering, meaningful progress bars, and immediate visual acknowledgment on tap.
5. **Optimistic UI** — *Don't make people wait for an answer you can safely guess.*
   - Show the expected result immediately when the action almost always succeeds; confirm with the server quietly in the background, and roll back cleanly with a clear notice on the rare failure.
   - Apply it with: likes/bookmarks, sent chat messages appearing immediately, toggling checkboxes, and dragging cards between columns. Skip it for irreversible or high-risk writes (payments, destructive deletes).

## 2. Interface structure and resilience
6. **Graceful Degradation** — *When something fails, fail a little, not completely.*
   - Isolate non-critical components so one broken dependency hides or falls back quietly instead of taking down the whole page.
   - Apply it with: error boundaries around secondary panels (e.g., hide "Recommended" while the main video still plays), offline fallbacks (maps without live traffic), and sensible defaults when a service times out.
7. **Progressive Disclosure** — *Don't make everyone pay for features only a few people need.*
   - Show the few essentials first and reveal advanced options only when the user asks for them.
   - Apply it with: a clean default view plus an "Advanced" or "Show more" expander, simple primary controls with pro settings tucked away, and step-by-step wizards instead of walls of fields.
8. **Information Scent** — *People click what looks closest to their goal, not what you meant.*
   - Every navigation label, button, and snippet should strongly signal what sits behind it. Vague words ("Solutions", "Resources") have no scent and make people give up; specific words ("Returns & refunds", "Pricing") lead them straight there.
   - Apply it with: concrete, user-goal labels in menus and buttons, descriptive link text, and informative search snippets.

## 3. System guarantees
9. **Liveness** — *Doing nothing is always safe. A useful system must also move forward.*
   - Safety means nothing bad happens; liveness means something good eventually happens. An app that never crashes because it hangs forever is safe and useless.
   - Apply it with: bounded timeouts, retry with backoff, clear terminal states, and progress guarantees on queues, loaders, and background jobs.
10. **Deadlock Freedom** — *If waiting can form a circle, one day it will. Add a rule that breaks it.*
    - Whenever actors can wait on each other in a cycle (like four cars at a four-way stop each yielding to the right), the whole system freezes even though everyone follows the rules.
    - Apply it with: consistent lock ordering, timeouts with abort/retry, single-owner coordination, or acyclic dependency rules.
11. **Linearizability** — *Once something is confirmed, the whole system agrees it happened.*
    - After a write is confirmed (like a bank deposit or booking the last seat), any subsequent read on any device must see the new value—never a stale one—as if there were a single copy.
    - Apply it with: strong consistency / read-your-writes for balances, inventory, auth, and permissions; reserve eventual consistency for things that can safely lag (like counts, analytics, feeds).

## 4. Verification honesty
12. **Vacuously True** — *"All passed" means nothing until you know how many there were.*
    - A claim about every item in an empty set is technically true and completely uninformative ("all tests passed" when 0 tests ran; "no errors" when logging was off).
    - Apply it with: always reporting counts alongside pass/fail ("5 of 5 tests passed"), failing CI when 0 tests match, and verifying that monitors/alerts actually fire on a real fault.

## Review checklist
1. **Coyote Time:** Do inputs, hit targets, and timing boundaries forgive normal human slips?
2. **Hitstop:** Do meaningful actions have a deliberate moment of tactile or visual confirmation?
3. **Impact Frame:** Are rare, high-stakes moments visually distinct without crying wolf elsewhere?
4. **Perceived Latency:** Does every wait show immediate structure or progress instead of a blank spinner?
5. **Optimistic UI:** Do safe, common actions update immediately with clean rollback on failure?
6. **Graceful Degradation:** If a secondary service fails, does the core flow still work?
7. **Progressive Disclosure:** Are only the essentials shown up front, with rare options tucked behind a clear trigger?
8. **Information Scent:** Do labels and links use the user's goal words rather than vague placeholders?
9. **Liveness:** Can every request, loader, and job make progress and reach a terminal state instead of hanging forever?
10. **Deadlock Freedom:** Are circular waits impossible (via lock ordering, timeouts, or acyclic rules)?
11. **Linearizability:** Do critical writes (money, seats, permissions) guarantee no reader sees stale state after confirmation?
12. **Vacuously True:** Do test runs, checks, and health signals report non-zero counts and prove they actually executed?

## Output when reviewing
List each issue found with the word it breaks, why it hurts the user or system, and a concrete fix. End with the top one or two changes that would make the biggest difference.

---

## Part C. 50 Concrete UI Pattern Words and Copy-Paste Prompts

Source: Isaac (@isaacdsign), [50 design words that make AI build what you actually want](https://x.com/isaacdsign/status/2136887219574939948).

Fifty concrete UI pattern words. Each has a short definition and a prompt you can copy and adapt. They work in Claude, Grok Build, v0, Lovable, and similar tools, and they work when briefing a human designer. Vague requests such as "make it more modern" or "make it pop" leave the model guessing; the named pattern does not.

- Vague: "Make the features section look more modern."
- Specific: "Turn the features section into a bento grid with one large card and three smaller ones. Use hairline borders instead of shadows, and stagger the cards as they appear."

Where a word already appears in Part A or Part B, the entry keeps Isaac's prompt and points back instead of repeating the definition.

### C1. Layout

Words for how things are arranged on a page.

- **Bento grid** — A grid of cards in different sizes, usually with one or two larger cards standing out. Good for showing several features at once without making them all look the same.
  Prompt: “Show the features as a bento grid, with one large card for the main feature and three smaller ones around it.”
- **Masonry** — Columns of equal width where each card keeps its own height, like Pinterest. Works well for photo galleries and content of uneven length.
  Prompt: “Lay out the gallery as a masonry grid with 3 columns and 16px gaps. Don’t crop the images.”
- **Full-bleed** — An element that stretches to both edges of the screen, with no side margins. Often used for large images, backgrounds, and video.
  Prompt: “Make the hero image full-bleed, but keep the text aligned with the rest of the page.”
- **Container** — An invisible box that stops content from stretching too wide on large screens. It usually has a max width and is centered. (Distinct from Part A's container queries, which adapt a component to its parent.)
  Prompt: “Put the page content in a centered container with a max width of 1200px, and 16px side padding on mobile.”
- **Split layout** — A section divided into two halves, usually text on one side and an image on the other. Common for heroes and sign-up pages.
  Prompt: “Use a split layout for the sign-up page, with the form on the left and a full-height image on the right.”
- **Zigzag layout** — Rows of text and image that swap sides from one row to the next. A good way to walk through a few features without repeating the same row.
  Prompt: “Show these three features in a zigzag layout. On mobile, always put the image above the text.”
- **Sticky header** — A header that stays at the top while the page scrolls underneath. Sidebars, table headers, and buy buttons can be sticky too.
  Prompt: “Make the header sticky. Once the page scrolls, give it a solid background and a thin line at the bottom.”
- **Floating nav** — A navigation bar that sits slightly away from the screen edges, usually as a rounded pill, so it looks like it floats above the page instead of stretching across it.
  Prompt: “Replace the header with a floating nav: a centered pill, 16px from the top, that stays visible while scrolling.”

### C2. Components

Small building blocks found in almost every interface.

- **Breadcrumbs** — A short trail of links showing where the current page sits, such as Home / Projects / Settings. Useful when pages are nested.
  Prompt: “Add breadcrumbs above the page title. Every level should be a link except the current page.”
- **Stepper** — A visual indicator of progress through a multi-step flow such as checkout or onboarding. On iOS, "stepper" usually means a plus/minus control, so say **progress stepper** to be safe.
  Prompt: “Split this form into three parts with a progress stepper at the top: Details, Shipping, Payment.”
- **Tabs** — A row of labels that switch between sections in the same place.
  Prompt: “Split the settings page into tabs: General, Team and Billing. Underline the active one.”
- **Segmented control** — Looks a bit like tabs, but switches how the same content is shown, such as Day / Week / Month on a chart. The options sit together inside one rounded box, so keep them few and short.
  Prompt: “Add a segmented control above the chart to switch between Day, Week and Month.”
- **Command palette** — See Part A, Information architecture & navigation (命令面板). A search box that opens over the page, usually with Cmd/Ctrl + K, for jumping to pages, finding things, or running actions.
  Prompt: “Add a command palette that opens with Cmd + K. Include pages, recent items and quick actions.”
- **Combobox** — A dropdown you can type into. The list narrows as you type, which beats a plain dropdown for long lists.
  Prompt: “Make the country field a combobox, so people can type to filter the list and pick with the arrow keys.”
- **Chip** — A small rounded element you can tap, usually to filter or to remove a selection.
  Prompt: “Add a row of filter chips above the list. Fill the selected ones and add a small x to remove them.”
- **Badge** — A small label showing a status or a count, such as New or 3. It looks like a chip, but it only displays information and is not clickable.
  Prompt: “Add a status badge to each invoice: Paid, Pending or Overdue.”
- **Kebab menu** — Three vertical dots, usually beside a list item or card, that open extra actions such as Edit, Duplicate, or Delete. Three horizontal dots are called a **meatball menu**.
  Prompt: “Move Edit, Duplicate and Delete into a kebab menu at the end of each row.”
- **Split button** — A button in two parts: the main part runs the primary action, and the small arrow beside it opens related actions.
  Prompt: “Make Publish a split button, with Schedule and Save as draft in the dropdown.”

### C3. Overlays

Things that appear on top of the page. Calling all of them "popups" tends to get a random one.

- **Drawer** — A panel that slides in from the side. It shows more detail without leaving the current page.
  Prompt: “When I click a row, open its details in a drawer from the right, 480px wide. Keep the table visible behind it.”
- **Bottom sheet** — The mobile counterpart of a drawer: it slides up from the bottom and can usually be dismissed by swiping down.
  Prompt: “On mobile, open the filters in a bottom sheet with a drag handle. Let people swipe down to close it.”
- **Popover** — A small panel that opens next to the element that was clicked. It can hold buttons, inputs, or a short form.
  Prompt: “Open the filters in a popover under the button. Close it when I click outside.”
- **Tooltip** — A small label that appears on hover and explains an icon or button in a few words. Don't put essential information in one, because phones have no hover.
  Prompt: “Add tooltips to the icon buttons in the toolbar. Show them on hover and on keyboard focus.”
- **Toast** — A short message that appears near an edge of the screen and disappears on its own. Good for confirming that something worked. See also Part A, Error tolerance & feedback (打扰梯度 / interruption hierarchy), for where a toast sits among other kinds of feedback.
  Prompt: “After saving, show a toast at the bottom right that says “Changes saved” with an Undo button.”
- **Banner** — A full-width bar for something people need to know, such as a failed payment or a trial about to end. Unlike a toast, it stays until it is dealt with. See also Part A, Visual perception & attention (旗帜盲区 / banner blindness).
  Prompt: “Show a banner at the top when the trial has 3 days left, with an Upgrade link and a close button.”

### C4. Surfaces

Words for how things look up close. These are often what people mean by "make it look premium".

- **Scrim** — A semi-transparent dark layer between an image and the text on it, so the text stays readable. It is often a gradient that fades out. The dimmed background behind a modal is also a scrim.
  Prompt: “Add a scrim to the bottom half of the hero image, from 60% black to transparent, so the white text is easy to read.”
- **Backdrop blur** — Blurs whatever sits behind an element, giving a frosted-glass look. It is one of the main ingredients of glassmorphism.
  Prompt: “Give the nav a backdrop blur with a white background at 70% opacity.”
- **Mesh gradient** — A gradient of several colors blended into soft, uneven shapes. Unlike a normal gradient, it does not run in one straight direction.
  Prompt: “Use a mesh gradient as the hero background in light blue, white and a little peach. Keep it subtle.”
- **Grain** — A fine noise texture laid over a color, gradient, or photo. It adds texture and can hide the banding that smooth gradients sometimes show.
  Prompt: “Add a subtle grain over the gradient, around 5% opacity.”
- **Hairline** — A very thin line, usually 1px and only slightly darker than the background, that separates things quietly.
  Prompt: “Remove the shadows from the cards and use 1px hairline borders instead, in black at 8% opacity.”
- **Elevation** — How high an element appears to sit above the page. The higher it is, the larger and softer its shadow.
  Prompt: “Use three levels of elevation: no shadow for cards, a small one for dropdowns and a large one for modals.”
- **Dot grid** — Evenly spaced small dots, like dotted notebook paper. A simple way to give an empty background some texture.
  Prompt: “Add a dot grid behind the hero, with 1px dots, 24px apart, in a very light grey.”
- **Edge fade** — A gradient or mask that fades content out at the edges instead of cutting it off. Common on scrolling logo rows and horizontal carousels.
  Prompt: “Add an edge fade to both sides of the logo row, so the logos fade out instead of getting cut off.”

### C5. Text

Words for the text around a headline, and for what happens when there is too much of it.

- **Eyebrow** — A small line of text above a headline, usually a category or short label. AI tools tend to add one above every section, so the word is just as useful for removing them.
  Prompt: “Remove the eyebrows above the section titles. Keep only the one in the hero.”
- **Subhead** — The sentence or two under a headline that explains it.
  Prompt: “Write a subhead for the hero. One sentence, under 20 words, saying what the product does and who it’s for.”
- **Line clamp** — Cuts text off after a set number of lines and ends it with an ellipsis. It keeps cards the same height when titles vary in length.
  Prompt: “Clamp the card titles to 2 lines and the descriptions to 3.”
- **Balanced text** — Evens out the line lengths of a headline so the lines are roughly equal, which avoids a single word left alone on the last line. In CSS this is `text-wrap: balance`. See also Part A, Visual craft & typography (孤字抑制 / widow and orphan prevention).
  Prompt: “Use balanced text wrapping on all headlines.”

### C6. States

What people see while something loads, when there is nothing to show, or when something goes wrong. AI often skips these unless you name them.

- **Skeleton** — Grey placeholder shapes that match the layout of the content while it loads. They make the wait feel shorter and stop the page from jumping when the real content arrives. See Part B, Perceived Latency, which uses skeleton placeholders to make waits feel shorter.
  Prompt: “Replace the loading spinner with a skeleton that matches the layout of the list.”
- **Empty state** — What people see when there is nothing to show yet, such as a new account with no invoices. A good one explains what will appear here and offers a way to get started.
  Prompt: “Design an empty state for the invoices page, with a short title, one sentence and a Create invoice button.”
- **Focus ring** — The outline that shows which element is selected when moving with the keyboard. It is easy to forget, and some people cannot use the product without it. See Part A, Accessibility & inclusive design (键盘焦点可见 / `:focus-visible`).
  Prompt: “Add a visible focus ring to every button, link and input: 2px, in the brand color, with a 2px gap.”
- **Inline validation** — Checks a form as people fill it in and shows the message next to the field, instead of listing errors at the end. See also Part A, Error tolerance & feedback (早奖励晚惩罚 / reward early, punish late).
  Prompt: “Add inline validation to the form. Check each field when I leave it and show the error right below it.”
- **Progressive disclosure** — See Part A, Information architecture & navigation, and Part B. Show only what people need right now and keep the rest hidden until they ask for it. Useful when a screen or form starts to feel overwhelming.
  Prompt: “Use progressive disclosure on this form. Show the required fields and hide the rest under “Advanced options”.”
- **Optimistic UI** — See Part A, Responsiveness & motion, and Part B. The interface updates as soon as someone acts, without waiting for the server, and reverts if the request fails. Liking a post is the usual example.
  Prompt: “Make the like button optimistic. Update the heart and the count right away, and undo it if the request fails.”

### C7. Motion

Motion is hard to describe without the right words. "Make it smooth" can mean almost anything.

- **Ease-out** — Movement that starts fast and slows down toward the end. It feels quick and natural, which makes it a good default for things that appear on screen.
  Prompt: “Open the dropdown in 200ms with an ease-out. No bounce.”
- **Spring** — See Part A, Responsiveness & motion (弹簧动画 / spring physics animation). An animation that behaves like a real spring and may overshoot slightly before settling. Good for draggable elements, toggles, and interactive controls.
  Prompt: “Use a spring animation for the toggle, with very little bounce.”
  Resource: https://www.easing.dev/
- **Scroll reveal** — Elements that appear as you scroll to them, usually with a fade and a small upward move.
  Prompt: “Add a scroll reveal to each section. Fade in and move up 16px, only once. Turn it off for people who prefer reduced motion.”
- **Stagger** — Items in a group that appear one after another, with a small delay between each, instead of all at once.
  Prompt: “Stagger the cards when they appear, with 50ms between each one.”
- **Marquee** — A row of content that moves sideways in a continuous loop. Often used for customer logos or testimonials on landing pages.
  Prompt: “Turn the logo row into a slow marquee with an edge fade on both sides. Pause it on hover.”
- **Parallax** — Layers that move at different speeds while scrolling, which creates a sense of depth. It is easy to overdo, so a little goes a long way.
  Prompt: “Add a subtle parallax to the hero, with the background moving slower than the text.”
- **Crossfade** — One element fades out while another fades in, in the same spot.
  Prompt: “When I switch tabs, crossfade the content in 150ms instead of sliding it.”
- **Shared element transition** — See Part A, Responsiveness & motion (共享元素转场). An element moves from one screen to another while staying recognizably the same, such as a thumbnail that grows into the header image of the page it opens.
  Prompt: “When I open a project, use a shared element transition so the thumbnail grows into the header image.”

### Putting them together

These words are most useful in combination. Isaac's order is layout, components, appearance, states, and motion, which maps onto the categories as:

**Layout → Components → Surfaces (appearance) → States → Motion**

Example, a pricing page:

“Build a pricing page in a centered container, 1200px max. Add a segmented control to switch between monthly and yearly. Use three cards with hairline borders and a badge on the recommended one. No eyebrows. Show a skeleton while the prices load, and crossfade them when the period changes.”

If you don't know the word for something, take a screenshot and ask "What is this pattern called?", then use that word in the next prompt.

### Cheatsheet

- Layout: bento grid, masonry, full-bleed, container, split layout, zigzag layout, sticky header, floating nav
- Components: breadcrumbs, stepper, tabs, segmented control, command palette, combobox, chip, badge, kebab menu, split button
- Overlays: drawer, bottom sheet, popover, tooltip, toast, banner
- Surfaces: scrim, backdrop blur, mesh gradient, grain, hairline, elevation, dot grid, edge fade
- Text: eyebrow, subhead, line clamp, balanced text
- States: skeleton, empty state, focus ring, inline validation, progressive disclosure, optimistic UI
- Motion: ease-out, spring, scroll reveal, stagger, marquee, parallax, crossfade, shared element transition
