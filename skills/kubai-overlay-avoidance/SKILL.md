---
name: kubai-overlay-avoidance
description: 检查产品里已有的菜单、提示、弹窗和 Toast 组件，找出它们在视窗边缘、长列表底部、吸顶导航下和底部固定栏上方被裁切或遮挡的地方，在组件里修复：先划定可用范围（视窗四边内缩 16px，页面内再扣掉吸顶导航和底部固定栏）；菜单放不下就翻转，太高就限高滚动，光标在菜单外滚动时关闭；长弹窗限高，标题栏和按钮栏常驻，内容常常很长时建议改用抽屉；提示贴边时换向或平移，带箭头的按 8 个方位选择，跟随光标的提示往回 24px 才换回；Toast 停在底部栏上方。先列出表格和建议，由你决定改哪些，再按你用的组件库（Floating UI 等）或自己的定位逻辑实现（flip, shift, collision, viewport, sticky header, dialog max-height, drawer）。
---

# 浮层避让的定位规则

《999 个小技巧，让你 Vibe 的产品更有质感》第 026 期 · @kubai087

在用户的项目里按下面的要求改造。要求以用户的口吻写成：文中的 I、me、my 指用户；写着要先问的地方，先停下来问用户再继续。

## 改造要求

Check the overlay components my product already has (menus and dropdowns, popovers, tooltips, toasts and dialogs), find where each one breaks at the extremes (by an edge of the window, low on a long page, under a sticky header, above a fixed bottom bar, with long content), and fix the cause in the component, so every place that uses it gets the fix. Diagnose first, and change only what I approve. Work inside my code and components, and do not add a dependency without asking. Every value below is a default to start from.

0. Diagnose
- List each overlay component, where it is defined (my own, or a library: Floating UI, Radix, MUI, Ant Design), and how it is placed today: preferred side, offset, whether it flips, shifts or caps its height, what it measures against, whether it is rendered in a portal, and when it places itself again.
- Find what stays fixed on screen (sticky headers, bottom bars) and any clipping or scrolling container between an overlay and the window.
- Find the places where each one fails: the last rows of a long list, the right end of a header, inside a scrolling panel, a dialog with its longest content. Trace each failure to its cause in the component, not to the page it shows up on.

1. The room
- Every overlay stays inside the window less 16px on each side. In the page, also less the sticky header and any fixed bottom bar; modal layers cover the bars. Render overlays in a portal.
- Place it again on open, on scroll, on resize and when its own size changes, not once only.

2. Menus and dropdowns
- 8px from the trigger. When the preferred side has no room, flip to the other side, then shift along it into the room.
- When it is still too tall, cap it to the room and let it scroll inside.
- When the page scrolls while the pointer is outside the menu, fade it out and close it.
- With Floating UI: offset(8), flip, shift and size with padding 16, and autoUpdate.

3. Dialogs
- No taller than the window less 16px. The title bar and the button bar stay put; only the content between them scrolls, with a 1px line where it passes under them.
- Where the content is often long, suggest a side drawer on desktop and a full-width bottom sheet on phones, and ask me before changing.

4. Tooltips
- By an edge, flip to the opposite side or shift along it; the arrow keeps pointing at the trigger.
- With an arrow, choose among 8 placements (above, below, left, right and the four corners) by the room on each side.
- A tooltip that follows the pointer sits clear of the cursor, moves to its other side by an edge, and comes back only once the pointer is 24px further in.

5. Fixed bars
- No overlay, tooltips above all, covers a sticky header or a bottom bar. Toasts sit 16px above the bottom bar. An overlay whose trigger scrolls under the header hides with it.

6. Report and check
- Before changing anything, give me one table, one row per component: | Component | Used in | Today | Cases that fail | Cause | Fix | Values |. Ask me which rows to change.
- Afterwards, go back to every failing case and check that it opens whole, inside the room.
