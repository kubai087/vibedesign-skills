---
name: kubai-long-lists
description: 为产品里一屏放不下的内容选择合适的处理方式：折叠、分页或滚动。先看用户看完这一屏要做什么：需要逐行核对的订单、账单、日志用分页（Pages），较长的商品详情和说明用渐隐加按钮折叠（Show more），信息流和图片列表用滚动（Scroll）。同时处理小模块的页码栏吸底、折叠后露出下一板块、有页脚时自动加载两次后换成按钮、返回时回到原来的位置（Return）、刷新和分享链接后的页码、加载失败与空状态、键盘与读屏。开始前先盘点产品里的长列表并逐个给出建议，确认后再修改；内容、排序、筛选和品牌样式保持不变，数值仅供参考。网页、iOS、Android、Flutter 和 React Native 均适用。
---

# 长列表与长内容改造

《999 个小技巧，让你 Vibe 的产品更有质感》第 037 期 · @kubai087

在用户的项目里按下面的要求改造。要求以用户的口吻写成：文中的 I、me、my 指用户；写着要先问的地方，先停下来问用户再继续。

## 改造要求

Rework how the long lists and long sections in my product continue. Most end up as infinite scroll whatever they hold: rows cannot be found again, the footer runs away, and going back starts from the top. Ask one thing of each list first: what does the reader do after this screen? Checks rows, or comes back to one: Pages. Decides whether to see the rest: Show more. Just browses: Scroll.

Work only on my product, with what it already has. This is a change to my code, not a demo or a redesign:
- Keep my content, columns, sorting, filters and routes. Use my components, colours, fonts and tokens; no new dependency unless I ask.
- The values below come from a working demo. They are defaults; where my product has its own scale, use its nearest step.

0. Look first, then ask
- Find every list that can outgrow its screen, and every section long enough to push the next one out of view. For each: what it holds, how many items it usually has, whether the total is known, how it loads now, what comes after it, and where it is used (desktop, phone or both).
- Try three things on each: open an item far down and go back, reload halfway, and reach the footer.
- Report one row per list: where it is, how it continues now, what you suggest and why, and the faults you found.
- Then ask me, one at a time, with the recommended answer marked: 1. Which lists to change. 2. Which faults to fix. 3. For lists that need the server to change (a cursor, a total), whether I want that too. Change only what I approve.

1. Which one where
- Pages: orders, invoices, logs, members, anything checked row by row, compared, or sent to someone as "page 3". A row keeps its place while the list does not change.
- Show more, folding one long section: details, specifications or a long text with other sections after it.
- Show more, adding to a list: a short list, or a list with something after it that people need. The reader decides whether to go on.
- Scroll: feeds and galleries with no particular item to find. On a phone, scrolling is the default; use page numbers there only when people really work by page.
- Pages do not replace finding. If people look for one item, give the list search, filters and sorting first.
- One list uses one way. If everything fits in about one and a half screens, show it all.

2. Pages
- A small module inside a page, shorter than the screen: the page bar is a fixed strip along the module's bottom edge, the rows scroll above it and end at its top line, and a scrollbar shows there is more. The strip does not float over the rows.
- A list that is the whole page: the bar comes at the end of the list, and the page scrolls.
- Show the range and the total ("51-75 of 238"), previous, next and numbers. Keep the same number of places on every page (1 2 3 4 5 ... 10), so no button moves from under the pointer. Current page: one clear fill.
- 25 rows a page by default. On a desktop, number cells are 26-28px in a strip 40-44px high; on a touch screen, every target is at least 44px.
- The bar has its space from the first frame. Its contents may fade in (360ms) once the total is known; nothing shifts.
- A new page starts at the top of the list. Keep the old rows in place, dimmed, until the new ones arrive; never show an empty box. If a slower, older answer arrives late, ignore it.
- Page, page size, filters and sorting live in the URL, so a reload, a shared link and the browser's Back button all return to the same page. Where new rows arrive at the top, that page holds other rows tomorrow: give shared links a fixed end point too, such as the newest id or a time. A new filter goes back to page 1; a page past the end goes to the last one.
- Give the sorting a tie-breaker, such as the id, so rows with equal values keep one order. When rows are added while someone pages, counting from the top repeats or skips some: use the fixed end point, or a cursor. With a cursor, or when the total is unknown or costly to count, show only previous and next.
- "Select all" says what it covers: first the 25 on this page, then offer "Select all 238". Keep the selection when the page changes, and show its count.

