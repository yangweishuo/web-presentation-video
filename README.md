# Web Presentation Video v4.0 项目说明

## 项目简介

**Web Presentation Video** 是一套全自动知识讲解视频生成技能，专为抖音/小红书/B站等平台打造。只需提供一个 GitHub 开源项目地址或 JSON 脚本，即可全自动生成包含 AI 配音、字幕、封面的完整知识讲解视频。

- **当前版本**：v4.0（内核）+ v6.0（功能标注）
- **技能类型**：QClaw 自定义技能
- **适用平台**：Windows 10/11 + Python 3.12
- **开源协议**：MIT License
- **作者**：QClaw AI Assistant

---

## 功能特性（v1 → v6 演进）

### v1.0 - 基础框架
- 端到端自动化：解析输入 → 生成脚本JSON → HTML幻灯片 → AI配音 → 截图 → ffmpeg合成
- 4种主题风格：modern / ocean / aurora / dark
- edge-tts 中文AI配音（支持多音色切换）

### v2.0 - 工业级升级
- 端到端全流程：HTML → 截图 → 配音 → ffmpeg合成
- 新增4种主题：glassmorphism / gradient-wave / dark-luxury / github-showcase
- 字幕烧录（SRT + ffmpeg subtitles滤镜）
- BGM背景音乐混音
- edge-tts 重试机制（3次指数退避）
- 异步并发架构（asyncio.gather）

### v3.0 - 动画与转场
- 10种HTML动画效果（fadeIn/slideIn/scaleIn等）
- 页面转场效果（xfade滤镜，28种转场）
- 并行截图（4线程html2image）
- 并行视频编码（4进程NVENC/QSV/AMF硬件加速）

### v4.0 - 智能分析与优化
- **Hyperframes 分析引擎**：自动分析脚本复杂度，推荐帧率、编码策略、配乐风格
- **帧率自适应**：根据内容复杂度自动选择24/30/60fps
- **智能编码**：balanced/quality/speed三种策略自动切换
- **叙事帧架构**：自动识别章节结构，生成叙事弧线
- **情感配乐推荐**：根据内容情感自动匹配BGM

### v5.0 - Hyperframes v2 深度升级
- **场景三阶段**：build（构建）→ breathe（呼吸）→ resolve（收束）
- **缓动情感语义**：ease-in/out匹配内容情感曲线
- **速度匹配转场**：转场速率与配音语速联动
- **视觉密度增强**：根据内容密度自动调整排版
- **反Monoculture检查**：避免单一视觉风格疲劳

### v6.0 - GitHub Showcase 与转场扩展
- **github-showcase 主题**：深蓝渐变 + 网格背景，专为开源项目介绍设计
- **28种转场效果**：fade/slide/wipe/circle等，支持随机/顺序/智能选择
- **封面缩略图自动生成**：科技博主卡片风格，支持横版(1920x1080)和竖版(1080x1440)
- **QA质检模块**：自动检测视频完整性、字幕同步、音频质量

---

## 使用方法

### 方式一：JSON脚本（推荐）

创建脚本文件 `your_script.json`：
```json
{
  "title": "什么是React",
  "slides": [
    {
      "title": "什么是React",
      "subtitle": "Facebook开源UI框架",
      "narration": "React是Facebook开源的前端UI框架..."
    },
    {
      "title": "核心特性",
      "bullets": ["虚拟DOM", "组件化", "单向数据流"],
      "narration": "React有三大核心特性..."
    }
  ]
}
```

运行命令：
```powershell
$env:PYTHONIOENCODING='utf-8'
python "C:\Users\admin\.qclaw\skills\web-presentation-video\scripts\auto_knowledge_video.py" --script "your_script.json" --style aurora --voice zh-CN-YunxiNeural
```

### 方式二：GitHub项目地址（需手动创建脚本）

1. 访问 `https://api.github.com/repos/用户名/项目名` 获取项目信息
2. 根据README内容编写脚本JSON
3. 按方式一运行

### 常用主题

| 主题 | 风格 | 适用场景 |
|------|------|---------|
| `aurora` | 绿→青→蓝渐变 | 通用，科技感强 |
| `ocean` | 蓝色渐变 | 温和，适合教学 |
| `github-showcase` | 深蓝+网格 | 开源项目介绍 |
| `dark-luxury` | 深色豪华 | 高端产品介绍 |
| `gradient-wave` | 波浪渐变 | 年轻化内容 |

### 常用音色

| 音色ID | 性别 | 风格 |
|--------|------|------|
| `zh-CN-YunxiNeural` | 男 | 沉稳，推荐 |
| `zh-CN-XiaoxiaoNeural` | 女 | 亲切 |
| `zh-CN-ShenyangNeural` | 男 | 磁性 |

---

## 技术架构

```
输入（JSON脚本 / GitHub地址）
    ↓
[1] 脚本解析 + Hyperframes分析
    ↓
[2] HTML幻灯片生成（Jinja2模板 × 22种主题）
    ↓
[3] AI配音生成（edge-tts，asyncio并发）
    ↓
[4] html2image截图（headless Chrome）
    ↓
[5] 字幕生成（SRT格式，逐句时间戳）
    ↓
[6] ffmpeg视频合成（硬件加速编码）
    ↓
输出（MP4视频 + SRT字幕 + 封面图片）
```

### 核心模块

