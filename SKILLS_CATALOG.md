# Claude Code Skills 目录

> 自动维护 | 最后更新: 2026-06-06

---

## 🎨 前端设计 & 审美

| Skill | 命令/触发 | 用途 | 适用场景 |
|-------|----------|------|---------|
| **impeccable** | `/impeccable <sub>` | AI 前端设计语言，20+ 子命令（craft/audit/critique/polish/bolder/quieter/overdrive 等），内置反模式规则禁止 Inter/Roboto 字体、纯黑纯白、卡片套卡片等 | 网站、落地页、仪表盘、产品 UI、组件、表单 |
| **design-taste-frontend** | 自动触发（检测前端任务） | Anti-slop 前端 skill v2，三档调节器（DESIGN_VARIANCE / MOTION_INTENSITY / VISUAL_DENSITY），自动推断设计方向 | 落地页、作品集、改版项目 |
| **taste-skill-v1** | 自动触发 | taste-skill v1 原版，向后兼容 | 依赖 v1 行为的旧项目 |
| **soft-skill** | 自动触发 | 高端奢华 UI：柔和对比、大留白、高级字体、弹簧动画 | 高端品牌站、Premium SaaS |
| **minimalist-skill** | 自动触发 | 极简编辑风：暖单色调、印刷级排版、平板便当网格、无渐变重阴影 | Notion/Linear 风格产品 |
| **brutalist-skill** | 自动触发 | 瑞士工业风：刚性网格、极端字号对比、实用主义色彩、模拟退化效果 | 数据密集仪表盘、另类作品集 |
| **redesign-skill** | 自动触发 | 已有网站/App 升级改造，先审计再修复，不破坏功能 | 已有项目的设计翻新 |
| **image-to-code-skill** | 自动触发 | 图片→代码：先生成设计参考图→深度分析→实现 | 视觉优先的网页任务 |
| **imagegen-frontend-web** | 自动触发 | 网页设计参考图生成，每区块一图，不合并 | 落地页、营销站设计稿 |
| **imagegen-frontend-mobile** | 自动触发 | 移动端 App 概念图生成，iOS/Android 原生感 | App 设计稿、多屏流程 |
| **brandkit** | 自动触发 | 品牌识别板生成：Logo 系统、调色板、字体、Identity Deck | 品牌设计前期探索 |
| **gpt-tasteskill** | 自动触发 | GSAP 高级动效：AIDA 页面结构、真实随机布局、严格 ScrollTrigger | 需要复杂滚动动画的页面 |
| **stitch-skill** | 自动触发 | Google Stitch 设计系统集成，生成 DESIGN.md | 使用 Stitch 的项目 |
| **output-skill** | 自动触发 | 强制完整代码生成，禁止占位符，处理 token 截断 | 需要完整输出的任务 |

---

## 📚 学术写作 & 出版

| Skill | 命令/触发 | 用途 | 适用场景 |
|-------|----------|------|---------|
| **nature-citation** | 用户提到"分段引用/补引用/Nature系列引用" | Nature/CNS 严格引用：自动匹配 Nature Portfolio + Science + Cell Press 子刊 | 学术论文引用补充 |
| **nature-data** | 用户提到"数据可用性/FAIR/存储库" | Nature 数据可用性声明、存储库规划、FAIR 元数据检查 | 投稿前的数据声明准备 |
| **nature-figure** | 用户要求"做图/期刊图表" | 投稿级科学图表（Python/matplotlib 或 R/ggplot2），SVG/PDF/TIFF 输出 | Nature 等高分期刊图表 |
| **nature-paper2ppt** | 用户要求"做论文PPT/组会PPT" | 论文→Nature 风格中文 PPTX，自动选图+中文解说+演讲备注 | 组会报告、论文分享 |
| **nature-polishing** | 用户要求"润色/改写/翻译学术段落" | Nature 风格学术英语润色+重构，基于 Scientific English Writing 原则 | 投稿前英文润色 |
| **nature-reader** | 用户要求"翻译论文/做精读" | 全文双语精读 Markdown，图表就近嵌入，保留源锚点 | 逐段翻译整篇论文 |
| **nature-response** | 用户提到"审稿回复/逐点回复" | 审稿意见逐点回复函（rebuttal letter）起草/审查/修改 | 大修/小修后的回复 |
| **edit-article** | 用户要求"编辑文章/改进结构" | 文章编辑：段落重构、清晰度提升、文字精简 | 非学术类的通用文章润色 |
| **writing-beats** | 用户有原材料要叙事组装 | Choose-your-own-adventure 式逐节写作 | 散料→叙事性文章 |
| **writing-fragments** | 用户想"碎片创作/头脑风暴" | 挖掘式采访，收集异质写作碎片 | 写作前的想法收集 |
| **writing-shape** | 用户有草稿需要成型 | 从笔记/碎片/初稿→结构化文章 | 已有材料需要整理成文 |