3. Show more: fold a long section
- Fold at a height that leaves the start of the next section in view on a common phone. In the demo 304px stay open, with a 72px fade at the end. Fade the content itself with a mask, so it works on any background. Do not cut a line of text or a row in half where it is still readable.
- This tells more than an accordion, which leaves only titles. Keep an accordion for parts people pick from, such as questions and answers.
- The button sits right under the fold, spans the section, and names what it opens ("Show all details").
- Never fold what a decision depends on: fees, limits, warnings, allergens, cancellation terms. Do not fold when only two or three lines would be hidden.
- Open by animating the height, 640ms on cubic-bezier(0.32, 0.72, 0, 1), while the fade clears. The button becomes "Show less" below the content; folding again brings the reader back to where they opened it.
- The full text stays in the page. Links and fields in the hidden part take no keyboard focus until it is open.

4. Show more: add to a list
- The button says how many will come ("Show 24 more"), or only "Show more" if that is not known.
- New items are added below; nothing above them moves. While loading, the button keeps its size and says so, and a second press does nothing.
- At the end, the button goes and a short line says that is all.

5. Scroll
- Ask for the next batch before the reader gets there: about 500px, or half a screen, ahead. One request at a time; drop items that are already in the list.
- If there is a footer, or anything else below the feed, load by itself twice at most, then stop at a button. The footer must stay reachable. Only a feed with nothing below it may run on.
- Reserve each picture's space from its width and height before it loads, so nothing jumps.
- New items at the top while someone is reading: show "3 new posts" and wait for a tap. Never insert them and push the page.
- When a feed grows to several hundred items, draw only the ones near the screen, without changing the scroll height.

6. Coming back
- Opening an item and going back returns to the same spot, with the same items loaded, filters and page. This holds for all three ways, on the browser's Back button, my own back button and the system's back gesture.
- Keep the list alive under the detail, or save what was loaded, the scroll position and the opened item, and restore them before the first frame. No visible jump, and no replay of the loading.
- If that item is gone, stop at its neighbour. If an answer from the server is old, show it first and refresh quietly in place.

7. When something goes wrong
- A failed load keeps everything already on screen and shows one line with "Try again" where the next items would be. Do not retry forever by scrolling.
- Empty, no match for the filter, and the end of the list are three different messages.
- Offline: keep what is there, and say so once.

8. Access
- The page bar is a nav landmark with a name; the current number has aria-current="page"; previous and next have names, and are disabled at the ends.
- The fold button has aria-expanded. After "Show more" adds items, focus goes to the first new one; say "24 more loaded" in a polite live region.
- A module that scrolls by itself can be reached and scrolled by keyboard, and has a name.
- Reduced motion: no height animation or smooth scrolling.

9. How to build it, by platform
These are suggestions; check them against my stack and versions.
- Web: IntersectionObserver with a rootMargin for loading ahead; the History API for the page and filters; aspect-ratio against jumps, and overflow-anchor where it exists (check Safari, and correct the scroll position yourself there); content-visibility or the virtual list I already have.
- iOS: List or LazyVStack with the scroll position kept in state. Android: Paging 3 with LazyColumn and rememberLazyListState. Flutter: ListView.builder with a PageStorageKey. React Native: FlatList with onEndReached.

10. Check, and show me the result
Go through these with an empty list, one item, exactly one page, and thousands, at 1440 and 390px wide:
- Go to page 4, reload, copy the link into a new window: the same rows, if none were added.
- Open an item far down and go back, three times in a row: the same spot, with the same items loaded.
- In a small module, the last row ends above the page bar, and the bar stays while the rows scroll.
- With the section folded on a phone, the next section can be seen.
- Reach the footer and press a link in it.
- A slow network, a failed request, fast repeated presses, a filter changed while loading.
- Keyboard only, a screen reader, reduced motion.
Give me one table: what was wrong, what you changed, where. List anything you left alone and why.