| 文件 | 功能 | 大小 |
|------|------|------|
| `auto_knowledge_video.py` | 主流程控制器 | 131 KB |
| `hyperframes_v2.py` | Hyperframes v2分析引擎 | 47 KB |
| `hyperframes.py` | Hyperframes v1分析引擎 | 25 KB |
| `html_supervisor.py` | HTML渲染监督器 | 17 KB |
| `qa_inspector.py` | QA质检模块 | 24 KB |
| `video_evolution.py` | 视频进化引擎 | 28 KB |
| `reveal_pipeline.py` | Reveal.js流水线 | 37 KB |

### 依赖环境

- **Python**：3.12+
- **Python包**：edge-tts, aiohttp, PIL, Jinja2, numpy
- **系统工具**：ffmpeg（需添加到PATH）、Chrome/Chromium（html2image依赖）
- **硬件推荐**：NVENC/NVIDIA显卡（硬件编码加速）

---

## 文件结构

```
web-presentation-video/
├── SKILL.md              # 技能说明文档（v6.0）
├── README.md             # 项目README
├── scripts/                  # 核心脚本目录
│   ├── auto_knowledge_video.py   # 主流程（131KB）
│   ├── hyperframes_v2.py        # Hyperframes v2（47KB）
│   ├── hyperframes.py           # Hyperframes v1（25KB）
│   ├── html_supervisor.py       # HTML监督器（17KB）
│   ├── qa_inspector.py         # QA质检（24KB）
│   ├── video_evolution.py      # 进化引擎（28KB）
│   ├── reveal_pipeline.py      # Reveal.js流水线（37KB）
│   ├── html_animations.py     # CSS动画（23KB）
│   ├── video_pipeline.py       # 视频流水线（12KB）
│   └── ...                    # 其他辅助脚本
├── references/                # 参考文档
│   ├── script-format.md       # 脚本格式说明
│   ├── slide-styles.md       # 幻灯片样式指南
│   ├── workflow.md           # 工作流程说明
│   └── troubleshooting.md    # 故障排查指南
└── node_modules/             # 依赖（reveal.js等）
```

---

## 输出文件

运行后生成：

| 文件 | 说明 |
|------|------|
| `什么是XXX.mp4` | 主视频文件（1920x1080，H.264） |
| `thumbnail.png` | 横版封面（1920x1080） |
| `thumbnail_vertical.png` | 竖版封面（1080x1440） |
| `subtitles.srt` | 字幕文件（SRT格式） |
| `manifest.json` | 视频清单（元数据） |

输出目录：`C:\Users\admin\.qclaw\workspace\项目名_vid\`

---

## 常见问题

### Q1：视频生成失败怎么办？
**A**：检查：
1. ffmpeg是否已安装并添加到PATH
2. Chrome/Chromium是否已安装（html2image依赖）
3. Python依赖是否完整（edge-tts等）
4. 查看临时目录日志：`C:\Users\admin\AppData\Local\Temp\webvid_*\`

### Q2：字幕与配音不同步？
**A**：这是已知问题，通常在per-slide多句配音时出现。修复方案：
- 确保 `auto_knowledge_video.py` 中 `sent_idx` 是per-slide序号（非全局）
- 模板中使用 `loop.index0`（0-based）而非 `loop.index`（1-based）

### Q3：截图文字偏淡/偏暗？
**A**：这是html2image（headless Chrome）的已知问题。解决方案：
1. 避免使用深色背景+浅色文字
2. 移除CSS `animation`（初始opacity:0会被捕获）
3. 使用纯黑文字（`#000`）替代深灰色

### Q4：如何添加新的主题风格？
**A**：编辑 `auto_knowledge_video.py` 中的 `STYLE_THEMES` 字典，参考现有主题格式添加新配置。

### Q5：QA质检报错 `unsupported operand type(s) for %: 'WindowsPath' and 'int'`？
**A**：这是已知bug，不影响视频输出。修复方法：
- 定位到 `qa_inspector.py` 中的 `WindowsPath % int` 操作
- 改为 `str(path) % int` 或使用f-string格式化

---

## 更新日志

### v4.0 (2026-05-25)
- ✅ 修复bullets逐条高亮bug（4次迭代，最终修复）
- ✅ 新增github-showcase主题
- ✅ 新增封面缩略图自动生成（横版+竖版）
- ✅ 新增QA质检模块（v2.1）
- ✅ Hyperframes v2分析引擎（10大系统）

### v3.0 (2026-05-22)
- ✅ 新增10种HTML动画效果
- ✅ 新增28种页面转场（xfade）
- ✅ 并行截图（4线程）
- ✅ 并行视频编码（硬件加速）

### v2.0 (2026-05-12)
- ✅ 端到端全流程自动化
- ✅ 字幕烧录
- ✅ BGM混音
- ✅ edge-tts重试机制

### v1.0 (2026-05-11)
- ✅ 初始版本发布
- ✅ 基础HTML→截图→配音→合成流程
- ✅ 4种主题风格

---

## 许可与贡献

- **开源协议**：MIT License
- **贡献指南**：欢迎提交PR或Issue
- **联系方式**：通过QClaw技能市场联系作者

---

## 致谢

- **edge-tts**：Microsoft Edge TTS引擎
- **ffmpeg**：视频处理底层
- **html2image**：headless Chrome截图
- **Jinja2**：HTML模板引擎
- **QClaw**：技能运行环境

---

**最后更新**：2026-05-25  
**技能版本**：v4.0（内核）+ v6.0（功能标注）  
**GitHub**：（待发布）  
**下载地址**：`C:\Users\admin\.qclaw\workspace\exported_skills\web-presentation-video.zip`
