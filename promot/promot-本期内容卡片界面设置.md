# AI 改造提示词：Header 标语"归零重启 · 自我革命 · 不忘初心"滚动效果

> 本提示词用于让 AI 在**已做好的 `index -便签风.html` 上直接修改**，
> 给 header 区域 Logo 旁的标语（`.logo-slogan`，文案："归零重启 · 自我革命 · 不忘初心"）
> 增加**单条横向滚动**效果。请将下方代码块内容整段复制粘贴给 AI 即可。

---

## 提示词正文（直接复制使用）

```
请给当前页面（index -便签风.html）的 header 区域 Logo 旁的一句标语
增加一个单条横向滚动效果，需求如下：

【目标元素】
HTML 结构（位于 <header class="header"> 内的 <a class="logo"> 内）：

    <span class="logo-slogan">归零重启 · 自我革命 · 不忘初心</span>

- 当前样式：display:block，font-size:10px，font-weight:500，
  letter-spacing:3px，color:#7f8c8d（灰色），margin-top:2px。
- 该元素位于 header 顶部 logo 右侧，与"信息化改革先锋号"主标题垂直排列。
- 在 ≤640px 移动端，header-nav 被隐藏，但 .logo-slogan 仍可见。

【字体颜色（重要 · 必须修改）】
把 .logo-slogan 的字体颜色从当前的 #7f8c8d（灰色）改为
**与 header 中"先锋号"三个字完全相同的颜色**。

参考样式（位于 :root 变量块下方）：
    .logo h1{font-size:17px;font-weight:800;letter-spacing:1px;color:var(--text)}
    .logo h1 span{color:var(--blue)}     /* ← "先锋号"就是这个颜色 */

因此 .logo-slogan 应该改用 var(--blue)，即与"先锋号"保持一致，
形成同色系呼应，而不是当前的灰色。

修改方式：将 .logo-slogan 样式里的 color:#7f8c8d 改为 color:var(--blue)。

【滚动行为（严格按此描述）】
内容**只有一条**标语（不要双份拼接、不要复制多份），完整文案为：

    归零重启 · 自我革命 · 不忘初心

滚动流程（无缝循环）：

1. 初始状态：标语从**右侧外**开始进入，慢慢向左滚动。
2. 当整条标语全部展示出来后，**停留 2 秒**（此时整段文字完整可见）。
3. 停留结束后，继续向左匀速滚动。
4. 当"归零重启 · "全部进入左侧消失后（即被左侧裁剪边界完全隐藏），
   立刻从**右侧开始重新出现**。
5. 重复步骤 1~4，无限循环。

【关键约束】
- 不要双份拼接文字（不允许出现两份"归零重启 · 自我革命 · 不忘初心"）；
- 不要做"瞬间跳回起点"的硬切，必须是从右侧平滑进入；
- 滚动是匀速的（linear），不要 ease-in / ease-out；
- 滚动速度要"克制"，整段滚动的"动起来"时间大约 12~16 秒，
  "停留 2 秒"是独立的一段；
- 鼠标悬停在标语上时暂停滚动；
- 整体节奏：滚动（约 12~16s）+ 停留（2s）= 一个完整周期约 14~18s。

【技术要求】
- 仅修改 CSS 和必要的 HTML 结构，不动 JS（如必须可用极简 JS 控制节奏）；
- 用 @keyframes 实现，建议用百分比关键帧把"停留 2 秒"编码进动画里
  （例如：0% 从右侧外；一部分% 滚到完全显示；停顿 2s；继续滚动；100% 完全消失）；
- 父容器 overflow:hidden；
- 不要影响 logo 主标题的布局与字号；
- 移动端（≤640px）保持可读，字号可适当缩小到 9px 但不要隐藏；
- 颜色**必须**改为 var(--blue)（与"先锋号"同色），不要再保留灰色 #7f8c8d；
- 字距 letter-spacing 保留 3px，不要破坏排版。

【保留不动】
- header 的高度（60px）、logo 图标、主标题"信息化改革先锋号"、导航栏、订阅按钮；
- 整个页面其他区域（Hero / 矩阵 / 轮播 / 文章页 / footer）；
- 所有 JS 交互逻辑（除非你判断极简 JS 更合适，且只新增不删除现有 JS）；
- top-bar 与 footer 中也存在的同句标语（.footer-slogan）—— 只改 .logo-slogan，
  不要顺手改 .footer-slogan。

【最终交付】
直接修改当前的 index -便签风.html，把改动保存回原文件，**不要新建文件**，
也不要新建 index-标语滚动效果.html。改完后告诉我具体改了哪几行即可。
```

