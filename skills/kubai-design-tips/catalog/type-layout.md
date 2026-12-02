# Type and layout

## 007 Type switches (rule)

- Also called: 中英文排版的CSS设置, 中英文排版
- Applies: Text-heavy web pages: sites, blogs, landing pages, docs, any mixed Chinese and English text.
- Signals: No text-wrap: balance or pretty; numbers in tables or counters without tabular-nums; no lang on <html>; Chinese paragraphs without justify or line-break rules.
- Skip: Native apps (the rules are CSS).
- Demo: https://vibedesign.tips/007-type-switches/
- Text: tips/007-type-switches.md (4.6k characters)

## 008 Wiki layout (rule)

- Also called: 兼顾PC和移动端的Wiki布局, Wiki 布局, 帮助中心布局
- Applies: Docs, wikis and help centers on desktop and mobile.
- Signals: A docs layout with a sidebar and a table of contents; Docusaurus, VitePress, Nextra, Mintlify, Starlight; a sidebar that scrolls away with the page.
- Skip: Products without a docs or help section.
- Demo: https://vibedesign.tips/008-wiki-layout/
- Text: tips/008-wiki-layout.md (4.3k characters)

## 028 Layout shift (rule)

- Also called: 消除界面里的布局偏移, 界面跳动, 布局偏移, 布局抖动, 页面跳动, 累积布局偏移, 内容跳动, 元素移位, 加载跳动
- Applies: Anything that changes size or appears after it is first shown: images, video, embeds and ad slots; lists, cards, feeds and search results that load; buttons and toggles whose label changes; form errors, hints and counters; updating numbers, badges, timers and progress; tabs, filters and navigation marked by weight; banners, toasts and sticky headers in the flow; web fonts; scrollbars and scroll locking; hover and focus styles.
- Signals: img or video without width and height or aspect-ratio; image boxes with no size until loaded; skeletons that differ in size from the content; buttons that swap their text or add a spinner beside it, so their width jumps; error messages rendered only when present; numbers without tabular-nums; tabs or nav items that turn bold when chosen; hover or focus styles that add borders or padding; banners or notices inserted at the top of the page; @font-face without size-adjust or a matched fallback; body overflow hidden for dialogs without scrollbar-gutter; content that differs between server and client render.
- Skip: Static pages where nothing loads or changes after the first paint.
- Demo: https://vibedesign.tips/028-layout-shift/
- Text: tips/028-layout-shift.md (10.2k characters)
