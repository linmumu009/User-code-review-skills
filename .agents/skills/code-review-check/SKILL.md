---
name: code-review-check
description: 只在用户要求做提交前代码审查、风险检查、review总结时触发；不要用于实现新功能。
---

按下面流程执行：
1. 先看 git diff。
2. 按 correctness、risk、maintainability 三个维度检查。
3. 输出：
   - 高风险问题
   - 一般问题
   - 可选优化项
4. 如果没有明显问题，明确说明“未发现阻塞性问题”。