---

## 给 AI 沟通时的 5 个技巧

1. **精确定位元素**：用 CSS 类名（`.logo-slogan`）+ HTML 结构片段，
   让 AI 一眼找到目标，不至于改错。
2. **给出当前样式**：AI 改版时最容易覆盖现有 CSS，明确告知当前字号、
   颜色、字距，避免风格跑偏。
3. **强调"内容不要双份拼接"**：防止 AI 用通用跑马灯模板拼接双份文本，
   写出"两条标语在跑"的奇怪效果。
4. **把节奏量化为秒数**：滚动 ~14s + 停留 2s = 周期约 16s，
   AI 才知道动多快。
5. **划清"保留不动"边界**：header 高度、logo 主标题、footer 同句标语等
   不要顺手改，否则会破坏整体。

---

## 关键 CSS 思路（供 AI 落地参考）

```css
/* 父容器：可视窗口 */
.logo-slogan-marquee{
  display:block;overflow:hidden;max-width:100%;margin-top:2px;
}
/* 移动的标语：宽度由内容撑开 */
.logo-slogan-track{
  display:inline-block;white-space:nowrap;
  padding-left:100%;            /* 起点在容器右侧外 */
  animation:logoMarquee 16s linear infinite;
}
.logo-slogan-marquee:hover .logo-slogan-track{animation-play-state:paused}
/* .logo-slogan 颜色已改为 var(--blue)，与"先锋号"同色 */
@keyframes logoMarquee{
  0%   { transform:translateX(0); }                /* 起点：右侧外 */
  /* 假设整段滚动用 12.5s，停 2s，停在最左端可见位置，
     那么停在 0%~12.5% 区间，停在 12.5%~25% 区间不可见，
     整个周期 16s => 100% = 16s */
  78%  { transform:translateX(-100%); }            /* 已滚到完全消失在左侧 */
  100% { transform:translateX(-100%); }            /* 等待 2s 期间不动 */
}
```

> 注意：上方关键帧的具体百分比需要 AI 按"内容宽度 / 容器宽度"
> 计算后调整。例如内容 280px、容器 220px，则位移需要约 280px 才完全消失。
> AI 应该根据实际宽度比例调整 `padding-left` 与 `transform`。

---

## 验收 Checklist

- [ ] header logo 旁标语开始横向滚动（单条，无双份拼接）
- [ ] 整条标语完整展示后会停留约 2 秒
- [ ] 停留结束后继续匀速向左滚动
- [ ] 当"归零重启 · "完全进入左侧消失后，从右侧重新平滑出现
- [ ] 整个周期约 14~18s（滚动 + 停留 2s）
- [ ] 鼠标悬停时滚动暂停
- [ ] 移动端（≤640px）仍可读，未被隐藏
- [ ] 文字颜色已改为 var(--blue)，与"先锋号"同色（不再是灰色 #7f8c8d）
- [ ] logo 主标题"信息化改革先锋号"未受影响
- [ ] header 高度 60px 未变
- [ ] footer 中的同句标语（.footer-slogan）未受影响
- [ ] 所有交互（点击、跳转、灯箱、轮播）正常