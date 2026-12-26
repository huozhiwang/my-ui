# my-ui 使用手册 / How-to guide

[中文指南](#中文指南) | [English guide](#english-guide)

本手册说明如何使用 `my-ui`（[SKILL.md](./SKILL.md)）和个人偏好文件（[references/taste.md](./references/taste.md)）完成三类常见任务。

This guide covers three tasks using `my-ui` ([SKILL.md](./SKILL.md)) and your preference file ([references/taste.md](./references/taste.md)).

## 中文指南

### 新建 UI 并联动 Prototype 与 Feature

按下面步骤生成可对比的临时原型，确认方向后再进入正式开发。

1. 在 `/poteto-mode` 对话中点名使用 `my-ui` 和目标页面。
2. 确认代理先读取 [references/taste.md](./references/taste.md)。当风格参考与硬约束冲突时，以 `Hard constraints`、`Pet peeves` 和 `Learned rules` 为准。
3. 让代理按 [prototype.md](../poteto-mode/playbooks/prototype.md) 在独立临时目录中创建 2 到 3 个可点击的原生 HTML、CSS 和 JS 方案，不要修改正式代码。所有方案共用一个顶部切换栏，支持按钮和数字键 `1`、`2`、`3` 切换。
4. 检查代理在浏览器中对每个方案完成以下四项验证：
   - **操作层级与安全。** 每个视口、卡片或弹窗最多 1 个主按钮，确认按钮放右下角，取消按钮在其左侧。破坏性操作与主按钮分开。可逆删除使用立即执行加撤销条，不可逆删除使用二次确认弹窗，按钮文案写明具体动词和名词，禁止使用模糊的 "确定" 或 "OK"。
   - **键盘与交互态。** 核心流程支持键盘操作，`Tab` 顺序与视觉顺序一致，`Enter` 提交，`Esc` 取消或关闭。每个可点击元素都要定义 `default`、`hover`、`active`、`focus-visible` 和 `disabled` 状态。
   - **异步数据五态。** 切换栏包含 `default`、`loading`（骨架屏，不用全屏转圈）、`empty`（简短说明加下一步按钮）、`error`（具体原因加重试按钮）和 `success`（不阻断操作的 Toast）。
   - **硬约束审查。** 对照 [references/taste.md](./references/taste.md) 的 `Hard constraints` 和 `Anti-patterns` 检查 4px 网格、字号层级、等宽数字、中性色占比、对比度、双通道状态、真实 `<label>` 和截断文本的 `title`。
5. 查看各方案对比、可用性检查结果、取舍、临时目录路径和推荐方案。确认原型仅用于一次性决策。
6. 选定方案后，把所选方案和约束交给 [feature.md](../poteto-mode/playbooks/feature.md) 进行正式代码实现。

可直接复制的 prompt：

```text
/poteto-mode 用 my-ui 给 <页面或功能名> 先出 3 个可点击的原生 HTML、CSS、JS 原型。放到独立临时目录，共用一个支持 1、2、3 键切换的顶部栏，不要改正式代码。跑完按钮层级与破坏性保护、键盘与五种交互态、异步五态和 references/taste.md 硬约束检查后，给我对比、临时路径和推荐方案。等我选定方向后再按 Feature 剧本正式实现。
```

### 优化已有 UI

[SKILL.md](./SKILL.md) 默认按新建界面编写，不会自动保留原布局。优化现有页面时，需要在 prompt 里明确把 "原布局清洗版" 设为方案 1。

1. 在 `/poteto-mode` 中指定待优化的页面路径或范围，要求先不修改正式代码。
2. 要求代理先读 [references/taste.md](./references/taste.md)，诊断当前页面的硬约束违规项和可用性问题。
3. 要求代理按 [prototype.md](../poteto-mode/playbooks/prototype.md) 在独立临时目录中构建 3 个方案：方案 1 保留现有布局并修复间距、字号、对比度、按钮层级和异步五态；方案 2 和方案 3 尝试结构改版（例如拆分为标签页、把低频操作收进溢出菜单或使用侧边抽屉）。
4. 确认每个方案都通过 `SKILL.md` 第 3 步的四项验证，再使用顶部切换栏对比 "微调原版" 和 "结构改版"。
5. 选定方向后，把结论交给 [feature.md](../poteto-mode/playbooks/feature.md) 修改正式代码。

可直接复制的 prompt：

```text
/poteto-mode 用 my-ui 优化 <现有页面路径或名称>。先读取 references/taste.md 并不要修改正式代码，在独立临时目录做出 3 个共用顶部切换栏（支持 1、2、3 键）的 HTML、CSS、JS 方案：方案 1 保留现有布局，仅修复 4px 网格、字号层级、对比度、按钮层级和异步五态；方案 2 和方案 3 做结构改版。完成四项可用性检查后给我对比和推荐，等我选定方向后再按 Feature 剧本改正式代码。
```

### 用 `/reflect` 和 Eval 更新 `taste.md`

需要调整全局密度或初始偏好时，直接编辑 [references/taste.md](./references/taste.md) 中的 `Default`（可选 `紧凑`、`适中`、`留白`）或 `Pet peeves`。需要沉淀对话中的纠正并验证效果时，按下面步骤操作。

1. 在你纠正过布局、交互或文案的 UI 会话结束后，运行 `/reflect`（[reflect](../reflect/SKILL.md)）。
2. 审查提案，只批准六个月后仍成立且会改变后续行为的规则。可由 linter 或组件库自动检查的规则不要写入文档。
3. 确认新规则按 `- [<area>] <concrete, testable rule>.` 格式追加到 [references/taste.md](./references/taste.md) 的 `Learned rules` 中。允许的 `area` 为 `layout`、`interaction`、`keyboard`、`states`、`visual` 和 `copy`。
4. 规则更新后，运行 `/poteto-mode` 的 Eval 剧本（[eval.md](../poteto-mode/playbooks/eval.md)），在真实页面上盲评启用 `my-ui` 与未启用 `my-ui` 的输出差距。

可直接复制的 prompt：

```text
/reflect 回顾本次 UI 会话中我纠正过的布局、交互、键盘或文案问题，把长期有效且可验证的规则按 `- [<area>] <concrete, testable rule>.` 格式提案追加到 ~/.gemini/config/skills/my-ui/references/taste.md 的 Learned rules。先给我看提案，等我批准后再写入。

规则写入后，执行评估：
/poteto-mode run the eval playbook on my `my-ui` skill. Compare a clean task with `my-ui` enabled vs without it on <真实页面名称>, and grade against button placement, state coverage, and adherence to `references/taste.md`.
```

## English guide

### Build a new UI with Prototype and Feature

Follow these steps to compare throwaway prototypes before writing production code.

1. Invoke `/poteto-mode`, name `my-ui`, and describe the target screen or component.
2. Confirm that the agent reads [references/taste.md](./references/taste.md) first. Entries under `Hard constraints`, `Pet peeves`, and `Learned rules` override `Style anchors` when they conflict.
3. Have the agent follow [prototype.md](../poteto-mode/playbooks/prototype.md) to build 2 to 3 clickable vanilla HTML, CSS, and JS variants in an isolated scratch directory without editing production files. Put all variants behind one labeled switcher bar that responds to number keys `1`, `2`, and `3`.
4. Confirm that the agent verifies every variant in a browser against these four gates:
   - **Action hierarchy and safety.** Keep at most 1 primary button per viewport, card, or dialog, placed per [references/taste.md](./references/taste.md). Separate destructive actions from primary actions. Use immediate execution with an undo bar for reversible deletions. Use a confirmation dialog for irreversible deletions, and label the confirm button with a specific verb and noun instead of "确定" or "OK".
   - **Keyboard and interactive states.** Support core flows from the keyboard. Match `Tab` order to visual order, submit with `Enter`, and cancel or close with `Esc`. Define `default`, `hover`, `active`, `focus-visible`, and `disabled` styles on every clickable element.
   - **Async data states.** Provide a state toggle covering `default`, `loading` with a skeleton instead of a full-screen spinner, `empty` with a short explanation and next-step CTA, `error` with the specific cause and a retry button, and `success` with a non-blocking toast.
   - **Constraint audit.** Check each variant against `Hard constraints` and `Anti-patterns` in [references/taste.md](./references/taste.md), including the `4px` grid, 4 font-size levels, `tabular-nums`, neutral palette balance, WCAG AA contrast, dual-channel status indicators, real `<label>` elements, and `title` attributes on truncated text.
5. Review the variants, usability check results, tradeoffs, scratch path, and recommendation. Treat the prototype as throwaway.
6. After you select a direction, hand the chosen variant and taste constraints to [feature.md](../poteto-mode/playbooks/feature.md) for production implementation.

Copy-paste prompt:

```text
/poteto-mode Use my-ui to build 3 clickable vanilla HTML, CSS, and JS prototypes for <screen or feature name>. Put them in an isolated scratch directory behind one switcher bar with 1, 2, and 3 key shortcuts, and do not edit production files. Run the action hierarchy and safety check, keyboard and interactive states check, 5 async states check, and references/taste.md constraint audit. Show me the comparison, scratch path, and recommendation. Wait for my pick before implementing with the Feature playbook.
```

### Optimize an existing UI

[SKILL.md](./SKILL.md) targets new screens by default and does not automatically preserve the current layout. Tell the agent to use a cleaned-up version of the current layout as Variant 1.

1. In `/poteto-mode`, specify the existing screen path or scope and instruct the agent not to edit production files yet.
2. Have the agent read [references/taste.md](./references/taste.md) and list current violations of the hard constraints and usability gates.
3. Have the agent follow [prototype.md](../poteto-mode/playbooks/prototype.md) to create 3 variants in an isolated scratch directory. Keep Variant 1 as the existing layout with fixes for spacing, typography, contrast, button hierarchy, and the 5 async states. Use Variants 2 and 3 to test structural changes such as tabs, overflow menus, or slide-over drawers.
4. Confirm that all 3 variants pass the four gates in Step 3 of [SKILL.md](./SKILL.md), then compare the cleaned-up baseline against the structural redesigns in the switcher bar.
5. After you choose a direction, hand it to [feature.md](../poteto-mode/playbooks/feature.md) to update production code.

Copy-paste prompt:

```text
/poteto-mode Use my-ui to optimize <existing screen path or name>. Read references/taste.md first and do not edit production files. Build 3 clickable HTML, CSS, and JS variants in an isolated scratch directory behind one switcher bar with 1, 2, and 3 key shortcuts. Make Variant 1 a cleaned-up version of the current layout that fixes the 4px grid, typography levels, contrast, button hierarchy, and 5 async states. Make Variants 2 and 3 structural redesigns. Run all four usability checks, show the comparison and recommendation, and wait for my pick before updating production code with the Feature playbook.
```

### Update `taste.md` with `/reflect` and Eval

Edit `Default` density (`紧凑`, `适中`, or `留白`) or `Pet peeves` directly in [references/taste.md](./references/taste.md) when you want to change global defaults. To capture session corrections and verify them, follow these steps.

1. After a UI session where you corrected layout, interaction, or copy choices, run `/reflect` ([reflect](../reflect/SKILL.md)).
2. Review the proposals and approve only rules that will still hold in six months and change what an agent builds. Move rules that a linter or component library can enforce out of prose.
3. Confirm that approved entries append to `Learned rules` in [references/taste.md](./references/taste.md) using the format `- [<area>] <concrete, testable rule>.`. Allowed areas are `layout`, `interaction`, `keyboard`, `states`, `visual`, and `copy`.
4. After changing rules, run `/poteto-mode` with the Eval playbook ([eval.md](../poteto-mode/playbooks/eval.md)) to blind-compare `my-ui` against a baseline on a real page.

Copy-paste prompt:

```text
/reflect Review the layout, interaction, keyboard, and copy corrections from this UI session. Propose durable, testable entries for Learned rules in ~/.gemini/config/skills/my-ui/references/taste.md using `- [<area>] <concrete, testable rule>.`. Wait for my approval before editing the file.

After updating the file, run an evaluation:
/poteto-mode run the eval playbook on my `my-ui` skill. Compare a clean task with `my-ui` enabled vs without it on <real screen name>, and grade against button placement, state coverage, and adherence to `references/taste.md`.
```
