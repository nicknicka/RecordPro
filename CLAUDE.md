# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 项目概述

RecordPro（拉屎日历）— 一款类似心情记录的排便日历 App，帮助用户记录和观察排便情况。

- **主要平台**：iOS（手机为主）
- **技术栈**：SwiftUI + SwiftData
- **用户模式**：支持多人使用，每人只记录自己的数据
- **PRD 文档**：`prd.md`

## 设计原则（来自 PRD）

1. **极简操作**：快速记录，拉完就记完，不要复杂表单
2. **侧重感受**：质量用"感受"描述而非"外观"
3. **经期辅助**：经期标记只是辅助准确记录的手段，不做独立功能
4. **语气温和**：多鼓励少警告，提示要友好不焦虑
5. **仅供参考**：健康提示仅供参考，不适请就医

## 核心数据模型

```swift
Record:
  - date: Date           // 日期 + 具体时间（默认当前，支持补记）
  - quality: Quality     // 很费力 / 挺顺畅 / 有点稀 / 拉肚子
  - color: Color         // 正常 / 偏深 / 偏浅 / 红色带血 / 黑色 / 无法判断 / 没关注
  - states: [State]      // 经期中 / 吃了带色食物 / 身体不适
  - note: String?        // 可选备注
```

## 核心功能模块

| 模块 | 说明 |
|------|------|
| **记录** | 快速记录界面，选择质量/颜色/状态，支持补记 |
| **日历视图** | 月历展示，用 💩 emoji 标记次数，点击查看详情 |
| **统计分析** | 频率/时间规律/质量分布/一周规律 + 趋势图表 |
| **健康提示** | 表扬类 + 提醒类，语气温和，频率控制 |
| **辅助功能** | 提醒记录、数据导出、隐私锁、编辑/删除 |

---

## MANDATORY: Agent Workflow

每个新 agent session 必须遵循此工作流：

### Step 1: 初始化环境

```bash
# 首次或依赖变更时
./init.sh

# 日常开发（Xcode 项目建立后）
xcodebuild build -scheme RecordPro -destination 'platform=iOS Simulator,name=iPhone 16'
```

### Step 2: 选择下一个任务

读取 `task.json`，选择一个任务：
1. 优先选择 `passes: false` 的任务
2. 考虑依赖关系 — 基础功能优先
3. 选择最高优先级的未完成任务

### Step 3: 实现任务

- 仔细阅读任务描述和步骤
- 遵循现有代码模式和约定
- 参考 `prd.md` 确保符合产品需求

### Step 4: 测试验证

**强制测试要求：**

1. **大幅度页面修改**（新建页面、重写组件、修改核心交互）：
   - 必须在 Xcode Simulator 中验证
   - 确认页面正确加载和渲染
   - 验证交互功能正常

2. **小幅度代码修改**（修复 bug、调整样式、添加辅助函数）：
   - 运行单元测试验证
   - 确保 `xcodebuild build` 无错误

3. **所有修改必须通过**：
   - 编译无错误、无警告
   - 单元测试通过
   - UI 在 Simulator 中正常显示

**测试清单：**
- [ ] 编译通过，无 Swift 错误
- [ ] 单元测试通过
- [ ] 功能在 Simulator 中正常工作（UI 相关修改）
- [ ] 符合 PRD 中的设计原则

### Step 5: 更新进度

写入 `progress.txt`：

```
## [日期] - Task: [任务描述]

### What was done:
- [具体改动]

### Testing:
- [测试方式]

### Notes:
- [后续 agent 需要注意的事项]
```

### Step 6: 提交更改（包含 task.json 更新）

**所有更改必须在同一个 commit 中提交：**

1. 更新 `task.json`，将任务 `passes` 从 `false` 改为 `true`
2. 更新 `progress.txt` 记录工作内容
3. 一次性提交所有更改：

```bash
git add .
git commit -m "[type]: [description]"
```

**规则：**
- 只有所有步骤验证通过后才标记 `passes: true`
- 不删除或修改任务描述
- 不从列表中移除任务
- 一个 task 的所有内容（代码、progress.txt、task.json）在同一个 commit 中提交

---

## 项目结构（目标）

```
RecordPro/
├── CLAUDE.md              # 本文件
├── prd.md                 # 产品需求文档
├── task.json              # 任务定义（source of truth）
├── progress.txt           # 进度日志
├── init.sh                # 初始化脚本
└── RecordPro/             # Xcode 项目
    ├── RecordPro.xcodeproj
    ├── RecordPro/
    │   ├── App/           # App 入口和生命周期
    │   ├── Models/        # SwiftData 模型
    │   ├── Views/         # SwiftUI 视图
    │   │   ├── Record/    # 记录相关页面
    │   │   ├── Calendar/  # 日历视图
    │   │   ├── Stats/     # 统计分析
    │   │   └── Settings/  # 设置
    │   ├── ViewModels/    # 视图模型（如需要）
    │   └── Utilities/     # 工具类和扩展
    └── RecordProTests/    # 单元测试
```

## 编码约定

- SwiftUI 声明式 UI，优先使用系统原生组件
- SwiftData 进行数据持久化
- 遵循 Apple Human Interface Guidelines
- 使用 Swift Concurrency（async/await）处理异步操作
- 中文 UI 文案，代码注释使用中文

---

## 阻塞处理

**任务无法完成时：**

**禁止：**
- ❌ 提交 git commit
- ❌ 将 task.json 的 passes 设为 true
- ❌ 假装任务已完成

**必须：**
- ✅ 在 progress.txt 中记录当前进度和阻塞原因
- ✅ 输出清晰的阻塞信息，说明需要人工做什么
- ✅ 停止任务，等待人工介入

---

## Key Rules

1. **One task per session** — 专注完成一个任务
2. **Test before marking complete** — 所有步骤必须通过
3. **Simulator testing for UI** — 新建或大幅修改页面必须在模拟器测试
4. **Document in progress.txt** — 帮助后续 agent 理解工作
5. **One commit per task** — 所有更改在同一个 commit 中提交
6. **Never remove tasks** — 只能将 `passes: false` 改为 `true`
7. **Stop if blocked** — 需要人工介入时，不提交，输出阻塞信息并停止
8. **Reference PRD** — 实现时参考 `prd.md` 确保符合产品需求
