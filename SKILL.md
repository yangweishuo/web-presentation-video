---
name: web-presentation-video
description: 全自动知识讲解视频生成（双产线）。长视频产线：输入GitHub热门开源项目URL/主题→深度解析→≥12页幻灯片→≥3分钟视频。抖音短视频产线：≤90秒/9:16竖版/3:4封面/抖音专项审核。品牌风格库+UI-UX引擎+设计审核员+Supertonic配音+ECC引擎+Harness记忆。触发词："制作知识视频"、"生成讲解视频"、"抖音短视频"、"抖音科普"、"深度解读源码"、"开源项目解读"、"UI设计审核"、"品牌风格"、"竖版视频"。
version: "6.8"
disable: false
---

# Web Presentation Video v6.9 - 全自动知识讲解视频（抖音短视频产线+3:4封面+60秒-6分钟时长约束）

输入知识内容，**一键生成**带网页演示的专业讲解视频（1920×1080 MP4）或抖音短视频（1080×1920 MP4，≤90秒）。

★ v6.8 新增：抖音短视频独立产线（≤90秒/9:16竖版/3:4封面）、双封面系统、抖音专项内容审核、精简深度解析、抖音爆款标题优化器。

## v6.0 新增：GitHub Showcase 主题 + 28种转场效果

### 新增主题：github-showcase