---

## 📊 演示 & 课件

| Skill | 命令/触发 | 用途 | 适用场景 |
|-------|----------|------|---------|
| **guizang-ppt-skill** | 用户提到"杂志风PPT/瑞士风PPT/web幻灯片" | 横向翻页网页 PPT（单 HTML），两种风格：电子杂志×电子墨水 或 瑞士国际主义 | 分享/演讲/发布会风格网页 PPT |
| **exampass-assistant** | `/exampass` | 课件→复习系统：上传 PPT/PDF/Word 自动生成教授式讲义+28题交互测试 | 期末复习、备考、课件转化 |

---

## 🔧 CAD / 工程

| Skill | 命令/触发 | 用途 | 适用场景 |
|-------|----------|------|---------|
| **autocad-drafting** | 使用 autocad-mcp 工具时 | AutoCAD 绘图：实体/图层/块/标注/P&ID/视图等 8 类工具 | DWG/DXF 图纸生成与修改 |
| **cad** | Build123d 建模请求 | STEP-first 3D CAD 建模（build123d/Python），支持关节、测量、导出 STL/3MF/DXF | 机械零件、装配体设计 |
| **cad-explorer** | 渲染 STEP/STL/URDF 等文件 | CAD/机器人模型可视化查看 | 3D 模型预览审查 |
| **sdf** | SDFormat 机器人模型 | SDF 仿真模型生成与验证（Gazebo 等仿真器） | 机器人仿真世界和模型 |
| **srdf** | MoveIt2 SRDF | MoveIt 规划语义（规划组/末端执行器/碰撞对） | 机器人运动规划配置 |
| **urdf** | URDF 机器人描述 | URDF 机器人结构生成（关节/惯量/碰撞/视觉几何） | ROS 机器人描述 |
| **step-parts** | 标准件查找 | step.parts 标准件目录搜索下载（螺丝/轴承/连接器） | 查找标准 CAD 零件 |
| **sendcutsend** | SendCutSend 下单前 | SendCutSend.com 订单预检（材料/厚度/服务兼容性） | 激光切割/CNC 外包前检查 |

---

## 💻 代码质量 & 开发流程

