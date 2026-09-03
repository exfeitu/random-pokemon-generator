# On-Page SEO 优化计划

## Goal
依据用户提供的体检报告，优化页面的 Title、Meta Description、H1、正文与站内链接，使页面更自然地聚焦关键词 `pokemon generator random`，并修复全部失败项。

## Current Phase
Complete

## Phases

### Phase 1: 审核当前实现
**Status:** complete
- [x] 定位 SEO 元信息、标题、正文和链接结构
- [x] 核对报告与源码之间的差异

### Phase 2: 实施文案与内链优化
**Status:** complete
- [x] 改写 Title、Meta Description、H1 与重点正文
- [x] 增加自然、有用途的站内链接
- [x] 保持页面功能和可读性

### Phase 3: 验证与交付
**Status:** complete
- [x] 检查 HTML 语法与链接目标
- [x] 复核关键词覆盖、长度与避免堆砌
- [x] 汇总逐项修改方案与文件位置

## Next Step
已完成，可向用户交付修改摘要与验证结果。

## Decisions Made
| Decision | Rationale |
|---|---|
| 直接修改现有静态页 | 用户要求修复问题，且仓库为单页静态站点 |
| 将目标短语按自然语序及其语义变体覆盖 | `pokemon generator random` 本身不符合自然英语表达，机械重复会损害文案质量 |
| 使用同页章节导航修复 0 内链 | 当前站点只有一个页面，锚点链接能提供真实导航价值，且不会制造低质量或不存在的子页面 |

## Errors Encountered
| Error | Attempt | Resolution |
|---|---|---|
| 首次规划文件补丁同时删除并新增同一路径，校验失败 | 1 | 改为原位更新文件 |
| PowerShell 中复合 `rg` 正则因双引号转义失效 | 1 | 改用多个固定字符串模式 |