基于 GitHub 项目展示页风格的深色科技卡片主题，特点：
- 深蓝渐变背景 (#0f172a → #1e3a5f)
- 青色强调色 (#22d3ee) + 灰蓝正文 (#94a3b8)
- grid 网格背景图案
- 适合技术项目介绍、开源项目展示

```bash
python scripts/auto_knowledge_video.py --script tutorial.json --style github-showcase
```

### 转场效果扩展：10种 → 28种

新增 18 种 ffmpeg xfade 转场效果：

| 类别 | 效果 | 持续时间 |
|------|------|----------|
| 擦除 | `wipeleft` / `wiperight` / `wipeup` / `wipedown` | 0.5s |
| 压缩 | `squeezeleft` / `squeezeright` / `squeezeup` / `squeezedown` | 0.5s |
| 缩放 | `zoomin` / `zoomout` | 0.6s |
| 颜色淡入 | `fadeblack` / `fadewhite` | 0.7s |
| 平滑方向 | `smoothleft` / `smoothright` / `smoothup` / `smoothdown` | 0.5s |
| 特效 | `irisbox` / `hblur` / `pixelize` | 0.6-0.8s |

```bash
# 使用新转场效果
python scripts/auto_knowledge_video.py --script tutorial.json --transition zoomin
python scripts/auto_knowledge_video.py --script tutorial.json --transition fadeblack
python scripts/auto_knowledge_video.py --script tutorial.json --transition hblur
```

### Reveal.js Pipeline 同步更新

`reveal_pipeline.py` 同步新增 github-showcase 主题映射和完整自定义CSS（tag-pill/stat-row/command-row/author-bar 组件样式）。

---

## v6.1 新增：视频优化规则 + 内容审核规则

基于大量AI生成视频的创作反馈，v6.1 新增两大规则体系：

### 视频优化规则
整合多维度创作建议，覆盖画面表现力、视觉呈现、信息呈现、讲解方式四大类，帮助生成更高质量的知识讲解视频。

### 内容审核规则
基于平台合规要求，明确内容审核红线：禁止引导第三方交易、禁止引导下载第三方应用等。

详见下方「视频优化规则」和「内容审核规则」章节。

---
## v6.3 新增：Supertonic配音字幕 + superpowers执行器 + agentmemory记忆 + Obsidian图谱

### 核心变化一览

| 模块 | v6.2 | v6.3 |
|------|-------|-------|
| 配音字幕 | edge-tts | ✅ **Supertonic**（高质量语音+精确字幕对齐） |
| 执行器 | 直接Python调用 | ✅ **superpowers**（技能编排执行器） |
| 记忆系统 | 无/evolution数据库 | ✅ **agentmemory**（本地文件夹记忆库+上下文管理） |
| 关系图谱 | 无 | ✅ **Obsidian**（模块间关系图谱+成长路线） |
| 自主学习 | 仅evolution模块 | ✅ **所有模块**（每模块具备自主成长/进化能力） |
| 视频封面 | 无 | ✅ **自动生成**（封面图片+标题设计） |
| 输入源 | 主题/文档 | ✅ **+URL项目地址**（自动爬取GitHub项目） |

### v6.3 工作流程概览

```
[输入：主题/文档/URL]
    ↓
[记忆检索：agentmemory]
    ├─ 检索相关历史项目/选题/反馈
    ├─ 加载用户偏好和风格记忆
    ↓
[选题生成 + 用户视角评分]  ← v6.2 已有
    ↓
[脚本生成（减少AI味）]
    ↓
[HTML幻灯片生成]
    ↓
[Supertonic：配音+字幕同步生成]
    ↓
[封面自动生成]
    ↓
[视频合成（superpowers执行器编排）]
    ↓
[记忆写入：agentmemory]
    ├─ 记录本次生成结果
    ├─ Obsidian图谱更新
    └─ 所有模块自主学习本次经验
```

## v6.5 新增：Harness 大脑记忆架构（记忆系统重构）

### 核心公式

> **Agent = Model + Harness**
> 模型提供智能，Harness 让智能变得有用。模型决定了 Agent 能力的下限，Harness 决定了 Agent 能力的上限。

### 重构内容

| 维度 | v6.4 agentmemory | v6.5 Harness 大脑记忆 |
|------|-------------------|----------------------|
| 记忆架构 | 单一文件夹存储 | **四层记忆**：工作上下文(L0) → 情景经验(L1) → 语义知识(L2) → 个性化记忆(L3) |
| 上下文管理 | 无 | **上下文预算管理**：像OS调度器一样动态分配token预算 |
| 记忆生命周期 | 仅存储+检索 | **完整生命周期**：压缩→巩固→遗忘→防投毒 |
| 记忆安全 | 无防护 | **四类风险防护**：陈旧失效/过度抽象/记忆投毒/上下文膨胀 |
| 模块协同 | agentmemory独立运行 | **闭环流动**：记忆↔技能↔协议↔Obsidian 六条流动路径 |
| 核心配置 | 散落各处 | **AGENTS.md** 统一配置：角色边界+记忆策略+上下文预算 |

详见「Harness 大脑记忆模块」和「v6.5 详细设计」章节。

---

## v6.6 新增：GitHub 项目深度解析模块（内容充实 + 时长保障）

### 问题诊断

**v6.5 及之前版本的核心问题**：视频时长变短、内容空洞。根因在于缺少「项目深度解析」环节——从选题直接跳到脚本生成，导致脚本内容太薄（narration 仅1-2句话），最终视频不足1分钟。

### 解决方案

在选题评分和脚本生成之间，新增 **项目深度解析（Project Deep Analysis）** 模块，强制执行6步解析流程，产出结构化的深度解析报告，再基于报告生成丰富的讲解脚本。

### 内容量保障机制

| 约束项 | v6.5 | v6.6 强制要求 |
|--------|-------|--------------|
| 幻灯片数量 | 无约束 | **≥ 12 页**（封面+≥10内容页+结尾） |
| 每页 narration | 无约束 | **≥ 100 字**（纯讲解文本，不含标题） |
| 每页 bullets | 3-5 个 | **3-6 个**（必须有实质性内容） |
| 视频总时长 | 配音决定 | **≥ 3 分钟**（180秒）→ **60秒-6分钟**（v6.9 硬限制） |
| 内容深度 | 无标准 | **6步解析全覆盖**（见下方） |
| 深度解析报告 | 无 | **必须生成**（作为脚本生成输入） |

### 六步深度解析流程

```
[1] 项目信息采集
    ├─ README.md 完整解析（项目定位/核心功能/安装使用）
    ├─ 代码仓库结构分析（目录树/核心模块/入口文件）
    ├─ 关键文件内容提取（package.json/setup.py/Cargo.toml等）
    └─ 输出：项目基础信息卡

[2] 架构拆解
    ├─ 技术栈识别（语言/框架/数据库/部署方式）
    ├─ 架构模式判定（MVC/微服务/单体/Serverless等）
    ├─ 核心模块关系梳理（模块依赖图）
    └─ 输出：架构总览图

[3] 核心特性深度分析
    ├─ 每个核心特性：是什么/为什么需要/怎么实现
    ├─ 提取关键代码片段（≤20行/段，附注释）
    ├─ 技术亮点和创新点识别
    └─ 输出：特性详解清单

[4] 代码解读（选核心文件1-3个）
    ├─ 核心算法/核心逻辑的代码逐行解读
    ├─ 设计模式识别（工厂/策略/观察者等）
    ├─ 代码质量评估（可读性/性能/安全性）
    └─ 输出：代码解读笔记

[5] 技术对比与应用场景
    ├─ 同类项目横向对比（至少3个竞品）
    ├─ 优劣势分析（表格形式）
    ├─ 适用场景/不适用场景
    └─ 输出：对比分析表

[6] 科普化转译
    ├─ 技术术语→生活化比喻映射
    ├─ 提炼"一句话总结"
    ├─ 生成"看完你将获得"价值清单
    └─ 输出：科普化转译稿
```

详见「GitHub 项目深度解析模块」和「v6.6 详细设计」章节。

---


## v6.9 新增：视频时长双向约束（60秒-6分钟）

### 核心变化

| 维度 | v6.8 | v6.9 |
|------|------|------|
| 长视频最短时长 | ≥3分钟（180秒） | **≥60秒（1分钟）** |
| 长视频最长时长 | 无上限 | **≤360秒（6分钟，硬限制）** |
| 时长约束类型 | 单向下限 | **双向约束**（下限+上限） |
| 超时处理 | 无 | 自动精简或建议拆分为多期 |
| 新增参数 | - | `--max-video-duration`（长视频上限） |

### 时长约束规则

```
长视频产线（--mode long-video）：
├── 最短时长：60秒（1分钟） — 内容太少时自动补充
├── 最长时长：360秒（6分钟） — 内容太多时自动精简或提示拆分
└── 目标时长：300秒（5分钟，默认）

抖音短视频产线（--mode douyin-short）：
├── 最短时长：45秒（不变）
├── 最长时长：90秒（不变）
└── 不受 --max-video-duration 影响
```

### 时长校验逻辑（ScriptContentValidator v6.9）

```python
# 双向约束检查
if estimated_duration < 60:
    → 警告 + 自动补充内容
if estimated_duration > 360:
    → 警告 + 建议精简内容或拆分为多期视频（"建议制作系列视频"）
if 60 <= estimated_duration <= 360:
    → ✅ 通过
```

### 参数

| 参数 | 默认值 | 说明 |
|------|--------|------|
| `--min-duration` | `60` | 最短视频时长（秒，v6.9 从180降为60） |
| `--max-video-duration` | `360` | v6.9 长视频最大时长（秒，360秒=6分钟） |


## v6.8 新增：抖音短视频独立产线（90秒限时 + 3:4封面）

### 核心变化一览

| 维度 | v6.7 主产线 | v6.8 抖音短视频产线 |
|------|------------|-------------------|
| 产线模式 | 单一产线（60秒-6分钟长视频） | ✅ **双产线**：长视频产线 + 抖音短视频产线 |
| 触发方式 | 默认 | `--mode douyin-short` / `--platform douyin` |
| 视频时长 | **60秒 - 6分钟**（硬限制） | **≤90秒**（1.5分钟） |
| 视频分辨率 | 1920×1080（16:9横版） | **1080×1920（9:16竖版）** |
| 幻灯片数量 | ≥12页 | **5-8页**（封面+3-5内容+结尾） |
| 每页 narration | ≥100字 | **30-60字**（精炼到秒） |
| 深度解析 | 完整6步解析 | **精简3步解析**（信息采集+核心特性+科普转译） |
| 封面规格 | 16:9/9:16/3:4 三规格 | **3:4（1080×1440）+ 9:16（1080×1920）** 双封面 |
| 封面设计 | 品牌封面模板 | ✅ **抖音短视频封面设计系统**（冲击力优先/大字醒目/色彩饱和） |
| 开头Hook | 建议有 | **强制3秒Hook**（必须在前3秒抓住注意力） |
| 节奏控制 | 正常语速 | **紧凑节奏**（无停顿/快速转场/高信息密度） |
| 字幕样式 | 标准字幕 | **大字突出字幕**（抖音适配，字号更大/加粗/半透明底） |
| 内容审核 | 平台通用审核 | ✅ **抖音专项审核**（违禁词/敏感词/引流检测更严格） |
| 配乐 | 可选BGM | **推荐BGM**（抖音热门音效适配/节奏卡点） |

### 产线切换

```bash
# 长视频产线（默认，v6.7 不变）
python scripts/auto_knowledge_video.py --script tutorial.json
python scripts/auto_knowledge_video.py --script tutorial.json --mode long-video

# 抖音短视频产线（v6.8 新增）
python scripts/auto_knowledge_video.py --url https://github.com/xxx/yyy --mode douyin-short
python scripts/auto_knowledge_video.py --script tutorial.json --mode douyin-short
python scripts/auto_knowledge_video.py --topic "AI编程助手" --mode douyin-short
```

### v6.8 抖音短视频工作流程

```
输入（--url / --topic / --script）+ --mode douyin-short
    ↓
[0] Harness 记忆检索（四层记忆，加载短视频创作偏好）
    ├─ L3 个性化：加载抖音平台偏好/短视频节奏偏好/历史表现
    └─ L2 语义：注入短视频创作规则/抖音算法偏好/爆款结构
    ↓
[ECC 决策层] ← 短视频产线积分预算更少，优化更激进
    ↓
[1] 解析输入 / URL项目爬取
    ↓
[2] 选题生成 + 抖音爆款标题优化（v6.2 + v6.8 抖音标题规则）
    ├─ 强制要求：标题≤15字（抖音标题展示限制）
    ├─ 标题公式：数字+痛点+解决方案 / 悬念+答案 / 反常识+真相
    ├─ 用户视角评分 + 抖音完播率预估
    └─ 输出：3个候选标题（选最优）
    ↓
[3] ★ 精简项目深度解析（v6.8 抖音版，仅3步）
    ├─ [3.1] 快速信息采集（README摘要 + Stars/Forks + 一句话定位）
    ├─ [3.2] 核心特性提炼（仅Top3特性，每特性一句话总结）
    └─ [3.3] 科普化转译（生活化比喻 + 一句话总结 + Hook）
    └─ 输出：精简解析摘要（约300字）
    ↓
[4] 脚本生成（抖音短视频结构）  ← 时长约束≤90秒
    ├─ 强制约束：5-8页幻灯片
    ├─ 强制约束：每页 narration 30-60字（共约200-350字）
    ├─ 强制约束：预估时长 60-90秒
    ├─ 强制约束：第1页必须为3秒Hook（开头就抓眼球）
    └─ 校验失败 → 精简内容 / 删减页面直到达标
    ↓
[5] 生成 HTML 幻灯片（竖版 9:16 适配）
    │   ★ 品牌风格库 / UI-UX风格引擎（适配竖版布局）
    │   竖版特殊处理：
    │   ├─ 内容区域居中（宽度≤600px，上下填充）
    │   ├─ 字号放大30%（竖版屏幕文字需更大）
    │   ├─ 关键词高亮加粗（核心信息突出）
    │   └─ 底部预留字幕区域（15%页面高度）
    ↓
[5.5] UI 设计审核（竖版专项审核）
    ├─ 竖版布局适配检查
    ├─ 字号可读性检查（竖版最小字号≥24px）
    └─ 审核不通过 → 修复
    ↓
[6] Supertonic 配音+字幕（紧凑模式）
    ├─ 语速：1.1-1.2x（略快于长视频）
    ├─ 情感：energetic（充满活力）
    ├─ 字幕样式：大字号/加粗/半透明黑色底条
    └─ 输出：voice_XXX.mp3 + voice_XXX.srt
    ↓
[7] HTML → PNG 截图（1080×1920 竖版）
    ↓
[8] ★ 抖音短视频封面生成（双封面）
    ├─ 3:4 封面（1080×1440）← v6.8 新增：抖音视频封面首选
    │   └─ 构图：大标题居中+副标题+项目Logo/装饰
    ├─ 9:16 封面（1080×1920）← 竖版视频首帧/缩略图
    │   └─ 构图：顶部标题+中间核心图+底部CTA
    └─ 封面设计审核（抖音专项）
    ↓
[9] ffmpeg 合成（竖版 9:16 MP4）
    ├─ 快速转场（0.3s，比长视频短）
    ├─ BGM混音（推荐抖音热门风格）
    └─ 输出：{title}_douyin.mp4（1080×1920）
    ↓
[10] ★ 抖音专项QA质检
    ├─ 时长检查：≤90秒
    ├─ 竖版完整性检查（无黑边/无拉伸）
    ├─ 字幕可读性检查（抖音小屏适配）
    ├─ 抖音违禁词检测（更严格）
    └─ 完播率预估（基于节奏/信息密度）
    ↓
[11] Harness 记忆写入 + 自主学习
    ↓
输出 ✅ MP4竖版视频 + 3:4封面 + 9:16封面 + 精简解析 + 审核报告
```

---

## v6.8 详细设计：抖音短视频脚本结构

### 一、抖音短视频脚本模板（5-8页，60-90秒）

```json
{
  "title": "项目名：一句话总结",
  "type": "douyin-short-video",
  "mode": "douyin-short",
  "project_url": "https://github.com/xxx/yyy",
  "target_duration": 75,
  "max_duration": 90,
  "platform": "douyin",
  "cover_ratio": "3:4",
  "slides": [
    {
      "title": "Hook（3秒抓住注意力）",
      "subtitle": "反常识/悬念/痛点切入",
      "type": "hook",
      "bullets": ["关键问题或反常识陈述"],
      "narration": "≤15字：如果你还不知道XX，你就亏大了！",
      "duration_hint": 3
    },
    {
      "title": "项目是什么？（15秒说清楚）",
      "bullets": ["一句话定位", "核心价值"],
      "narration": "30-50字：通俗解释项目，用生活比喻",
      "type": "intro"
    },
    {
      "title": "核心亮点①",
      "bullets": ["亮点关键词"],
      "narration": "30-50字：一个特性一句话说透",
      "type": "feature"
    },
    {
      "title": "核心亮点②",
      "bullets": ["亮点关键词"],
      "narration": "30-50字",
      "type": "feature"
    },
    {
      "title": "核心亮点③",
      "bullets": ["亮点关键词", "效果/数据"],
      "narration": "30-50字",
      "type": "feature"
    },
    {
      "title": "速查对比（可选，15秒）",
      "bullets": ["本项目 vs 竞品：一句话差异"],
      "narration": "30-50字：用表格/对比形式快速展示差异",
      "type": "comparison"
    },
    {
      "title": "推荐理由 + 行动号召",
      "subtitle": "适合谁？一键Star！",
      "bullets": ["推荐指数", "一句话总结"],
      "narration": "20-40字：总结+引导互动（点赞/关注/收藏）",
      "type": "ending"
    }
  ]
}
```

### 二、抖音短视频脚本校验器

```python
class DouyinShortScriptValidator:
    """抖音短视频脚本校验器 — v6.8"""

    MIN_SLIDES = 5
    MAX_SLIDES = 8
    MIN_NARRATION_CHARS = 30    # 每页最少30字
    MAX_NARRATION_CHARS = 60    # 每页最多60字（短视频要精炼）
    MIN_TOTAL_CHARS = 200       # 总 narration 最少200字
    MAX_TOTAL_CHARS = 400       # 总 narration 最多400字
    MIN_TARGET_DURATION = 45    # 最短45秒
    MAX_TARGET_DURATION = 90    # 最长90秒（硬限制）
    HOOK_REQUIRED = True        # 第一页必须是Hook类型

    def validate(self, script: dict) -> ValidationResult:
        errors = []
        warnings = []

        # 检查1：页数范围
        slide_count = len(script["slides"])
        if slide_count < self.MIN_SLIDES:
            errors.append(f"仅{slide_count}页，抖音短视频需要≥{self.MIN_SLIDES}页")
        if slide_count > self.MAX_SLIDES:
            warnings.append(f"{slide_count}页偏多，建议控制在{self.MAX_SLIDES}页以内")

        # 检查2：Hook强制
        if self.HOOK_REQUIRED:
            first_slide = script["slides"][0]
            if first_slide.get("type") != "hook":
                errors.append("第一页必须是Hook类型（前3秒抓住注意力）")

        # 检查3：每页 narration 字数（精炼约束）
        for i, slide in enumerate(script["slides"]):
            if slide.get("type") == "hook":
                # Hook特别短：≤15字
                narration = slide.get("narration", "")
                if len(narration) > 15:
                    warnings.append(f"Hook页narration {len(narration)}字，建议≤15字")
                continue
            narration = slide.get("narration", "")
            if len(narration) < self.MIN_NARRATION_CHARS:
                errors.append(f"第{i+1}页narration仅{len(narration)}字，需≥{self.MIN_NARRATION_CHARS}字")
            if len(narration) > self.MAX_NARRATION_CHARS:
                warnings.append(f"第{i+1}页narration {len(narration)}字，短视频建议≤{self.MAX_NARRATION_CHARS}字")

        # 检查4：总字数和预估时长
        total_chars = sum(len(s.get("narration", "")) for s in script["slides"])
        estimated_duration = total_chars / 5.0  # 短视频语速约5字/秒（略快）

        if total_chars < self.MIN_TOTAL_CHARS:
            errors.append(f"总narration仅{total_chars}字，需≥{self.MIN_TOTAL_CHARS}字")
        if total_chars > self.MAX_TOTAL_CHARS:
            errors.append(f"总narration {total_chars}字，超出{self.MAX_TOTAL_CHARS}字上限（视频会>90秒）")
        if estimated_duration > self.MAX_TARGET_DURATION:
            errors.append(
                f"预估时长{estimated_duration:.0f}秒，超出{self.MAX_TARGET_DURATION}秒限制。"
                f"需要精简约{total_chars - self.MAX_TOTAL_CHARS}字。"
            )

        # 检查5：互动引导（结尾页应有CTA）
        last_slide = script["slides"][-1]
        last_narration = last_slide.get("narration", "")
        cta_keywords = ["关注", "点赞", "收藏", "评论", "分享", "star"]
        if not any(kw in last_narration.lower() for kw in cta_keywords):
            warnings.append("结尾页缺少互动引导（建议加入关注/点赞/收藏等CTA）")

        return ValidationResult(
            passed=len(errors) == 0,
            errors=errors,
            warnings=warnings,
            estimated_duration=estimated_duration,
            total_chars=total_chars,
            slide_count=slide_count
        )
```

### 三、抖音短视频标题优化器

```python
class DouyinTitleOptimizer:
    """抖音短视频标题优化器 — v6.8"""

    # 抖音爆款标题公式
    TITLE_FORMULAS = [
        # 公式：数字 + 痛点 + 解决方案
        "3个理由告诉你为什么{project}是{category}最佳选择",
        "用{project}，{pain_point}再也不怕了",
        # 公式：悬念 + 答案
        "99%的{audience}都不知道的{project}用法",
        "原来{project}还能这样用？",
        # 公式：反常识 + 真相
        "别再用{old_way}了！{project}教你{new_way}",
        "{project}凭什么{star_count}Star？真相来了",
        # 公式：身份 + 利益
        "程序员必备：{project}让你效率翻10倍",
        "前端开发者必看：{project}改变了游戏规则",
        # 公式：对比 + 震撼
        "{project} vs {competitor}：差距太明显了",
        "{before} → {after}：{project}带来的变化",
    ]

    MAX_TITLE_LENGTH = 15  # 抖音标题展示限制（中文15字以内最佳）

    def optimize(self, project_name: str, analysis_summary: dict) -> list[dict]:
        """生成3个候选标题，按预估CTR排序"""
        candidates = []

        for formula in self.TITLE_FORMULAS:
            title = formula.format(
                project=project_name,
                category=analysis_summary.get("category", "开发工具"),
                pain_point=analysis_summary.get("pain_point", "效率低下"),
                audience=analysis_summary.get("audience", "开发者"),
                old_way=analysis_summary.get("old_way", "传统方法"),
                new_way=analysis_summary.get("new_way", "更聪明的方式"),
                star_count=analysis_summary.get("star_count", "10万"),
                competitor=analysis_summary.get("competitor", "同类工具"),
                before=analysis_summary.get("before", "之前"),
                after=analysis_summary.get("after", "之后"),
            )

            # 精简到15字以内
            title = self._condense(title, self.MAX_TITLE_LENGTH)

            # CTR预估评分
            ctr_score = self._estimate_ctr(title)

            candidates.append({
                "title": title,
                "formula": formula[:20],
                "ctr_score": ctr_score,
                "char_count": len(title)
            })

        # 按CTR排序，取Top3
        candidates.sort(key=lambda x: x["ctr_score"], reverse=True)
        return candidates[:3]

    def _condense(self, title: str, max_len: int) -> str:
        """精简标题到指定长度"""
        if len(title) <= max_len:
            return title
        # 保留核心信息的精简策略
        # 1. 去掉冗余词
        condensed = title.replace("告诉你为什么", "").replace("原来", "").replace("真相来了", "")
        # 2. 截断到max_len
        if len(condensed) > max_len:
            condensed = condensed[:max_len-1] + "…"
        return condensed

    def _estimate_ctr(self, title: str) -> float:
        """预估标题点击率（0-10分）"""
        score = 5.0  # 基础分
        # 数字加分
        import re
        if re.search(r'\d+', title):
            score += 1.5
        # 标点符号加分（！/？）
        if '！' in title or '?' in title or '？' in title:
            score += 1.0
        # 身称词加分（你/我）
        if '你' in title or '我' in title:
            score += 0.5
        # 短标题加分（≤10字更易读）
        if len(title) <= 10:
            score += 0.5
        # 悬念词加分
        suspense_words = ["秘密", "真相", "居然", "竟然", "原来", "凭什么"]
        if any(w in title for w in suspense_words):
            score += 1.0
        return min(10.0, score)
```

---

## v6.8 详细设计：抖音短视频封面设计系统

### 一、双封面规格

| 封面类型 | 尺寸 | 比例 | 用途 | 设计优先级 |
|----------|------|------|------|-----------|
| **视频封面（3:4）** | 1080×1440 | 3:4 | 抖音上传时的视频封面图 | ★★★ 冲击力+大字醒目 |
| **竖版首帧（9:16）** | 1080×1920 | 9:16 | 视频第一帧/缩略图 | ★★ 信息完整+节奏感 |

### 二、3:4 封面设计规范

```
┌─────────────────────────────────┐
│         ◆ 顶部装饰条            │  ← 品牌色渐变条（高8px）
│                                 │
│   ┌───────────────────────┐    │
│   │   🔥                  │    │  ← 左上角：项目Logo/图标
│   │                       │    │
│   │  「大标题」            │    │  ← 主标题：字号≥72px，加粗
│   │   副标题说明           │    │  ← 副标题：字号≥28px
│   │                       │    │
│   │  ★★★★★               │    │  ← 评分/Stars（可选）
│   │                       │    │
│   │  [核心数据/对比图]     │    │  ← 中央信息区（可选）
│   │                       │    │
│   └───────────────────────┘    │
│                                 │
│   底部标签：#开源 #AI #效率     │  ← 底部标签区（可选）
│         ◆ 底部装饰条            │  ← 品牌色渐变条
└─────────────────────────────────┘

设计规则：
- 主标题占封面宽度≥60%，居中偏上
- 字号≥72px（封面宽度1080px的6.7%），加粗
- 标题与背景对比度≥4.5:1
- 安全区域：边缘12%内无关键信息
- 背景色：品牌主色或深色渐变（高饱和度优先）
- 装饰元素：几何图形/渐变色块/项目Logo
```

### 三、9:16 竖版首帧设计规范

```
┌──────────────┐
│  顶部标题栏   │  ← 项目名+标签（小字，≤24px）
│              │
│              │
│              │
│   核心内容区   │  ← 大标题/关键词/图标（居中）
│   （视觉焦点） │     字号≥96px
│              │
│              │
│              │
│   副标题      │  ← 一句话说明（≥36px）
│              │
│  ── 分隔线 ──│
│  底部信息栏   │  ← Star数/语言/一句话推荐
└──────────────┘

设计规则：
- 核心内容居中偏上40%区域
- 底部30%留白给字幕区域
- 最小字号≥24px（竖版小屏适配）
- 背景使用品牌色渐变或深色
```

### 四、抖音短视频封面生成器

```python
class DouyinShortCoverGenerator:
    """抖音短视频封面生成器 — v6.8"""

    # 抖音封面色彩策略（高饱和度优先）
    COLOR_STRATEGIES = {
        "tech": {
            "bg": "linear-gradient(135deg, #667eea 0%, #764ba2 100%)",
            "accent": "#00f5ff",
            "text": "#ffffff",
            "tag_bg": "rgba(255,255,255,0.15)"
        },
        "ai": {
            "bg": "linear-gradient(135deg, #0f0c29 0%, #302b63 50%, #24243e 100%)",
            "accent": "#00d4ff",
            "text": "#ffffff",
            "tag_bg": "rgba(0,212,255,0.15)"
        },
        "vibrant": {
            "bg": "linear-gradient(135deg, #f093fb 0%, #f5576c 100%)",
            "accent": "#ffd700",
            "text": "#ffffff",
            "tag_bg": "rgba(255,255,255,0.2)"
        },
        "dark_premium": {
            "bg": "linear-gradient(135deg, #0c0c1d 0%, #1a1a2e 50%, #16213e 100%)",
            "accent": "#e94560",
            "text": "#ffffff",
            "tag_bg": "rgba(233,69,96,0.15)"
        },
        "neon": {
            "bg": "linear-gradient(135deg, #000000 0%, #0d0d0d 100%)",
            "accent": "#39ff14",
            "text": "#ffffff",
            "tag_bg": "rgba(57,255,20,0.1)"
        }
    }

    def generate_3_4_cover(self, title: str, subtitle: str,
                          project_info: dict, brand_theme: dict) -> str:
        """
        生成 3:4 封面（1080×1440）
        返回 HTML 字符串（用于截图/渲染）
        """
        strategy = self._select_color_strategy(project_info, brand_theme)
        tags = self._generate_tags(project_info)

        return f"""
        <div style="
            width: 1080px; height: 1440px;
            background: {strategy['bg']};
            display: flex; flex-direction: column;
            align-items: center; justify-content: center;
            font-family: 'Noto Sans SC', 'PingFang SC', sans-serif;
            position: relative; overflow: hidden;
        ">
            <!-- 顶部装饰条 -->
            <div style="position:absolute; top:0; left:0; right:0; height:8px;
                        background: linear-gradient(90deg, {strategy['accent']}, transparent);"></div>

            <!-- 项目Logo区 -->
            <div style="font-size:64px; margin-bottom:32px;">
                {self._get_project_emoji(project_info)}
            </div>

            <!-- 主标题 -->
            <div style="
                font-size: 80px; font-weight: 900;
                color: {strategy['text']};
                text-align: center; max-width: 900px;
                line-height: 1.2; letter-spacing: 2px;
                text-shadow: 0 4px 20px rgba(0,0,0,0.3);
                margin-bottom: 24px;
            ">{title}</div>

            <!-- 副标题 -->
            <div style="
                font-size: 32px; font-weight: 400;
                color: {strategy['text']}; opacity: 0.85;
                text-align: center; max-width: 800px;
                line-height: 1.5; margin-bottom: 40px;
            ">{subtitle}</div>

            <!-- 评分/Stars -->
            <div style="
                font-size: 28px; color: #ffd700;
                margin-bottom: 48px;
            ">{'★' * min(5, project_info.get('rating', 5))}</div>

            <!-- 标签区 -->
            <div style="display: flex; gap: 16px; flex-wrap: wrap; justify-content: center;">
                {''.join(f'<span style="background:{strategy["tag_bg"]}; padding:8px 20px; border-radius:20px; font-size:24px; color:{strategy["text"]};">#{tag}</span>' for tag in tags)}
            </div>

            <!-- 底部装饰条 -->
            <div style="position:absolute; bottom:0; left:0; right:0; height:8px;
                        background: linear-gradient(90deg, transparent, {strategy['accent']});"></div>
        </div>
        """

    def generate_9_16_thumbnail(self, title: str, project_info: dict,
                                 brand_theme: dict) -> str:
        """
        生成 9:16 竖版首帧缩略图（1080×1920）
        返回 HTML 字符串
        """
        strategy = self._select_color_strategy(project_info, brand_theme)

        return f"""
        <div style="
            width: 1080px; height: 1920px;
            background: {strategy['bg']};
            display: flex; flex-direction: column;
            align-items: center; justify-content: center;
            font-family: 'Noto Sans SC', 'PingFang SC', sans-serif;
            position: relative;
        ">
            <!-- 顶部信息栏 -->
            <div style="position:absolute; top:40px; left:40px; right:40px;
                        display: flex; justify-content: space-between; align-items: center;">
                <span style="font-size:24px; color:{strategy['text']}; opacity:0.7;">
                    {project_info.get('name', 'Project')}
                </span>
                <span style="font-size:24px; color:{strategy['accent']};">
                    ⭐ {project_info.get('stars', '0')}
                </span>
            </div>

            <!-- 核心内容区 -->
            <div style="flex:1; display:flex; flex-direction:column;
                        align-items:center; justify-content:center; padding: 0 80px;">
                <!-- Emoji图标 -->
                <div style="font-size:120px; margin-bottom:48px;">
                    {self._get_project_emoji(project_info)}
                </div>

                <!-- 大标题 -->
                <div style="
                    font-size: 96px; font-weight: 900;
                    color: {strategy['text']};
                    text-align: center; line-height: 1.15;
                    text-shadow: 0 6px 30px rgba(0,0,0,0.4);
                    margin-bottom: 32px;
                ">{title}</div>

                <!-- 副标题 -->
                <div style="
                    font-size: 36px; font-weight: 300;
                    color: {strategy['text']}; opacity: 0.8;
                    text-align: center; line-height: 1.6;
                    max-width: 800px;
                ">{project_info.get('one_liner', '')}</div>
            </div>

            <!-- 底部信息栏 -->
            <div style="position:absolute; bottom:120px; left:40px; right:40px;
                        border-top: 1px solid rgba(255,255,255,0.15);
                        padding-top: 24px; text-align: center;">
                <span style="font-size: 28px; color:{strategy['text']}; opacity:0.7;">
                    {project_info.get('language', '')} · {project_info.get('license', '')}
                </span>
            </div>

            <!-- 底部字幕安全区 -->
            <div style="position:absolute; bottom:0; left:0; right:0; height:100px;
                        background: linear-gradient(transparent, rgba(0,0,0,0.8));"></div>
        </div>
        """

    def _select_color_strategy(self, project_info, brand_theme):
        """根据项目类型选择封面色彩策略"""
        if brand_theme:
            return self._brand_to_strategy(brand_theme)

        category = project_info.get("category", "")
        if "ai" in category or "ml" in category:
            return self.COLOR_STRATEGIES["ai"]
        elif "tech" in category:
            return self.COLOR_STRATEGIES["tech"]
        else:
            return self.COLOR_STRATEGIES["dark_premium"]
```

### 五、抖音短视频封面审核器（扩展 v6.7 封面审核）

```python
class DouyinCoverReviewer(CoverDesignReviewer):
    """抖音短视频封面专项审核 — v6.8"""

    # 3:4 封面规格
    COVER_3_4_SPECS = {
        "width": 1080, "height": 1440,
        "ratio": "3:4", "safe_zone": 0.12,
        "min_title_size": 72,  # 最小标题字号
        "min_subtitle_size": 28,
    }

    # 9:16 首帧规格
    THUMBNAIL_9_16_SPECS = {
        "width": 1080, "height": 1920,
        "ratio": "9:16", "safe_zone": 0.15,
        "min_title_size": 96,
        "min_content_size": 36,
    }

    # 抖音专项审核规则
    DOUYIN_SPECIFIC_RULES = [
        {"rule": "冲击力优先", "description": "封面色彩饱和度需≥60%（抖音推荐流需高饱和度吸引点击）"},
        {"rule": "大字醒目", "description": "标题字号≥封面宽度6.7%（3:4为72px，9:16为96px）"},
        {"rule": "信息层级清晰", "description": "标题→副标题→标签，三层信息层级分明"},
        {"rule": "品牌色一致性", "description": "封面色彩与幻灯片风格一致"},
        {"rule": "安全区域", "description": "3:4边缘12%、9:16边缘15%内无关键信息（避免被裁切）"},
        {"rule": "无水印无二维码", "description": "禁止包含任何水印或二维码（抖音审核红线）"},
    ]
```

---

## v6.8 详细设计：抖音平台适配规则

### 一、竖版幻灯片布局适配

抖音短视频采用 9:16 竖版，幻灯片布局需要完全重新设计：

| 适配项 | 长视频（16:9） | 抖音短视频（9:16） |
|--------|---------------|-------------------|
| 内容宽度 | 全屏（1920px） | 居中约束（≤600px，两侧留白） |
| 字号基准 | 标题48px/正文18px | 标题64px/正文28px（放大30%） |
| 排版方向 | 横向排列 | 纵向堆叠（标题→内容→标签） |
| 信息密度 | 每页3-6个要点 | 每页2-4个要点（减少拥挤） |
| 动画方向 | 左右滑动为主 | 上下弹入为主（符合竖屏滑动习惯） |
| 背景处理 | 全屏渐变/图案 | 纵向渐变+底部留白（字幕区） |
| 装饰元素 | 分散布局 | 集中在内容区外（避免干扰文字） |

### 二、竖版 CSS 模板

```css
/* 抖音短视频竖版幻灯片基础样式 */
.douyin-slide {
    width: 1080px;
    height: 1920px;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: flex-start;
    padding: 120px 80px 300px 80px; /* 顶部120px，底部300px给字幕 */
    box-sizing: border-box;
    position: relative;
    overflow: hidden;
}

.douyin-slide .title {
    font-size: 64px;
    font-weight: 800;
    line-height: 1.2;
    text-align: center;
    margin-bottom: 48px;
    max-width: 900px;
}

.douyin-slide .content {
    width: 100%;
    max-width: 720px;
}

.douyin-slide .bullet {
    font-size: 32px;
    line-height: 1.6;
    margin-bottom: 24px;
    padding-left: 40px;
}

.douyin-slide .subtitle-area {
    position: absolute;
    bottom: 0;
    left: 0;
    right: 0;
    height: 280px;
    background: linear-gradient(transparent, rgba(0,0,0,0.85));
    display: flex;
    align-items: flex-end;
    padding: 0 60px 40px;
}

/* 竖版动画（上下方向为主） */
.douyin-animate-in {
    animation: douyinSlideUp 0.4s cubic-bezier(0.16, 1, 0.3, 1) forwards;
    opacity: 0;
    transform: translateY(60px);
}

@keyframes douyinSlideUp {
    to { opacity: 1; transform: translateY(0); }
}

/* 竖版弹入 */
.douyin-bounce-in {
    animation: douyinBounce 0.5s cubic-bezier(0.34, 1.56, 0.64, 1) forwards;
    opacity: 0;
    transform: scale(0.8);
}

@keyframes douyinBounce {
    to { opacity: 1; transform: scale(1); }
}
```

### 三、抖音专项内容审核规则

在 v6.1 通用审核基础上，抖音产线额外执行以下审核：

| # | 审核项 | 检测方式 | 严重级别 |
|---|--------|----------|----------|
| 1 | 违禁词检测 | 匹配抖音违禁词库（政治/暴力/色情/虚假宣传等） | ❌ 致命 |
| 2 | 敏感词检测 | 匹配抖音敏感词库（广告法违禁词等） | ⚠️ 警告 |
| 3 | 引流检测 | 检测微信号/QQ号/二维码/外部链接 | ❌ 致命 |
| 4 | 低俗内容 | AI语义分析检测低俗/擦边内容 | ❌ 致命 |
| 5 | 虚假数据 | 检测夸大数据（如"1000万Star"实际只有1万） | ⚠️ 警告 |
| 6 | 版权风险 | 检测受版权保护的素材引用 | ⚠️ 警告 |
| 7 | 时长合规 | 视频≤90秒（硬限制） | ❌ 致命 |
| 8 | 竖版完整性 | 无黑边/无拉伸/无变形 | ❌ 致命 |

```python
class DouyinContentReviewer:
    """抖音专项内容审核 — v6.8"""

    # 违禁词库（简化示例，实际需完整词库）
    BANNED_WORDS = [
        # 政治敏感
        # （此处省略具体词，实际部署时加载完整词库文件）
        # 虚假宣传
        "世界第一", "全网唯一", "100%有效", "绝对安全",
        # 广告法违禁
        "最", "第一", "首个", "独家", "极品",
    ]

    SENSITIVE_WORDS = [
        "免费领取", "限时优惠", "加微信", "扫码关注",
        "点击链接", "下载安装", "私信我",
    ]

    def review(self, script: dict) -> DouyinReviewReport:
        """审核脚本内容的抖音合规性"""
        all_text = self._extract_all_text(script)

        banned_found = self._check_banned_words(all_text)
        sensitive_found = self._check_sensitive_words(all_text)
        external_links = self._detect_external_leads(all_text)

        return DouyinReviewReport(
            banned_violations=banned_found,      # 违禁词（致命）
            sensitive_warnings=sensitive_found,   # 敏感词（警告）
            external_leads=external_links,        # 引流检测
            passed=len(banned_found) == 0 and len(external_links) == 0,
            auto_fixable=self._check_auto_fixable(banned_found, sensitive_found)
        )
```

### 四、抖音短视频节奏控制

```
抖音短视频黄金节奏模板（90秒）：

[0-3秒]   Hook     — 反常识/悬念/痛点 → 必须抓住注意力
[3-15秒]  介绍     — 项目是什么，一句话说清
[15-25秒]  亮点①   — 第一个核心特性
[25-35秒]  亮点②   — 第二个核心特性
[35-45秒]  亮点③   — 第三个核心特性（或对比）
[45-55秒]  速查对比 — 快速对比/数据展示（可选）
[55-65秒]  总结     — 一句话推荐理由
[65-75秒]  CTA     — 行动号召（关注/收藏/Star）
[75-90秒]  结尾     — 最后一个画面/Logo停留

关键原则：
- 前3秒决定完播率（最重要！）
- 每15秒一个信息点（保持节奏紧凑）
- 无空白/无长停顿（观众随时划走）
- 结尾必须有CTA（提升互动率）
```

---

## v6.8 新增参数

| 参数 | 默认值 | 说明 |
|------|--------|------|
| `--mode` | `long-video` | v6.8 产线模式：`long-video`（默认长视频）/ `douyin-short`（抖音短视频） |
| `--douyin-title` | `auto` | v6.8 抖音标题：`auto`（自动优化）/ 手动指定 |
| `--douyin-hook` | `True` | v6.8 强制3秒Hook（短视频开头抓眼球） |
| `--douyin-cta` | `True` | v6.8 结尾CTA（关注/点赞/收藏引导） |
| `--douyin-bgm` | `auto` | v6.8 抖音BGM风格：`auto`/`energetic`/`chill`/`none` |
| `--cover-3-4` | `True` | v6.8 生成3:4封面（1080×1440） |
| `--no-cover-3-4` | `False` | v6.8 跳过3:4封面生成 |
| `--vertical-res` | `1080x1920` | v6.8 竖版视频分辨率 |
| `--max-duration` | `90` | v6.8 短视频最大时长（秒） |

### v6.8 命令示例

```bash
# 基础用法：抖音短视频产线
python scripts/auto_knowledge_video.py --url https://github.com/vercel/next.js --mode douyin-short

# 使用脚本JSON
python scripts/auto_knowledge_video.py --script douyin_script.json --mode douyin-short

# 自定义标题
python scripts/auto_knowledge_video.py --topic "AI编程助手" --mode douyin-short --douyin-title "3个AI编程神器，效率翻10倍"

# 仅生成封面（不生成视频）
python scripts/auto_knowledge_video.py --script tutorial.json --mode douyin-short --generate-cover-only

# 自定义时长上限（短视频）
python scripts/auto_knowledge_video.py --topic "React 19" --mode douyin-short --max-duration 60

# v6.9 自定义长视频时长范围（60秒-6分钟）
python scripts/auto_knowledge_video.py --topic "Next.js" --min-duration 120 --max-video-duration 300

# 品牌主题 + 抖音短视频
python scripts/auto_knowledge_video.py --topic "Supabase" --mode douyin-short --brand-theme supabase

# 组合使用：抖音产线 + 品牌主题 + 设计审核
python scripts/auto_knowledge_video.py --url https://github.com/openai/whisper \
    --mode douyin-short --brand-theme openai --design-review

# 对比：同主题生成两个版本
python scripts/auto_knowledge_video.py --script tutorial.json --mode long-video -o long_version.mp4
python scripts/auto_knowledge_video.py --script tutorial.json --mode douyin-short -o douyin_version.mp4
```

---

## v6.8 输出结构（抖音短视频产线）

```
{work_dir}/
├── html/               # 竖版 HTML 幻灯片（1080×1920）
│   ├── slide_001.html
│   ├── slide_002.html
│   └── ...
├── supertonic/         # 配音+字幕（紧凑模式）
├── images/             # 竖版截图（1080×1920）
├── segments/           # 编码中间片段
├── cover/              # ★ v6.8 双封面
│   ├── cover_3_4.png       # 3:4封面（1080×1440）← 抖音视频封面
│   └── cover_9_16.png      # 9:16首帧（1080×1920）← 视频缩略图
├── subtitles.srt       # 大字号字幕
├── manifest.json
├── design_review_report.json   # 设计审核报告
├── douyin_content_review.json  # ★ v6.8 抖音内容审核报告
├── douyin_script.json          # ★ v6.8 抖音短视频脚本（优化后）
├── reports/
│   └── {project}_analysis_brief.md  # ★ v6.8 精简解析报告
└── {title}_douyin.mp4    # ★ 竖版短视频（1080×1920，≤90秒）
```

---

## v6.8 Obsidian 模块笔记

```markdown
---
title: 抖音短视频产线
module_id: douyin_short_pipeline
version: 1.0
---

# 抖音短视频产线模块

## 功能描述
独立于长视频产线的抖音短视频专用产线，90秒限时，竖版9:16，3:4封面。

## 独有特性
- 精简3步深度解析（vs 长视频6步）
- 强制3秒Hook开头
- 抖音爆款标题优化器
- 双封面系统（3:4 + 9:16）
- 抖音专项内容审核
- 竖版幻灯片布局适配

## 自主学习记录
- [2026-06-05] 初始版本上线

## 依赖模块
- [[Harness大脑记忆模块]]（短视频创作偏好）
- [[品牌风格库]]（竖版适配）
- [[UI设计审核员]]（竖版专项审核）
- [[ECC高效引擎]]（短视频积分预算更少）
```

---

## v6.7 新增：UI 设计审核员 + 品牌风格库 + UI-UX 智能风格引擎

### 核心变化一览

| 维度 | v6.6 | v6.7 |
|------|-------|-------|
| 页面主题来源 | 手写20种固定主题 | ✅ **品牌风格库**（54个知名品牌设计系统）+ **UI-UX风格引擎**（50+风格智能匹配）+ 原有20种 |
| 封面主题来源 | 基础平台适配 | ✅ **品牌封面模板**（54品牌封面规范）+ **UI-UX配色引擎**（18配色方案+10排版组合） |
| 设计审核 | 无专门审核（仅QA质检内容完整性） | ✅ **UI设计审核员**（6维度审核+自动修复+评分体系） |
| 风格推荐 | 固定规则推荐 | ✅ **自进化风格引擎**（SQLite+遗传算法+用户反馈循环） |
| 品牌一致性 | 无 | ✅ **跨幻灯片品牌一致性检查**（字体/色彩/间距/层级统一性） |
| 封面质量保障 | 延迟生成+基础模板 | ✅ **封面设计审核**（视觉冲击力/可读性/品牌一致性/平台适配） |

### 融合来源

| 来源项目 | 类型 | 贡献内容 |
|----------|------|----------|
| **awesome-design-md** | 品牌设计系统库（54个品牌） | Google Stitch 格式的完整设计系统：视觉主题、配色方案、排版规则、组件样式、布局原则、深度与层级、设计规范、响应式行为、AI提示指南 |
| **ui-ux-ultra** | UI/UX 设计智能引擎 | 50+ UI风格（BM25搜索）、20条行业推理规则、18个配色方案、10个排版组合（含中文优化）、7种落地页模式、3种仪表盘风格、自进化引擎 |

### v6.7 工作流程变化

```
[原有流程不变] ... [5] 生成 HTML 幻灯片 ...
    ↓
[5.5] ★ UI 设计审核（v6.7 新增）
    ├─ 页面内容审核（6维度检查）
    ├─ 品牌一致性审核
    ├─ 自动修复可修复问题
    └─ 审核不通过 → 重新生成幻灯片（使用风格引擎推荐优化方案）
    ↓
[原有流程不变] ... [8] 视频封面自动生成 ...
    ↓
[8.5] ★ 封面设计审核（v6.7 新增）
    ├─ 视觉冲击力评分
    ├─ 可读性检查
    ├─ 品牌一致性检查
    ├─ 平台适配检查
    └─ 审核不通过 → 重新生成封面（使用品牌风格库优化）
    ↓
[原有流程继续] → [9] 合成 → [10] QA → ...
```

---

## v6.7 详细设计：UI 设计审核员模块

### 一、模块定位

UI 设计审核员是 v6.7 新增的**视觉质量把关**模块，位于 HTML 幻灯片生成后和视频封面生成后各执行一次，确保产出的页面和封面达到专业设计水准。

```
[HTML 幻灯片生成] → ★ 页面设计审核 → [截图]
[封面设计生成] → ★ 封面设计审核 → [视频合成]
```

**核心目标**：让每个生成的视频页面和封面都具备专业设计师水准的视觉效果。

### 二、页面内容设计审核（6维度）

#### 审核维度与评分标准

| 维度 | 权重 | 审核内容 | 评分规则（0-10） |
|------|------|----------|-----------------|
| **色彩和谐度** | 20% | 主色/辅色/背景色搭配是否和谐；对比度是否足够（WCAG AA）；渐变方向是否合理 | ≥8：和谐舒适；5-7：轻微不协调；<5：严重冲突 |
| **排版层次感** | 20% | 标题/正文/注释字号对比（≥1.5:1）；行间距（1.4-1.8）；段落间距；字体一致性 | ≥8：层次分明；5-7：对比不足；<5：层次混乱 |
| **视觉平衡** | 15% | 元素分布是否均衡；留白是否合理（≥15%页面面积）；重心是否稳定 | ≥8：平衡舒适；5-7：偏重一侧；<5：严重失衡 |
| **信息密度** | 15% | 单页信息量是否适中（3-6个要点）；文字密度（每行≤40字）；是否有过载或空洞 | ≥8：密度适中；5-7：略密/略空；<5：严重过载/空洞 |
| **动态效果质量** | 15% | 动画是否增强理解（vs 装饰性）；缓动是否自然；动画时长是否合适（0.3-0.8s） | ≥8：恰到好处；5-7：略显多余/不足；<5：喧宾夺主/死板 |
| **品牌一致性** | 15% | 跨页面字体统一；色彩统一；间距统一；组件风格统一 | ≥8：高度一致；5-7：轻微偏差；<5：风格割裂 |

#### 页面设计审核器

```python
class PageDesignReviewer:
    """页面内容设计审核员 - v6.7"""

    # 审核维度配置
    DIMENSIONS = {
        "color_harmony": {"weight": 0.20, "min_score": 6.0},
        "typography_hierarchy": {"weight": 0.20, "min_score": 6.0},
        "visual_balance": {"weight": 0.15, "min_score": 5.5},
        "information_density": {"weight": 0.15, "min_score": 5.5},
        "animation_quality": {"weight": 0.15, "min_score": 5.0},
        "brand_consistency": {"weight": 0.15, "min_score": 6.0},
    }
    OVERALL_MIN_SCORE = 6.0  # 总分低于6分需要重新生成

    def review(self, html_dir: str, style_config: dict) -> DesignReviewReport:
        """
        审核所有 HTML 幻灯片的设计质量

        Args:
            html_dir: HTML 幻灯片目录
            style_config: 当前使用的主题配置

        Returns:
            DesignReviewReport: 包含各维度评分、问题列表、修复建议
        """
        results = {}

        for html_file in sorted(Path(html_dir).glob("*.html")):
            slide_result = self._review_single(html_file, style_config)
            results[html_file.name] = slide_result

        # 品牌一致性跨页面审核
        consistency = self._review_cross_slide_consistency(results)

        return DesignReviewReport(
            slides=results,
            consistency=consistency,
            overall_score=self._calc_overall(results),
            issues=self._collect_issues(results),
            auto_fixes=self._generate_auto_fixes(results),
            recommendations=self._generate_recommendations(results)
        )

    def _review_color_harmony(self, html_content: str) -> DimensionScore:
        """色彩和谐度审核 — 基于 ui-ux-ultra 18配色方案验证"""
        colors = self._extract_colors(html_content)
        issues = []

        # 对比度检查（WCAG AA 标准）
        for text_color, bg_color in self._get_text_bg_pairs(html_content):
            contrast = self._calc_contrast_ratio(text_color, bg_color)
            if contrast < 4.5:
                issues.append(f"对比度不足 {contrast:.1f}:1（需≥4.5:1）")

        # 色彩数量检查
        if len(set(colors)) > 6:
            issues.append(f"色彩过多（{len(set(colors))}种），建议≤6种")

        # 色彩和谐度评分（基于色彩距离矩阵）
        harmony = self._calc_color_harmony_score(colors)
        return DimensionScore(score=harmony, issues=issues)

    def _review_typography(self, html_content: str) -> DimensionScore:
        """排版层次感审核 — 基于 awesome-design-md 排版规则验证"""
        fonts = self._extract_fonts(html_content)
        sizes = self._extract_font_sizes(html_content)
        issues = []

        # 字号层级检查（标题 vs 正文）
        if sizes:
            max_size, min_size = max(sizes), min(sizes)
            if max_size / max(min_size, 1) < 1.5:
                issues.append(f"字号对比不足 {max_size/min_size:.1f}:1（建议≥1.5:1）")

        # 行间距检查
        line_heights = self._extract_line_heights(html_content)
        for lh in line_heights:
            if lh < 1.3 or lh > 2.0:
                issues.append(f"行间距异常 {lh}（建议1.4-1.8）")

        # 字体数量检查（≤2种）
        if len(set(fonts)) > 2:
            issues.append(f"字体过多（{len(set(fonts))}种），建议≤2种")

        return DimensionScore(score=self._calc_typo_score(issues), issues=issues)

    def _review_brand_consistency(self, all_results: dict) -> ConsistencyReport:
        """跨页面品牌一致性审核"""
        consistency = ConsistencyReport()
        slide_styles = [r.extracted_style for r in all_results.values()]

        # 字体一致性
        font_sets = [set(s.fonts) for s in slide_styles]
        if not all(fs == font_sets[0] for fs in font_sets):
            consistency.issues.append("跨页面字体不统一")
            consistency.scores.fonts = 5.0

        # 色彩一致性
        color_sets = [set(s.primary_colors) for s in slide_styles]
        if not all(cs == color_sets[0] for cs in color_sets):
            consistency.issues.append("跨页面主色不统一")
            consistency.scores.colors = 5.0

        # 间距一致性
        spacing_sets = [s.spacing_rules for s in slide_styles]
        if not all(ss == spacing_sets[0] for ss in spacing_sets):
            consistency.issues.append("跨页面间距规则不统一")
            consistency.scores.spacing = 5.5

        return consistency
```

### 三、封面设计审核（4维度）

| 维度 | 权重 | 审核内容 | 评分规则 |
|------|------|----------|----------|
| **视觉冲击力** | 30% | 第一眼吸引力；色彩饱和度；图像/图形质量；是否有记忆点 | ≥8：强烈吸引；5-7：平庸；<5：无吸引力 |
| **文字可读性** | 25% | 标题字号（≥封面宽度8%）；标题与背景对比度（≥4.5:1）；文字层级清晰 | ≥8：清晰易读；5-7：勉强可读；<5：难以辨认 |
| **品牌一致性** | 25% | 封面风格与视频内容一致；配色与幻灯片风格协调；字体风格统一 | ≥8：高度一致；5-7：轻微违和；<5：风格割裂 |
| **平台适配** | 20% | 尺寸符合平台规范；安全区域留白（边缘15%无关键信息）；缩略图可见性 | ≥8：完美适配；5-7：轻微裁切；<5：关键信息被裁 |

#### 封面设计审核器

```python
class CoverDesignReviewer:
    """封面设计审核员 - v6.7"""

    PLATFORM_SPECS = {
        "bilibili": {"width": 1920, "height": 1080, "ratio": "16:9", "safe_zone": 0.15},
        "douyin": {"width": 1080, "height": 1920, "ratio": "9:16", "safe_zone": 0.15},
        "xiaohongshu": {"width": 1080, "height": 1440, "ratio": "3:4", "safe_zone": 0.12},
    }

    def review(self, cover_image_path: str, cover_html: str,
               platform: str, video_style: dict) -> CoverReviewReport:
        """审核封面设计质量"""
        specs = self.PLATFORM_SPECS[platform]

        return CoverReviewReport(
            visual_impact=self._review_visual_impact(cover_html),
            readability=self._review_readability(cover_html, specs),
            brand_consistency=self._review_brand_match(cover_html, video_style),
            platform_compliance=self._review_platform(cover_html, specs),
            overall_score=0,  # 加权计算
            improvement_suggestions=[]
        )

    def _review_visual_impact(self, cover_html: str) -> ImpactScore:
        """视觉冲击力审核"""
        scores = {}

        # 色彩饱和度
        saturation = self._analyze_saturation(cover_html)
        scores["saturation"] = min(10, saturation * 10)  # 0-100 → 0-10

        # 元素丰富度（至少3个视觉元素）
        elements = self._count_visual_elements(cover_html)
        scores["elements"] = min(10, elements * 2.5)

        # 布局动感（非纯居中对称）
        dynamism = self._analyze_layout_dynamism(cover_html)
        scores["dynamism"] = dynamism

        return ImpactScore(**scores, weighted_avg=...)

    def _review_readability(self, cover_html: str, specs: dict) -> ReadabilityScore:
        """文字可读性审核"""
        # 标题字号 ≥ 宽度8%
        title_font_size = self._extract_title_size(cover_html)
        min_size = specs["width"] * 0.08
        if title_font_size < min_size:
            return ReadabilityScore(passed=False, reason=f"标题字号{title_font_size}px < 最低{min_size:.0f}px")

        # 对比度 ≥ 4.5:1
        contrast = self._calc_title_contrast(cover_html)
        if contrast < 4.5:
            return ReadabilityScore(passed=False, reason=f"对比度{contrast:.1f}:1 < 4.5:1")

        # 安全区域检查（边缘15%无关键信息）
        safe_zone = self._check_safe_zone(cover_html, specs["safe_zone"])
        return ReadabilityScore(passed=safe_zone.ok, ...)
```

### 四、设计审核自动修复机制

| 问题类型 | 自动修复策略 | 是否可自动修复 |
|----------|-------------|---------------|
| 对比度不足 | 增大字号/调整颜色/添加文字阴影 | ✅ 可自动修复 |
| 字号对比不足 | 调大标题字号/调小正文字号 | ✅ 可自动修复 |
| 色彩过多 | 合并相近色彩/移除低频色 | ✅ 可自动修复 |
| 行间距异常 | 调整为1.5-1.6 | ✅ 可自动修复 |
| 视觉失衡 | 调整元素位置/添加平衡元素 | ✅ 可自动修复 |
| 品牌不一致 | 统一为品牌规范字体/色彩 | ✅ 可自动修复 |
| 封面安全区域违规 | 缩小元素/调整布局 | ✅ 可自动修复 |
| 设计风格过时 | 推荐新风格（需确认） | ❌ 需人工确认 |

#### 自动修复流程

```
[设计审核] → 检测问题列表
    ↓
[问题分类]
    ├─ 可自动修复 → 直接修复 → 重新审核 → 通过则继续
    ├─ 需风格调整 → 使用 UI-UX 风格引擎推荐新方案 → 重新生成 → 审核通过
    └─ 需人工确认 → 输出修复建议报告 → 暂停等待确认
    ↓
[审核通过] → 继续（截图/合成）
```

---

## v6.7 详细设计：品牌风格库（awesome-design-md 融合）

### 一、品牌风格库架构

将 awesome-design-md 的 54 个品牌设计系统作为高质量主题来源，每个品牌提供完整的 Google Stitch DESIGN.md 格式规范。

#### 品牌列表（按风格分类）

**科技/开发者工具**（16个）：
| 品牌 | 风格特征 | 适用视频类型 |
|------|----------|-------------|
| Vercel | 极简黑白、等宽字体、锐利几何 | 前端框架、部署工具、开发者平台 |
| Stripe | 渐变紫色、优雅曲线、精确排版 | 支付API、金融科技、SaaS |
| Linear | 深灰蓝、流畅动画、效率感 | 项目管理、效率工具、团队协作 |
| Notion | 暖白背景、圆润边角、柔和阴影 | 知识管理、笔记工具、协作平台 |
| GitHub | 深色主题、绿色accent、代码友好 | 开源项目、代码工具、DevOps |
| Figma | 多彩渐变、工具感UI、协作标识 | 设计工具、UI组件库、原型工具 |
| Cursor | 深色代码编辑器风格、AI光效 | AI编程工具、代码编辑器、IDE |
| Claude | 暖色调、学术感、可信赖 | AI助手、研究工具、知识类 |
| Apple | 极简奢华、大量留白、衬线标题 | 高端产品、设计理念、硬件 |
| IBM | 经典蓝色、网格系统、企业感 | 企业级工具、云服务、数据平台 |
| Supabase | 深色+绿色accent、开发者友好 | 后端即服务、数据库、API |
| Docker | 蓝色海洋风格、容器意象 | 容器化、DevOps、基础设施 |
| Tailwind | 紫蓝渐变、实用主义、CSS框架 | CSS框架、前端工具、UI组件 |
| Next.js | 黑白高对比、性能感、Vercel生态 | React框架、全栈开发、SSR |
| Vue.js | 绿色品牌色、渐进式、友好感 | JS框架、前端开发、MVVM |
| TypeScript | 蓝色品牌色、精确感、类型安全 | 编程语言、类型系统、开发工具 |

**AI/数据/云**（12个）：
| 品牌 | 风格特征 | 适用视频类型 |
|------|----------|-------------|
| OpenAI | 深色极简、现代感、未来科技 | AI模型、大语言模型、AGI |
| Anthropic | 暖棕色、安全可靠、学术感 | AI安全、对齐研究、AI助手 |
| Hugging Face | 黄色品牌色、友好社区、模型中心 | ML模型、NLP、开源AI |
| Databricks | 橙色品牌色、数据湖、企业数据 | 数据工程、大数据、AI平台 |
| Snowflake | 冰蓝色、云数据仓库、精确 | 数据仓库、云服务、SQL |
| PostgreSQL | 深蓝、可靠、数据库权威 | 数据库、SQL、后端存储 |
| Redis | 红色品牌色、高性能、缓存 | 缓存、内存数据库、高性能 |
| LangChain | 绿色链式意象、LLM编排 | AI应用、RAG、Agent框架 |
| Composio | 深色+多彩accent、AI工具编排 | AI工作流、工具集成、Agent |
| voltagent | 能量蓝+紫渐变、Agent框架 | AI Agent、自动化、工作流 |
| coinbase | 深蓝+蓝色渐变、金融信任 | 加密货币、区块链、金融科技 |
| wise | 绿色清新、透明金融、跨国 | 金融科技、支付、跨境 |

**创意/社交/其他**（26个）：
Airbnb, Superhuman, Sanity, SpaceX, wise 等...

### 二、品牌设计系统结构

每个品牌设计系统包含 9 个标准化部分：

```markdown
# {品牌名} Design System

## 1. Visual Theme（视觉主题）
- 设计理念/核心风格关键词
- 情感基调/品牌调性

## 2. Color Palette（配色方案）
- Primary/Secondary/Accent/Background/Surface/Text 颜色
- 渐变定义
- 暗色/亮色模式对比

## 3. Typography Rules（排版规则）
- 字体家族（标题/正文/代码）
- 字号阶梯
- 字重规范
- 行高/字间距

## 4. Component Styles（组件样式）
- 按钮样式（主/次/幽灵）
- 卡片样式（圆角/阴影/内边距）
- 输入框/选择器
- 导航组件

## 5. Layout Principles（布局原则）
- 网格系统（列数/间距）
- 响应式断点
- 容器最大宽度

## 6. Depth & Layering（深度与层级）
- 阴影阶梯（0-5级）
- Z-index 规范
- 模糊/叠加效果

## 7. Design Tokens（设计规范）
- CSS 变量名映射
- 间距阶梯（4/8/12/16/24/32/48/64）
- 动画时长阶梯

## 8. Responsive Behavior（响应式行为）
- 断点策略
- 字体缩放规则
- 布局切换规则

## 9. AI Prompt Guide（AI提示指南）
- 用自然语言描述该品牌风格的AI提示词
- 用于生成匹配品牌风格的HTML/CSS
```

### 三、品牌主题使用方式

```bash
# 使用品牌主题生成幻灯片
python scripts/auto_knowledge_video.py --script tutorial.json --brand-theme vercel

# 使用品牌主题生成封面
python scripts/auto_knowledge_video.py --script tutorial.json --brand-theme stripe --generate-cover

# 查看所有可用品牌
python scripts/auto_knowledge_video.py --list-brand-themes

# 智能匹配品牌（根据项目类型自动推荐）
python scripts/auto_knowledge_video.py --script tutorial.json --auto-brand

# 品牌主题 + 自定义覆盖
python scripts/auto_knowledge_video.py --script tutorial.json --brand-theme github --style-override "accent_color=#ff6600"
```

### 四、智能品牌匹配算法

```python
class BrandMatcher:
    """智能品牌匹配器 - 根据项目特征自动推荐最合适的品牌主题"""

    # 项目特征 → 品牌映射规则
    MATCHING_RULES = {
        "frontend_framework": ["vercel", "nextjs", "tailwind", "vuejs", "angular"],
        "backend_api": ["stripe", "supabase", "firebase"],
        "ai_ml": ["openai", "anthropic", "huggingface", "langchain"],
        "database": ["postgresql", "redis", "mongodb", "databricks"],
        "devops": ["docker", "github", "gitlab", "jenkins"],
        "design_tool": ["figma", "framer", "sketch"],
        "mobile_app": ["apple", "google", "react-native"],
        "blockchain": ["coinbase", "ethereum", "solana"],
    }

    def match(self, project_info: dict, analysis_report: str) -> list[BrandRecommendation]:
        """基于项目信息智能匹配品牌"""
        # 1. 从项目信息提取特征标签
        features = self._extract_features(project_info, analysis_report)

        # 2. 规则匹配 + BM25语义搜索（基于 ui-ux-ultra 搜索引擎）
        rule_matches = self._rule_match(features)
        semantic_matches = self._semantic_search(analysis_report)

        # 3. 综合排序
        recommendations = self._rank_and_merge(rule_matches, semantic_matches)

        return recommendations  # 返回 Top-5 推荐，附匹配理由

    def _extract_features(self, project_info, analysis_report):
        """从深度解析报告中提取项目特征"""
        features = []

        # 技术栈检测
        for keyword, brands in self.MATCHING_RULES.items():
            if keyword in project_info.get("tech_stack", {}):
                features.append(keyword)

        # 行业检测
        industry_keywords = {
            "fintech": ["payment", "banking", "finance"],
            "healthcare": ["medical", "health", "clinical"],
            "gaming": ["game", "unity", "unreal"],
            "education": ["learn", "course", "tutorial"],
        }
        for industry, kws in industry_keywords.items():
            if any(kw in analysis_report.lower() for kw in kws):
                features.append(industry)

        return features
```

---

## v6.7 详细设计：UI-UX 智能风格引擎

### 一、引擎架构

基于 ui-ux-ultra 的 BM25 搜索引擎 + 自进化算法，为视频幻灯片和封面提供智能风格推荐。

```
[项目深度解析报告]
    ↓
[UI-UX 风格引擎]
    ├─ 风格搜索（BM25，50+ 风格库）
    ├─ 行业推理（20 条行业规则）
    ├─ 配色推荐（18 个配色方案）
    ├─ 排版推荐（10 个排版组合，含中文优化）
    ├─ 落地页模式匹配（7 种模式）
    └─ 自进化增强（SQLite + 遗传算法）
    ↓
[输出：完整设计系统配置]
    ├─ style_name: "Cyberpunk UI"
    ├─ color_palette: {primary, secondary, accent, bg, text}
    ├─ typography: {heading: "Noto Sans SC", body: "LXGW WenKai", ...}
    ├─ layout_pattern: "Hero-Centric"
    ├─ anti_patterns: ["避免纯黑背景", "避免过多动画"]
    └─ design_tokens: CSS 变量完整定义
```

### 二、风格引擎与视频生成的集成点

#### 集成点1：幻灯片主题生成（步骤5前）

```python
# 在生成 HTML 幻灯片前，调用风格引擎获取设计配置
design_system = ui_ux_engine.generate(
    query=f"{project_name} {project_type} 讲解视频",
    industry=detected_industry,
    preferences=harness_memory.get_personal("style_prefs")
)

# 将设计系统转换为幻灯片 CSS 变量
slide_css = design_system.to_css_variables()
# → --color-primary: #6366f1
# → --color-bg: #0f172a
# → --font-heading: 'Noto Sans SC', sans-serif
# → --font-body: 'LXGW WenKai', serif
# → --spacing-unit: 8px
# → --border-radius: 12px
# → --shadow-sm: 0 1px 2px rgba(0,0,0,0.05)
```

#### 集成点2：封面设计生成（步骤8前）

```python
# 在生成封面时，使用风格引擎获取配色和排版
cover_design = ui_ux_engine.generate_cover_config(
    platform=platform,
    style_name=design_system.style_name,
    title=script["title"],
    brand_theme=selected_brand  # 品牌风格库覆盖
)
```

#### 集成点3：设计审核参考标准（步骤5.5/8.5）

```python
# 审核时，将风格引擎的设计规范作为审核参考标准
reviewer = PageDesignReviewer(
    reference_standard=design_system,
    brand_spec=brand_theme_spec  # 如果使用了品牌主题
)
```

### 三、风格引擎自进化与记忆联动

```python
# 风格引擎的学习信号来源
LEARNING_SIGNALS = {
    "design_review_scores": "设计审核评分 → 哪些风格得分高",
    "cover_click_rates": "封面点击率 → 哪种配色/排版更吸引人",
    "user_feedback": "用户偏好 → 直接反馈喜欢的风格",
    "platform_performance": "平台表现 → 哪种风格在哪个平台表现更好",
}

# 联动 Harness 记忆系统
def evolve_style_engine(review_report, platform_stats):
    # 写入 L1 情景经验
    harness.save_episodic("style_reviews", {
        "style": current_style,
        "score": review_report.overall_score,
        "issues": review_report.issues
    })

    # 更新 L2 语义知识（风格→视频类型映射规则）
    if review_report.overall_score >= 8.0:
        harness.save_semantic("style_rules", {
            "rule": f"{current_style} 适合 {video_type} 类视频",
            "confidence": 0.9
        })

    # 更新 L3 个性化偏好
    harness.update_personal("preferred_brand_themes", current_brand_theme, confidence=0.85)
```

---

## v6.7 详细设计：页面主题风格升级

### 一、主题选择架构（三级选择）

```
[主题选择]
    ├─ Level 1: 品牌主题（--brand-theme）
    │   └─ 54个知名品牌设计系统，最高质量
    ├─ Level 2: UI-UX 风格引擎推荐（--ui-ux-style）
    │   └─ 50+ 智能匹配风格，基于项目类型推荐
    └─ Level 3: 原有固定主题（--style）
        └─ 20 种手写主题（保持兼容）

优先级：品牌主题 > UI-UX推荐 > 固定主题
```

### 二、新增强制参数

| 参数 | 默认值 | 说明 |
|------|--------|------|
| `--brand-theme` | `auto` | v6.7 品牌主题：54品牌名/`auto`（智能匹配）/`none`（不使用） |
| `--auto-brand` | `False` | 自动根据项目类型匹配品牌主题 |
| `--list-brand-themes` | `False` | 列出所有可用品牌主题 |
| `--ui-ux-style` | `auto` | v6.7 UI-UX风格引擎：`auto`/具体风格名/`none` |
| `--design-review` | `True` | v6.7 启用UI设计审核（页面+封面） |
| `--no-design-review` | `False` | 跳过设计审核 |
| `--design-review-strict` | `False` | 严格模式（总分<7分则拒绝，默认6分） |
| `--cover-review` | `True` | v6.7 启用封面设计审核 |
| `--style-override` | `None` | 覆盖品牌主题的特定属性（JSON字符串） |

### 三、页面CSS变量增强

品牌主题和UI-UX引擎产出的 CSS 变量（远超原有20种主题）：

```css
/* 品牌主题 CSS 变量示例（以 Vercel 为例） */
:root {
  /* 色彩系统 */
  --color-primary: #000000;
  --color-secondary: #666666;
  --color-accent: #0070f3;
  --color-bg: #ffffff;
  --color-surface: #fafafa;
  --color-text: #111111;
  --color-text-secondary: #666666;
  --color-border: #eaeaea;

  /* 渐变 */
  --gradient-primary: linear-gradient(135deg, #000 0%, #333 100%);
  --gradient-accent: linear-gradient(135deg, #0070f3 0%, #00a8ff 100%);

  /* 排版 */
  --font-heading: 'Inter', 'Noto Sans SC', sans-serif;
  --font-body: 'Inter', 'Noto Sans SC', sans-serif;
  --font-mono: 'JetBrains Mono', 'Fira Code', monospace;
  --font-size-hero: 72px;
  --font-size-h1: 48px;
  --font-size-h2: 32px;
  --font-size-body: 18px;
  --font-size-caption: 14px;
  --font-weight-heading: 800;
  --font-weight-body: 400;
  --line-height-heading: 1.1;
  --line-height-body: 1.6;

  /* 间距 */
  --spacing-xs: 4px;
  --spacing-sm: 8px;
  --spacing-md: 16px;
  --spacing-lg: 24px;
  --spacing-xl: 32px;
  --spacing-2xl: 48px;
  --spacing-3xl: 64px;

  /* 圆角 */
  --radius-sm: 4px;
  --radius-md: 8px;
  --radius-lg: 16px;
  --radius-full: 9999px;

  /* 阴影 */
  --shadow-sm: 0 1px 2px rgba(0,0,0,0.05);
  --shadow-md: 0 4px 6px rgba(0,0,0,0.07);
  --shadow-lg: 0 10px 15px rgba(0,0,0,0.1);
  --shadow-xl: 0 20px 25px rgba(0,0,0,0.15);

  /* 动画 */
  --duration-fast: 150ms;
  --duration-normal: 300ms;
  --duration-slow: 500ms;
  --easing-default: cubic-bezier(0.4, 0, 0.2, 1);
  --easing-in: cubic-bezier(0.4, 0, 1, 1);
  --easing-out: cubic-bezier(0, 0, 0.2, 1);
}
```

### 四、封面主题风格升级

#### 封面设计系统

每个品牌主题自动生成对应的封面模板，包含：

```python
class CoverDesignSystem:
    """封面设计系统 - 从品牌/风格引擎生成"""

    def generate(self, brand_theme: str, ui_ux_config: dict,
                title: str, platform: str) -> CoverDesign:
        """
        生成封面设计配置

        输出：
        - layout: 元素位置定义（标题/副标题/装饰/品牌色块）
        - colors: 从品牌/风格引擎获取的配色
        - typography: 字体、字号、字重
        - decorations: 装饰元素（渐变、几何图形、图案）
        - composition: 构图规则（三分法/居中/偏移/对角线）
        """
        # 品牌规范获取
        brand_spec = self.load_brand_spec(brand_theme)

        # 平台适配
        platform_rules = self.PLATFORM_RULES[platform]

        # 构图推荐
        composition = self.recommend_composition(
            title_length=len(title),
            platform=platform,
            brand_style=brand_spec.style_keywords
        )

        return CoverDesign(
            layout=...,
            colors=brand_spec.color_palette,
            typography=brand_spec.typography_rules,
            decorations=self._generate_decorations(brand_spec),
            composition=composition,
            safe_zone=platform_rules["safe_zone"]
        )
```

#### 平台封面适配规则

| 平台 | 构图策略 | 关键设计规则 |
|------|----------|-------------|
| **B站** (16:9) | 横向三栏式 / 左图右文 | 标题占60%宽度；左侧放项目Logo/图形；背景使用品牌渐变 |
| **抖音** (9:16) | 纵向上下分区 / 居中标题 | 标题居中偏上30%；底部留白放副标题/CTA；使用高饱和度色彩 |
| **小红书** (3:4) | 杂志封面式 / 亮点聚焦 | 大标题+小描述；柔和配色（参考品牌浅色模式）；留白充足 |
| **抖音短视频 3:4** (3:4) | 大字冲击式（v6.8） | 主标题≥72px加粗居中；高饱和度渐变背景；项目Emoji图标+标签区；品牌色装饰条；边缘12%安全区域 |
| **抖音竖版首帧** (9:16) | 纵向信息流（v6.8） | 大标题≥96px居中偏上40%；底部30%字幕安全区渐变；顶部项目名+Stars信息栏；深色背景优先 |

---

## v6.7 设计审核命令

```bash
# 启用设计审核（默认开启）
python scripts/auto_knowledge_video.py --script tutorial.json --design-review

# 严格审核模式（总分<7分拒绝）
python scripts/auto_knowledge_video.py --script tutorial.json --design-review-strict

# 跳过设计审核
python scripts/auto_knowledge_video.py --script tutorial.json --no-design-review

# 使用品牌主题
python scripts/auto_knowledge_video.py --script tutorial.json --brand-theme vercel

# 智能匹配品牌
python scripts/auto_knowledge_video.py --script tutorial.json --auto-brand

# 使用 UI-UX 风格引擎
python scripts/auto_knowledge_video.py --script tutorial.json --ui-ux-style cyberpunk

# 列出所有品牌主题
python scripts/auto_knowledge_video.py --list-brand-themes

# 品牌主题 + 风格覆盖
python scripts/auto_knowledge_video.py --script tutorial.json \
  --brand-theme stripe --style-override '{"accent_color": "#ff6b35"}'

# 组合使用：品牌主题 + UI-UX引擎 + 设计审核
python scripts/auto_knowledge_video.py --script tutorial.json \
  --brand-theme auto --ui-ux-style auto --design-review --design-review-strict
```

---

## v6.7 设计审核报告格式

设计审核完成后生成 `design_review_report.json`：

```json
{
  "review_version": "6.7",
  "timestamp": "2026-06-05T12:00:00Z",
  "page_review": {
    "total_slides": 15,
    "overall_score": 7.8,
    "dimensions": {
      "color_harmony": 8.2,
      "typography_hierarchy": 7.5,
      "visual_balance": 8.0,
      "information_density": 7.2,
      "animation_quality": 7.8,
      "brand_consistency": 8.5
    },
    "issues_found": 3,
    "auto_fixed": 2,
    "requires_manual": 1
  },
  "cover_review": {
    "overall_score": 8.1,
    "dimensions": {
      "visual_impact": 8.5,
      "readability": 7.8,
      "brand_consistency": 8.2,
      "platform_compliance": 7.9
    },
    "platform": "bilibili",
    "issues_found": 1,
    "auto_fixed": 1
  },
  "style_source": {
    "brand_theme": "github",
    "ui_ux_style": "dark-mode-oled",
    "matched_reason": "项目为GitHub开源项目，匹配GitHub品牌主题"
  },
  "recommendations": [
    "封面标题字号可增大至120px以增强缩略图可见性",
    "第7页信息密度偏高，建议拆分为两页"
  ]
}
```

---

## v6.7 依赖更新

| 依赖 | 用途 | 安装状态 |
|------|------|---------|
| `awesome-design-md` | v6.7 54品牌设计系统库 | ✅ 已安装（技能市场） |
| `ui-ux-ultra` | v6.7 UI/UX设计智能引擎（50+风格/18配色/10排版） | ✅ 已安装 |
| `design-reviewer` | v6.7 UI设计审核引擎（页面+封面） | 📦 内置（基于上述两个库） |

**品牌风格库路径**：`~/.workbuddy/skills-marketplace/skills/awesome-design-md/references/`
**UI-UX引擎路径**：`~/.workbuddy/skills/ui-ux-ultra/scripts/core.py`

---

## v6.7 Obsidian 模块笔记

```markdown
---
title: UI 设计审核员
module_id: design_reviewer
version: 1.0
---

# UI 设计审核员模块

## 功能描述
审核HTML幻灯片和视频封面的视觉设计质量，基于 awesome-design-md 和 ui-ux-ultra 的设计规范。

## 审核维度
- 页面：色彩和谐度、排版层次感、视觉平衡、信息密度、动态效果质量、品牌一致性
- 封面：视觉冲击力、文字可读性、品牌一致性、平台适配

## 自主学习记录
- [2026-06-05] 初始版本上线，集成54品牌+50+UI风格

## 依赖模块
- [[品牌风格库]]（awesome-design-md）
- [[UI-UX风格引擎]]（ui-ux-ultra）
- [[Harness大脑记忆模块]]（审核评分→记忆学习）
```


## v6.4 新增：ECC 高效内容创作引擎（速度优化 + 积分节省）

### 核心理念

**ECC（Efficient Content Creation）** = 用最少的AI调用次数和时间，产出同等质量的视频。

| 维度 | v6.3 | v6.4 ECC |
|------|-------|-----------|
| 脚本生成 | 每次全量AI生成 | **记忆复用 + 增量生成**（相似主题复用历史脚本） |
| HTML幻灯片 | 逐页独立生成 | **模板缓存 + 批量渲染**（复用公共布局，仅更新差异化内容） |
| 截图 | 顺序逐张截图 | **并行截图 + 缓存命中跳过** |
| 配音 | 逐句AI配音 | **缓存复用 + 批量并发**（相同文本不重复调用TTS） |
| 视频合成 | 顺序编码 | **并行编码 + 增量合成**（仅重新编码变更片段） |
| 封面生成 | AI生成每种规格 | **单次设计 + 多规格导出**（一个设计布局→三种尺寸） |
| 积分消耗 | 无优化 | **积分预算控制 + 自动降级**（预算不足时用edge-tts替代supertonic） |

### ECC 优化策略总览

```
ECC 引擎架构：

[输入解析]
    ↓
[ECC 决策层] ← 评估：缓存命中率预估 / 积分预算 / 时间预算
    ├─ 缓存策略：哪些步骤可跳过？
    ├─ 并行策略：哪些步骤可并发？
    ├─ 降级策略：积分不够怎么办？
    ↓
[按优化策略执行各步骤]
    ↓
[ECC 计费统计] ← 本次消耗多少积分？节省了多少？
```

### 积分节省效果预估

| 场景 | v6.3 积分消耗 | v6.4 ECC | 节省比例 |
|------|---------------|----------|----------|
| 全新主题视频（无缓存） | 100% | ~85% | 15% |
| 相似主题视频（有历史） | 100% | ~50% | 50% |
| 修改已有视频（改几页） | 100% | ~20% | 80% |
| 仅换配音/封面 | 100% | ~10% | 90% |
| 批量生成3个视频 | 300% | ~160% | 47% |

---





## v5.0 新增：HTML Supervisor 监督模式

**功能**：在生成视频前，先生成 HTML 预览文件供人工审查和修改，确保内容准确无误后再合成视频。

### 监督模式使用场景

- **内容校对**：检查生成的 HTML 内容是否正确显示
- **样式调整**：手动微调 CSS 样式
- **错误修复**：修复 bullets 显示异常、占位符未替换等问题
- **协作审查**：团队成员审查后再最终生成

### 监督模式命令

```bash
# 启用监督模式（生成预览后暂停，等待审查）
python scripts/auto_knowledge_video.py --script tutorial.json --supervise

# 指定审查目录
python scripts/auto_knowledge_video.py --script tutorial.json --supervise --review-dir ./my_review
```

### 监督模式工作流程

```
[1] 生成 HTML 幻灯片
    ↓
[2] HTML Supervisor 介入
    ├─ 保存所有 HTML 预览到 review/html_previews/
    ├─ 自动校验内容（检测空 bullets、损坏 emoji、未替换占位符等）
    ├─ 自动修复可修复的问题
    ├─ 生成审查报告 review/report_YYYYMMDD_HHMMSS.md
    ↓
[3] 暂停，等待人工审查
    ├─ 检查 review/html_previews/slide_XXX.html
    ├─ 修改需要调整的文件
    ↓
[4] 重新运行（去掉 --supervise）
    └─ 使用修改后的 HTML 继续合成视频
```

### 自动校验规则

| 问题类型 | 检测方式 | 自动修复 |
|----------|----------|----------|
| 空列表项 | `<li></li>` | ✅ 隐藏显示 |
| 损坏 emoji | Unicode 代理对异常 | ✅ 移除 |
| 模板占位符 | `{{ title }}` / `{{ points }}` | ❌ 需手动修复 |
| 空标题 | `<div class="title"></div>` | ✅ 隐藏显示 |
| 未闭合标签 | 标签不匹配 | ❌ 需手动修复 |

### 审查报告示例

```markdown
# HTML内容审查报告

**会话ID**: 20250522_165733
**幻灯片数**: 15

## 审查统计

| 状态 | 数量 |
|------|------|
| ✅ 已通过 | 12 |
| ✏️ 已修改 | 2 |
| ❌ 已拒绝 | 0 |
| ⏳ 待审查 | 1 |

## 详细记录

### Slide 3: Vuex核心概念
- **状态**: ✏️ modified
- **修复**: 空列表项: 修复 1 处
```

---

## v5.0 Hyperframes 深度升级（借鉴 heygen-com/hyperframes 开源项目）

输入知识内容，**一键生成**带网页演示的专业讲解视频（1920×1080 MP4）或抖音短视频（1080×1920 MP4，≤90秒）。

## v5.0 Hyperframes 深度升级（借鉴 heygen-com/hyperframes 开源项目）

v5.0 深度拆解 [Hyperframes 开源项目](https://github.com/heygen-com/hyperframes) 后，将10大核心设计理念融入 web-presentation-video：

| # | Hyperframes 亮点 | v5.0 实现 | 模块 |
|---|-----------------|---------|------|
| 1 | Layout Before Animation | Hero Frame 优先布局 | `LayoutEngine` |
| 2 | Frame Adapter Pattern | GSAP式时间轴→CSS适配 | `CompositionBuilder` |
| 3 | Scene Structure (build/breathe/resolve) | 三阶段场景编排 | `SceneDirector` |
| 4 | Velocity-Matched Transitions | 30+转场+速度匹配 | `TransitionEngine` |
| 5 | Visual Density (8-10 elements/scene) | 自动补充装饰层 | `DensityEnhancer` |
| 6 | Beat Direction & Rhythm | 场景节奏规划 | `RhythmPlanner` |
| 7 | Easing is Emotion | 15+缓动函数（情感语义） | `EasingPreset` |
| 8 | Depth Layers (BG/MG/FG) | 三层深度自动分配 | `SceneDirector` |
| 9 | Motion Principles | 反monoculture检查 | `MotionValidator` |
| 10 | HTML-native Composition | 声明式data-attribute模板 | `CompositionBuilder` |

### v5.0 核心新增概念

**场景三阶段** — 每个场景分 build(构建) / breathe(呼吸) / resolve(收束)，避免"全构建无呼吸"：
- Build (0-30%): 元素入场，交错出现，非同时
- Breathe (30-70%): 内容静止可见，一个环境动效让场景活着
- Resolve (70-100%): 出场或确定结束，出场比入场快

**缓动是情感** — 缓动不是技术选择，是情感表达：
- `CONFIDENT` (expo.out) → 自信、果断
- `PLAYFUL` (elastic.out) → 俏皮、惊喜
- `DREAMY` (sine.inOut) → 梦幻、柔和
- `SNAPPY` (power3.out) → 快速、干脆

**速度匹配转场** — 出场加速+blur，入场减速+blur清除，最快点在切口相遇：
```bash
# 32种转场可选
python scripts/auto_knowledge_video.py --script tutorial.json --transition velocity_matched
python scripts/auto_knowledge_video.py --script tutorial.json --transition whip_pan
python scripts/auto_knowledge_video.py --script tutorial.json --transition blur_through
```

**视觉密度** — 每场景至少8-10个视觉元素，2个装饰是用户没要求但你加的：
- BG: 径向辉光 / 超大模糊文字 / 颜色面板 / 胶片颗粒
- MG: 实际内容（卡片、统计、代码块）
- FG: 分割线 / 数据条 / 对位标记 / 品牌强调条

**反Monoculture检查** — 自动检测LLM视频通病：
- 所有缓动相同 → 警告
- 所有速度相同 → 警告
- 所有入场方向相同(y偏移+透明度) → 提示
- 第一个动画在t=0 → 提示

### v5.0 新增命令

```bash
# 启用 v5.0 增强分析
python scripts/auto_knowledge_video.py --script tutorial.json --hyperframes-v5

# 单独测试 Hyperframes v2 模块
python scripts/hyperframes_v2.py
```

---

## v4.0 Hyperframes 核心升级

**Hyperframes** = 超帧系统，让每个视频自动找到最适合的"帧结构"。

| 功能 | v3.0 | v4.0 |
|------|------|------|
| 帧率 | 固定30fps | ✅ **内容复杂度自适应（24/30/60fps）** |
| 编码 | 固定preset | ✅ **智能质量编码（fast/balanced/high_quality）** |
| 时长 | 配音决定 | ✅ **智能时长优化 + 目标时长约束** |
| 配乐 | 纯手动选择 | ✅ **情感分析自动推荐风格** |
| 章节 | 无 | ✅ **叙事帧架构：自动章节标记** |
| 进化 | 独立引擎 | ✅ **深度集成：学习历史持续优化** |
| 诊断 | 无 | ✅ **完整诊断报告（复杂度/帧率/章节/配乐）** |

### v4.0 新增命令

```bash
# 启用 Hyperframes 分析（默认开启）
python scripts/auto_knowledge_video.py --script tutorial.json

# 显示详细诊断报告
python scripts/auto_knowledge_video.py --script tutorial.json --verbose

# 指定目标时长（秒），Hyperframes 自动调整内容分配
python scripts/auto_knowledge_video.py --script tutorial.json --target-duration 300

# 指定配乐风格
python scripts/auto_knowledge_video.py --script tutorial.json --music-style energetic

# 跳过 Hyperframes（使用默认配置）
python scripts/auto_knowledge_video.py --script tutorial.json --no-hyperframes
```

### Hyperframes 工作原理

1. **内容复杂度分析**：评估幻灯片数量、要点密度、技术词汇、代码模式
2. **帧配置生成**：根据复杂度选择最优帧率/编码策略/码率
3. **叙事帧构建**：自动识别章节边界，生成知识点书签
4. **情感配乐推荐**：分析叙述语气，推荐配乐风格（energetic/calm/professional/neutral）
5. **进化学习**：记录每次生成到数据库，持续优化推荐

### 内容复杂度评分

| 分数 | 级别 | 推荐帧率 | 编码策略 | 配乐 |
|------|------|----------|----------|------|
| 0-30% | 简单 | 24fps | ultrafast | neutral |
| 30-60% | 中等 | 30fps | veryfast | professional |
| 60-100% | 复杂 | 30fps | medium | energetic/calm |

---

## v3.0 升级亮点（动画增强 + 页面转场 + HTML录制）

### v3.0 新增：10种HTML动画效果

通过 `--effects` 参数为HTML注入丰富的动画效果：

| 效果 | 说明 |
|------|------|
| `typewriter` | 标题逐字显示（打字机效果） |
| `gradient-flow` | 背景渐变缓慢流动 |
| `particles` | 浮动粒子装饰 |
| `count-up` | 数字滚动效果 |
| `pulse-glow` | 脉冲发光 |
| `float-decor` | 浮动装饰元素 |
| `shimmer` | 文字闪光扫过 |
| `bounce-in` | 元素弹入 |
| `rotate-in` | 元素旋转进入 |
| `scale-in` | 元素缩放进入 |

```bash
# 使用全部动画效果
python scripts/auto_knowledge_video.py --script tutorial.json --effects all

# 指定效果
python scripts/auto_knowledge_video.py --script tutorial.json --effects typewriter,particles,shimmer
```

### v3.0 新增：页面出入动画

通过 `--page-transition` 参数为相邻页面生成转场视频片段：

```bash
# 淡入淡出转场
python scripts/auto_knowledge_video.py --script tutorial.json --page-transition fade

# 滑动转场
python scripts/auto_knowledge_video.py --script tutorial.json --page-transition slideleft
```

支持的转场类型：`fade`、`slideleft`、`slideright`、`slideup`、`slidedown`、`zoom`、`flip`

### v3.0 新增：HTML录制模式

通过 `--record` 参数将HTML动画录制为视频片段（替代静态截图）：

```bash
# 录制模式（保留所有CSS动画）
python scripts/auto_knowledge_video.py --script tutorial.json --record --record-fps 10
```

录制方案：
- **优先**: Playwright（如已安装）- 最佳质量
- **备选**: html2image 多帧捕获 - 无额外依赖

---

**技术细节**：
- `generate_all_voiceovers` 使用 `asyncio.gather()` 并发执行
- 每个配音任务通过 `asyncio.to_thread(generate_voiceover, ...)` 转为真正的异步
- 自动检测 CPU 核心数，最多 8 个线程并行
- 支持缓存（跳过已存在的音频文件）

**完整优化历程**：
- v2.6：HTML 动画 + 转场支持
- v2.7：截图8线程 + 编码4进程 + 硬件加速
- v2.8：配音真正并行化（3-8倍提升）

---

## v2.7 升级亮点（并行优化 + 硬件加速）

| 优化项 | v2.6 | v2.7 |
|--------|------|------|
| 截图并行 | 4 线程 | ✅ **8 线程**（根据CPU核心数自适应） |
| 编码并行 | 2 进程 | ✅ **4 进程**（动态调整，16核CPU=4进程） |
| 转场编码 | 软件编码 | ✅ **硬件加速检测**（NVENC/QSV/AMF） |
| ffmpeg 参数 | 无 | ✅ **-threads 0**（自动检测CPU核心） |
| 配音生成 | 顺序执行 | ⏳ **待优化**（需重构 generate_all_voiceovers） |

**硬件加速支持**：
- **NVENC**（NVIDIA GPU）：使用 `h264_nvenc` 编码器，preset=p1（最快）
- **QSV**（Intel GPU）：使用 `h264_qsv` 编码器
- **AMF**（AMD GPU）：使用 `h264_amf` 编码器
- ** fallback**：自动检测失败则使用 `libx264` + `-threads 0`

**性能提升预估**：
- 截图速度：提升 **2倍**（4→8线程）
- 编码速度：提升 **1.5-2倍**（2→4进程 + 硬件加速）
- 转场编码：提升 **3-5倍**（硬件加速）

⚠️ **配音并行化** 尚未实现，将在 v2.8 中完成（需要重构 `generate_all_voiceovers`）

---

## v2.6 升级亮点（动画效果 + 转场支持）

| 功能 | v2.5 | v2.6 |
|------|------|------|
| HTML动画 | 静态页面 | ✅ **CSS动画：标题滑入、列表项交错淡入、分割线展开** |
| 页面转场 | ❌ 无 | ✅ **ffmpeg xfade：fade/slideleft/slideright 等8种** |
| 视觉丰富度 | 静态 | ✅ **emoji脉冲发光、背景浮动、副标题淡入** |

**新增 `--transition` 参数（28种转场效果）**：

| 类别 | 效果 | 说明 |
|------|------|------|
| 基础 | `none` | 快速拼接（默认，最快） |
| 基础 | `fade` | 淡入淡出 |
| 滑动 | `slideleft` / `slideright` / `slideup` / `slidedown` | 方向性滑动 |
| 形状 | `circleopen` / `circleclose` / `rectcrop` | 圆形/矩形裁剪 |
| 擦除 | `wipeleft` / `wiperight` / `wipeup` / `wipedown` | 擦除方向 |
| 压缩 | `squeezeleft` / `squeezeright` / `squeezeup` / `squeezedown` | 挤压变形 |
| 缩放 | `zoomin` / `zoomout` | 缩放过渡 |
| 颜色 | `fadeblack` / `fadewhite` | 通过黑/白屏过渡 |
| 平滑 | `smoothleft` / `smoothright` / `smoothup` / `smoothdown` | 平滑方向 |
| 特效 | `irisbox` / `hblur` / `pixelize` | 光圈/模糊/像素化 |
| 溶解 | `dissolve` | 溶解过渡 |

---

## v2.5 升级亮点（自主进化模块）

| 功能 | v2.4 | v2.5 |
|------|------|------|
| 学习能力 | ❌ 无 | ✅ **自动记录每次生成，学习最佳实践** |
| 参数推荐 | 固定参数 | ✅ **基于历史数据智能推荐风格/参数** |
| 模板选择 | 固定规则 | ✅ **进化后自适应最优模板** |
| 质量追踪 | 无 | ✅ **记录质量分数，迭代优化** |
| 用户反馈 | 无 | ✅ **支持评分，持续改进** |
| 统计数据 | 无 | ✅ **查看风格表现统计** |

**进化功能**：
- `video_evolution.py` - 核心进化引擎（数据库 + 遗传算法）
- `evolution_integration.py` - 追踪器（集成到生成流程）
- 自动学习最佳风格/参数组合
- 基于内容类型推荐最优设置
- 记录用户评分，持续改进推荐算法

## v2.4 升级亮点（速度优化）

| 优化项 | v2.3 | v2.4 |
|--------|------|------|
| 截图速度 | 顺序执行，每张 ~1-2秒 | ✅ **4线程并行**，速度提升 3-4倍 |
| 视频编码 | 顺序执行，每段 ~2-5秒 | ✅ **2进程并行**，速度提升 1.5-2倍 |
| 缓存支持 | 无，每次重新生成 | ✅ **跳过已生成文件**，重复运行更快 |
| FFmpeg编码 | preset=medium | ✅ **preset=ultrafast**，编码速度提升 3-5倍 |
| 1080p清晰度 | ✅ 保持 | ✅ **保持不变** |

**预计速度提升**：整体生成速度提升 3-5倍（以52张视频为例，从 ~15分钟 降至 ~3-5分钟）

## v2.3 升级亮点（相比 v2.2）

| 功能 | v2.2 | v2.3 |
|------|------|------|
| 分辨率 | 1280×720 | ✅ **1920×1080（1080p）** |
| Bug修复 | 有WindowsPath % int错误 | ✅ **已修复** |
| Emoji编码 | GBK崩溃 | ✅ **已修复** |
| QA质检 | 有bug | ✅ **已修复** |

## v2.1 升级亮点（相比 v2.0）

| 功能 | v2.0 | v2.1 |
|------|------|------|
| 字幕时间戳 | 整页一个SRT条目 | ✅ **每句话独立时间戳**（智能估算朗读时长）|
| QA 质检 | ❌ 无 | ✅ **自动质检 6 大项目**（视频/音频/截图/字幕/HTML/元数据）|
| 自动修复 | ❌ 无 | ✅ **自动修复 + 最多 3 轮重试** |
| 流水线 | 需手动调用 | ✅ **video_pipeline.py 一键端到端** |
| manifest | 手动记录 | ✅ **自动生成 manifest.json**（供 QA 使用）|

## v2.2 升级亮点（相比 v2.1）

| 功能 | v2.1 | v2.2 |
|------|------|------|
| 字幕-画面同步 | ❌ 每页一段，句子和画面可能不同步 | ✅ **每句话一张幻灯片，语音-字幕-画面完全对齐** |
| Emoji 装饰 | 固定主题装饰 | ✅ **关键词驱动动态 Emoji**（标题+要点自动匹配图标）|
| 流程编排 | HTML→配音→截图→字幕→合成 | ✅ **配音→HTML→截图→字幕→合成（配音先行）** |
| 模板 Emoji | ❌ 无 | ✅ **封面/结尾页支持 emoji 装饰动画** |
| 内容页 Emoji | 纯圆点 | ✅ **列表项 emoji 替换圆点，内容更生动** |

### Per-Sentence 模式工作原理

v2.2 彻底解决长页面字幕堆积问题：

1. **Step 1**：解析脚本 → 生成配音（每句话独立 mp3）
2. **Step 2**：配音列表 → 生成 HTML（每句话一张幻灯片）
   - 封面句（sentence_idx==0）：显示全叙述
   - 内容句：显示当前单句文本
3. **Step 3**：截图 → voice_001.png ~ voice_NNN.png
4. **Step 4**：字幕 → 每句话独立 SRT 条目（时长按字数比例分配）
5. **Step 5**：合成视频（每张截图对应一句配音）
6. **Step 6**：QA 质检
7. **Step 7**：输出 final.mp4

> 注：旧脚本（无 `--script` 参数）自动降级为 per-slide 模式（兼容）

## 核心用法（推荐）

```bash
# 推荐：使用流水线脚本（自动包含 QA 质检）
python scripts/video_pipeline.py --script tutorial.json

# 或者：直接使用核心脚本
python scripts/auto_knowledge_video.py --script tutorial.json

# 跳过 QA 质检（加速）
python scripts/video_pipeline.py --script tutorial.json --no-qa

# 指定 QA 重试次数
python scripts/video_pipeline.py --script tutorial.json --qa-rounds 5
```

---

## 快速开始

### 推荐用法：脚本JSON → 视频（端到端）

```bash
python scripts/auto_knowledge_video.py --script tutorial.json
```

一条命令完成：HTML幻灯片 → AI配音 → 截图 → 字幕 → **视频输出**

### 从Markdown/文本生成

```bash
python scripts/auto_knowledge_video.py --input notes.md --voice zh-CN-YunxiNeural
```

### 自定义样式和BGM

```bash
python scripts/auto_knowledge_video.py --script data.json --style tech --music bgm.mp3
```

---

## 工作流程（v6.6 项目深度解析）

```
输入（--script / --input / --topic / --url）
    ↓
[0] Harness 记忆检索（四层记忆）  ← ECC: 缓存命中则跳过语义检索
    ├─ L0 工作上下文恢复（中断恢复）
    ├─ L1 情景经验检索（历史选题/脚本）
    ├─ L2 语义知识注入（创作规则/模板）
    ├─ L3 个性化记忆加载（用户偏好）
    └─ 输出：结构化记忆上下文（受上下文预算约束）
    ↓
[ECC 决策层] ← ★ v6.4：评估缓存命中/积分预算/并行策略
    ├─ 输出：ECCPlan（哪些步骤跳过/并行/降级）
    ↓
[1] 解析脚本 JSON / Markdown / URL项目爬取
    ↓
[2] 选题生成 + 用户视角模拟评分（v6.2）  ← ECC: 相似主题可复用历史选题
    ↓
[3] ★ GitHub 项目深度解析（v6.6）← 确保内容充实的关键步骤
    ├─ [3.1] 项目信息采集（README/目录树/配置文件/源码）
    ├─ [3.2] 架构拆解（技术栈/架构模式/模块关系）
    ├─ [3.3] 核心特性分析（是什么→为什么→怎么做 + 代码片段）
    ├─ [3.4] 代码解读（核心文件逐段解读 + 设计模式）
    ├─ [3.5] 技术对比与应用场景（≥3竞品横向对比）
    └─ [3.6] 科普化转译（术语→比喻 + 一句话总结 + Hook）
    └─ 输出：{project}_analysis.md 深度解析报告
    ↓
[4] 脚本生成（基于解析报告，内容量校验）  ← ECC: 记忆复用+增量生成
    ├─ 强制约束：≥12页幻灯片
    ├─ 强制约束：每页 narration ≥100字
    ├─ 强制约束：预估时长 60-360秒（60秒-6分钟，硬限制）
    └─ 校验失败 → 自动补充内容直到达标
    ↓
[5] 生成 HTML 幻灯片（封面/内容/结尾自动识别）  ← ECC: 模板缓存+批量渲染
    │   ★ v6.7: 品牌风格库（54品牌）/ UI-UX风格引擎（50+风格智能匹配）
    │   ★ v6.7: 品牌主题优先级 > UI-UX推荐 > 原有固定主题
    ↓
[5.5] ★ UI 设计审核（v6.7 新增）
    ├─ 6维度页面审核（色彩和谐/排版层次/视觉平衡/信息密度/动画质量/品牌一致性）
    ├─ 跨页面品牌一致性检查
    ├─ 审核不通过 → 自动修复 / 使用UI-UX引擎推荐优化方案
    └─ 评分<6分 → 重新生成幻灯片
    ↓
[6] Supertonic 配音+字幕同步生成  ← ECC: 配音缓存+批量并发+积分降级
    ├─ 高质量神经网络语音（或降级edge-tts）
    ├─ ASR反向校验字幕对齐
    └─ 输出：voice_XXX.mp3 + voice_XXX.srt
    ↓
[7] HTML → PNG 截图（html2image / Playwright录制）  ← ECC: 缓存命中跳过+并行截图
    ↓
[8] 视频封面自动生成（延迟到QA后）  ← ECC: 单次设计→多规格导出+缓存复用
    │   ★ v6.7: 品牌封面模板（54品牌规范）/ UI-UX配色引擎（18配色+10排版）
    ├─ B站/YouTube 16:9（1920×1080）
    ├─ 抖音 9:16（1080×1920）
    └─ 小红书 3:4（1080×1440）
    ↓
[8.5] ★ 封面设计审核（v6.7 新增）
    ├─ 4维度审核（视觉冲击力/文字可读性/品牌一致性/平台适配）
    ├─ 安全区域检查（边缘15%无关键信息）
    └─ 审核不通过 → 使用品牌风格库优化 → 重新生成
    ↓
[9] ffmpeg 合成（superpowers 编排）：  ← ECC: 增量合成+并行编码+硬件加速
    ├─ 图片+音频 → 单段MP4 × N
    ├─ concat 拼接
    ├─ BGM 混音（可选）
    ├─ 封面嵌入（可选）
    └─ manifest.json 生成
    ↓
[10] QA 质检（6大检查项 + 内容量校验 + 自动修复）
    ↓
[11] Harness 记忆写入（四层记忆）  ← ECC: 缓存本次结果到L1/L2
    ├─ L1 保存情景经验（决策轨迹+解析报告+用户反馈）
    ├─ L2 语义知识更新（经验巩固+规则提炼）
    ├─ L3 个性化偏好微调（风格/主题/平台偏好更新）
    ├─ 记忆生命周期管理（压缩→巩固→遗忘→防投毒）
    ├─ 更新 Obsidian 模块笔记 + 关系图谱
    └─ 所有模块自主学习本次经验
    ↓
[ECC 积分消耗报告] ← ★ v6.4：输出节省统计
    ↓
输出 ✅ MP4 视频 + 封面图片 + 深度解析报告 + qa_report.json + ecc_report.md

> **v6.8 双产线模式**：
> - `--mode long-video`（默认）：16:9横版长视频，**60秒-6分钟**，≥12页，完整6步深度解析
> - `--mode douyin-short`：9:16竖版短视频，≤90秒，5-8页，精简3步解析，3:4封面+9:16首帧
```

> **ECC 并行策略**：步骤 [3.1]-[3.2]（README采集+目录树）可并行；[5] 幻灯片生成、[6] 配音、[8] 封面设计可并行。
> **ECC 降级链**：supertonic → edge-tts（配音）；AI封面 → CSS封面（封面）；全量解析 → 增量解析（项目更新时）。
> **内容量保障**：步骤 [3] 深度解析 → [4] 脚本生成 + 内容量校验（60秒-6分钟） → [10] QA二次校验，三道防线确保视频时长合规。

---

## 参数说明

| 参数 | 默认值 | 说明 |
|------|--------|------|
| `--script` | - | **推荐** 结构化脚本JSON文件路径 |
| `--input` | - | 输入文本/Markdown文件路径 |
| `--topic` | - | 知识主题（需AI先生成JSON） |
| `--slides` | `5` | 幻灯片数量 |
| `--voice` | `zh-CN-XiaoxiaoNeural` | AI配音音色 |
| `--style` | `modern` | 幻灯片样式主题（20种，v6.0新增github-showcase） |
| `--music` | - | 背景音乐文件路径（可选） |
| `--output` / `-o` | `{title}.mp4` | 输出视频路径 |
| `--work-dir` | `temp` | 工作目录（存放中间文件） |
| `--no-subtitle` | False | 不生成字幕 |
| `--no-qa` | False | 跳过 QA 质检环节（v2.1）|
| `--qa-rounds` | `3` | QA 质检最大重试次数（v2.1）|
| `--page-transition` | `none` | v3.0 页面出入动画 (fade/slideleft/slideright/slideup/slidedown/zoom/flip) |
| `--effects` | `none` | v3.0 动画效果 (逗号分隔, 或 all/none) |
| `--record` | False | v3.0 录制模式（保留HTML动画，替代静态截图） |
| `--record-fps` | `10` | v3.0 录制帧率 |
| `--supervise` | False | v5.0 启用HTML监督模式（生成预览供审查修改） |
| `--review-dir` | `work_dir/review` | v5.0 审查目录路径（监督模式下保存审查文件） |
| `--tts` | `supertonic` | v6.3 TTS引擎：`supertonic`（默认）/ `edge-tts` |
| `--tts-voice` | `zh-CN-XiaoxiaoNeural` | v6.3 Supertonic 语音选择 |
| `--tts-speed` | `1.0` | v6.3 语速倍率 |
| `--tts-emotion` | `neutral` | v6.3 情感模式：neutral/happy/sad/angry |
| `--use-superpowers` | `True` | v6.3 使用 superpowers 执行器编排流程 |
| `--flow` | `video_gen.yaml` | v6.3 superpowers 流程定义文件路径 |
| `--use-memory` | `True` | v6.5 启用 Harness 记忆检索（四层记忆） |
| `--no-memory` | `False` | v6.5 跳过记忆检索（全新生成） |
| `--memory-layers` | `episodic,semantic,personal` | v6.5 指定加载的记忆层（逗号分隔） |
| `--memory-dir` | `~/.web-presentation-video/memory` | v6.5 Harness 记忆库根目录 |
| `--use-harness` | `True` | v6.5 启用完整 Harness 大脑记忆架构 |
| `--harness-status` | `False` | v6.5 查看记忆统计（不执行生成） |
| `--harness-consolidate` | `False` | v6.5 手动触发记忆巩固 |
| `--harness-cleanup` | `False` | v6.5 清理过期记忆 |
| `--obsidian-vault` | `~/.web-presentation-video/obsidian-vault` | v6.3 Obsidian vault 目录 |
| `--generate-cover` | `True` | v6.3 自动生成视频封面 |
| `--no-cover` | `False` | v6.3 跳过封面生成 |
| `--cover-platform` | `bilibili` | v6.3 封面平台：bilibili/douyin/xiaohongshu |
| `--url` | `None` | v6.3 GitHub项目URL（自动触发v6.6深度解析） |
| `--deep-analysis` | `True` | v6.6 启用GitHub项目深度解析（6步拆解流程） |
| `--no-analysis` | `False` | v6.6 跳过深度解析（直接生成脚本，不推荐） |
| `--analysis-depth` | `full` | v6.6 解析深度：full（6步全量）/ standard（4步跳过代码解读）/ quick（仅信息采集+科普转译） |
| `--min-slides` | `12` | v6.6 最少幻灯片数量（内容量保障） |
| `--min-duration` | `60` | v6.6→v6.9 最短视频时长（秒，最低60秒=1分钟） |
| `--max-video-duration` | `360` | v6.9 长视频最大时长（秒，360秒=6分钟，硬限制） |
| `--min-chars-per-slide` | `100` | v6.6 每页 narration 最少字数 |
| `--analysis-output` | `reports/` | v6.6 深度解析报告输出目录 |
| `--ecc` | `True` | v6.4 启用ECC高效创作引擎（缓存/并行/降级） |
| `--no-ecc` | `False` | v6.4 禁用ECC（完全原始流程，调试用） |
| `--ecc-level` | `balanced` | v6.4 ECC激进程度：minimal/balanced/aggressive |
| `--ecc-credits-max` | `None` | v6.4 本次生成积分上限（None=不限制） |
| `--ecc-time-max` | `600` | v6.4 本次生成时间上限（秒） |
| `--ecc-allow-degrade` | `True` | v6.4 允许积分不足时自动降级 |
| `--ecc-no-cache` | `False` | v6.4 禁用缓存复用（仍启用并行和增量） |
| `--ecc-report` | `True` | v6.4 生成结束后输出ECC积分消耗报告 |
| `--cache-dir` | `~/.web-presentation-video/cache` | v6.4 ECC缓存目录 |
| `--cache-clean` | `False` | v6.4 执行后清理过期缓存（30天+） |
| `--brand-theme` | `auto` | v6.7 品牌主题：54品牌名/`auto`（智能匹配）/`none` |
| `--auto-brand` | `False` | v6.7 自动根据项目类型匹配品牌主题 |
| `--list-brand-themes` | `False` | v6.7 列出所有可用品牌主题 |
| `--ui-ux-style` | `auto` | v6.7 UI-UX风格引擎：`auto`/具体风格名/`none` |
| `--design-review` | `True` | v6.7 启用UI设计审核（页面+封面） |
| `--no-design-review` | `False` | v6.7 跳过设计审核 |
| `--design-review-strict` | `False` | v6.7 严格审核模式（总分<7分拒绝） |
| `--cover-review` | `True` | v6.7 启用封面设计审核 |
| `--style-override` | `None` | v6.7 覆盖品牌主题特定属性（JSON字符串） |
| `--mode` | `long-video` | v6.8 产线模式：`long-video`（默认长视频）/ `douyin-short`（抖音短视频） |
| `--douyin-title` | `auto` | v6.8 抖音标题：`auto`（自动优化）/ 手动指定 |
| `--douyin-hook` | `True` | v6.8 强制3秒Hook（短视频开头抓眼球） |
| `--douyin-cta` | `True` | v6.8 结尾CTA（关注/点赞/收藏引导） |
| `--douyin-bgm` | `auto` | v6.8 抖音BGM风格：`auto`/`energetic`/`chill`/`none` |
| `--cover-3-4` | `True` | v6.8 生成3:4封面（1080×1440） |
| `--no-cover-3-4` | `False` | v6.8 跳过3:4封面生成 |
| `--vertical-res` | `1080x1920` | v6.8 竖版视频分辨率 |
| `--max-duration` | `90` | v6.8 短视频最大时长（秒） |

---

## 样式主题

### 基础主题（7种）

| 样式 | 说明 | 配色 |
|------|------|------|
| `modern` | 现代渐变（默认） | 紫→蓝渐变 + 金色点缀 |
| `minimal` | 极简白底 | 白→浅灰 + 紫色点缀 |
| `tech` | 科技深色 | 深蓝黑 + 绿色终端风 |
| `warm` | 温暖粉红 | 粉→红渐变 |
| `ocean` | 海洋清新 | 蓝→青渐变 |
| `forest` | 自然森林 | 绿→青绿渐变 |
| `sunset` | 日落暖阳 | 粉→黄渐变 |

### 高级主题（v4.0+ 新增）

| 样式 | 说明 | 配色 |
|------|------|------|
| `cyberpunk` | 赛博朋克 | 深紫 + 品红 accent |
| `neon` | 霓虹灯光 | 纯黑 + 绿色发光 |
| `purple` | 紫色梦幻 | 紫→青绿渐变 |
| `fire` | 烈焰风格 | 深红黑 + 橙红 accent |
| `gold` | 黄金奢华 | 深金 + 金色 accent |
| `midnight` | 午夜深蓝 | 深海蓝 + 天蓝 accent |
| `military` | 军事迷彩 | 军绿 + 草绿 accent |
| `coffee` | 咖啡暖色 | 咖啡色渐变 |
| `aurora` | 极光 | 绿→青→蓝渐变 |
| `glassmorphism` | 玻璃拟态 | 半透明毛玻璃效果 |
| `gradient-wave` | 渐变波浪 | 多色渐变波浪背景 |
| `dark-luxury` | 暗黑奢华 | 纯黑 + 金色 accent |
| `github-showcase` | **GitHub展示页** | 深蓝渐变 + 青色 accent |

### 品牌主题（v6.7 新增，54个）

来自 **awesome-design-md** 品牌设计系统库，每个品牌提供完整的 Google Stitch DESIGN.md 格式规范（配色/排版/组件/布局/阴影/设计Token）。

| 类别 | 品牌示例 | 总数 |
|------|----------|------|
| 科技/开发者工具 | Vercel, Stripe, Linear, GitHub, Figma, Cursor, Claude, Apple, IBM, Docker, Tailwind, Next.js, Vue.js, TypeScript, Supabase, PostgreSQL | 16 |
| AI/数据/云 | OpenAI, Anthropic, Hugging Face, Databricks, LangChain, Composio, voltagent, Redis, Snowflake, coinbase, wise | 12 |
| 创意/社交/其他 | Airbnb, Superhuman, Sanity, SpaceX 等 | 26 |

```bash
# 使用品牌主题
python scripts/auto_knowledge_video.py --script tutorial.json --brand-theme vercel
python scripts/auto_knowledge_video.py --script tutorial.json --brand-theme stripe

# 智能匹配品牌（根据项目类型自动推荐）
python scripts/auto_knowledge_video.py --script tutorial.json --auto-brand

# 查看所有品牌
python scripts/auto_knowledge_video.py --list-brand-themes
```

### UI-UX 智能风格引擎（v6.7 新增，50+风格）

来自 **ui-ux-ultra** 设计智能引擎，基于 BM25 搜索 + 自进化算法，根据项目类型智能推荐最优风格/配色/排版。

```bash
# 使用 UI-UX 风格引擎
python scripts/auto_knowledge_video.py --script tutorial.json --ui-ux-style cyberpunk
python scripts/auto_knowledge_video.py --script tutorial.json --ui-ux-style glassmorphism

# 自动推荐
python scripts/auto_knowledge_video.py --script tutorial.json --ui-ux-style auto
```

**风格示例**（50+种）：
Minimalism, Glassmorphism, Brutalism, Cyberpunk, AI-Native UI, Dark Mode OLED, Aurora UI, Retro-Futurism, Neumorphism, Bento Box Grid, Y2K Aesthetic, Kinetic Typography, Spatial UI, Liquid Glass, Gradient Mesh 等。

**主题选择优先级**：品牌主题 > UI-UX推荐 > 原有固定主题

### 模板类型（自动识别）

- **封面模板**：大标题居中 + 副标题 + 装饰emoji动画
- **内容模板**：标题 + 分割线 + 要点列表（带入场动画） + 右上角页码
- **结尾模板**：居中大字 + 分隔线 + 副标题

系统根据幻灯片位置和标题关键词自动判断使用哪种模板。

---

## 脚本 JSON 格式

```json
{
  "title": "视频标题",
  "type": "github-project-deep-analysis",
  "project_url": "https://github.com/xxx/yyy",
  "analysis_report": "reports/xxx_analysis.md",
  "target_duration": 300,
  "slides": [
    {
      "title": "封面标题",
      "subtitle": "副标题（仅封面/结尾有效）",
      "type": "cover",
      "bullets": ["要点1", "要点2", "要点3"],
      "narration": "这段文字会作为AI配音的文本。v6.6要求：每页 narration ≥ 100字。"
    }
  ]
}
```

### 字段说明

| 字段 | 必填 | 说明 |
|------|------|------|
| `title` | ✅ | 幻灯片标题 |
| `type` | ❌ | 幻灯片类型：`cover`/`hook`/`intro`/`feature`/`ending` |
| `subtitle` | ❌ | 副标题（封面/结尾模板中使用） |
| `bullets` | ❌ | 要点列表（内容页显示为列表项，**3-6 个**） |
| `narration` | ❌ | 讲解词（**v6.6：每页 ≥100 字**；不填则从title+bullets合成） |
| `project_url` | ❌ | v6.6 GitHub 项目地址（触发深度解析流程） |
| `analysis_report` | ❌ | v6.6 深度解析报告路径（脚本生成的输入源） |
| `target_duration` | ❌ | v6.6→v6.9 目标时长（秒，默认300=5分钟，范围60-360秒） |

> **v6.6→v6.9 内容量强制约束**：
> - 幻灯片数量：**≥ 12 页**（封面+≥10内容页+结尾）
> - 每页 narration：**≥ 100 字**（封面页除外）
> - 总 narration 字数：**≥ 1200 字**
> - 预估视频时长：**60秒 - 6分钟**（硬限制，超出需精简或拆分）
> - 校验失败时自动调整内容直到达标

> **提示**：如果一张幻灯片没有 `bullets` 但有较长的 `narration`，系统会自动截取 narration 前250字作为页面文字显示。

---

## 自主进化模块（v2.5）

进化模块自动记录每次视频生成的数据，学习最佳实践，持续优化推荐算法。

- **成功案例库**：记录每次生成的风格、参数、质量分数
- **样式参数表**：记录各风格的最佳CSS参数组合
- **用户反馈表**：记录评分，持续改进推荐

```bash
# 查看进化统计
python scripts/video_evolution.py --action stats

# 获取推荐参数
python scripts/video_evolution.py --action recommend --topic "Python教程"
```

```python
from video_evolution import VideoEvolutionEngine

with VideoEvolutionEngine() as engine:
    rec = engine.get_recommendation(topic="Python教程", content_type="tutorial")
    print(rec)  # {'style': 'ocean', 'voice': 'zh-CN-XiaoxiaoNeural', ...}
    
    stats = engine.get_statistics()
    print(f"总案例数: {stats['total_cases']}")
```

---

## 配音音色推荐

| 场景 | 推荐音色 |
|------|---------|
| 知识讲解（女声） | `zh-CN-XiaoxiaoNeural` |
| 知识讲解（男声） | `zh-CN-YunxiNeural` |
| 科技内容 | `zh-CN-YunyangNeural` |
| 亲和力强 | `zh-CN-XiaoxiaoNeural` |
| 英文讲解 | `en-US-JennyNeural` |

---

## QA 质检模块（v2.1 新增）

使用 `video_pipeline.py` 时会自动运行 QA 质检，最多重试修复 3 轮。

### 检查项目

| # | 检查项 | 说明 |
|---|--------|------|
| 1 | 视频文件 | 存在性、最小尺寸 |
| 2 | 视频元数据 | ffprobe 验证分辨率(1280x720)、时长、编码 |
| 3 | 音频片段 | 所有片段存在、文件大小正常 |
| 4 | 截图文件 | 所有PNG存在、尺寸正确 |
| 5 | 字幕文件 | SRT 格式有效性、时间单调性 |
| 6 | HTML源文件 | 所有HTML文件存在 |

### 修复策略

发现问题后自动尝试修复：
- **截图缺失** → 重新截图（调用 `capture_screenshots`）
- **音频缺失** → 重新生成配音（调用 `generate_all_voiceovers`）
- **视频异常** → 重新合成（调用 `assemble_video`）

### 报告文件

质检完成后生成 `qa_report.json`，包含每轮检查结果、发现的问题、自动修复尝试记录。

### 独立运行 QA

```python
from qa_inspector import run_qa_and_fix
ok, report = run_qa_and_fix(work_dir, max_rounds=3)
```

---

## 视频优化规则（v6.1）

> 以下规则基于大量AI生成知识讲解视频的创作反馈总结而成，在生成视频内容时应尽可能遵循。

### 一、画面表现力优化

| # | 规则 | 适用场景 | 实现方式 |
|---|------|----------|----------|
| 1 | 技术点配合动态示意图/动画 | 技术教程、编程讲解 | HTML 幻灯片中使用 CSS 动画/SVG 示意图；v3.0 `--effects` 参数 |
| 2 | 多用相关素材画面，避免单一背景 | 所有类型 | 选择丰富主题（如 `cyberpunk`、`gradient-wave`）；使用 `--effects particles,float-decor` |
| 3 | 介绍项目时穿插官网截图或演示录屏 | GitHub 热榜、项目介绍 | `--record` 录制模式 + `--record-fps 15`；或手动插入截图到脚本 |
| 4 | 深色背景换成明亮/有科技感的渐变色或动态背景 | 技术类视频 | 优先选择 `tech`、`neon`、`gradient-wave`、`github-showcase` 等主题 |
| 5 | 加入实际操作录屏 | 产品演示、工具介绍 | 使用 HTML 录制模式 (`--record`) 或手动插入外部素材 |
| 6 | 用动态动画解释技术痛点 | 概念讲解、技术对比 | 利用 Hyperframes v5.0 SceneDirector 的 build/breathe/resolve 三阶段编排 |
| 7 | 适当提高视频画面亮度和对比度 | 深色主题 | 选择 `modern`、`ocean`、`aurora` 等明亮主题；或在审查阶段手动调亮 |

### 二、视觉呈现优化

| # | 规则 | 适用场景 | 实现方式 |
|---|------|----------|----------|
| 1 | 字幕样式更突出（更大字号/加粗/加背景阴影） | 所有类型 | 修改字幕生成参数；审查阶段调整 SRT 样式 |
| 2 | 给文字加上简单的入场动画 | 内容页 | v3.0 `--effects bounce-in,scale-in,rotate-in` |
| 3 | 用小图标辅助说明项目功能 | 技术介绍 | 脚本 JSON 中使用 emoji 作为列表项装饰（v2.2 emoji 驱动） |
| 4 | 动态柱状图或数字滚动效果展示数据 | 数据对比、star 数展示 | v3.0 `--effects count-up` + 自定义 CSS |
| 5 | 讲解功能时穿插实际截图 | 工具/库介绍 | HTML 幻灯片中嵌入截图；或 `--record` 录制模式 |

### 三、信息呈现优化

| # | 规则 | 适用场景 | 实现方式 |
|---|------|----------|----------|
| 1 | 加入一两句"一句话点评" | 项目介绍、产品评测 | 在脚本 JSON 的 `narration` 字段中加入点评语句 |
| 2 | 提炼出最核心的"卖点"或"记忆点" | 知识科普、产品推广 | 在 `bullets` 中将核心卖点置顶；使用突出样式高亮 |
| 3 | 数据用可视化方式呈现（图表、对比条） | 数据对比、指标展示 | HTML 幻灯片中嵌入 CSS 柱状图/进度条 |

### 四、讲解方式优化

| # | 规则 | 适用场景 | 实现方式 |
|---|------|----------|----------|
| 1 | 用生活化比喻解释技术名词 | 概念讲解、技术科普 | 在 `narration` 中加入比喻性解释；如"Agent → 智能小助手" |
| 2 | 结合具体工作场景讲解 | 工具介绍、教程 | 脚本中加入场景化描述；如"当你需要开发一个新功能时…" |
| 3 | 避免纯念稿，加入互动式提问或总结 | 知识讲解 | 在 narration 中穿插"那么问题来了…""总结一下…"等句式 |

### 优化检查清单

在生成视频前，建议逐项检查：

```
□ 画面是否有动态元素？（动画/粒子/渐变流动）
□ 背景是否单一？（至少 2 种以上视觉层次）
□ 字幕是否清晰可读？
□ 关键数据是否有可视化呈现？
□ 是否有"一句话点评"或记忆点？
□ 技术名词是否有通俗解释？
□ 是否结合了具体使用场景？
```

---

## 内容审核规则（v6.1）

> **违规将导致作品被减少推荐或下架。** 在生成脚本和视频内容时必须严格遵守。

### 审核红线

| # | 违规行为 | 具体表现 | 处罚 |
|---|----------|----------|------|
| 1 | **引导至风险不可控渠道** | 在作品中引导用户至第三方平台、线下等渠道完成交易 | 减少推荐 / 下架 |
| 2 | **引导下载第三方应用** | 引导用户下载或前往使用其他应用程序、小程序、网站等 | 减少推荐 / 下架 |

### 禁止内容清单

在生成的所有内容中（包括但不限于脚本文字、HTML 幻灯片文字、配音文本、字幕、结尾引导语），**绝对禁止**出现以下内容：

- ❌ 引导用户添加微信/QQ/其他联系方式
- ❌ 引导用户访问非官方第三方网站
- ❌ 引导用户下载未经平台审核的应用程序
- ❌ 引导用户至线下完成交易
- ❌ 在视频中包含二维码/链接跳转至外部平台
- ❌ 暗示或明示"脱离平台操作更优惠"
- ❌ 任何形式的第三方平台导流行为

### 合规检查流程

在生成脚本（JSON）后、渲染视频前，应对脚本进行内容审核：

```
[脚本生成] 
    ↓
[内容审核] ← 逐条检查「禁止内容清单」
    ├─ 通过 → 继续生成视频
    ├─ 违规 → 修改脚本，删除违规内容
    └─ 无法判定 → 人工审查
    ↓
[生成视频]
```

### 审核要点

| 检查项 | 检查方法 |
|--------|----------|
| narration 是否包含联系方式 | 正则匹配手机号/邮箱/微信号等模式 |
| bullets 是否包含外部链接 | 检查 URL、二维码描述 |
| subtitle/ending 是否引导下载 | 关键词检测：「下载」「安装」「前往」「扫码」 |
| 是否提及第三方平台名称 | 警惕非合作平台名称 |

> **原则**：所有用户行为应闭环在平台内完成，不得有任何形式的站外导流。

---

## v6.3 详细设计：六大新能力

### 一、Supertonic 配音字幕引擎

**替代**原有的 edge-tts 配音方案，Supertonic 提供：
- 高质量神经网络语音（支持多语言、多情感）
- 语音与字幕精确时间对齐（ASR反向校验）
- 自动断句+标点符号优化
- 支持声音克隆（可选）

#### 使用方式

```bash
# 使用 Supertonic 生成配音（默认）
python scripts/auto_knowledge_video.py --script tutorial.json --tts supertonic

# 回退到 edge-tts（兼容模式）
python scripts/auto_knowledge_video.py --script tutorial.json --tts edge-tts

# Supertonic 高级参数
python scripts/auto_knowledge_video.py --script tutorial.json \
  --tts supertonic \
  --tts-voice zh-CN-XiaoxiaoNeural \
  --tts-speed 1.0 \
  --tts-emotion neutral
```

#### Supertonic 输出结构

```
{work_dir}/
├── supertonic/
│   ├── voice_001.mp3      # 配音音频（精确时长）
│   ├── voice_001.srt      # 字幕（与音频帧对齐）
│   ├── voice_001.json     # 元数据（音量、语速、停顿标记）
│   └── ...
```

---

### 二、superpowers 执行器

**替代**原有的直接 Python 函数调用，superpowers 提供：
- 声明式技能编排（YAML/JSON 定义执行流程）
- 自动错误处理和重试
- 执行过程可视化（每一步的输入/输出/耗时）
- 支持并行执行和依赖管理

#### superpowers 流程定义示例

```yaml
# .superpowers/video_gen.yaml
name: video_generation
steps:
  - name: retrieve_memory
    tool: agentmemory.retrieve
    args:
      query: "{{ topic }}"
      max_results: 5
    
  - name: generate_script
    tool: script_generator.generate
    depends_on: [retrieve_memory]
    args:
      topic: "{{ topic }}"
      memory_context: "{{ retrieve_memory.output }}"
      
  - name: generate_slides
    tool: html_slide_generator.generate
    depends_on: [generate_script]
    args:
      script: "{{ generate_script.output }}"
      
  - name: supertonic_tts
    tool: supertonic.generate
    depends_on: [generate_script]
    args:
      script: "{{ generate_script.output }}"
      voice: "{{ voice }}"
      
  - name: capture_screenshots
    tool: screenshot_capture.capture
    depends_on: [generate_slides]
    args:
      html_dir: "{{ generate_slides.output.html_dir }}"
      
  - name: generate_cover
    tool: cover_generator.generate
    depends_on: [generate_script]
    args:
      script: "{{ generate_script.output }}"
      style: "{{ style }}"
      
  - name: assemble_video
    tool: video_assembler.assemble
    depends_on: [capture_screenshots, supertonic_tts, generate_cover]
    args:
      images: "{{ capture_screenshots.output }}"
      audio: "{{ supertonic_tts.output }}"
      cover: "{{ generate_cover.output }}"
      
  - name: save_memory
    tool: agentmemory.save
    depends_on: [assemble_video]
    args:
      topic: "{{ topic }}"
      result: "{{ assemble_video.output }}"
      rating: "{{ user_rating }}"
```

#### 执行 superpowers 流程

```bash
# 使用 superpowers 执行器运行（推荐）
python scripts/run_with_superpowers.py --flow video_gen.yaml

# 查看执行计划（不执行）
python scripts/run_with_superpowers.py --flow video_gen.yaml --dry-run

# 从某一步重新开始
python scripts/run_with_superpowers.py --flow video_gen.yaml --resume-from generate_slides
```

---

### 三、Harness 大脑记忆模块（v6.5 重构）

> **核心公式**：Agent = Model + Harness
> **记忆定位**：Harness 位于中心，记忆、技能、协议围绕其组织。记忆解决智能体在时间跨度上的连续性负担。

#### 四层记忆架构

| 层级 | 名称 | 用途 | 存储位置 | 生命周期 |
|------|------|------|----------|----------|
| L0 | **工作上下文**（Working Context） | 当前任务的实时中间状态：打开的文件、临时变量、部分完成的计划、执行检查点 | 内存（进程级） | 会话内，支持中断恢复 |
| L1 | **情景经验**（Episodic Experience） | 过去实际发生的运行轨迹：决策点、工具调用过程、失败教训、反思日志 | `agentmemory/episodic/` | 跨会话，LRU淘汰 |
| L2 | **语义知识**（Semantic Knowledge） | 超越单一事件的抽象规则：领域事实、通用启发式规则、项目规范、视频创作方法论 | `agentmemory/semantic/` | 长期，人工审核固化 |
| L3 | **个性化记忆**（Personalized Memory） | 特定用户的稳定偏好：语言风格、封面偏好、主题倾向、常关注的技术领域 | `agentmemory/personal/` | 长期，用户可手动编辑 |

#### Harness 记忆库目录结构（v6.5 扩展）

```
~/.web-presentation-video/memory/
├── harness/                # ★ v6.5 Harness 核心目录
│   ├── AGENTS.md           # Harness 主配置：角色边界、记忆策略、上下文预算
│   ├── context_budget.yaml # 上下文预算配置（各模块token分配）
│   └── hooks/              # Harness Hooks：记忆安全校验
│       ├── anti_poison.py  # 记忆防投毒检测
│       └── staleness.py    # 记忆过期检测
├── episodic/               # L1 情景经验记忆
│   ├── topics/             # 选题生成轨迹
│   ├── scripts/            # 脚本生成轨迹
│   ├── qa/                 # QA质检轨迹
│   └── feedback/           # 用户反馈记录
├── semantic/               # L2 语义知识记忆
│   ├── creation_rules/     # 视频创作方法论（固化规则）
│   ├── templates/          # 优秀脚本模板
│   ├── failure_patterns/   # 失败模式库（避免重复踩坑）
│   └── domain_knowledge/   # 领域知识库
├── personal/               # L3 个性化记忆
│   ├── user_profile.yaml   # 用户画像（风格/偏好/领域）
│   ├── platform_prefs.yaml # 平台偏好（B站/抖音/小红书）
│   └── learning_history/   # 长期学习历史
├── embeddings/             # 向量索引（语义检索用）
│   ├── episodic.index
│   ├── semantic.index
│   └── personal.index
└── memory.db              # SQLite 元数据
```

#### Harness AGENTS.md 配置

```yaml
# AGENTS.md - Harness 记忆策略配置
# 位于 ~/.web-presentation-video/memory/harness/AGENTS.md

# 角色边界
role: "全自动知识讲解视频生成Agent"
capabilities:
  - 选题生成与评分
  - 脚本创作（减少AI味）
  - HTML幻灯片渲染
  - Supertonic配音字幕
  - 视频合成与封面生成
constraints:
  - 禁止站外导流（内容审核红线）
  - 积分预算上限由ECC控制
  - 记忆写入需通过Hooks校验

# 上下文预算（单位：tokens）
context_budget:
  total: 32000
  allocation:
    system_prompt: 2000
    harness_memory: 4000      # 记忆注入总量
    episodic_context: 1500      # L1 情景上下文
    semantic_knowledge: 1500    # L2 语义知识
    personal_memory: 500       # L3 个性化
    working_context: auto      # L0 动态
    tool_results: 8000         # 工具输出
    generation: 14500          # 生成空间

# 记忆策略
memory_policy:
  episodic:
    max_records: 1000
    retention_days: 90
    consolidation_threshold: 50  # 超过50条同类→抽象为语义知识
  semantic:
    review_cycle_days: 30       # 每30天人工审核一次
    auto_extract_patterns: true # 自动从情景经验中提取模式
  personal:
    learning_rate: 0.1           # 偏好更新速率（0-1）
    confidence_min: 0.7          # 偏好置信度最低门槛
  hooks:
    anti_poison: true
    staleness_check: true
    conflict_detection: true
```

#### Harness 记忆 API（兼容 agentmemory 原有接口）

```python
from harness_memory import HarnessBrain

# 初始化Harness大脑（兼容原agentmemory接口）
brain = HarnessBrain(base_dir="~/.web-presentation-video/memory")

# === 四层记忆统一接口 ===

# L0: 工作上下文（内存级，会话内）
brain.set_working(key="current_topic", value="AI编程工具")
brain.get_working("current_topic")  # → "AI编程工具"
brain.snapshot()  # 保存检查点，支持中断恢复

# L1: 情景经验（跨会话）
brain.save_episodic(
    category="topics",
    event={
        "topic": "AI编程工具",
        "score": 8.5,
        "decision": "选择个人经验分享角度",
        "outcome": "用户反馈标题吸引人"
    },
    metadata={"date": "2026-06-05", "session": "sess_001"}
)

# L2: 语义知识（长期固化）
brain.save_semantic(
    category="creation_rules",
    knowledge={
        "rule": "标题包含具体数字比泛描述点击率高3倍",
        "source": "episodic_consolidation",  # 从50+情景经验中提炼
        "confidence": 0.92
    }
)

# L3: 个性化记忆
brain.update_personal(
    key="preferred_style",
    value="口语化、减少AI味、多用比喻",
    confidence=0.85
)

# === 跨层检索 ===
# 智能检索：自动判断需要哪些层的记忆
context = brain.retrieve_context(
    query="AI编程工具选题",
    layers=["episodic", "semantic", "personal"],
    max_tokens=4000  # 受上下文预算控制
)
# 返回结构化上下文，包含各层记忆的相关片段

# === 记忆生命周期管理 ===
# 压缩：将旧工作上下文压缩为摘要
brain.compress_working_context(age_hours=24)

# 巩固：将重复的情景经验抽象为语义知识
brain.consolidate_episodic(category="topics", min_occurrences=10)

# 遗忘：清理过期的低价值记忆
brain.forget(criteria={"max_age_days": 90, "min_access_count": 1, "min_score": 3.0})

# 防投毒检测
brain.validate_integrity()  # 检测矛盾记忆、陈旧记忆、投毒记忆
```

#### 上下文工程策略（v6.5 新增）

> **"Harness 本质上就是好的上下文工程的交付机制。"**

| 策略 | 说明 | 应用场景 |
|------|------|----------|
| **压缩（Compression）** | 定期对历史上下文摘要压缩，替换冗长记录为简洁摘要 | 情景经验超过50条时 |
| **工具输出卸载** | 大段HTML/音频日志存文件系统，上下文仅保留摘要和引用 | 截图/配音/合成阶段 |
| **Skills 渐进加载** | 根据任务阶段动态加载/卸载相关 Skill 定义 | 选题→脚本→合成流程切换 |
| **分层上下文结构** | 核心层（始终保留）、工作层（按需更新）、历史层（逐渐压缩） | 全流程 |
| **上下文预算管理** | 像OS内存调度器一样动态分配token预算给各模块 | 每次模型调用前评估 |

#### 记忆风险防护（v6.5 新增）

| 风险类型 | 检测方式 | 处理策略 |
|----------|----------|----------|
| **陈旧失效** | 记忆时间戳 + 环境变更检测 | 自动标记过期，降低检索权重 |
| **过度抽象** | 记忆粒度审计（是否丢失关键操作细节） | 保留原始情景引用，不直接删除 |
| **记忆投毒** | 矛盾检测 + 来源可信度评分 + 异常模式识别 | 隔离标记 + 人工审核 + 可选回滚 |
| **上下文膨胀** | 实时token计数 + 预算检查 | 自动驱逐低优先级记忆 + 压缩 |

#### 在视频生成中使用 Harness 记忆

```bash
# 启用完整Harness记忆系统（默认开启）
python scripts/auto_knowledge_video.py --script tutorial.json --use-harness

# 跳过记忆检索（全新生成，不加载历史）
python scripts/auto_knowledge_video.py --script tutorial.json --no-memory

# 仅加载特定层记忆
python scripts/auto_knowledge_video.py --script tutorial.json --memory-layers episodic,semantic

# 查看当前记忆统计
python scripts/auto_knowledge_video.py --harness-status

# 手动触发记忆巩固（将情景经验→语义知识）
python scripts/auto_knowledge_video.py --harness-consolidate

# 清理过期记忆
python scripts/auto_knowledge_video.py --harness-cleanup
```

#### Harness 与其他模块的闭环流动

```
[记忆 → 技能]：大量成功轨迹 → 抽象 → 转化为可复用的脚本模板/选题模式
[技能 → 记忆]：每次执行过程/挫折/微调 → 写入情景经验
[记忆 → 协议]：历史成功率 + 用户偏好 → 影响路由逻辑（如选题评分策略）
[协议 → 记忆]：执行约束 → 标准化结果 → 写回记忆
[记忆 → Obsidian]：每次生成后 → 自动更新模块笔记 + 关系图谱
[Obsidian → 记忆]：图谱分析发现的知识缺口 → 反馈回记忆系统
```



**使用 Obsidian** 构建模块间关系图谱、成长路线、记忆关联网络。

#### Obsidian vault 结构

```
~/.web-presentation-video/obsidian-vault/
├── README.md              # Vault 入口
├── Modules/              # 模块笔记（每模块一笔记）
│   ├── 选题生成模块.md
│   ├── 脚本生成模块.md
│   ├── HTML幻灯片模块.md
│   ├── Supertonic配音模块.md
│   ├── 视频合成模块.md
│   └── ...
├── Memory/               # 记忆笔记（每条记忆一笔记）
│   ├── 20250604_AI编程工具_选题.md
│   ├── 20250604_AI编程工具_脚本.md
│   └── ...
├── Growth/               # 成长记录（每次学习一笔记）
│   ├── 20250604_选题模块_学习记录.md
│   ├── 20250605_脚本模块_优化记录.md
│   └── ...
├── Relations/            # 关系笔记（模块间依赖）
│   ├── 选题到脚本的依赖.md
│   └── ...
└── Dashboard.md          # 仪表盘（成长总览）
```

#### 模块笔记格式（Obsidian）

```markdown
---
title: 选题生成模块
module_id: topic_generator
version: 1.0
last_updated: 2025-06-04
---

# 选题生成模块

## 功能描述
自动生成视频选题，模拟用户视角评分。

## 输入输出
- 输入：知识领域/主题
- 输出：选题方案（3-5个）+ 评分

## 自主学习记录
- [2025-06-04] 学习了"AI编程工具"选题，评分8.5，用户反馈"标题不够吸引人"
  → 调整策略：加入对比/反差/疑问句
- [2025-06-05] 学习了"Python教程"选题，评分7.2，需要调整...

## 相关记忆
- [[20250604_AI编程工具_选题]]
- [[20250605_Python教程_选题]]

## 成长路线
```mermaid
graph LR
    A[初始版本] --> B[加入评分体系]
    B --> C[自主学习调整策略]
    C --> D[多平台适配]
```

## 依赖模块
- [[记忆检索模块]]（获取历史选题）
- [[脚本生成模块]]（传递选题结果）

## 被依赖模块
- [[脚本生成模块]]（接收选题）
```

#### 自动更新 Obsidian 笔记

每次生成完成后，自动更新相关 Obsidian 笔记：
- 更新模块笔记的"自主学习记录"
- 创建新的记忆笔记
- 更新 Dashboard 统计

---

### 五、所有模块自主学习/成长/进化

**每模块具备**自主成长能力，不依赖中心化进化引擎。

#### 模块自主成长机制

| 模块 | 学习信号 | 成长行为 |
|------|----------|----------|
| 选题生成 | 用户点击率、模拟评分 | 调整标题模式（加入更多疑问/对比） |
| 脚本生成 | 完播率、用户反馈 | 调整文案风格（减少AI味、增加口语化） |
| HTML幻灯片 | 视觉评分、用户停留 | 调整模板选择、动画参数 |
| Supertonic配音 | 语音自然度评分 | 调整语速、情感参数 |
| 视频合成 | 最终质量评分 | 调整编码参数、转场选择 |
| 封面生成 | 封面点击率 | 调整封面设计风格 |
| 记忆检索 | 检索相关性反馈 | 调整 embedding 模型、检索策略 |
| Obsidian图谱 | 图谱质量评估 | 调整笔记结构、关联关系 |

#### 自主学习循环

```
[执行模块] 
    ↓
[记录结果] → 写入 agentmemory + Obsidian
    ↓
[评估信号] ← 用户反馈 / 模拟评分 / 质量指标
    ↓
[自主调整] → 更新模块内部参数/策略
    ↓
[下次执行] → 使用新策略
    ↓
[再次评估] → 比较前后效果
    ↓
[巩固/回滚] → 效果好则保留，不好则回滚
```

#### 模块自主学习接口

每个模块实现 AutonomousLearner 接口：

```python
class AutonomousLearner:
    """所有模块的自主学习接口"""
    
    def record_execution(self, input_data, output_data, metrics):
        """记录本次执行"""
        raise NotImplementedError
    
    def evaluate_performance(self, execution_record) -> float:
        """评估本次表现，返回分数0-10"""
        raise NotImplementedError
    
    def adjust_strategy(self, execution_record, score) -> dict:
        """根据评分调整策略，返回新参数"""
        raise NotImplementedError
    
    def save_learning(self, strategy_update):
        """保存学习结果到 agentmemory + Obsidian"""
        raise NotImplementedError
```

---

### 六、视频封面自动生成

**自动生成**视频封面图片（用于B站/YouTube/抖音等平台上传时的封面）。

#### 封面生成策略

| 平台 | 封面规格 | 生成策略 |
|------|----------|----------|
| B站/YouTube | 16:9，1920×1080 | 主题色+大标题+副标题+装饰元素 |
| 抖音 | 9:16，1080×1920 | 竖版布局+人物/产品特写 |
| 小红书 | 3:4，1080×1440 | 温柔色调+关键词突出 |
| **抖音短视频** | **3:4 + 9:16**，**1080×1440 + 1080×1920** | ★v6.8 **双封面系统**：3:4视频封面（冲击力优先/大字醒目）+ 9:16首帧缩略图（信息完整） |

#### 封面生成命令

```bash
# 自动生成封面（默认，根据输出平台）
python scripts/auto_knowledge_video.py --script tutorial.json --generate-cover

# 指定封面平台规格
python scripts/auto_knowledge_video.py --script tutorial.json --cover-platform bilibili
python scripts/auto_knowledge_video.py --script tutorial.json --cover-platform douyin
python scripts/auto_knowledge_video.py --script tutorial.json --cover-platform xiaohongshu

# 跳过封面生成
python scripts/auto_knowledge_video.py --script tutorial.json --no-cover
```

#### 封面输出

```
{work_dir}/
├── cover_bilibili.png    # B站封面 1920×1080
├── cover_douyin.png     # 抖音封面 1080×1920
├── cover_xiaohongshu.png # 小红书封面 1080×1440
├── cover_3_4.png          # ★ v6.8 抖音3:4视频封面（1080×1440）
├── cover_9_16.png         # ★ v6.8 抖音竖版首帧缩略图（1080×1920）
└── ...
```

---

### v6.3 新增命令参数汇总

| 参数 | 默认值 | 说明 |
|------|--------|------|
| `--tts` | `supertonic` | TTS引擎选择：`supertonic` / `edge-tts` |
| `--tts-voice` | `zh-CN-XiaoxiaoNeural` | Supertonic 语音选择 |
| `--tts-speed` | `1.0` | 语速倍率 |
| `--tts-emotion` | `neutral` | 情感：neutral/happy/sad/angry |
| `--use-superpowers` | `True` | 使用 superpowers 执行器 |
| `--flow` | `video_gen.yaml` | superpowers 流程定义文件 |
| `--use-memory` | `True` | v6.5 启用 Harness 记忆检索（四层记忆） |
| `--memory-dir` | `~/.web-presentation-video/memory` | v6.5 Harness 记忆库根目录 |
| `--use-harness` | `True` | v6.5 启用完整 Harness 大脑记忆架构 |
| `--obsidian-vault` | `~/.web-presentation-video/obsidian-vault` | Obsidian vault 目录 |
| `--generate-cover` | `True` | 自动生成视频封面 |
| `--cover-platform` | `bilibili` | 封面平台：bilibili/douyin/xiaohongshu |
| `--no-cover` | `False` | 跳过封面生成 |
| `--no-memory` | `False` | 跳过记忆检索 |
| `--url` | `None` | 输入GitHub项目URL（自动爬取） |

## v6.6 详细设计：GitHub 项目深度解析模块

### 一、模块定位

```
[选题评分] → ★ 项目深度解析（v6.6） → [脚本生成] → [HTML幻灯片] → ...
```

**核心目标**：确保每个 GitHub 热门开源项目都能被充分拆解、深度分析，产出时长合规（60秒-6分钟）的科普视频内容。

### 二、六步深度解析详细设计

#### 步骤1：项目信息采集

```python
class ProjectInfoCollector:
    """项目信息采集器"""

    async def collect(self, repo_url: str) -> ProjectInfo:
        # 1.1 爬取 README.md（优先中文/英文）
        readme = await self.fetch_readme(repo_url)

        # 1.2 解析项目元数据
        meta = await self.fetch_repo_meta(repo_url)
        # → stars/forks/issues/language/license/latest_release

        # 1.3 分析目录结构
        tree = await self.fetch_file_tree(repo_url, depth=3)

        # 1.4 提取关键配置文件
        config_files = await self.detect_configs(tree)
        # → package.json / setup.py / Cargo.toml / go.mod / pom.xml

        # 1.5 提取关键源码文件（入口+核心模块）
        source_files = await self.detect_entry_points(tree, config_files)

        return ProjectInfo(
            readme=readme,
            meta=meta,
            tree=tree,
            configs=config_files,
            sources=source_files
        )
```

#### 步骤2：架构拆解

```python
class ArchitectureAnalyzer:
    """架构拆解器"""

    def analyze(self, info: ProjectInfo) -> ArchitectureReport:
        # 2.1 技术栈识别
        tech_stack = self.identify_tech_stack(info.configs)
        # → {language: "Python", framework: "FastAPI", db: "PostgreSQL", ...}

        # 2.2 架构模式判定
        pattern = self.detect_pattern(info.tree, info.sources)
        # → "微服务架构" / "MVC单体" / "CLI工具" / "库/SDK" / ...

        # 2.3 核心模块梳理
        modules = self.map_modules(info.tree, info.sources)
        # → [{name: "core", path: "src/core/", role: "核心引擎", deps: ["utils", "config"]}]

        return ArchitectureReport(
            tech_stack=tech_stack,
            pattern=pattern,
            modules=modules,
            diagram=self.generate_diagram(modules)  # 生成模块依赖图描述
        )
```

#### 步骤3：核心特性深度分析

对每个核心特性，强制执行「是什么→为什么→怎么做」三问：

```
特性1：XXX
├─ 【是什么】用一句话说清楚这个特性
│   └─ 示例：「热重载——代码改了保存就生效，不用重启服务器」
├─ 【为什么需要】解决了什么痛点
│   └─ 示例：「传统开发每改一次代码要重启→浪费10-30秒→一天浪费30分钟」
├─ 【怎么实现的】技术原理（降维到科普级别）
│   └─ 示例：「监听文件变化→重新编译→替换内存中的旧模块→无缝切换」
├─ 【关键代码】核心实现片段（≤20行，带注释）
└─ 【创新点】相比传统方案的优势
```

#### 步骤4：代码解读

选择标准：选最能体现项目核心价值的 1-3 个文件。

```
解读模板：
┌─────────────────────────────┐
│ 文件：src/core/engine.py    │
│ 角色：项目核心引擎           │
│ 代码量：156行               │
├─────────────────────────────┤
│ 🔍 逐段解读：               │
│                              │
│ [第1-20行] 初始化引擎        │
│   设计意图：延迟加载策略     │
│   设计模式：建造者模式        │
│                              │
│ [第45-80行] 核心处理逻辑     │
│   设计意图：管道模式处理     │
│   性能亮点：O(n)线性复杂度  │
│                              │
│ [第120-156行] 结果聚合       │
│   设计意图：策略模式选择聚合 │
│                              │
│ 💡 代码质量评分：8/10        │
│   ✅ 可读性高、命名规范      │
│   ⚠️ 缺少类型注解            │
└─────────────────────────────┘
```

#### 步骤5：技术对比与应用场景

```
对比分析表（必须包含 ≥3 个同类项目）：

| 维度 | 本项目 | 竞品A | 竞品B | 竞品C |
|------|--------|-------|-------|-------|
| 定位 | ... | ... | ... | ... |
| 语言 | ... | ... | ... | ... |
| Stars | ... | ... | ... | ... |
| 核心优势 | ... | ... | ... | ... |
| 主要劣势 | ... | ... | ... | ... |
| 上手难度 | 低/中/高 | ... | ... | ... |
| 性能 | ... | ... | ... | ... |
| 社区活跃度 | ... | ... | ... | ... |

适用场景清单：
✅ 适合：[具体场景1] [具体场景2] [具体场景3]
❌ 不适合：[具体场景1] [具体场景2]
```

#### 步骤6：科普化转译

```python
class SciencePopTranslator:
    """科普化转译器 — 减少AI味的关键模块"""

    def translate(self, analysis: DeepAnalysis) -> PopTranslation:
        translation = PopTranslation()

        # 6.1 技术术语→生活化比喻
        translation.metaphors = self.generate_metaphors(analysis.tech_terms)
        # → {"微服务"： "像一个大饭店，厨房分中餐部和西餐部，各做各的"}
        # → {"依赖注入"： "像手机换电池，不用把整个手机拆了，直接换电池"}

        # 6.2 一句话总结
        translation.one_liner = self.generate_one_liner(analysis)
        # → "一个让你写代码速度提升10倍的AI助手"

        # 6.3 "看完你将获得"价值清单
        translation.value_list = self.extract_values(analysis)
        # → ["了解XX的核心设计思想", "学会XX的最佳实践", "知道什么时候该用XX"]

        # 6.4 开头hook生成（5秒抓住注意力）
        translation.opening_hook = self.generate_hook(analysis)
        # → "如果有个工具能让你的代码自动写完80%，你会用吗？"

        return translation
```

### 三、基于解析报告的脚本生成规则

**核心原则**：深度解析报告是脚本生成的**唯一输入源**，禁止凭空编造内容。

#### 脚本结构模板（GitHub项目科普视频）

```json
{
  "title": "项目名称科普解读",
  "type": "github-project-deep-analysis",
  "project_url": "https://github.com/xxx/yyy",
  "analysis_report": "reports/xxx_analysis.md",
  "target_duration": 300,
  "slides": [
    {
      "title": "【封面】项目名称",
      "subtitle": "一句话总结（来自科普转译）",
      "type": "cover",
      "narration": "（无配音，封面停留3秒）"
    },
    {
      "title": "开头Hook",
      "bullets": ["Hook问题（来自科普转译）"],
      "narration": "≥100字：用生活化场景引入项目，提出一个让观众想知道答案的问题",
      "type": "hook"
    },
    {
      "title": "项目是什么？",
      "bullets": ["定位", "一句话总结", "核心价值"],
      "narration": "≥100字：通俗解释项目是什么，为什么值得关注（结合生活比喻）",
      "type": "intro"
    },
    {
      "title": "为什么要做这个项目？",
      "bullets": ["解决的痛点1", "解决的痛点2", "解决的痛点3"],
      "narration": "≥100字：描述没有这个工具之前的痛苦/低效场景"
    },
    {
      "title": "核心特性①：特性名",
      "bullets": ["是什么", "为什么需要", "效果/数据"],
      "narration": "≥100字：三问式讲解（是什么→为什么→怎么做）",
      "type": "feature"
    },
    {
      "title": "核心特性②：特性名",
      "bullets": ["是什么", "为什么需要", "效果/数据"],
      "narration": "≥100字",
      "type": "feature"
    },
    {
      "title": "核心特性③：特性名",
      "bullets": ["是什么", "关键代码片段", "创新点"],
      "narration": "≥100字",
      "type": "feature"
    },
    {
      "title": "架构解读",
      "bullets": ["技术栈", "架构模式", "模块关系"],
      "narration": "≥100字：用图示描述的方式讲解架构（配音描述图中关系）"
    },
    {
      "title": "核心代码解读",
      "bullets": ["文件名+角色", "设计模式", "代码亮点"],
      "narration": "≥100字：用通俗语言解释核心代码的设计思想"
    },
    {
      "title": "对比分析",
      "bullets": ["本项目优势", "对比竞品差异", "适合谁用"],
      "narration": "≥100字：客观对比，突出本项目独特价值"
    },
    {
      "title": "实际应用场景",
      "bullets": ["场景1", "场景2", "场景3"],
      "narration": "≥100字：结合具体工作场景，描述如何使用这个项目"
    },
    {
      "title": "快速上手",
      "bullets": ["安装命令", "基本用法", "第一个示例"],
      "narration": "≥100字：手把手教观众如何快速开始使用"
    },
    {
      "title": "总结与推荐",
      "subtitle": "看完你将获得：价值1 | 价值2 | 价值3",
      "bullets": ["一句话总结", "推荐指数", "适合人群"],
      "narration": "≥80字：回顾核心价值，给出使用建议",
      "type": "ending"
    }
  ]
}
```

#### 内容量校验规则

```python
class ScriptContentValidator:
    """脚本内容量校验器 — 确保视频不会太短"""

    MIN_SLIDES = 12          # 最少12页幻灯片
    MIN_NARRATION_CHARS = 100 # 每页 narration 最少100字
    MIN_TOTAL_CHARS = 1200   # 总 narration 最少1200字
    MIN_TARGET_DURATION = 60  # v6.9 最短60秒（1分钟）
    MAX_TARGET_DURATION = 360 # v6.9 最长360秒（6分钟，硬限制）

    def validate(self, script: dict) -> ValidationResult:
        errors = []

        # 检查1：幻灯片数量
        if len(script["slides"]) < self.MIN_SLIDES:
            errors.append(f"幻灯片仅{len(script['slides'])}页，需要≥{self.MIN_SLIDES}页")

        # 检查2：每页 narration 字数
        for i, slide in enumerate(script["slides"]):
            if slide.get("type") == "cover":
                continue
            narration = slide.get("narration", "")
            if len(narration) < self.MIN_NARRATION_CHARS:
                errors.append(f"第{i+1}页 narration 仅{len(narration)}字，需要≥{self.MIN_NARRATION_CHARS}字")

        # 检查3：总字数
        total_chars = sum(len(s.get("narration", "")) for s in script["slides"])
        if total_chars < self.MIN_TOTAL_CHARS:
            errors.append(f"总 narration 仅{total_chars}字，需要≥{self.MIN_TOTAL_CHARS}字")

        # 检查4：预估时长范围（v6.9 双向约束）
        estimated_duration = total_chars / 4.5  # 中文约4.5字/秒
        if estimated_duration < self.MIN_TARGET_DURATION:
            errors.append(
                f"预估时长{estimated_duration:.0f}秒，低于最低{self.MIN_TARGET_DURATION}秒。"
                f"建议补充{self.MIN_TOTAL_CHARS - total_chars}字内容。"
            )
        if estimated_duration > self.MAX_TARGET_DURATION:
            errors.append(
                f"预估时长{estimated_duration:.0f}秒，超出最大{self.MAX_TARGET_DURATION}秒限制。"
                f"建议精简内容或拆分为多期视频。"
            )

        return ValidationResult(
            passed=len(errors) == 0,
            errors=errors,
            estimated_duration=estimated_duration,
            total_chars=total_chars,
            slide_count=len(script["slides"])
        )
```

### 四、深度解析报告格式

输出到 `{work_dir}/reports/{project_name}_analysis.md`：

```markdown
# {项目名称} 深度解析报告

> 自动生成时间：{timestamp}
> 项目地址：{url}
> Stars：{stars} | Forks：{forks} | 语言：{language}

## 一、项目概览
{README摘要 + 一句话定位}

## 二、技术栈
{语言/框架/数据库/工具链}

## 三、架构分析
{架构模式 + 模块关系 + 依赖图描述}

## 四、核心特性详解
### 特性1：{name}
- 是什么：{通俗解释}
- 为什么需要：{痛点描述}
- 怎么实现：{技术原理科普版}
- 关键代码：{≤20行代码片段+注释}
- 创新点：{对比传统方案的优势}

### 特性2：...
### 特性3：...

## 五、代码解读
### 文件：{path}
{逐段解读 + 设计模式 + 质量评分}

## 六、技术对比
| 维度 | 本项目 | 竞品A | 竞品B |
...

## 七、应用场景
- ✅ 适合：{场景列表}
- ❌ 不适合：{场景列表}

## 八、科普转译
- 生活化比喻：{映射表}
- 一句话总结：{one_liner}
- 开头Hook：{hook}
- 看完你将获得：{价值清单}
```

### 五、深度解析的ECC优化

| 策略 | 说明 | 节省 |
|------|------|------|
| README缓存 | 同一项目不重复爬取 | 每次节省 1 次 API 调用 |
| 解析报告复用 | 相似项目（同语言/同领域）复用解析模板 | 节省 30% 解析时间 |
| 并行采集 | 步骤1-2可并行执行（README + 目录树） | 速度提升 2x |
| 增量解析 | 项目更新时仅解析变更的文件 | 节省 60%+ |



---

## v6.5 详细设计：Harness 大脑记忆架构

### 一、Harness 六大组件映射到视频生成

Harness 是模型之外的一切工程基础设施。在 web-presentation-video 中，六大组件的映射：

| Harness 组件 | 对应模块 | 实现 |
|--------------|----------|------|
| **文件系统** | 工作目录结构 + 记忆库 + Obsidian vault | `~/.web-presentation-video/` 下完整目录体系 |
| **Bash + 沙箱** | superpowers 执行器编排 | `run_with_superpowers.py --flow video_gen.yaml` |
| **记忆（AGENTS.md）** | Harness 大脑记忆模块 | 四层记忆架构 + 上下文预算管理 |
| **Web Search + MCP** | URL项目爬取 + 领域知识检索 | `--url` 参数自动爬取 + WebSearch API |
| **上下文工程** | 记忆注入策略 + token预算 | AGENTS.md `context_budget` 配置 |
| **编排 + Hooks** | superpowers DAG编排 + ECC决策层 | YAML流程定义 + Hooks安全校验 |

### 二、四层记忆深度设计

#### L0 工作上下文（Working Context）

```
用途：当前任务的实时中间状态
存储：内存（进程级）
数据：当前选题结果、脚本草稿、ECC执行计划、检查点
特性：
  - 支持中断恢复（snapshot/restore）
  - 会话结束自动清理
  - 超大上下文自动压缩
```

#### L1 情景经验（Episodic Experience）

```
用途：过去的实际运行轨迹
存储：~/.web-presentation-video/memory/episodic/
数据：
  - 每次选题的决策过程和结果
  - 脚本生成的中间修改记录
  - QA质检的失败案例和修复过程
  - 用户反馈的具体内容和时间
特性：
  - 语义检索（向量索引）
  - LRU淘汰（90天/1000条上限）
  - 超过50条同类经验→触发巩固为语义知识
```

#### L2 语义知识（Semantic Knowledge）

```
用途：超越单一事件的抽象规则
存储：~/.web-presentation-video/memory/semantic/
数据：
  - 创作规则（"标题含数字点击率高3倍"）
  - 优秀模板（高评分脚本的固化模板）
  - 失败模式（"纯技术术语视频完播率低"）
  - 领域知识（技术趋势、行业事实）
特性：
  - 由情景经验自动提炼（consolidation）
  - 每30天人工审核
  - 可手动编辑添加
```

#### L3 个性化记忆（Personalized Memory）

```
用途：特定用户的稳定偏好
存储：~/.web-presentation-video/memory/personal/
数据：
  - 用户画像（语言风格、技术偏好）
  - 平台偏好（主发B站/抖音/小红书）
  - 主题偏好（AI/前端/后端/产品）
  - 历史学习轨迹
特性：
  - 低学习率更新（0.1），避免频繁波动
  - 用户可直接编辑 user_profile.yaml
  - 置信度门槛（>0.7才生效）
```

### 三、记忆生命周期管理

```python
class MemoryLifecycleManager:
    """记忆生命周期管理器 - Harness核心组件"""

    def run_lifecycle(self):
        """每次生成完成后执行"""
        # 1. 压缩：将旧工作上下文压缩为摘要
        self.compress_working_context(age_hours=24)

        # 2. 巩固：将重复情景经验→语义知识
        self.consolidate_episodic(
            min_occurrences=10,
            confidence_threshold=0.8
        )

        # 3. 遗忘：清理过期低价值记忆
        self.forget(
            max_age_days=90,
            min_access_count=1,
            min_relevance_score=3.0
        )

        # 4. 防投毒：检测并隔离异常记忆
        self.validate_integrity(
            check_staleness=True,
            check_conflicts=True,
            check_poison=True
        )

        # 5. 上下文预算重评估
        self.reassess_budget()
```

### 四、上下文工程实施策略

| 阶段 | 上下文内容 | token预算 | 策略 |
|------|-----------|-----------|------|
| 选题生成 | L1历史选题+L3用户偏好+L2创作规则 | 4000 | 压缩历史为摘要，保留最新5条完整记录 |
| 脚本生成 | L1脚本模板+L3风格偏好+L2方法论 | 6000 | 模板按需加载，避免全量注入 |
| 幻灯片渲染 | L0当前幻灯片参数 | 1000 | 仅工作上下文 |
| 配音字幕 | L0当前段文本+L3语速偏好 | 500 | 最精简注入 |
| QA质检 | L0当前产物+L2失败模式库 | 3000 | 失败模式按相关性检索Top5 |
| 记忆写入 | 本次执行完整记录 | 写入不占上下文 | 异步写入，不阻塞主流程 |

### 五、记忆风险评估与防护

```python
class MemoryRiskGuard:
    """记忆风险防护 - Harness Hooks"""

    # 风险1：陈旧失效
    def check_staleness(self, memory):
        """检测记忆是否因环境变化而过时"""
        age_days = (now() - memory.created).days
        env_version = memory.metadata.get("env_version")
        if env_version != current_version:
            memory.flags.append("stale")
            memory.relevance_weight *= 0.3  # 降低检索权重

    # 风险2：过度抽象
    def check_over_abstraction(self, memory):
        """检测记忆是否丢失关键操作细节"""
        if memory.layer == "semantic":
            # 检查是否有原始情景引用
            if not memory.source_episodic_ids:
                memory.flags.append("over_abstracted")
                memory.confidence *= 0.7

    # 风险3：记忆投毒
    def check_poison(self, memory):
        """检测矛盾/异常/恶意记忆"""
        # 矛盾检测：同一话题有相反结论
        conflicts = self.find_conflicts(memory)
        if conflicts:
            memory.flags.append("conflicted")
            memory.quarantine = True

        # 异常模式：与用户历史行为不符
        anomaly_score = self.detect_anomaly(memory)
        if anomaly_score > 0.8:
            memory.flags.append("suspicious")
            memory.quarantine = True

    # 风险4：上下文膨胀
    def check_context_bloat(self, context):
        """实时检测上下文是否超出预算"""
        if context.total_tokens > context.budget * 0.9:
            # 驱逐低优先级记忆
            self.evict_low_priority(context, target_ratio=0.7)
```

### 六、Harness 记忆架构演进路线

```
阶段一（当前v6.5）：分层记忆 + 上下文预算 + 风险防护
  ↓
阶段二（v7.0规划）：自适应记忆系统
  - 基于强化学习动态调整检索策略
  - 根据任务类型自动选择最优记忆组合
  - 碎片化经验自动蒸馏为轻量级知识组件
```

---

## v6.4 详细设计：ECC 高效内容创作引擎

### 一、ECC 决策层

在执行视频生成流程前，ECC 决策层先评估当前任务的优化空间：

```python
class ECCDecisionEngine:
    """ECC 决策层 - 在生成前评估优化策略"""

    def evaluate(self, topic: str, script: dict, budget: dict) -> ECCPlan:
        """
        评估并生成优化执行计划

        Args:
            topic: 视频主题
            script: 脚本 JSON（可能为空=全新生成）
            budget: { credits_max: int, time_max_sec: int }

        Returns:
            ECCPlan: 优化后的执行计划
        """
        # 1. 缓存检索（agentmemory）
        cache_hits = self.check_cache(topic, script)

        # 2. 评估节省潜力
        savings = self.estimate_savings(cache_hits, budget)

        # 3. 生成优化计划
        plan = self.build_plan(cache_hits, savings, budget)

        return plan
```

#### ECC 决策输出（ECCPlan）

```json
{
  "total_steps": 10,
  "cached_steps": 4,
  "parallel_groups": [
    ["generate_slides", "supertonic_tts", "generate_cover"],
    ["capture_screenshots"]
  ],
  "skippable_steps": ["topic_generation", "part_of_script"],
  "degraded_steps": {
    "supertonic_tts": "edge-tts",
    "cover_generation": "template"
  },
  "estimated_credits_saved": 0.45,
  "estimated_time_saved": 0.35
}
```

---

### 二、视频生成 ECC 策略

#### 2.1 脚本生成优化

| 策略 | 触发条件 | 优化方式 | 积分节省 |
|------|----------|----------|----------|
| **记忆复用** | 相似主题存在历史脚本 | 从 agentmemory 检索历史脚本，AI 仅做增量修改 | 60-80% |
| **段落复用** | 部分幻灯片与历史相同 | 直接复用历史段落，仅对差异部分调用 AI | 30-50% |
| **结构模板** | 相同类型视频（教程/评测/科普） | 复用结构骨架（开头/结尾模板），仅生成核心内容 | 20-30% |

```python
# ECC 脚本生成流程
def ecc_generate_script(topic, memory_store, budget):
    # Step 1: 语义检索相似历史脚本
    similar = memory_store.search("scripts", topic, top_k=3)

    if similar and similarity > 0.8:
        # 高相似度：复用+增量修改
        return incremental_edit(similar[0], topic, budget)
    elif similar and similarity > 0.5:
        # 中相似度：复用结构，重新生成内容
        return structure_reuse(similar[0], topic, budget)
    else:
        # 低相似度：全量生成（但使用结构模板）
        return template_generate(topic, budget)
```

#### 2.2 HTML 幻灯片生成优化

| 策略 | 优化方式 | 速度提升 |
|------|----------|----------|
| **模板缓存** | 主题+样式组合首次渲染后缓存 CSS/布局模板 | 2-3x |
| **批量渲染** | Jinja2 批量渲染替代逐页独立生成 | 1.5x |
| **差异化更新** | 仅重新生成变更页，未变页面从缓存读取 | N/A（修改场景极大提升） |

```python
# ECC 幻灯片生成流程
def ecc_generate_slides(script, style, cache_store):
    template_key = f"{style}_{script['layout_type']}"
    cached_template = cache_store.get(template_key)

    if cached_template:
        # 复用缓存的 CSS + 布局骨架
        # 仅填充数据差异部分
        return batch_render(script, cached_template)
    else:
        # 首次：全量生成 + 缓存模板
        htmls = full_render(script, style)
        cache_store.set(template_key, extract_template(htmls))
        return htmls
```

#### 2.3 截图优化

| 策略 | 优化方式 | 速度提升 |
|------|----------|----------|
| **缓存命中跳过** | HTML 内容哈希一致时，直接复用已有 PNG | ∞（跳过耗时） |
| **并行截图** | html2image 多线程截图（v2.7 已有8线程） | 2-4x |
| **选择性重截图** | 仅重截变更页，未变页面保留 | 变更页数越少，提升越大 |

```python
# ECC 截图流程
def ecc_capture_screenshots(html_dir, image_dir):
    for html_file in sorted(html_files):
        content_hash = md5(read(html_file))

        if content_hash in cache_store:
            # 缓存命中：跳过截图
            copy(cached_image[content_hash], image_dir)
            stats.cache_hits += 1
        else:
            # 缓存未命中：并行截图
            parallel_queue.put((html_file, image_dir))
            stats.cache_misses += 1
```

#### 2.4 配音优化

| 策略 | 优化方式 | 积分节省 |
|------|----------|----------|
| **配音缓存** | 相同文本已配音过时直接复用 mp3 | 100%（该句） |
| **批量并发** | 多句配音并行提交 TTS 请求 | 速度提升3-8x |
| **积分降级** | 积分不足时自动从 supertonic 降级到 edge-tts | 80%（supertonic→edge-tts） |

```python
# ECC 配音流程
def ecc_generate_voiceover(script, tts_engine, budget):
    voice_cache = load_voice_cache()

    tasks = []
    for sentence in script.sentences:
        text_hash = md5(sentence.text)
        if text_hash in voice_cache:
            # 缓存命中：跳过 TTS 调用
            tasks.append(CachedTask(voice_cache[text_hash]))
        elif budget.remaining < SUPERSONIC_COST:
            # 积分不足：降级到 edge-tts
            tasks.append(EdgeTTSTask(sentence.text))
        else:
            tasks.append(SuperTonicTask(sentence.text))

    # 批量并发执行
    return asyncio.gather(*tasks)
```

#### 2.5 视频合成优化

| 策略 | 优化方式 | 速度提升 |
|------|----------|----------|
| **增量合成** | 仅重新编码变更片段，未变片段复用已有 MP4 | 变更比例越低提升越大 |
| **并行编码** | 多片段同时编码（v2.7 已有4进程） | 1.5-2x |
| **硬件加速** | NVENC/QSV/AMF（v2.7 已有） | 3-5x（转场） |
| **智能preset** | 根据内容复杂度选择编码preset（v4.0 Hyperframes） | 1.5x |

```python
# ECC 增量合成流程
def ecc_assemble_video(segments, manifest):
    encoded_segments = []
    for seg in segments:
        seg_hash = md5(seg.image + seg.audio + seg.params)

        if seg_hash in segment_cache and not seg.force_reencode:
            # 缓存命中：复用已有片段
            encoded_segments.append(segment_cache[seg_hash])
            stats.reused_segments += 1
        else:
            # 需要重新编码
            encoded = encode_segment(seg)
            segment_cache[seg_hash] = encoded
            encoded_segments.append(encoded)

    # concat 拼接（仅此步骤必须执行）
    return ffmpeg_concat(encoded_segments)
```

---

### 三、封面生成 ECC 策略

#### 3.1 单次设计 + 多规格导出

**核心思路**：封面设计只做一次（最耗积分），然后通过缩放/裁剪导出三种规格。

```
[AI 生成设计稿] → 1次 AI 调用
    ↓
[智能布局引擎] → 自动适配三种比例
    ├─ 16:9 (B站/YouTube)   → 居中裁切/扩展
    ├─ 9:16 (抖音)          → 竖向重排元素
    └─ 3:4 (小红书)         → 竖向压缩
    ↓
[导出 3 张封面] → 0次额外 AI 调用
```

| 策略 | 优化方式 | 积分节省 |
|------|----------|----------|
| **模板缓存** | 主题/风格组合首次设计后缓存模板 | 后续 100% |
| **多规格复用** | 一个设计→CSS 布局适配→三种尺寸导出 | 67%（3次→1次AI调用） |
| **延迟生成** | 仅在视频最终审核通过后才生成封面 | 失败视频不浪费封面积分 |
| **降级策略** | 积分不足时用 HTML+CSS 纯代码生成（0积分） | 100%（降级场景） |

#### 3.2 封面生成 ECC 流程

```python
def ecc_generate_cover(script, style, platform, budget):
    # Step 1: 检查缓存
    cache_key = f"cover_{style}_{script_hash}"
    cached = cover_cache.get(cache_key)
    if cached:
        # 缓存命中：直接导出目标规格
        return export_variant(cached, platform)

    # Step 2: 积分预算检查
    if budget.remaining < AI_COVER_COST:
        # 降级：纯 HTML+CSS 生成（0 积分）
        return css_cover_generator.generate(script, style, platform)

    # Step 3: AI 生成设计稿（1次调用）
    design = ai_cover_designer.generate(script, style)

    # Step 4: 缓存设计稿
    cover_cache.set(cache_key, design)

    # Step 5: 导出目标规格
    return export_variant(design, platform)

    # 如果需要多规格：
    # all_platforms = export_all_variants(design)  # 无额外AI调用
```

#### 3.3 封面延迟生成机制

封面生成延迟到视频 QA 通过后执行，避免以下浪费：
- 视频内容有误被废弃 → 封面白生成了
- 脚本修改导致标题变化 → 封面需要重新生成
- QA 修复导致时长变化 → 封面时间码需调整

```
[视频合成完成] → [QA 质检]
    ├─ 通过 → 触发封面生成
    ├─ 修复后通过 → 触发封面生成
    └─ 未通过 → 不生成封面（节省积分）
```

---

### 四、积分预算控制系统

#### 4.1 积分预算参数

| 参数 | 默认值 | 说明 |
|------|--------|------|
| `--ecc-credits-max` | `None`（不限制） | 本次生成最大积分消耗 |
| `--ecc-time-max` | `600`（10分钟） | 本次生成最大耗时（秒） |
| `--ecc-level` | `balanced` | ECC 激进程度：`minimal`/`balanced`/`aggressive` |
| `--ecc-allow-degrade` | `True` | 允许积分不足时自动降级（supertonic→edge-tts, AI封面→CSS封面） |

#### 4.2 ECC 激进程度

| 级别 | 策略 | 积分节省 | 质量影响 |
|------|------|----------|----------|
| `minimal` | 仅启用缓存复用，不做降级 | 10-20% | 无影响 |
| `balanced` | 缓存+增量生成+智能降级（默认） | 30-50% | 极小影响 |
| `aggressive` | 全部策略+强制降级（所有AI调用用最便宜方案） | 50-80% | 可能有感知差异 |

#### 4.3 积分预算分配

```python
# 默认积分分配策略
DEFAULT_BUDGET_ALLOCATION = {
    "script_generation": 0.25,    # 25% 用于脚本生成
    "tts_voiceover": 0.30,        # 30% 用于配音
    "cover_generation": 0.15,     # 15% 用于封面
    "memory_operations": 0.10,    # 10% 用于记忆读写
    "reserved": 0.20,             # 20% 预留（降级/重试）
}
```

#### 4.4 积分消耗追踪

每次生成结束后输出积分消耗报告：

```markdown
# ECC 积分消耗报告

## 总览
| 项目 | 消耗 |
|------|------|
| 总积分预算 | 1000 |
| 实际消耗 | 487 |
| 节省比例 | **51.3%** |
| 节省来源 | 缓存复用: 280 / 降级: 180 / 增量: 53 |

## 各步骤消耗
| 步骤 | 预算 | 实际 | 节省 | 策略 |
|------|------|------|------|------|
| 脚本生成 | 250 | 87 | 163 | 记忆复用 |
| 配音 | 300 | 180 | 120 | 缓存命中5句 |
| 封面生成 | 150 | 150 | 0 | 首次生成 |
| 幻灯片 | 0 | 0 | 0 | 本地生成 |
| 截图 | 0 | 0 | 0 | 本地生成 |
| 视频合成 | 0 | 0 | 0 | 本地生成 |

## 降级记录
| 步骤 | 原方案 | 降级方案 | 原因 |
|------|--------|----------|------|
| 语音 #7-9 | supertonic | edge-tts | 预算余量不足 |
```

---

### 五、ECC 缓存管理器

#### 缓存层级

| 层级 | 存储位置 | 内容 | 有效期 |
|------|----------|------|--------|
| L1 内存缓存 | 进程内 dict | 本次会话中间结果 | 会话结束销毁 |
| L2 本地缓存 | `~/.web-presentation-video/cache/` | HTML模板、配音文件、截图、视频片段 | 30天（LRU清理） |
| L3 记忆缓存 | agentmemory 记忆库 | 历史脚本、选题、封面设计 | 永久（手动清理） |

#### 缓存目录结构

```
~/.web-presentation-video/cache/
├── html_templates/       # HTML 模板缓存（按 style 哈希）
├── voice_cache/          # 配音缓存（按文本内容哈希）
│   ├── {text_md5}.mp3
│   └── {text_md5}.srt
├── image_cache/          # 截图缓存（按 HTML 内容哈希）
│   └── {html_md5}.png
├── segment_cache/        # 视频片段缓存（按 图片+音频+参数 哈希）
│   └── {seg_md5}.mp4
├── cover_cache/          # 封面设计缓存（按 主题+风格 哈希）
│   └── {design_md5}.json
└── cache_manifest.json   # 缓存元数据（大小、命中率、过期时间）
```

#### 缓存清理策略

```bash
# 手动清理缓存
python scripts/ecc_manager.py --cache-clean --older-than 30d

# 查看缓存状态
python scripts/ecc_manager.py --cache-stats

# 预热缓存（提前生成常用模板）
python scripts/ecc_manager.py --cache-warm --styles modern,tech,github-showcase
```

#### 缓存命中率监控

```python
class ECCCacheMonitor:
    """缓存命中率追踪器"""

    def report(self):
        return {
            "html_template_hit_rate": 0.72,
            "voice_cache_hit_rate": 0.45,
            "image_cache_hit_rate": 0.38,
            "segment_cache_hit_rate": 0.60,
            "cover_cache_hit_rate": 0.25,
            "overall_hit_rate": 0.48,
            "total_cache_size_mb": 256.3,
            "credits_saved_this_session": 487
        }
```

---

### 六、ECC 自主学习与调优

ECC 引擎具备自主学习能力，根据历史数据持续优化缓存策略和降级决策。

#### 学习信号

| 信号 | 数据来源 | 学习行为 |
|------|----------|----------|
| 缓存命中率 | 每次生成的缓存统计 | 调整缓存 TTL、预加载热门模板 |
| 降级质量差异 | supertonic vs edge-tts 输出对比 | 优化降级阈值（何时降级） |
| 积分实际消耗 vs 预算 | 积分消耗报告 | 调整预算分配比例 |
| 时间消耗 | 各步骤耗时统计 | 调整并行策略、优化瓶颈步骤 |

#### ECC 学习循环

```
[执行生成任务]
    ↓
[收集 ECC 统计数据]
    ├─ 缓存命中率
    ├─ 积分消耗
    ├─ 时间消耗
    └─ 降级次数/效果
    ↓
[写入 agentmemory + Obsidian]
    ↓
[评估优化效果]
    ├─ 上次策略 vs 本次策略
    └─ 节省比例是否提升？
    ↓
[调整 ECC 策略]
    ├─ 更新缓存 TTL
    ├─ 调整预算分配
    └─ 优化降级阈值
    ↓
[下次生成使用新策略]
```

#### Obsidian ECC 模块笔记

```markdown
---
title: ECC 高效创作引擎
module_id: ecc_engine
version: 1.0
---

# ECC 高效创作引擎

## 核心功能
- 缓存管理（L1内存/L2本地/L3记忆）
- 积分预算控制
- 降级策略
- 增量生成

## 自主学习记录
- [2026-06-04] 初始版本上线，balanced 模式节省 35% 积分
  → 观察中，待积累更多数据后调优

## 性能数据
- 平均缓存命中率：48%
- 平均积分节省：35%
- 最常用降级：supertonic→edge-tts（占降级的72%）

## 依赖模块
- [[记忆检索模块]]（缓存 L3）
- [[Supertonic配音模块]]（配音降级目标）
- [[视频合成模块]]（增量合成）
```

---

### 七、ECC 新增命令参数

| 参数 | 默认值 | 说明 |
|------|--------|------|
| `--ecc` | `True` | 启用 ECC 优化引擎（默认开启） |
| `--no-ecc` | `False` | 禁用 ECC（完全原始流程，不使用缓存/降级） |
| `--ecc-level` | `balanced` | ECC 激进程度：`minimal`/`balanced`/`aggressive` |
| `--ecc-credits-max` | `None` | 本次生成积分上限 |
| `--ecc-time-max` | `600` | 本次生成时间上限（秒） |
| `--ecc-allow-degrade` | `True` | 允许自动降级（积分不足时） |
| `--ecc-no-cache` | `False` | 禁用缓存复用（仍启用并行和增量） |
| `--ecc-report` | `True` | 生成结束后输出 ECC 积分消耗报告 |
| `--cache-dir` | `~/.web-presentation-video/cache` | ECC 缓存目录 |
| `--cache-clean` | `False` | 执行后清理过期缓存 |

### 使用示例

```bash
# 默认：ECC balanced 模式（推荐）
python scripts/auto_knowledge_video.py --script tutorial.json

# 激进 ECC（最大节省积分，质量略降）
python scripts/auto_knowledge_video.py --script tutorial.json --ecc-level aggressive

# 设置积分预算
python scripts/auto_knowledge_video.py --script tutorial.json --ecc-credits-max 500

# 禁用 ECC（调试/对比用）
python scripts/auto_knowledge_video.py --script tutorial.json --no-ecc

# 仅启用缓存复用，不做降级
python scripts/auto_knowledge_video.py --script tutorial.json --ecc-level minimal

# 查看缓存状态
python scripts/ecc_manager.py --cache-stats

# 清理缓存
python scripts/ecc_manager.py --cache-clean --older-than 30d
```

---



---

---

## 输出结构

运行后工作目录结构：

```
{work_dir}/
├── html/           # HTML 幻灯片源文件
│   ├── slide_001.html
│   ├── slide_002.html
│   └── ...
├── supertonic/     # v6.3 Supertonic 配音+字幕
│   ├── voice_001.mp3      # 配音音频
│   ├── voice_001.srt      # 精确对齐字幕
│   ├── voice_001.json     # 元数据
│   └── ...
├── audio/          # AI 配音 MP3 文件（edge-tts兼容模式）
│   ├── voice_001.mp3
│   └── ...
├── images/         # PNG 截图
│   ├── slide_001.png
│   └── ...
├── segments/       # ffmpeg 编码中间片段
│   ├── seg_001.mp4
│   └── ...
├── cover/          # v6.3 视频封面
│   ├── cover_bilibili.png      # B站 16:9
│   ├── cover_douyin.png        # 抖音 9:16
│   └── cover_xiaohongshu.png   # 小红书 3:4
│   ├── cover_3_4.png          # ★ v6.8 抖音3:4视频封面（1080×1440）
│   └── cover_9_16.png         # ★ v6.8 抖音竖版首帧（1080×1920）
├── subtitles.srt   # 字幕文件（v2.1: 每句独立时间戳）
├── manifest.json   # 清单文件（v2.1: 供 QA 模块使用）
├── design_review_report.json  # v6.7 UI设计审核报告（页面+封面）
├── qa_report.json  # QA 质检报告（v2.1）
├── ecc_report.md   # v6.4 ECC积分消耗报告
├── reports/        # v6.6 深度解析报告目录
│   └── {project}_analysis.md  # GitHub项目深度解析报告
└── {title}.mp4     # 🎬 最终视频输出（v6.9: 60秒-6分钟）
```

**持久化记忆输出**（v6.3，跨会话保留）：
```
~/.web-presentation-video/memory/        # v6.5 Harness 大脑记忆（四层记忆+harness配置）
~/.web-presentation-video/obsidian-vault/ # Obsidian 关系图谱
~/.web-presentation-video/cache/          # v6.4 ECC 缓存（模板/配音/截图/片段）
```

---

## 详细文档

- 脚本格式说明 → `references/script-format.md`
- 幻灯片样式自定义 → `references/slide-styles.md`
- 工作流程详解 → `references/workflow.md`
- 故障排查 → `references/troubleshooting.md`

---

## 依赖

| 依赖 | 用途 | 安装状态 |
|------|------|---------|
| `ffmpeg` | 视频编码/合成 | ✅ 已安装 (v8.1.1) |
| `supertonic` | v6.3 高质量配音+字幕对齐 | ⚙️ 需安装 |
| `superpowers` | v6.3 技能编排执行器 | ⚙️ 需安装 |
| `agentmemory` | v6.5 本地记忆库+语义检索+四层记忆 | ⚙️ 需安装 |
| `harness-memory` | v6.5 Harness大脑记忆架构+上下文预算+生命周期管理 | ⚙️ 需安装 |
| `edge-tts` | AI语音合成（兼容回退） | ✅ 已安装 |
| `html2image` | HTML→PNG截图 | ✅ 已安装 |
| `jinja2` | HTML模板渲染 | ✅ 已安装 |
| `obsidian` | v6.3 关系图谱+记忆管理 | 📁 本地Vault（无需安装） |
| `ecc-manager` | v6.4 ECC缓存管理+积分预算+降级决策 | 📦 内置（无需安装） |
| `awesome-design-md` | v6.7 54品牌设计系统库（视觉主题/配色/排版/组件/布局/阴影） | ✅ 已安装（技能市场） |
| `ui-ux-ultra` | v6.7 UI/UX设计智能引擎（50+风格/20行业规则/18配色/10排版/自进化） | ✅ 已安装 |
| `design-reviewer` | v6.7 UI设计审核引擎（页面6维度+封面4维度+自动修复） | 📦 内置（基于上述两个库） |
| `douyin-reviewer` | v6.8 抖音专项内容审核（违禁词/敏感词/引流检测/竖版完整性） | 📦 内置（扩展自 content-reviewer） |

**品牌风格库路径**：`~/.workbuddy/skills-marketplace/skills/awesome-design-md/references/`
**UI-UX引擎路径**：`~/.workbuddy/skills/ui-ux-ultra/scripts/core.py`

**安装缺失依赖**：
```bash
pip install supertonic superpowers agentmemory harness-memory edge-tts html2image jinja2
```

**Obsidian 配置**：
- 安装 [Obsidian](https://obsidian.md/) 应用
- 将 `~/.web-presentation-video/obsidian-vault/` 作为 Vault 打开
- 建议安装插件：Dataview（查询）、Graph Analysis（图谱分析）

ffmpeg 便携版已安装在 `C:\Users\admin\bin\ffmpeg\bin\` 并已加入 PATH。