| Skill | 命令/触发 | 用途 | 适用场景 |
|-------|----------|------|---------|
| **code-review** | `/code-review` | Diff 审查：正确性 bug + 复用/简化/效率问题 | PR 审查、提交前检查 |
| **simplify** | `/simplify` | Diff 质量改进：复用/简化/效率，不找 bug | 代码优化清理 |
| **review** | `/review` | 双轴审查：Standards（编码规范）+ Spec（需求匹配） | 分支/PR 审查 |
| **security-review** | `/security-review` | 当前分支安全审查 | 安全审计 |
| **tdd** | TDD 开发 | 红-绿-重构循环，测试驱动开发 | 新功能/修 bug |
| **verify** | 验证改动 | 运行 App 确认改动生效 | 手动验证 PR/修复 |
| **diagnose** | 用户说"诊断/debug/坏了" | 严格诊断循环：复现→最小化→假设→插桩→修复→回归 | 硬 bug 和性能回归 |
| **improve-codebase-architecture** | 用户要求"改进架构" | 代码库架构深化：发现耦合/重构机会 | 架构重构 |
| **migrate-to-shoehorn** | 用户提到 shoehorn/替换 as | 测试文件 `as` 类型断言→@total-typescript/shoehorn 迁移 | TypeScript 测试类型 |
| **setup-pre-commit** | 用户要求"设置 pre-commit" | Husky + lint-staged + 类型检查 + 测试 | 新项目的提交前检查 |
| **init** | `/init` | 初始化 CLAUDE.md 代码库文档 | 新项目启动 |
| **claude-api** | 用户涉及 Anthropic SDK/API 时 | Claude API 参考：模型 ID/定价/缓存/token 计数/迁移 | 构建 Claude API 应用 |

---

## 🛠 工作流 & 效率

| Skill | 命令/触发 | 用途 | 适用场景 |
|-------|----------|------|---------|
| **find-skills** | 用户问"有技能能…/找skill" | 搜索和安装新 Skill | 扩展功能时 |
| **write-a-skill** | 用户要创建新 Skill | 按标准结构编写 Skill（渐进披露+打包资源） | 创建自定义 Skill |
| **to-issues** | `/to-issues` 或"拆成issues" | 计划/PRD→独立 Issues（tracer-bullet 垂直切片） | 需求→开发任务 |
| **to-prd** | `/to-prd` 或"生成PRD" | 对话上下文→PRD 并发布到 Issue 跟踪器 | 需求文档化 |
| **triage** | 用户要"分类issue/管理issue" | Issue 状态机管理（按角色驱动的分类流水线） | Issue 管理 |
| **handoff** | 用户要"交接/让其他agent继续" | 对话→交接文档 | Agent 间任务传递 |
| **grill-me** | 用户说"grill me/拷打我" | 深入拷问用户的设计/计划直到完全清晰 | 计划评审 |
| **grill-with-docs** | 用户要"对照领域模型拷问" | 拷问+领域模型对照+术语修正+文档实时更新 | 设计决策记录 |
| **prototype** | 用户要"原型/快速验证" | 快速原型：终端 App（状态/业务逻辑）或 UI 多方案切换 | 设计探索 |
| **build-your-own-lab** | `/build-your-own-lab [主题]` | 基于 build-your-own-x 教程合集引导从零构建 OS/数据库/Git/Shell 等底层技术，结合练习生成 | 学习底层技术、动手构建系统 |
| **scaffold-exercises** | 用户要"脚手架练习题" | 创建练习目录结构（章节/问题/解答/讲解） | 课程/教程练习设计 |
| **obsidian-vault** | 用户要"笔记/Obsidian" | Obsidian 笔记：搜索/创建/管理+wikilinks+索引 | Obsidian 知识库操作 |
| **loop** | `/loop [间隔] [命令]` | 定时循环执行命令 | 轮询状态/定时任务 |
| **deep-research** | 用户要"深入研究某话题" | 多源研究：搜索→抓取→对抗验证→综合报告 | 需要深度调研的专题 |
| **caveman** | `/caveman` 或"省token" | 超压缩沟通模式，节约 ~75% token | 大量对话时的 token 优化 |

---

## ⚙️ 系统 & 配置

| Skill | 命令/触发 | 用途 | 适用场景 |
|-------|----------|------|---------|
| **update-config** | 用户调整 settings.json | 配置 Claude Code：权限/hooks/环境变量/插件/MCP | 任何设置变更 |
| **keybindings-help** | 用户要"改快捷键" | 自定义键盘快捷键/和弦快捷键 | 修改默认键位 |
| **fewer-permission-prompts** | 用户想"减少权限弹窗" | 扫描常用只读命令，添加优先允许列表 | 权限弹窗太多时 |

---

## 📋 简历求职

| Skill | 命令/触发 | 用途 | 适用场景 |
|-------|----------|------|---------|
| **resume-ats-optimizer** | 用户需要"ATS优化/关键词匹配" | ATS 兼容优化、关键词匹配度分析、格式检查 | 投递前检查简历通过率 |
| **resume-bullet-writer** | 用户需要"优化bullet/加强描述" | STAR+XYZ 法则重写 bullet point，加入量化指标 | 简历描述平淡、缺乏量化 |
| **resume-tailor** | 用户需要"针对JD定制简历" | 针对具体 JD 定制简历内容，匹配关键词 | 投不同岗位需要差异化 |
| **resume-quantifier** | 用户需要"添加量化数据" | 寻找机会添加量化指标，估算合理范围 | 简历缺少数字和成果 |
| **resume-formatter** | 用户需要"美化排版/格式" | ATS 友好格式化、清晰排版、专业布局 | 简历排版单调或混乱 |
| **resume-section-builder** | 用户需要"构建简历章节" | 按经验和角色构建针对性简历章节 | 不确定某段经历怎么写 |
| **resume-version-manager** | 用户需要"管理多版本简历" | 跟踪不同版本、维护主简历 | 投多个方向需要版本管理 |
| **cover-letter-generator** | 用户需要"生成求职信" | 从简历+JD 生成个性化求职信 | 需要提交 cover letter |
| **job-description-analyzer** | 用户需要"分析JD" | 分析职位描述、计算匹配度、识别差距 | 不确定是否适合某岗位 |
| **interview-prep-generator** | 用户需要"面试准备" | 生成 STAR 故事、模拟面试题 | 面试前准备 |
| **linkedin-profile-optimizer** | 用户需要"优化LinkedIn" | LinkedIn 搜索优化、可见性提升 | 求职季需要曝光 |
| **tech-resume-optimizer** | 用户要做"技术岗简历" | 软件工程/PM/技术岗简历优化 | 投技术类岗位 |
| **executive-resume-writer** | 用户要做"高管简历" | C-suite/VP 级简历撰写 | 高管级别求职 |
| **academic-cv-builder** | 用户要做"学术CV" | 学术 CV（出版物/基金/教学） | 学术/科研岗位申请 |
| **career-changer-translator** | 用户需要"转行简历" | 跨行业可迁移技能识别与转换 | 转行求职 |
| **creative-portfolio-resume** | 用户要做"创意岗简历" | 创意岗简历（设计/艺术方向） | 投设计/创意类岗位 |
| **salary-negotiation-prep** | 用户要"薪资谈判" | 市场薪酬调研、谈判策略、还价脚本 | 接到 offer 后谈薪 |
| **offer-comparison-analyzer** | 用户要"对比offer" | 多 offer 总包对比分析 | 同时拿到多个 offer |
| **portfolio-case-study-writer** | 用户要"作品集案例" | 简历 bullet→作品集案例转化 | 需要详细作品集 |
| **reference-list-builder** | 用户要"推荐人列表" | 专业推荐人列表格式与准备 | 面试后需要提交推荐人 |

---

## 🎯 其他

| Skill | 命令/触发 | 用途 | 适用场景 |
|-------|----------|------|---------|
| **cyber-eyes** | 用户发送图片/截图时 | 千问 VL 图片识别转文字 | 看图/识图/读图 |
| **pdf-extraction** | 读取 PDF 文件时 | 用 pdfplumber 精准提取 PDF 中的文字、表格和元数据 | 带表格/复杂排版的 PDF 文档 |
| **git-guardrails-claude-code** | 用户要"防误操作git" | 阻断危险 git 命令（push --force / reset --hard / branch -D 等） | Git 安全防护 |
| **run** | `/run` 或"跑一下" | 启动项目 App 验证改动 | 实际运行确认 |
